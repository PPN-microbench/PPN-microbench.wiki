# CPU Frequency

The CPU frequency benchmark measures the per-core speed of the processor(s).

All measurements are in gigahertz like the classical specifications of CPUs.

## Functionning

Because the benchmarks are written in assembler, it detects the architectures to associate the right file.

Here is the list of currently supported / unsupported architectures :

|Architecture    |Status     |
|----------------|-----------|
|x86 - 32 bits   |Unsupported|
|x86 - 64 bits   |Supported  |
|Arm - 32 bits   |Unsupported|
|Arm - 64 bits   |Supported  |
|RISC-V - 64 bits|Unsupported|

The benchmark works quite simply: a sequence of add (1 CPU cycle) that is repeated 16 times, then looped over a defined number of times. Once the loops are finished, the time taken to obtain an instruction frequency is measured. Finally, each measurement is repeated 11 times to obtain an average.

We make sure that the adds are well dependent to avoid parallelization which would distort the measurements.

## Functions

### executeBench()

Executebench is a function called only to start the measurement loop by calling the function corresponding to the CPU architecture.

### run()

This is the main function. It affects the threads mapped in `context.cpp` and runs measurements on the different cores. After each measurement, it saves the result in a linearized list, while it is sent to the json.

### getJson()

This is the function to read the list of results to send it as a JSON object to the benchmark driver.

## JSON format

The `CPU frequency` part of the JSON is a list of lists :

- A main list contains sub-lists named "Core 1, Core 2, ..."
- These sub-lists contains others sub-lists with 11 measures to have a mean and standard deviation for measurements accuracy.

Example with a 4 cores CPU in `data` part of JSON (refer to the [JSON](JSON) page for a global JSON view) :

```json
"name": "CPU Frequency",
"results": {
    "Cores1": [
        [
            3.7881386280059814,
            3.771578788757324,
            3.7111549377441406,
            3.74176287651062,
            3.7486579418182373,
            3.7419378757476807,
            3.7199549674987793,
            3.7399935722351074,
            3.69407057762146,
            3.750823974609375
        ]
    ],
    "Cores2": [
        [
            3.7199549674987793,
            3.7399935722351074,
            3.69407057762146,
            3.750823974609375,
            3.7156786918640137,
            3.7017693519592285,
            3.6319503784179688,
            3.672070026397705,
            3.5577199459075928,
            3.7609200477600098
        ],
        [
            3.6247706413269043,
            3.469435930252075,
            3.5827996730804443,
            3.4841971397399902,
            3.550750494003296,
            2.588456869125366,
            3.17852783203125,
            3.046776294708252,
            3.671159267425537,
            3.739292621612549
        ]
    ]
}
```