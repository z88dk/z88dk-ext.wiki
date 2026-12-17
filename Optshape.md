# optshape — human-readable results

optshape measures how effectively a compiler lowers a fixed set of C code shapes for each CPU. Each task is timed with `z88dk-ticks` and its kernel size is read from the map. The score is a percentage of the hand-lowered optimum for that task and CPU:

`score = 100 x reference / measured`

100 means the compiler matched the reviewed hand-lowered reference. A correct sequence faster than the reference moves the reference (oracle fault); scores above 100 are not published. A wrong result scores 0. A compiler with no build for that CPU is absent, not zero. Speed references are general (any 16-bit `n`, any buffer alignment) and must fit a code-size budget; fully unrolled straight-line chains are not the target.

The working example is in [`misc/optshape`](https://github.com/z88dk/z88dk-ext/tree/master/misc/optshape). The design proposal is [z88dk/z88dk#3417](https://github.com/z88dk/z88dk/issues/3417).

## Spider web

![optshape compiler lowering web](optshape-web.svg)

Each web is one CPU and one goal (top row speed preset against the speed reference, bottom row size preset against the size reference). Each spoke is one benchmark task: compute (`byte-sum`, `isort`, `huffman`, `rle`), library (`lib-strlen`), float (`fadd`, `fdiv`), and I/O (`screen-copy`, `serial-out`). The outer edge is 100%; each coloured polygon is one compiler. The closer a polygon reaches the edge on a spoke, the closer that compiler is to the best accepted hand lowering for that task and CPU.

## Summary indexes

Slice index = geometric mean of the seven non-float task scores; float index = geometric mean of fadd and fdiv; balanced = geometric mean of speed and size.

| Compiler | CPU | Speed index | Size index | Balanced | Float speed | Float size | Float balanced |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | z80 | 13.7 | 36.3 | 22.3 | 74.4 | 82.9 | 78.5 |
| sccz80 | 8080 | 15.6 | 37.7 | 24.3 | 85.6 | 82.4 | 84.0 |
| sccz80 | 8085 | 19.3 | 38.5 | 27.3 | 88.5 | 93.0 | 90.7 |
| 80cc | z80 | 37.6 | 46.5 | 41.8 | 74.3 | 61.4 | 67.5 |
| 80cc | 8080 | 40.1 | 43.8 | 41.9 | 85.4 | 59.4 | 71.2 |
| 80cc | 8085 | 41.8 | 48.2 | 44.9 | 87.8 | 67.9 | 77.2 |
| zsdcc | z80 | 24.1 | 57.9 | 37.4 | 72.7 | 68.8 | 70.7 |
| sdcc | z80 | 26.5 | 45.5 | 34.7 | 67.3 | 67.4 | 67.3 |

## Speed preset scores (%)

| Compiler | CPU | byte-sum | isort | huffman | rle | lib-strlen | fadd | fdiv | screen-copy | serial-out |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | z80 | 6.1 | 35.6 | 21.6 | 14.4 | 49.2 | 60.1 | 92.0 | 4.8 | 5.7 |
| sccz80 | 8080 | 5.9 | 35.9 | 21.4 | 14.9 | 56.4 | 76.0 | 96.5 | 5.7 | 10.5 |
| sccz80 | 8085 | 8.9 | 40.4 | 26.3 | 17.7 | 53.6 | 80.7 | 97.1 | 7.8 | 14.4 |
| 80cc | z80 | 28.2 | 60.1 | 46.8 | 28.6 | 50.1 | 60.0 | 92.0 | 40.9 | 22.7 |
| 80cc | 8080 | 29.2 | 56.2 | 35.2 | 27.2 | 57.5 | 75.6 | 96.4 | 46.7 | 39.7 |
| 80cc | 8085 | 31.1 | 62.7 | 43.3 | 28.0 | 54.2 | 79.5 | 96.9 | 44.5 | 39.0 |
| zsdcc | z80 | 20.0 | 46.6 | 31.2 | 18.7 | 50.1 | 57.9 | 91.3 | 11.7 | 14.9 |
| sdcc | z80 | 20.2 | 63.7 | 32.2 | 21.6 | 50.3 | 51.0 | 88.8 | 11.7 | 17.5 |

## Size preset scores (%)

| Compiler | CPU | byte-sum | isort | huffman | rle | lib-strlen | fadd | fdiv | screen-copy | serial-out |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | z80 | 30.1 | 45.2 | 36.3 | 36.4 | 51.2 | 83.6 | 83.6 | 37.0 | 25.5 |
| sccz80 | 8080 | 31.6 | 45.4 | 36.9 | 36.5 | 51.2 | 83.8 | 83.8 | 39.7 | 29.1 |
| sccz80 | 8085 | 30.5 | 46.4 | 39.1 | 37.7 | 43.2 | 93.0 | 93.0 | 38.7 | 36.4 |
| 80cc | z80 | 45.9 | 63.1 | 52.2 | 47.4 | 78.6 | 77.0 | 77.0 | 41.5 | 36.8 |
| 80cc | 8080 | 47.6 | 57.8 | 40.9 | 39.9 | 78.6 | 77.8 | 77.8 | 40.3 | 40.0 |
| 80cc | 8085 | 44.6 | 65.1 | 49.5 | 43.0 | 59.3 | 85.3 | 85.3 | 42.1 | 41.0 |
| zsdcc | z80 | 70.0 | 61.6 | 45.2 | 41.4 | 67.9 | 78.2 | 78.2 | 57.4 | 84.4 |
| sdcc | z80 | 40.7 | 69.1 | 43.8 | 44.0 | 54.5 | 67.4 | 67.4 | 39.6 | 34.3 |

## Full proof data

The complete proof matrix (every preset, ticks, kernel bytes and image bytes, reference self-checks and the human asm comparison) is in [`misc/optshape/REPORT.md`](https://github.com/z88dk/z88dk-ext/blob/fm/optshape-build/misc/optshape/REPORT.md).
