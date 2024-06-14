In the previous section, we used the Go testing package’s benchmarking support, and gotest’s standard `-cpuprofile` and `-memprofile` flags to generate profiles. In a standalone program, we have to import `runtime/pprof` and add a few lines of code to capture our profiles.

The [`runtime/pprof`](https://pkg.go.dev/runtime/pprof) package in Go provides several predefined profiles to help diagnose performance issues in Go programs. Here are the main predefined profiles:

1. **cpu**: Where program spends time consuming CPU cycles
2. **heap**: Sampling of heap allocations, current and historical, and checking for leaks
3. **threadcreate**: Stack traces that led to the creation of new OS threads.
4. **goroutine**: Stack traces of all current goroutines.
5. **block**: Stack traces that led to blocking on synchronization primitives.
6. **mutex**: Stack traces that led to holding a contended mutex.

For our exploration, we'll revisit the semaphore-based version of our port scanner to demonstrate most of the profiles above.

> `profiling/portscan/main.go`

```go
package main

import (
	"context"
	"errors"
	"flag"
	"fmt"
	"log"
	"math/rand/v2"
	"net"
	"os"
	"runtime"
	"runtime/pprof"
	"sort"
	"strconv"
	"strings"
	"time"

	"golang.org/x/sync/semaphore"
)

var (
	host                string
	ports               string
	numWorkers          int
	timeout             int
	profileDir          string
	cpuprofile          string
	memprofile          string
	blockprofile        string
	mutexprofile        string
	goroutineprofile    string
	threadcreateprofile string
)

func init() {
	flag.StringVar(&host, "host", "127.0.0.1", "Host to scan.")
	flag.StringVar(&ports, "ports", "5000-5500", "Port(s) (e.g. 80, 22-100).")
	flag.IntVar(&numWorkers, "workers", runtime.NumCPU(), "Number of workers. Defaults to system's number of CPUs.")
	flag.IntVar(&timeout, "timeout", 5, "Timeout in seconds (default is 5).")
	flag.StringVar(&profileDir, "profile-dir", "profiling/profiles", "Directory to store profiles.")
	flag.StringVar(&cpuprofile, "cpuprofile", "", "write cpu profile to file")
	flag.StringVar(&memprofile, "memprofile", "", "write memory profile to file")
	flag.StringVar(&blockprofile, "blockprofile", "", "write block profile to file")
	flag.StringVar(&mutexprofile, "mutexprofile", "", "write mutex profile to file")
	flag.StringVar(&goroutineprofile, "goroutineprofile", "", "write goroutine profile to file")
	flag.StringVar(&threadcreateprofile, "threadcreateprofile", "", "write threadcreate profile to file")
}

func main() {
	flag.Parse()

	if cpuprofile != "" {
		pf, err := os.Create(fmt.Sprintf("%s/%s.cpu.pprof", profileDir, cpuprofile))
		if err != nil {
			log.Fatalln(err)
		}
		defer pf.Close()

		if err := pprof.StartCPUProfile(pf); err != nil {
			log.Fatalln(err)
		}
		defer pprof.StopCPUProfile()
	}

	if blockprofile != "" {
		pf, err := os.Create(fmt.Sprintf("%s/%s.block.pprof", profileDir, blockprofile))
		if err != nil {
			log.Fatalln(err)
		}
		defer pf.Close()
		runtime.SetBlockProfileRate(1)             // enables block profiling
		defer pprof.Lookup("block").WriteTo(pf, 0) //nolint:errcheck
	}

	if mutexprofile != "" {
		pf, err := os.Create(fmt.Sprintf("%s/%s.mutex.pprof", profileDir, mutexprofile))
		if err != nil {
			log.Fatalln(err)
		}
		defer pf.Close()
		runtime.SetMutexProfileFraction(1)         // enables mutex profiling
		defer pprof.Lookup("mutex").WriteTo(pf, 0) //nolint:errcheck
	}

	if goroutineprofile != "" {
		pf, err := os.Create(fmt.Sprintf("%s/%s.goroutine.pprof", profileDir, goroutineprofile))
		if err != nil {
			log.Fatalln(err)
		}
		defer pf.Close()
		defer pprof.Lookup("goroutine").WriteTo(pf, 0) //nolint:errcheck
	}

	portsToScan, err := parsePortsToScan(ports)
	if err != nil {
		fmt.Printf("failed to parse ports to scan: %s", err)
		os.Exit(1)
	}

	sem := semaphore.NewWeighted(int64(numWorkers))
	openPorts := make([]int, 0)
	ctx, cancel := context.WithTimeout(context.Background(), time.Duration(timeout)*time.Second)
	defer cancel()

	for _, port := range portsToScan {
		if err := sem.Acquire(ctx, 1); err != nil {
			fmt.Printf("failed to acquire semaphore: %v", err)
			break
		}

		go func(port int) {
			defer sem.Release(1)
			sleepy(10)
			p := scan(host, port)
			if p != 0 {
				openPorts = append(openPorts, p)
			}
		}(port)
	}

	if err := sem.Acquire(ctx, int64(numWorkers)); err != nil {
		fmt.Printf("failed to acquire semaphore: %v", err)
	}

	fmt.Println()
	sort.Ints(openPorts)
	for _, p := range openPorts {
		fmt.Printf("%d - open\n", p)
	}

	if memprofile != "" {
		pf, err := os.Create(fmt.Sprintf("%s/%s.mem.pprof", profileDir, memprofile))
		if err != nil {
			log.Fatalln(err)
		}
		defer pf.Close()
		runtime.GC() // get up-to-date statistics
		if err := pprof.WriteHeapProfile(pf); err != nil {
			log.Fatalln(err)
		}
	}
}
```

This version of the program is instrumented to capture all but one profile (i.e. `threadcreate`). By specifying one or more the profiles you'd like to create at execution time, profiles will be generated and subsequently be usable with `go tool pprof`.

```bash
go run ./profiling/portscan/main.go \
                -ports=5430-5440 \
                -timeout=15 \
                -profile-dir=./profiling/profiles \
                -cpuprofile=semaphore \
                -memprofile=semaphore \
                -blockprofile=semaphore \
                -mutexprofile=semaphore \
                -goroutineprofile=semaphore
5437 CLOSED (dial tcp 127.0.0.1:5437: connect: connection refused)
5433 CLOSED (dial tcp 127.0.0.1:5433: connect: connection refused)
5439 CLOSED (dial tcp 127.0.0.1:5439: connect: connection refused)
5434 CLOSED (dial tcp 127.0.0.1:5434: connect: connection refused)
5440 CLOSED (dial tcp 127.0.0.1:5440: connect: connection refused)
5436 CLOSED (dial tcp 127.0.0.1:5436: connect: connection refused)
5431 CLOSED (dial tcp 127.0.0.1:5431: connect: connection refused)
5435 CLOSED (dial tcp 127.0.0.1:5435: connect: connection refused)
5438 CLOSED (dial tcp 127.0.0.1:5438: connect: connection refused)
5430 CLOSED (dial tcp 127.0.0.1:5430: connect: connection refused)

5432 - open
```
In the above, the program is invoked with all of the supported profile options specified, thereby generating the following files:

- `profiling/profiles/semaphore.cpu.pprof`
- `profiling/profiles/semaphore.mem.pprof`
- `profiling/profiles/semaphore.block.pprof`
- `profiling/profiles/semaphore.mutex.pprof`
- `profiling/profiles/semaphore.goroutine.pprof`

From here, we can invoke `go tool pprof` with each file to examine the results.

### CPU

```bash
go tool pprof profiling/profiles/semaphore.cpu.pprof      
File: main
Type: cpu
Time: Jun 14, 2024 at 2:06am (EDT)
Duration: 9.19s, Total samples = 10ms ( 0.11%)
Entering interactive mode (type "help" for commands, "o" for options)
(pprof) top
Showing nodes accounting for 10ms, 100% of 10ms total
      flat  flat%   sum%        cum   cum%
      10ms   100%   100%       10ms   100%  runtime/pprof.mach_vm_region
         0     0%   100%       10ms   100%  main.main
         0     0%   100%       10ms   100%  runtime.main
         0     0%   100%       10ms   100%  runtime/pprof.(*Profile).WriteTo
         0     0%   100%       10ms   100%  runtime/pprof.(*profileBuilder).readMapping
         0     0%   100%       10ms   100%  runtime/pprof.machVMInfo
         0     0%   100%       10ms   100%  runtime/pprof.newProfileBuilder
         0     0%   100%       10ms   100%  runtime/pprof.printCountCycleProfile
         0     0%   100%       10ms   100%  runtime/pprof.writeMutex
         0     0%   100%       10ms   100%  runtime/pprof.writeProfileInternal
(pprof) 
```

### Memory

"In Use" memory profiling is the default. Note that if you get an empty profile sometimes, it simply means that you captured the in-use memory profile at a point in time where there was no memory in use (typically at the end of your program execution).

```bash
go tool pprof profiling/profiles/semaphore.mem.pprof 
File: main
Type: inuse_space
Time: Jun 14, 2024 at 2:06am (EDT)
Entering interactive mode (type "help" for commands, "o" for options)
(pprof) top
Showing nodes accounting for 1.16MB, 100% of 1.16MB total
      flat  flat%   sum%        cum   cum%
    1.16MB   100%   100%     1.16MB   100%  runtime/pprof.StartCPUProfile
         0     0%   100%     1.16MB   100%  main.main
         0     0%   100%     1.16MB   100%  runtime.main
(pprof) 

```

"Allocation" memory profiling can be obtained using the `--alloc_space` flag.

```bash
go tool pprof --alloc_space profiling/profiles/semaphore.mem.pprof
File: main
Type: alloc_space
Time: Jun 14, 2024 at 2:06am (EDT)
Entering interactive mode (type "help" for commands, "o" for options)
(pprof) top
Showing nodes accounting for 1.16MB, 100% of 1.16MB total
      flat  flat%   sum%        cum   cum%
    1.16MB   100%   100%     1.16MB   100%  runtime/pprof.StartCPUProfile
         0     0%   100%     1.16MB   100%  main.main
         0     0%   100%     1.16MB   100%  runtime.main
(pprof) 
```

> Caution: There is a [known inconsistency](https://github.com/golang/go/issues/65328) between memory profiles generated by `go test` and those generated by `runtime/pprof` mainly surrounding the dafault behavior aforementioned.

### Block

```bash
go tool pprof profiling/profiles/semaphore.block.pprof            
File: main
Type: delay
Time: Jun 14, 2024 at 2:06am (EDT)
Entering interactive mode (type "help" for commands, "o" for options)
(pprof) top
Showing nodes accounting for 9s, 100% of 9s total
      flat  flat%   sum%        cum   cum%
        9s   100%   100%         9s   100%  runtime.selectgo
         0     0%   100%         9s   100%  golang.org/x/sync/semaphore.(*Weighted).Acquire
         0     0%   100%         9s   100%  main.main
         0     0%   100%         9s   100%  runtime.main
(pprof) 
```

### Mutex

```bash
go tool pprof profiling/profiles/semaphore.mutex.pprof 
File: main
Type: delay
Time: Jun 14, 2024 at 2:06am (EDT)
Entering interactive mode (type "help" for commands, "o" for options)
(pprof) top
Showing nodes accounting for 243.29us, 100% of 243.29us total
      flat  flat%   sum%        cum   cum%
  243.29us   100%   100%   243.29us   100%  runtime._LostContendedRuntimeLock
(pprof) 
```

### Goroutines

```bash
go tool pprof profiling/profiles/semaphore.goroutine.pprof 
File: main
Type: goroutine
Time: Jun 14, 2024 at 2:06am (EDT)
Entering interactive mode (type "help" for commands, "o" for options)
(pprof) top
Showing nodes accounting for 2, 100% of 2 total
      flat  flat%   sum%        cum   cum%
         1 50.00% 50.00%          1 50.00%  runtime.gopark
         1 50.00%   100%          1 50.00%  runtime.goroutineProfileWithLabels
         0     0%   100%          1 50.00%  main.main
         0     0%   100%          1 50.00%  runtime.main
         0     0%   100%          1 50.00%  runtime/pprof.(*Profile).WriteTo
         0     0%   100%          1 50.00%  runtime/pprof.profileWriter
         0     0%   100%          1 50.00%  runtime/pprof.runtime_goroutineProfileWithLabels
         0     0%   100%          1 50.00%  runtime/pprof.writeGoroutine
         0     0%   100%          1 50.00%  runtime/pprof.writeRuntimeProfile
         0     0%   100%          1 50.00%  time.Sleep
(pprof)
```

### Threadcreate

This kind of profile is not often used or very well documented, unfortunately. There are a number of issues that have been [documented](https://github.com/golang/go/issues/6104) about it and it's generally [recommended that you avoid it](https://github.com/DataDog/go-profiler-notes/tree/main/guide#threadcreate-profiler) for the time being.

## Exercise 3

Time to instrument with `runtime/pprof`! Your task is to instrument a `main.go` file that makes use of the refactored port scanner from our last session. See [https://github.com/idiomat/dodtnyt/blob/main/e2/main.go](https://github.com/idiomat/dodtnyt/blob/main/e2/main.go).

### Objectives

1. Instrument `main.go` to support at least two profiles, `block` and `mutex`.
2. Use `go tool pprof` to explore the generated profiles and identify the most resource-intensive aspects of the program.
3. Discuss the difference in the profiles for the semaphore-based scanner vs the fan-out/fan-in scanner with teammates in breakout room.

## Benchmarking vs Profiling

1. Benchmark first, profile later: Start with benchmarking to identify which parts of your code need optimization. Then, use profiling to understand why these parts are slow.
2. Use benchmarks to validate optimizations: After profiling and optimizing your code, use benchmarks to validate that your changes have improved performance.
3. Analyze benchmark variability: If you notice significant variability in benchmark results, use profiling to understand the underlying causes.
4. Profile during benchmark runs: For deeper insights, profile your application while running benchmarks to capture detailed performance data.
5. Automate both: Automate running benchmarks and capturing profiles regularly to continuously monitor and improve performance. Maybe as test flags in your CI environment.

## Additional Exploration

- Profiling data can be made available to `go tool pprof` via an [HTTP server](https://pkg.go.dev/net/http/pprof#hdr-Usage_examples) running in your application.