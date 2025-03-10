# CPU Frequency

The CPU frequency benchmark measures the per-core speed of the processor(s).

All measurements are in gigahertz like the classical specifications of CPUs.

## Functioning

Because the benchmarks are written in assembler, it detects the architectures to associate the right file.

Here is the list of currently supported / unsupported architectures:

|Architecture    |Status     |
|----------------|-----------|
|x86 - 32 bits   |Unsupported|
|x86 - 64 bits   |Supported  |
|Arm - 32 bits   |Unsupported|
|Arm - 64 bits   |Supported  |
|RISC-V - 64 bits|Unsupported|

The benchmark works quite simply: a sequence of add (1 CPU cycle) that is repeated 16 times, then looped over a defined number of times. Once the loops are finished, the time taken to obtain an instruction frequency is measured. Finally, each measurement is repeated 10 times to obtain an average.

We make sure that the adds are well dependent to avoid parallelization which would distort the measurements.

## Functions

### ExecuteBench()

Executebench is a function called only to start the measurement loop by calling the function corresponding to the CPU architecture.

### Run()

This is the main function. It affects the threads mapped in `context.cpp` and runs measurements on the different cores. After each measurement, it saves the result in a linearized list, while it is sent to the json.

### getJson()

This is the function to read the list of results to send it as a json object to the benchmark driver.