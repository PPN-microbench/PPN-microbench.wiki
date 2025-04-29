# Load test

The load test is similar as [CPU Freqency](CPU Frequency) benchmark but there is some subtile changes.

All measurements are in gigahertz like the classical specifications of CPUs.

## Functionning

This benchmark detects the type of instructions available at compilation.

Here's the list of currently supported / unsupported instruction list :

|Architecture|Status   |
|------------|---------|
|SSE         |Supported|
|AVX         |Supported|
|AVX-2       |Supported|
|AVX-512     |Supported|
|NEON        |Supported|
|SVE         |Supported|

The benchmark use fma operations to load at the maximum the CPU operation units to measure the maximum gigaflops per second for an FMA operation.

It do 100 millions FMA operations on one core and increase the number of core for each rep (each core have to do 100 millions FMA operations). We do 11 samples for each rep to have stats in out data.

when the maximum number of cores has been reached, all measurement is saved in a JSON.

## Functions

### run()

This is the main function which call the threads to affects the operations and measure the elapsed time.

### getJson()

This is the function to read the list of results to send it as a JSON object to the benchmark driver.

## JSON format

The `Load Test` part of JSON is a list of lists :

- A main list contains sub-lists of each rep.
- These sub-lists contains others sub-lists with 11 measurements to have a mean, std, max, and min stat and a better measurement accuracy.

Example with a 4 cores CPU in `data` part of JSON (refer to the [JSON](JSON) page for a global view) :

```json
"name": "Load Test",
"results": [
    [
        4.026273450025486,
        4.453113387114084,
        4.418911529184372,
        4.4435592379828375,
        4.460988650351541,
        4.282447267544992,
        4.40271377433903,
        4.451093934337901,
        4.453365906244466,
        4.472461486512173,
        4.455780495754643
    ],
    [
        4.4383775597975275,
        4.458570733671263,
        4.387942897060604,
        4.41084609519886,
        4.454037997847363,
        4.34571640518247,
        4.4428488527119185,
        4.4238713597064905,
        4.395289040829162,
        4.358997953450256,
        4.505008669139216
    ],
    [
        4.2300655321817775,
        4.1459471669461845,
        2.3064644168821067,
        4.440292490976215,
        4.4269464123247975,
        4.355847671635843,
        2.708514758698396,
        4.366182920232959,
        4.408779909716996,
        2.7326866520814055,
        4.415945775713208
    ],
    [
        4.33376102743661,
        2.31692386004342,
        2.3201924708122657,
        2.2977763764744594,
        2.3230896941148775,
        4.330827468189347,
        2.320073775259999,
        2.3092714409524238,
        4.299278387546881,
        4.305901461014042,
        4.377564541723666
    ]
]
```