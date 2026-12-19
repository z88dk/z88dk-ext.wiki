# optshape — human-readable results

optshape measures how effectively a compiler lowers a fixed set of C code shapes for each CPU. Each task is timed with `z88dk-ticks` and its kernel size is read from the map. The score is a percentage of the hand-lowered optimum for that task and CPU:

`score = 100 x reference / measured`

100 means the compiler matched the reviewed hand-lowered reference. A correct sequence faster than the reference moves the reference (oracle fault); scores above 100 are not published. A wrong result scores 0. A compiler with no build for that CPU is absent, not zero. Speed references are general (any 16-bit `n`, any buffer alignment) and must fit a code-size budget; fully unrolled straight-line chains are not the target.

The working example is in [`misc/optshape`](https://github.com/z88dk/z88dk-ext/tree/master/misc/optshape). The design proposal is [z88dk/z88dk#3417](https://github.com/z88dk/z88dk/issues/3417).

Generated 2026-12-19 UTC. z88dk v27871-0d2fc6b766-20261218, llvm-z80 24.0.0git 959cca56d82f, sdcc 3b72e33d5ab0, uc80 0.11.0.

## Spider web

![optshape compiler lowering web](optshape-web.svg)

Each web is one CPU and one goal (top row speed preset against the speed reference, bottom row size preset against the size reference). The eight panels are z80, 8080, 8085 and sm83. Each spoke is one benchmark task. The outer edge is 100%; each coloured polygon is one compiler. The closer a polygon reaches the edge on a spoke, the closer that compiler is to the best accepted hand lowering for that task and CPU. A compiler with no target for that CPU is left off that web.

### z80 side by side

![optshape z80 speed and size webs](optshape-z80.svg)

The z80 pair: the speed web on the left and the size (minsize) web on the right, with the same conventions as the eight-panel radar.

## Results by CPU

One section per CPU that the report measured. The compilers are the columns. A compiler with no target for that CPU is left out of the section. A task that a listed compiler did not score is an em dash. Slice index = geometric mean of the 14 non-float task scores; float index = geometric mean of fadd and fdiv, and those columns and rows appear only where a float library was scored; balanced = geometric mean of speed and size. A zero in a group makes the index zero. Speed scores are the speed preset. Size scores are the minsize preset. The size index is the slice index of the preset named size.

## z80

### Indexes

| Compiler | Speed index | Size index | Balanced | Float speed | Float size | Float balanced |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | 18.1 | 39.5 | 26.8 | 74.4 | 82.9 | 78.5 |
| 80cc | 42.1 | 44.9 | 43.5 | 74.3 | 61.4 | 67.5 |
| zsdcc | 32.2 | 55.7 | 42.3 | 72.7 | 68.8 | 70.7 |
| sdcc | 35.4 | 45.9 | 40.3 | 67.3 | 67.4 | 67.3 |
| llvm-z80 | 46.9 | 73.3 | 58.6 | 73.2 | 86.7 | 79.6 |
| uc80 | 30.5 | 39.1 | 34.6 | 81.3 | 78.2 | 79.7 |

### Speed preset

| Task | sccz80 | 80cc | zsdcc | sdcc | llvm-z80 | uc80 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| byte-sum | 6.1 | 28.2 | 20.0 | 20.2 | 56.6 | 15.1 |
| screen-copy | 4.8 | 40.9 | 11.7 | 11.7 | 36.6 | 9.6 |
| serial-out | 5.7 | 22.7 | 13.3 | 17.5 | 32.4 | 8.1 |
| lib-strlen | 49.2 | 50.1 | 50.1 | 50.3 | 50.5 | 49.5 |
| isort | 26.6 | 44.8 | 34.8 | 47.5 | 47.6 | 54.1 |
| huffman | 18.5 | 40.2 | 26.7 | 27.6 | 28.3 | 49.0 |
| rle | 14.4 | 28.6 | 18.7 | 21.6 | 21.3 | 23.1 |
| switch-op | 13.9 | 51.1 | 39.5 | 37.2 | 58.0 | 42.9 |
| indirect | 19.4 | 36.0 | 37.1 | 46.4 | 58.2 | 22.8 |
| word-div | 35.9 | 50.6 | 47.1 | 49.5 | 54.1 | 44.4 |
| const-div | 36.8 | 46.8 | 46.2 | 48.2 | 54.8 | 40.3 |
| hist-rmw | 21.0 | 78.1 | 49.8 | 59.2 | 68.3 | 43.3 |
| stride-store | 9.9 | 24.9 | 31.0 | 34.6 | 37.1 | 23.7 |
| lib-memcpy | 95.0 | 95.9 | 95.1 | 97.5 | 100.0 | 95.1 |
| fadd | 60.1 | 60.0 | 57.9 | 51.0 | 58.5 | 69.8 |
| fdiv | 92.0 | 92.0 | 91.3 | 88.8 | 91.5 | 94.6 |

### Size preset

Minsize scores. The size index above is the size preset, not minsize.

| Task | sccz80 | 80cc | zsdcc | sdcc | llvm-z80 | uc80 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| byte-sum | 30.1 | 45.9 | 70.0 | 40.7 | 81.5 | 36.4 |
| screen-copy | 37.0 | 41.5 | 57.4 | 39.6 | 91.3 | 34.2 |
| serial-out | 25.5 | 36.8 | 84.4 | 34.3 | 57.1 | 31.0 |
| lib-strlen | 51.2 | 78.6 | 67.9 | 54.5 | 85.7 | 33.9 |
| isort | 43.9 | 61.2 | 59.8 | 67.0 | 74.9 | 59.8 |
| huffman | 35.9 | 51.6 | 44.8 | 43.3 | 51.4 | 54.3 |
| rle | 36.4 | 47.4 | 41.4 | 44.0 | 39.9 | 43.5 |
| switch-op | 46.1 | 69.6 | 87.3 | 60.0 | 91.7 | 67.2 |
| indirect | 56.5 | 65.7 | 65.4 | 65.3 | 93.3 | 37.0 |
| word-div | 40.3 | 50.9 | 79.5 | 50.6 | 89.8 | 49.2 |
| const-div | 37.7 | 61.1 | 44.7 | 39.8 | 94.2 | 37.7 |
| hist-rmw | 61.5 | 55.2 | 74.4 | 54.2 | 65.0 | 46.4 |
| stride-store | 69.0 | 67.1 | 100.0 | 86.0 | 100.0 | 63.6 |
| lib-memcpy | 17.6 | 15.8 | 9.1 | 13.0 | 100.0 | 7.9 |
| fadd | 83.6 | 77.0 | 78.2 | 67.4 | 86.7 | 78.2 |
| fdiv | 83.6 | 77.0 | 78.2 | 67.4 | 86.7 | 78.2 |

## 8080

### Indexes

| Compiler | Speed index | Size index | Balanced | Float speed | Float size | Float balanced |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | 19.0 | 40.3 | 27.7 | 85.6 | 82.4 | 84.0 |
| 80cc | 40.1 | 42.7 | 41.4 | 85.4 | 59.4 | 71.2 |

### Speed preset

| Task | sccz80 | 80cc |
| --- | ---: | ---: |
| byte-sum | 5.9 | 29.2 |
| screen-copy | 5.7 | 46.7 |
| serial-out | 10.5 | 39.7 |
| lib-strlen | 55.9 | 57.0 |
| isort | 27.0 | 42.3 |
| huffman | 18.5 | 30.4 |
| rle | 14.9 | 27.2 |
| switch-op | 14.8 | 50.4 |
| indirect | 20.7 | 35.5 |
| word-div | 33.8 | 44.7 |
| const-div | 35.9 | 43.5 |
| hist-rmw | 21.1 | 66.7 |
| stride-store | 10.0 | 15.4 |
| lib-memcpy | 70.8 | 71.1 |
| fadd | 76.0 | 75.6 |
| fdiv | 96.5 | 96.4 |

### Size preset

Minsize scores. The size index above is the size preset, not minsize.

| Task | sccz80 | 80cc |
| --- | ---: | ---: |
| byte-sum | 31.6 | 47.6 |
| screen-copy | 39.7 | 40.3 |
| serial-out | 29.1 | 40.0 |
| lib-strlen | 51.2 | 78.6 |
| isort | 44.1 | 56.2 |
| huffman | 36.6 | 40.5 |
| rle | 36.5 | 39.9 |
| switch-op | 46.1 | 64.6 |
| indirect | 57.1 | 65.0 |
| word-div | 39.7 | 41.1 |
| const-div | 36.4 | 59.1 |
| hist-rmw | 65.4 | 75.6 |
| stride-store | 69.0 | 66.2 |
| lib-memcpy | 17.6 | 15.8 |
| fadd | 83.8 | 77.8 |
| fdiv | 83.8 | 77.8 |

## 8085

### Indexes

| Compiler | Speed index | Size index | Balanced | Float speed | Float size | Float balanced |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | 23.0 | 41.0 | 30.7 | 88.5 | 93.0 | 90.7 |
| 80cc | 41.4 | 50.2 | 45.6 | 87.8 | 67.9 | 77.2 |

### Speed preset

| Task | sccz80 | 80cc |
| --- | ---: | ---: |
| byte-sum | 8.9 | 31.1 |
| screen-copy | 7.8 | 44.5 |
| serial-out | 14.4 | 39.0 |
| lib-strlen | 53.0 | 53.6 |
| isort | 29.9 | 46.5 |
| huffman | 22.4 | 36.8 |
| rle | 17.7 | 28.0 |
| switch-op | 14.9 | 47.7 |
| indirect | 23.6 | 35.6 |
| word-div | 40.2 | 47.7 |
| const-div | 44.0 | 49.7 |
| hist-rmw | 34.4 | 68.9 |
| stride-store | 15.4 | 19.9 |
| lib-memcpy | 57.1 | 57.1 |
| fadd | 80.7 | 79.5 |
| fdiv | 97.1 | 96.9 |

### Size preset

Minsize scores. The size index above is the size preset, not minsize.

| Task | sccz80 | 80cc |
| --- | ---: | ---: |
| byte-sum | 30.5 | 44.6 |
| screen-copy | 38.7 | 42.1 |
| serial-out | 36.4 | 41.0 |
| lib-strlen | 43.2 | 59.3 |
| isort | 45.1 | 63.3 |
| huffman | 38.7 | 49.0 |
| rle | 37.7 | 43.0 |
| switch-op | 45.3 | 66.7 |
| indirect | 56.9 | 71.3 |
| word-div | 43.8 | 46.1 |
| const-div | 43.1 | 64.1 |
| hist-rmw | 56.9 | 63.0 |
| stride-store | 71.0 | 78.6 |
| lib-memcpy | 15.8 | 15.8 |
| fadd | 93.0 | 85.3 |
| fdiv | 93.0 | 85.3 |

## sm83

sm83 is the gbz80 row. Measured cells use `zcc +gb`, `z80asm -mgbz80` and `ticks -mgbz80`.

### Indexes

| Compiler | Speed index | Size index | Balanced | Float speed | Float size | Float balanced |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| sccz80 | 18.7 | 38.7 | 26.9 | 89.7 | 90.3 | 90.0 |
| 80cc | 34.4 | 47.7 | 40.5 | 93.6 | 76.1 | 84.4 |
| zsdcc | 27.3 | 54.9 | 38.7 | 84.4 | 55.7 | 68.6 |

### Speed preset

| Task | sccz80 | 80cc | zsdcc |
| --- | ---: | ---: | ---: |
| byte-sum | 5.5 | 19.4 | 12.8 |
| screen-copy | 7.8 | 47.6 | 11.7 |
| serial-out | 10.2 | 26.3 | 18.5 |
| lib-strlen | 55.6 | 56.4 | 56.9 |
| isort | 25.8 | 42.6 | 38.7 |
| huffman | 22.3 | 35.9 | 24.1 |
| rle | 10.3 | 18.0 | 14.1 |
| switch-op | 11.3 | 44.8 | 24.8 |
| indirect | 20.1 | 30.8 | 25.5 |
| word-div | 30.9 | 36.4 | 33.6 |
| const-div | 31.0 | 40.3 | 40.5 |
| hist-rmw | 27.5 | 63.2 | 44.5 |
| stride-store | 15.2 | 13.8 | 31.6 |
| lib-memcpy | 49.7 | 49.7 | 49.8 |
| fadd | 82.7 | 89.1 | 74.6 |
| fdiv | 97.2 | 98.3 | 95.5 |

### Size preset

Minsize scores. The size index above is the size preset, not minsize.

| Task | sccz80 | 80cc | zsdcc |
| --- | ---: | ---: | ---: |
| byte-sum | 29.7 | 46.6 | 62.8 |
| screen-copy | 35.7 | 39.7 | 44.6 |
| serial-out | 39.1 | 46.2 | 72.0 |
| lib-strlen | 46.7 | 70.0 | 95.0 |
| isort | 41.6 | 57.1 | 54.9 |
| huffman | 41.2 | 52.5 | 46.6 |
| rle | 29.3 | 36.9 | 35.5 |
| switch-op | 40.9 | 63.8 | 65.1 |
| indirect | 43.3 | 61.4 | 63.0 |
| word-div | 38.3 | 48.2 | 64.3 |
| const-div | 35.7 | 53.1 | 51.5 |
| hist-rmw | 53.4 | 67.4 | 83.8 |
| stride-store | 60.0 | 61.6 | 88.2 |
| lib-memcpy | 12.0 | 12.5 | 13.0 |
| fadd | 88.7 | 85.0 | 55.7 |
| fdiv | 88.7 | 85.0 | 55.7 |

80cc switch-op and word-div pass with the fixed 80cc from [z88dk/z88dk#3418](https://github.com/z88dk/z88dk/pull/3418) (branch fm/80cc-jt-wordpr, commit 954628436c); earlier runs exposed those two 80cc miscompiles and a serial-out use-after-free, all fixed there.

## Full proof data

The complete proof matrix (every preset, ticks, kernel bytes and image bytes, reference self-checks and comparisons) is in [`misc/optshape/REPORT.md`](https://github.com/z88dk/z88dk-ext/blob/master/misc/optshape/REPORT.md).
