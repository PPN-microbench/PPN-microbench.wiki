This benchmarks aims to measure the data bandwidth between host (CPU) RAM and GPU memory.

### Inner workings

This benchmark is implemented with OpenCL, performing `queue.enquewritebuffer()` on buffers from 1KiB to 1GiB. 500 runs are executed and time is measured around those runs. This test is only run on the main OpenCL device found by the context.

### JSON format

First an `info` string is provided. This string is usually empty, but gets populated when an error is encountered during the benchmark. For example, if no OpenCL device is found on the system. This allows the python report to display an error.

The `meta` array contains buffer sizes.

The `data` array contains one array per run, each of them containing times to perform 500 copies of each size.