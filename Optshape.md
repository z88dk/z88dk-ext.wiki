# optshape — human-readable results

optshape measures how effectively a compiler lowers a fixed set of C code shapes for each CPU. Each task is timed with `z88dk-ticks` and its kernel size is read from the map. The score is a percentage of the hand-lowered optimum for that task and CPU:

`score = 100 x reference / measured`

100 means the compiler matched the reviewed hand-lowered reference. A correct sequence faster than the reference moves the reference (oracle fault); scores above 100 are not published. A wrong result scores 0. A compiler with no build for that CPU is absent, not zero. Speed references are general (any 16-bit `n`, any buffer alignment) and must fit a code-size budget; fully unrolled straight-line chains are not the target.

The working example is in [`misc/optshape`](https://github.com/z88dk/z88dk-ext/tree/master/misc/optshape). The design proposal is [z88dk/z88dk#3417](https://github.com/z88dk/z88dk/issues/3417).

Generated 2026-12-18 UTC. z88dk v27871-0d2fc6b766-20261218, llvm-z80 24.0.0git d68d1b90357a, sdcc 4993527b8ef2, uc80 0.11.0.

## Spider web

![optshape compiler lowering web](optshape-web.svg)

Each web is one CPU and one goal (top row speed preset against the speed reference, bottom row size preset against the size reference). Each spoke is one benchmark task. The outer edge is 100%; each coloured polygon is one compiler. The closer a polygon reaches the edge on a spoke, the closer that compiler is to the best accepted hand lowering for that task and CPU.

### z80 side by side

![optshape z80 speed and size webs](optshape-z80.svg)

The z80 pair: the speed web on the left and the size (minsize) web on the right, with the same conventions as the six-panel radar.

## Summary indexes

Slice index = geometric mean of the 14 non-float task scores; float index = geometric mean of fadd and fdiv (where a float library exists); balanced = geometric mean of speed and size. A zero in a group makes the index zero.

| Compiler | CPU | Speed index | Size index | Balanced | Float speed | Float size | Float balanced |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | z80 | 18.1 | 39.5 | 26.8 | 74.4 | 82.9 | 78.5 |
| sccz80 | 8080 | 19.0 | 40.3 | 27.7 | 85.6 | 82.4 | 84.0 |
| sccz80 | 8085 | 23.0 | 41.0 | 30.7 | 88.5 | 93.0 | 90.7 |
| 80cc | z80 | 42.1 | 44.9 | 43.5 | 74.3 | 61.4 | 67.5 |
| 80cc | 8080 | 40.1 | 42.7 | 41.4 | 85.4 | 59.4 | 71.2 |
| 80cc | 8085 | 41.4 | 50.2 | 45.6 | 87.8 | 67.9 | 77.2 |
| zsdcc | z80 | 32.2 | 55.7 | 42.3 | 72.7 | 68.8 | 70.7 |
| sdcc | z80 | 35.4 | 45.9 | 40.3 | 67.3 | 67.4 | 67.3 |
| llvm-z80 | z80 | 46.9 | 73.3 | 58.6 | 73.2 | 86.7 | 79.6 |
| uc80 | z80 | 30.5 | 39.1 | 34.6 | 81.3 | 78.2 | 79.7 |

80cc switch-op and word-div pass with the fixed 80cc from [z88dk/z88dk#3418](https://github.com/z88dk/z88dk/pull/3418) (branch fm/80cc-jt-wordpr, commit 954628436c); earlier runs exposed those two 80cc miscompiles and a serial-out use-after-free, all fixed there.

## Speed preset scores (%)

| Compiler | CPU | byte-sum | screen-copy | serial-out | lib-strlen | isort | huffman | rle | switch-op | indirect | word-div | const-div | hist-rmw | stride-store | lib-memcpy | fadd | fdiv |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | z80 | 6.1 | 4.8 | 5.7 | 49.2 | 26.6 | 18.5 | 14.4 | 13.9 | 19.4 | 35.9 | 36.8 | 21.0 | 9.9 | 95.0 | 60.1 | 92.0 |
| sccz80 | 8080 | 5.9 | 5.7 | 10.5 | 55.9 | 27.0 | 18.5 | 14.9 | 14.8 | 20.7 | 33.8 | 35.9 | 21.1 | 10.0 | 70.8 | 76.0 | 96.5 |
| sccz80 | 8085 | 8.9 | 7.8 | 14.4 | 53.0 | 29.9 | 22.4 | 17.7 | 14.9 | 23.6 | 40.2 | 44.0 | 34.4 | 15.4 | 57.1 | 80.7 | 97.1 |
| 80cc | z80 | 28.2 | 40.9 | 22.7 | 50.1 | 44.8 | 40.2 | 28.6 | 51.1 | 36.0 | 50.6 | 46.8 | 78.1 | 24.9 | 95.9 | 60.0 | 92.0 |
| 80cc | 8080 | 29.2 | 46.7 | 39.7 | 57.0 | 42.3 | 30.4 | 27.2 | 50.4 | 35.5 | 44.7 | 43.5 | 66.7 | 15.4 | 71.1 | 75.6 | 96.4 |
| 80cc | 8085 | 31.1 | 44.5 | 39.0 | 53.6 | 46.5 | 36.8 | 28.0 | 47.7 | 35.6 | 47.7 | 49.7 | 68.9 | 19.9 | 57.1 | 79.5 | 96.9 |
| zsdcc | z80 | 20.0 | 11.7 | 13.3 | 50.1 | 34.8 | 26.7 | 18.7 | 39.5 | 37.1 | 47.1 | 46.2 | 49.8 | 31.0 | 95.1 | 57.9 | 91.3 |
| sdcc | z80 | 20.2 | 11.7 | 17.5 | 50.3 | 47.5 | 27.6 | 21.6 | 37.2 | 46.4 | 49.5 | 48.2 | 59.2 | 34.6 | 97.5 | 51.0 | 88.8 |
| llvm-z80 | z80 | 56.6 | 36.6 | 32.4 | 50.5 | 47.6 | 28.3 | 21.3 | 58.0 | 58.2 | 54.1 | 54.8 | 68.3 | 37.1 | 100.0 | 58.5 | 91.5 |
| uc80 | z80 | 15.1 | 9.6 | 8.1 | 49.5 | 54.1 | 49.0 | 23.1 | 42.9 | 22.8 | 44.4 | 40.3 | 43.3 | 23.7 | 95.1 | 69.8 | 94.6 |

## Size preset scores (%)

| Compiler | CPU | byte-sum | screen-copy | serial-out | lib-strlen | isort | huffman | rle | switch-op | indirect | word-div | const-div | hist-rmw | stride-store | lib-memcpy | fadd | fdiv |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | z80 | 30.1 | 37.0 | 25.5 | 51.2 | 43.9 | 35.9 | 36.4 | 46.1 | 56.5 | 40.3 | 37.7 | 61.5 | 69.0 | 17.6 | 83.6 | 83.6 |
| sccz80 | 8080 | 31.6 | 39.7 | 29.1 | 51.2 | 44.1 | 36.6 | 36.5 | 46.1 | 57.1 | 39.7 | 36.4 | 65.4 | 69.0 | 17.6 | 83.8 | 83.8 |
| sccz80 | 8085 | 30.5 | 38.7 | 36.4 | 43.2 | 45.1 | 38.7 | 37.7 | 45.3 | 56.9 | 43.8 | 43.1 | 56.9 | 71.0 | 15.8 | 93.0 | 93.0 |
| 80cc | z80 | 45.9 | 41.5 | 36.8 | 78.6 | 61.2 | 51.6 | 47.4 | 69.6 | 65.7 | 50.9 | 61.1 | 55.2 | 67.1 | 15.8 | 77.0 | 77.0 |
| 80cc | 8080 | 47.6 | 40.3 | 40.0 | 78.6 | 56.2 | 40.5 | 39.9 | 64.6 | 65.0 | 41.1 | 59.1 | 75.6 | 66.2 | 15.8 | 77.8 | 77.8 |
| 80cc | 8085 | 44.6 | 42.1 | 41.0 | 59.3 | 63.3 | 49.0 | 43.0 | 66.7 | 71.3 | 46.1 | 64.1 | 63.0 | 78.6 | 15.8 | 85.3 | 85.3 |
| zsdcc | z80 | 70.0 | 57.4 | 84.4 | 67.9 | 59.8 | 44.8 | 41.4 | 87.3 | 65.4 | 79.5 | 44.7 | 74.4 | 100.0 | 9.1 | 78.2 | 78.2 |
| sdcc | z80 | 40.7 | 39.6 | 34.3 | 54.5 | 67.0 | 43.3 | 44.0 | 60.0 | 65.3 | 50.6 | 39.8 | 54.2 | 86.0 | 13.0 | 67.4 | 67.4 |
| llvm-z80 | z80 | 81.5 | 91.3 | 57.1 | 85.7 | 74.9 | 51.4 | 39.9 | 91.7 | 93.3 | 89.8 | 94.2 | 65.0 | 100.0 | 100.0 | 86.7 | 86.7 |
| uc80 | z80 | 36.4 | 34.2 | 31.0 | 33.9 | 59.8 | 54.3 | 43.5 | 67.2 | 37.0 | 49.2 | 37.7 | 46.4 | 63.6 | 7.9 | 78.2 | 78.2 |

## Full proof data

The complete proof matrix (every preset, ticks, kernel bytes and image bytes, reference self-checks and comparisons) is in [`misc/optshape/REPORT.md`](https://github.com/z88dk/z88dk-ext/blob/master/misc/optshape/REPORT.md).
