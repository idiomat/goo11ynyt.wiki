## Caution

Diagnostic tools are best used in isolation and not together. For example, CPI profiles may be affected by memory profiling.

## Other Profilers

- [perf tools](https://perf.wiki.kernel.org/index.php/Tutorial): profile and unwind cgo/SWIG code and kernel
- [Instruments](https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/) on macOS

## Resources

- [cmd/pprof](https://pkg.go.dev/cmd/pprof)
- [cmd/trace](https://pkg.go.dev/cmd/trace)
- [Interpreting pprof callgraphs](https://github.com/google/pprof/blob/main/doc/README.md#interpreting-the-callgraph)
- [DataDog / go-profiler-notes](https://github.com/DataDog/go-profiler-notes)
- [go.dev/doc/pgo](https://go.dev/doc/pgo)
- [Boost performance of Go applications with profile guided optimization](https://youtu.be/FwzE5Sdhhdw?si=nD-Q2EWD_-_nrkNV&t=551) (implemtation details from 9:12 to 31:30 time codes)