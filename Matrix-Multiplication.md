# Matrix Multiplication Benchmark (DGEMM)

## Description
This benchmark evaluates the performance of dense matrix multiplication using Eigen's optimized DGEMM implementation. It measures achieved GFLOPS (Giga Floating Point Operations Per Second) across varying matrix sizes to analyze computational efficiency.

## Methodology
### Core Technique
- **Eigen DGEMM**: Uses Eigen's highly optimized matrix multiplication (equivalent to BLAS DGEMM)
- **Statistical Sampling**: Runs 5 repetitions per matrix size for reliable measurements
- **Adaptive Sizing**: Tests matrices from 512x512 up to (cores×512)x(cores×512)

### Key Metric
```cpp
double Gflop_rate = (2.0 * N * N * N / duration) / 1e9;  // 2N³ operations
```

## Code structure
### Main files
1. `matrix_bench.cpp`:
- Generates random N×N matrices using Eigen
- Measures execution time with `std::chrono::high_resolution_clock`
- Calculates GFLOPS and standard deviation

2. `matrix_bench.py`:
- Generates performance plots with error bands
- Compares against theoretical peak (Rpeak)
- Computes hardware efficiency metrics

## How to use
Run the benchmark and generate report:
```bash
./run --matrix-mult
```
Results will be available in:
```bash
report/out/report.pdf
```
## Technical notes
- **Precision**: Uses double-precision floating point (FP64)
- **Hardware Awareness**: Auto-detects:
>* CPU cores/sockets
>* AVX/AVX2/AVX-512 capabilities
> * Maximum clock frequency
- **Error Handling**: Calculates standard deviation across runs

## Results
### Example output
![image](https://github.com/user-attachments/assets/e094cf8e-4a19-4ce0-823a-1093494f8555)
### Performance metrics
![image](https://github.com/user-attachments/assets/95d9e279-93c8-4acc-b460-f680be7733ae)
### Plot features
- **Blue Line**: Measured GFLOPS per matrix size
- **Red Dashed**: Experimental RMax (135.63 GFLOPS)
- **Orange Dashed**: Theoretical Rpeak (144.00 GFLOPS)
- **Blue Band**: GFLOPS measurement standart deviation

### Interpretation guide 
- **Plateau**: Optimal performance range
- **Variance Spikes**: Memory/cache effects
- **RMax vs Rpeak**: Shows hardware utilization efficiency