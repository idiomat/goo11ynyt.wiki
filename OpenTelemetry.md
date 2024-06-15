The fundamentals of OpenTelemetry can be learned through the docs at [https://opentelemetry.io/docs]. Our focus here will be in showing how we can instrument an application to emit traces to a third-party vendor using the OTel-compatible Go SDK.

We'll use Honeycomb as the backend for our traces so familiarize yourself with their [guide](https://docs.honeycomb.io/send-data/go/opentelemetry-sdk/) to set things up quickly for a Go program.

Consider a refactored version of the embedding generator we explored in the last session. We've instrumented it to emit traces like so:

> `otel/main.go`

```go
package main

import (
	"context"
	"flag"
	"log"
	"net/http"
	"net/url"
	"os"
	"time"

	"github.com/idiomat/goo11ynyt/otel/embed"
	"github.com/pgvector/pgvector-go"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/otlp/otlptrace"
	"go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/sdk/trace"
	oteltrace "go.opentelemetry.io/otel/trace"
	"gorm.io/driver/postgres"
	"gorm.io/gorm"
	"gorm.io/gorm/clause"
	"gorm.io/gorm/logger"
	"gorm.io/plugin/opentelemetry/tracing"
)

var bookPath string
var db *gorm.DB

func init() {
	flag.StringVar(&bookPath, "book", "", "path to the book ")
	flag.Parse()

	var err error
	var dsn = "postgres://postgres:password@localhost:5432/test?sslmode=disable"
	db, err = gorm.Open(postgres.Open(dsn), &gorm.Config{
		Logger:          logger.Default.LogMode(logger.Silent),
		CreateBatchSize: 1000,
	})
	if err != nil {
		log.Fatalln("failed to connect database", err)
	}

	if err := db.Use(tracing.NewPlugin(tracing.WithoutMetrics())); err != nil {
		log.Fatalln("failed to use tracing plugin", err)
	}

	if err := db.Exec("CREATE EXTENSION IF NOT EXISTS vector").Error; err != nil {
		log.Fatalln("failed to create extension", err)
	}

	if err := db.AutoMigrate(&embed.Book{}, &embed.BookEmbedding{}); err != nil {
		log.Fatalln("failed to migrate", err)
	}

	if err := db.Exec("CREATE INDEX ON book_embeddings USING hnsw (embedding vector_l2_ops)").Error; err != nil {
		log.Fatalln("failed to create index", err)
	}
}

func main() {
	ctx := context.Background()

	// Configure a new OTLP exporter using environment variables for sending data to Honeycomb over gRPC
	client := otlptracegrpc.NewClient()
	exp, err := otlptrace.New(ctx, client)
	if err != nil {
		log.Fatalf("failed to initialize exporter: %e", err)
	}

	// Create a new tracer provider with a batch span processor and the otlp exporter
	tp := trace.NewTracerProvider(
		trace.WithBatcher(exp),
	)

	// Handle shutdown to ensure all sub processes are closed correctly and telemetry is exported
	defer func() {
		_ = exp.Shutdown(ctx)
		_ = tp.Shutdown(ctx)
	}()

	// Register the global Tracer provider
	otel.SetTracerProvider(tp)

	// Register the W3C trace context and baggage propagators so data is propagated across services/processes
	otel.SetTextMapPropagator(
		propagation.NewCompositeTextMapPropagator(
			propagation.TraceContext{},
			propagation.Baggage{},
		),
	)

	tracer := otel.Tracer("app")
	ctx, span := tracer.Start(ctx, "main", oteltrace.WithAttributes(
		attribute.String("book", bookPath),
	))
	defer span.End()

	log.Println("Start")

	if bookPath == "" {
		log.Fatalln("book path is required")
	}

	f, err := os.Open(bookPath)
	if err != nil {
		log.Fatalln(err)
	}
	defer f.Close()

	var b embed.Book
	if err := db.WithContext(ctx).FirstOrCreate(
		&b,
		embed.Book{Title: "Meditations", Author: "Marcus Aurelius"},
	).Error; err != nil {
		log.Fatalln("failed to create book", err)
	}

	var endpoint *url.URL
	if endpoint, err = url.Parse("http://localhost:11434/api/embeddings"); err != nil {
		log.Fatalln(err)
	}

	chunker, err := embed.NewChunker(
		embed.DefaultChunkSize,
		embed.DefaultChunkOverlap,
	)
	if err != nil {
		log.Fatalln(err)
	}

	httpClient := http.Client{Timeout: 30 * time.Second}
	eg, err := embed.NewGenerator(&httpClient, endpoint, embed.DefaultModel)
	if err != nil {
		log.Fatalln(err)
	}

	log.Println("Chunking book...")

	chunks, err := chunker.Chunk(ctx, f)
	if err != nil {
		log.Fatalln(err)
	}

	bookEmbeddings := make([]embed.BookEmbedding, 0, len(chunks))

	for _, chunk := range chunks[:10] { // only process the first 10 chunks for now
		log.Println("Generating embeddings for chunk...")

		vals, err := eg.Generate(ctx, chunk)
		if err != nil {
			log.Fatalln(err)
		}

		bookEmbeddings = append(bookEmbeddings, embed.BookEmbedding{
			BookID:    b.ID,
			Text:      chunk,
			Embedding: pgvector.NewVector(vals),
		})
	}

	if err := db.WithContext(ctx).Save(&bookEmbeddings).Error; err != nil {
		log.Fatalln("failed to save book embeddings", err)
	}

	log.Println("Testing query for embeddings...")

	str := "How short lived the praiser and the praised, the one who remembers and the remembered."

	strEmbedding, err := eg.Generate(ctx, str)
	if err != nil {
		log.Fatalln(err)
	}

	var bookEmbeddingResults []embed.BookEmbedding
	db.WithContext(ctx).Clauses(
		clause.OrderBy{
			Expression: clause.Expr{
				SQL: "embedding <-> ?",
				Vars: []interface{}{
					pgvector.NewVector(strEmbedding),
				},
			},
		},
	).Limit(1).Find(&bookEmbeddingResults)

	for _, be := range bookEmbeddingResults {
		log.Println(be.Text[:100])
	}

	// ensure all spans are finished before the program exits
	span.End()
	tp.Shutdown(ctx) //nolint:errcheck
	log.Println("Done")
}
```

> Don't forget to add the expected environment variables for this to work as implemented above (i.e. `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, and `OTEL_SERVICE_NAME`).

Note the initialization of tracer which is used to start a root span `main` for our program. Next, we instrument the chunker and generator.

> `otel/embed/chunker.go`

```go
package embed

import (
	"bufio"
	"context"
	"errors"
	"io"
	"strings"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/trace"
)

const DefaultChunkSize = 512
const DefaultChunkOverlap = 128

type Chunker struct {
	chunkSize    int
	chunkOverlap int
}

func (c *Chunker) validate() error {
	if c.chunkSize == 0 {
		return errors.New("chunkSize is required")
	}
	if c.chunkOverlap == 0 {
		return errors.New("chunkOverlap is required")
	}
	return nil
}

func NewChunker(chunkSize, chunkOverlap int) (*Chunker, error) {
	c := &Chunker{chunkSize: chunkSize, chunkOverlap: chunkOverlap}
	if c.chunkSize == 0 {
		c.chunkSize = DefaultChunkSize
	}
	if c.chunkOverlap == 0 {
		c.chunkOverlap = DefaultChunkOverlap
	}
	return c, c.validate()
}

func (c *Chunker) Chunk(ctx context.Context, rdr io.Reader) ([]string, error) {
	_, span := otel.Tracer("app").Start(ctx, "Chunker.Chunk", trace.WithAttributes(
		attribute.Int("chunkSize", c.chunkSize),
		attribute.Int("chunkOverlap", c.chunkOverlap),
	))
	defer span.End()

	var chunks []string                     // store the final chunks of text
	var currentChunkBuilder strings.Builder // helps efficiently build the current chunk of text
	var currentChunkWords int               // keeps track of the number of words in the current chunk

	scanner := bufio.NewScanner(rdr)
	for scanner.Scan() {
		words := strings.Fields(scanner.Text()) // split the line into words
		for _, word := range words {
			if currentChunkWords > 0 {
				currentChunkBuilder.WriteString(" ") // add a space before adding the next word
			}
			currentChunkBuilder.WriteString(word) // add the word to the current chunk
			currentChunkWords++                   // increment the number of words in the current chunk

			// build the full chunk
			if currentChunkWords >= c.chunkSize {
				chunks = append(chunks, currentChunkBuilder.String())
				overlapWords := strings.Fields(currentChunkBuilder.String())
				currentChunkBuilder.Reset()
				currentChunkWords = 0
				for i := len(overlapWords) - c.chunkOverlap; i < len(overlapWords); i++ {
					if currentChunkWords > 0 {
						currentChunkBuilder.WriteString(" ")
					}
					currentChunkBuilder.WriteString(overlapWords[i])
					currentChunkWords++
				}
			}
		}
	}

	// add the last chunk
	if currentChunkWords > 0 {
		chunks = append(chunks, currentChunkBuilder.String())
	}

	span.SetAttributes(attribute.Int("numChunks", len(chunks)))

	return chunks, nil
}
```

```go
package embed

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"net/url"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	"go.opentelemetry.io/otel/trace"
)

const DefaultModel = "all-minilm"

type Generator struct {
	model        string
	httpClient   *http.Client
	httpEndpoint *url.URL
}

func (g *Generator) validate() error {
	if g.httpClient == nil {
		return errors.New("httpClient is required")
	}
	if g.httpEndpoint == nil {
		return errors.New("httpEndpoint is required")
	}
	if g.model == "" {
		return errors.New("model is required")
	}
	return nil
}

func NewGenerator(httpClient *http.Client, endpoint *url.URL, model string) (*Generator, error) {
	g := &Generator{
		httpClient:   httpClient,
		httpEndpoint: endpoint,
		model:        model,
	}
	if g.model == "" {
		g.model = DefaultModel
	}
	return g, g.validate()
}

func (g *Generator) Generate(ctx context.Context, text string) ([]float32, error) {
	ctx, span := otel.Tracer("app").Start(ctx, "Generator.Generate", trace.WithAttributes(
		attribute.String("model", g.model),
		attribute.String("httpEndpoint", g.httpEndpoint.String()),
	))
	defer span.End()

	bs, err := json.Marshal(EndpointRequest{
		Model:  g.model,
		Prompt: text,
	})
	if err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return nil, err
	}

	req, err := http.NewRequestWithContext(
		ctx,
		http.MethodPost,
		g.httpEndpoint.String(),
		bytes.NewReader(bs),
	)
	if err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return nil, err
	}

	req.Header.Set("Content-Type", "application/json")
	res, err := g.httpClient.Do(req)
	if err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return nil, err
	}
	defer res.Body.Close()

	if res.StatusCode != http.StatusOK {
		span.RecordError(fmt.Errorf("unexpected status code: %s", res.Status))
		span.SetStatus(codes.Error, res.Status)
		return nil, fmt.Errorf("unexpected status code: %s", res.Status)
	}

	var response EndpointResponse
	if err := json.NewDecoder(res.Body).Decode(&response); err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return nil, err
	}

	return response.Embedding, nil
}

type EndpointRequest struct {
	Model  string `json:"model"`
	Prompt string `json:"prompt"`
}

type EndpointResponse struct {
	Embedding []float32 `json:"embedding"`
}
```

Note that in both chunker and generator, the first thing we do is create a new span from the incoming context which carries information about the root span we initialized back in `main`. This allows the SDK to associate each child span we create throughout our program with a parent span.

When we run our program, traces are emitted to the backend for consumption:

```bash
$ go run otel/*.go -book=data/pg2680.txt
2024/06/14 16:18:56 Start
2024/06/14 16:18:56 Chunking book...
2024/06/14 16:18:56 Generating embeddings for chunk...
2024/06/14 16:18:56 Generating embeddings for chunk...
2024/06/14 16:18:57 Generating embeddings for chunk...
2024/06/14 16:18:57 Generating embeddings for chunk...
2024/06/14 16:18:57 Generating embeddings for chunk...
2024/06/14 16:18:58 Generating embeddings for chunk...
2024/06/14 16:18:58 Generating embeddings for chunk...
2024/06/14 16:18:58 Generating embeddings for chunk...
2024/06/14 16:18:59 Generating embeddings for chunk...
2024/06/14 16:18:59 Generating embeddings for chunk...
2024/06/14 16:18:59 Testing query for embeddings...
2024/06/14 16:18:59 that he was this Wise Man, but that each strove after it as an ideal
2024/06/14 16:19:00 Done
```

[[https://github.com/idiomat/goo11ynyt.wiki.git/blob/main/images/trace.png|alt=Trace]]