This benchmark measures the maximum instruction per second for additions on a set of different data types.

### Data types

Measured data types are the following:

 - 32 bit integers
 - 64 bit integers
 - 32 bit floats
 - 64 bit float
 - maximum SIMD size integers
 - maximum SIMD size floats

SIMD sizes are based on the machine architecture and are provided with c++ macros.

### Inner workings

The main loops are written in assembly for all data types, supporting, on x86: SSE, AVX2, AVX512 and on Arm: NEON.

### JSON format

The json has the following format:

```json
{
            "name": "OPS",
            "ops_count": 135930016,
            "results": [
                [
                    ...
                ],
                ...
            ]
        }
```

`ops_count` is the number of operations performed by each core.
The `results` array is an array of times. Each array corresponds to a data type, in the order defined above. The measure is repeated 11 times, each time added to the corresponding array.