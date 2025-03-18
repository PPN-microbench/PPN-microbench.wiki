# Core-to-core Latency

## Functioning

This benchmark calls 2 threads to exchange data and measures the latency between send and recieve.

In a 2 for loops it calls in order core 1 with core 2 / 3 / ... / n, switch to core 2 with 1 / 3 / ... / n, and so on.

In result of this benchmark, we got a matrix (like this example of a Ryzen 5 4600H) representing core-to-core latency in nonaseconds. The latency between same core isn't measured and it's grayed out in this plot.

![image](https://github.com/user-attachments/assets/0a406def-b26c-4006-a774-da6a0d3ffa03)

Note : This benchmark is largely inspired of [c2clat](https://github.com/rigtorp/c2clat) benchmark. 

## Functions

### pinThread(int core)

This function is used to pin the thread that we are currently using (because this benchmark needs to switch very often of threads).

### run()

Used to execute this benchmark, this function loops on every threads to call it with `pinThread` function and send and receive information to another thread. When this work is done, this benchmark switch to this other thread to send and receive information (and during this second thread work, we measure the elapsed time). 

This measurement is divided by 2 (because of send AND recieve) and also by the number of iterations of send / receive. To ensure a good result, this measurement is repeated 10 times and we only keep the shortest time.

### getJson()

It is used to return a JSON object containing measurements of core-to-core latency.

## JSON Format

The JSON format of these results is a list of lists containing each line of the final matrix.

We also have a second list of unused average values (not presented in this example because useless).

Example of a 6 cores Ryzen 5 4600H (same as the picture) in `data` part of the JSON (refer to the [JSON](JSON) page for a global JSON view) :

```json
"name": "Core To Core Latency",
"results": {
    "min": [
        [
            0,
            50,
            50,
            143,
            141,
            142
        ],
        [
            50,
            0,
            50,
            142,
            142,
            143
        ],
        [
            52,
            50,
            0,
            142,
            142,
            156
        ],
        [
            154,
            154,
            141,
            0,
            50,
            50
        ],
        [
            144,
            145,
            142,
            50,
            0,
            51
        ],
        [
            144,
            143,
            50,
            50,
            50,
            0
        ]
    ],
```