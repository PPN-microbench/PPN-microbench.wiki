This class is the main entrypoint of the application, managing command line arguments, benchmark execution and result saving.

### Initialisation

Command line arguments are parsed when the class constructor called, setting execution options and benchmark selection.

### Benchmark execution

Benchmarks are run in the same order as they are given in the CLI. If no benchmark are provided by the user, all of them are run in the following order:

 - Ops
 - CPUFrequency
 - LoadTest
 - CoreToCoreLatency
 - MatMulBench
 - CacheLatency
 - MemoryBandwidth
 - Stream
 - GPUH2DBandwidth

### Results

the json file is saved at the end of the application.