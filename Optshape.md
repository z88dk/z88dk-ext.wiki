# optshape — human-readable results

optshape measures how effectively a compiler lowers a fixed set of C code shapes for each CPU. Each task is timed with `z88dk-ticks` and its kernel size is read from the map. The score is a percentage of the hand-lowered optimum for that task and CPU:

`score = 100 x reference / measured`

100 means the compiler matched the reviewed hand-lowered reference. A correct sequence faster than the reference moves the reference (oracle fault); scores above 100 are not published. A wrong result scores 0. A compiler with no build for that CPU is marked absent, not zero.

The working example lives in [`misc/optshape`](https://github.com/z88dk/z88dk-ext/tree/master/misc/optshape). The design proposal is [z88dk/z88dk#3417](https://github.com/z88dk/z88dk/issues/3417). This is a first slice: four tasks on z80, 8080 and 8085. More tasks and CPUs are planned.

## Spider web

![optshape compiler lowering web](optshape-web.svg)

Each spoke is one benchmark task; the outer diamond is 100%. Each coloured polygon is one compiler, one task per spoke. The top row is the compiler's speed preset scored against the speed reference; the bottom row is its size preset (minsize) scored against the size reference. The closer a polygon reaches the outer edge on a spoke, the closer that compiler is to the best accepted hand lowering on that task.

The web shows profile shape at a glance: where a compiler is near optimum and where it is far. Exact numbers are in the tables below.

## Speed preset scores (%)

| Compiler | CPU | byte-sum | screen-copy | serial-out | lib-strlen |
| --- | --- | ---: | ---: | ---: | ---: |
| sccz80 | z80 | 5.6 | 3.8 | 5.2 | 49.2 |
| sccz80 | 8080 | 5.9 | 4.4 | 6.8 | 53.6 |
| sccz80 | 8085 | 8.2 | 5.9 | 9.3 | 46.0 |
| 80cc | z80 | 25.9 | 32.1 | 20.6 | 50.1 |
| 80cc | 8080 | 29.0 | 36.0 | 25.9 | 54.7 |
| 80cc | 8085 | 28.7 | 33.3 | 25.1 | 46.4 |
| zsdcc | z80 | 18.4 | 9.2 | 12.5 | 50.1 |
| sdcc | z80 | 18.5 | 9.2 | 15.8 | 50.3 |

## Size preset scores (%)

Minsize preset (size minimisation); scored against the size reference.

| Compiler | CPU | byte-sum | screen-copy | serial-out | lib-strlen |
| --- | --- | ---: | ---: | ---: | ---: |
| sccz80 | z80 | 30.1 | 30.1 | 25.5 | 51.2 |
| sccz80 | 8080 | 31.6 | 39.7 | 29.1 | 51.2 |
| sccz80 | 8085 | 30.5 | 38.7 | 36.4 | 43.2 |
| 80cc | z80 | 45.9 | 33.8 | 36.8 | 78.6 |
| 80cc | 8080 | 47.6 | 40.3 | 40.0 | 78.6 |
| 80cc | 8085 | 44.6 | 42.1 | 41.0 | 59.3 |
| zsdcc | z80 | 70.0 | 46.8 | 53.1 | 67.9 |
| sdcc | z80 | 40.7 | 30.2 | 34.3 | 54.5 |

## Full proof data

The complete proof matrix (every preset, ticks, kernel bytes and image bytes) is in [`misc/optshape/REPORT.md`](https://github.com/z88dk/z88dk-ext/blob/fm/optshape-build/misc/optshape/REPORT.md). The benchmark reads runtime seeds patched after the link, so the compiler cannot fold the work away, and runs all tasks with two seeds.
