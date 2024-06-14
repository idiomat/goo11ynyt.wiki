## Exercise 1

Now that you've seen what a typical performance optimization workflow might look like, it's time to apply what you've learned. In this exercise, you are tasked with investigating if you can further optimize the `WordLens` type's `FindPalindromes` method. Given that determining if one word is a palindrome does not have any dependencies on any other word, this creates an "embarassingly parallel" type of opportunity for improvement. Or does it?

### Objectives

1. Before you introduce concurrency, run the benchmarks for the _optimized_ version of the program first in order to generate the `benchmarking/wordlens/benchmarks/optimized.*` files that you'll need for `go tool pprof` and for `benchstat` later on.
2. Refactor the `FindPalindromes` method to perform its work concurrently using the `sync` package's `WaitGroup` and `Mutex` types.
3. Run the benchmarks on the new version of the code, making sure to not overwrite the initial profiles.
4. Compare the results using the techniques above. Was there any improvement to the program when the work was done concurrently? Show the benchmarks to prove it.

> Sample solution located `e1/*`. `Makefile` has useful targets you can emulate.

## Discussion

- Were the benchmark results surprising to you?
- Do you think using a different concurrency technique would be better?

## Exercise 2

In the previous exerice, you were asked to use the `sync` package's `WaitGroup` and `Mutex` types to implement concurrent palindrome search. In this exercise, your task is to investigate the effect of additional concurrency techniques, mainly:

- using channels for communication (no `sync.WaitGroup` or `sync.Mutex`)
- using a worker pool

### Objectives

1. Use channels synchronization and capture benchmark results.
2. Use worker pool and capture benchmark results.
3. Use `benchstat` to compare the benchmarks for the _optimized_ sequential version, the version from exervice 1 (uses `sync.WaitGroup` and `sync.Mutex`), and the two versions you'll create in this exercise.
4. You will be able to produce better formatted results with `benchstat` if all the implementations are benchmarked from the same package. See solution (`e2/*.go`) for how the instructor achieved this for educational purposes.

### Sample Output

Ultimately, your results should provide insights similar to the following:

```plain
$ benchstat \
	seq=./e2/benchmarks/sequential.bench.txt \
	mutex=./e2/benchmarks/mutex.bench.txt \
	channel=./e2/benchmarks/channel.bench.txt \
	workers=./e2/benchmarks/workers.bench.txt
```

```plain
goos: darwin
goarch: arm64
pkg: github.com/idiomat/goo11ynyt/e2
                      │     seq     │                  mutex                  │                 channel                 │                 workers                 │
                      │   sec/op    │    sec/op      vs base                  │    sec/op      vs base                  │    sec/op      vs base                  │
FindPalindromes/25-8    239.8n ± 1%    5772.0n ± 5%  +2307.51% (p=0.000 n=10)    7323.0n ± 5%  +2954.43% (p=0.000 n=10)    9358.0n ± 1%  +3803.23% (p=0.000 n=10)
FindPalindromes/50-8    935.2n ± 1%   10926.0n ± 2%  +1068.24% (p=0.000 n=10)   12366.5n ± 3%  +1222.27% (p=0.000 n=10)   17392.5n ± 5%  +1759.66% (p=0.000 n=10)
FindPalindromes/75-8    1.142µ ± 1%    15.773µ ± 4%  +1281.13% (p=0.000 n=10)    16.825µ ± 1%  +1373.29% (p=0.000 n=10)    24.055µ ± 4%  +2006.39% (p=0.000 n=10)
FindPalindromes/100-8   1.822µ ± 1%    19.950µ ± 6%   +994.95% (p=0.000 n=10)    22.024µ ± 1%  +1108.78% (p=0.000 n=10)    32.071µ ± 6%  +1660.21% (p=0.000 n=10)
geomean                 826.5n          11.87µ       +1336.09%                    13.53µ       +1537.65%                    18.82µ       +2177.67%

                      │     seq      │                 mutex                 │                channel                 │                workers                │
                      │     B/op     │     B/op      vs base                 │     B/op       vs base                 │     B/op      vs base                 │
FindPalindromes/25-8      272.0 ± 0%    1872.0 ± 0%  +588.24% (p=0.000 n=10)     2408.0 ± 0%  +785.29% (p=0.000 n=10)    1170.0 ± 0%  +330.15% (p=0.000 n=10)
FindPalindromes/50-8    1.604Ki ± 0%   4.729Ki ± 0%  +194.95% (p=0.000 n=10)    5.722Ki ± 0%  +256.82% (p=0.000 n=10)   2.952Ki ± 0%   +84.10% (p=0.000 n=10)
FindPalindromes/75-8    1.646Ki ± 0%   6.334Ki ± 0%  +284.73% (p=0.000 n=10)    7.701Ki ± 0%  +367.73% (p=0.000 n=10)   3.370Ki ± 0%  +104.69% (p=0.000 n=10)
FindPalindromes/100-8   3.501Ki ± 0%   9.752Ki ± 0%  +178.51% (p=0.000 n=10)   11.619Ki ± 0%  +231.84% (p=0.000 n=10)   5.726Ki ± 0%   +63.52% (p=0.000 n=10)
geomean                 1.252Ki        4.807Ki       +284.03%                   5.891Ki       +370.56%                  2.840Ki       +126.90%

                      │    seq     │                 mutex                  │                channel                 │               workers                │
                      │ allocs/op  │  allocs/op    vs base                  │  allocs/op    vs base                  │  allocs/op   vs base                 │
FindPalindromes/25-8    3.000 ± 0%    53.000 ± 0%  +1666.67% (p=0.000 n=10)    56.000 ± 0%  +1766.67% (p=0.000 n=10)   14.000 ± 0%  +366.67% (p=0.000 n=10)
FindPalindromes/50-8    5.000 ± 0%   105.000 ± 0%  +2000.00% (p=0.000 n=10)   108.000 ± 0%  +2060.00% (p=0.000 n=10)   16.000 ± 0%  +220.00% (p=0.000 n=10)
FindPalindromes/75-8    5.000 ± 0%   155.000 ± 0%  +3000.00% (p=0.000 n=10)   158.000 ± 0%  +3060.00% (p=0.000 n=10)   16.000 ± 0%  +220.00% (p=0.000 n=10)
FindPalindromes/100-8   7.000 ± 0%   207.000 ± 0%  +2857.14% (p=0.000 n=10)   210.000 ± 0%  +2900.00% (p=0.000 n=10)   18.000 ± 0%  +157.14% (p=0.000 n=10)
geomean                 4.787          115.6       +2314.92%                    119.0       +2386.46%                   15.94       +232.94%
```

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