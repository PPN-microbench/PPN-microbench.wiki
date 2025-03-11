# JSON

The out.json located in `report/` folder is automatically generated before a benchmark's run.

## Generation

This JSON file always contains the `meta` part which is the cpu info and mem info gathered by reading `proc\cpuinfo`.

The second part named `data` is the generated part containing the benchmark results. It can be more or less filled depending on the selected benchmarks, those not executed are not in the JSON (in the absence of measurements).

## Data parts

The different parts of data corresponds to the runned banchmarks :

### CPU Frequency

For more details on this benchmark, refer to [CPU Frequency](CPU-Frequency) page.

The `CPU frequency` part of the JSON is a list of lists :

- A main list contains sub-lists named "Core 1, Core 2, etc"
- These sub-lists contains others sub-lists with 11 measures of a CPU speed to have a mean and standard deviation for measurements accuracy.

Example with a 4 cores CPU in data part of JSON :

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

### Ops

For more details on this benchmark, refer to [Ops](Ops) page.

### Memory Latency

For more details on this benchmark, refer to [Memory Latency](Memory-Latency) page.