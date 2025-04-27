# Cache Latency Benchmark

## Description
This benchmark measures access latency across different cache levels (L1, L2, L3) and main memory using a **pointer chasing** technique. It visualizes the performance characteristics of a CPU's cache hierarchy.

## Results
The output is presented as a scatter plot with:
- **X-axis**: Tested buffer size (in KiB, log₂ scale)
- **Y-axis**: Measured latency (in nanoseconds, log₁₀ scale)
- **Error bands**: Measurement uncertainty (±1 standard deviation)
- **Vertical lines**: Theoretical cache sizes (extracted from `/proc/cpuinfo`)

![Example output](out/cache_latency.png)

## Methodology
### Core Technique
- **Pointer Chasing**: Sequentially accesses randomly distributed pointers in memory, forcing the CPU to fetch data from different cache/memory levels
- **Loop Unrolling**: Main loop is unrolled 16 times to minimize loop overhead

### Key Metric
```cpp
double ns_per_it = elapsed / ((double)iterations * 16.0); // Average latency per access
```
## Code Structure
### Main files
1. `cache_latency.cpp`:
- Initializes memory block with shuffled pointers
- Measures access time across varying buffer sizes
- Dynamically adjusts iteration count for precision

2. `cache_latency.py`:
- Generates interactive Matplotlib visualization
- Overlays theoretical cache sizes (L1/L2/L3)
- Computes statistical error bands

## How to use
This command compile, execute and generates the report associated with this benchmark.
```cpp
./run --cache-latency
``` 
You'll find the report in this file :
```cpp
report/out/report.pdf
``` 
## Technical Notes
- Theoretical cache sizes are read from `/proc/cpuinfo` (architecture-dependent)
- Uses `clock_gettime(CLOCK_MONOTONIC_RAW)` for high-precision timing
- Memory is 64-byte aligned to prevent edge effects
- Includes automatic iteration scaling for consistent measurement duration

## Result Interpratation 
### Exemple
![image](https://github.com/user-attachments/assets/e60d645c-6108-45f8-99be-0e9befb83a82)
- **Latency jumps:** Indicate transitions between cache levels (e.g., L1→L2)
- **Plateaus:** Represent stable access latency for specific cache levels
- **Wide error bands:** May reveal branch prediction or CPU scheduling artifacts