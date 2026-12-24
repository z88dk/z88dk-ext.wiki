# optshape — human-readable results

optshape measures how effectively a compiler lowers a fixed set of C code shapes for each CPU. Each task is timed with `z88dk-ticks` and its kernel size is read from the map. The score is a percentage of the hand-lowered optimum for that task and CPU:

`score = 100 x reference / measured`

100 means the compiler matched the reviewed hand-lowered reference. A correct sequence faster than the reference inside the speed budget, or a smaller size-goal kernel, is an oracle fault and moves the reference; scores above 100 are not published. A correct speed-goal cell that beats the reference only by exceeding the speed budget is an oracle exception: an em dash, not a score. A wrong result scores 0. A compiler with no build for that CPU is absent, not zero. Speed references are general (any 16-bit `n`, any buffer alignment) and must fit a code-size budget; fully unrolled straight-line chains are not the target.

The working example is in [`misc/optshape`](https://github.com/z88dk/z88dk-ext/tree/master/misc/optshape). The design proposal is [z88dk/z88dk#3417](https://github.com/z88dk/z88dk/issues/3417).

Generated 2026-12-24 UTC. z88dk v28042-71b52c6ee4-20261224, llvm-z80 24.0.0git de3fef4ac45a, sdcc a49281aa2969, uc80 0.16.0.

## Spider web

![optshape compiler lowering web](optshape-web.svg)

Each web is one CPU and one goal (top row speed preset against the speed reference, bottom row size preset against the size reference). The eight panels are z80, 8080, 8085 and sm83. Each spoke is one benchmark task. The outer edge is 100%; each coloured polygon is one compiler. The closer a polygon reaches the edge on a spoke, the closer that compiler is to the best accepted hand lowering for that task and CPU. A compiler with no target for that CPU is left off that web.

### z80 side by side

![optshape z80 speed and size webs](optshape-z80.svg)

The z80 pair: the speed web on the left and the size (minsize) web on the right, with the same conventions as the eight-panel radar.

## Results by CPU

One section per CPU that the report measured. The compilers are the columns. A compiler with no target for that CPU is left out of the section. A task that a listed compiler did not score is an em dash. An oracle exception is a correct speed-goal cell that beats the reference only because its kernel bytes exceed the speed budget. It is an em dash too, and it is left out of the slice index.[^oracle-exception] Slice index = geometric mean of the scored tasks; balanced = geometric mean of speed and size. A zero in a group makes the index zero. A missing score is not treated as zero. Speed scores are the speed preset. Size scores are the minsize preset. The size index is the slice index of the preset named size.

## z80

### Indexes

| Compiler | Speed index | Size index | Balanced |
| --- | ---: | ---: | ---: |
| sccz80 | 16.7 | 35.1 | 24.2 |
| 80cc | 45.6 | 50.3 | 47.9 |
| zsdcc | 31.1 | 49.9 | 39.4 |
| sdcc | 32.7 | 41.3 | 36.7 |
| llvm-z80 | 45.4 | 63.5 | 53.7 |
| uc80 | 29.7 | 35.6 | 32.5 |

### Speed preset

| Task | sccz80 | 80cc | zsdcc | sdcc | llvm-z80 | uc80 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| byte-sum | 6.2 | 48.0 | 20.0 | 20.2 | 56.6 | 15.1 |
| screen-copy | 4.8 | 40.9 | 11.7 | 11.7 | 36.6 | 9.6 |
| serial-out | 5.7 | 36.6 | 13.7 | 17.3 | 32.1 | 8.4 |
| isort | 26.6 | 44.8 | 34.8 | 47.5 | 47.6 | 54.2 |
| huffman | 18.5 | 40.2 | 26.7 | 27.6 | 28.3 | 49.1 |
| rle | 12.0 | 23.8 | 15.5 | 18.0 | 17.7 | 19.6 |
| switch-op | 20.7 | 49.3 | 38.1 | 35.8 | 55.8 | 41.3 |
| indirect | 18.6 | 50.7 | 35.7 | 44.7 | 56.1 | 21.9 |
| word-div | 35.9 | 51.0 | 47.1 | 49.5 | 54.1 | 44.4 |
| const-div | 36.8 | 48.6 | 46.2 | 48.2 | 54.8 | 42.9 |
| hist-rmw | 21.0 | 78.1 | 49.8 | 59.2 | 68.3 | 43.3 |
| stride-store | 9.9 | 30.2 | 30.9 | 34.6 | 37.1 | 23.7 |
| lib-memcpy | 95.0 | 99.6 | 95.1 | 97.5 | 100.0 | 95.1 |
| crc32 | 14.4 | 51.7 | 27.7 | 16.1 | 32.9 | 31.4 |
| frame-array | 15.8 | 33.2 | 43.7 | 43.9 | 59.3 | 37.5 |

### Size preset

Minsize scores. The size index above is the size preset, not minsize.

| Task | sccz80 | 80cc | zsdcc | sdcc | llvm-z80 | uc80 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| byte-sum | 29.3 | 48.2 | 65.0 | 35.2 | 70.4 | 33.8 |
| screen-copy | 35.6 | 40.0 | 55.3 | 37.7 | 87.0 | 32.9 |
| serial-out | 25.5 | 40.0 | 53.1 | 34.3 | 57.1 | 19.5 |
| isort | 39.9 | 55.6 | 54.3 | 60.8 | 67.9 | 54.3 |
| huffman | 29.8 | 42.9 | 37.1 | 35.7 | 42.4 | 45.1 |
| rle | 32.0 | 41.7 | 36.4 | 38.3 | 34.7 | 38.3 |
| switch-op | 39.2 | 59.5 | 74.6 | 50.8 | 77.7 | 57.5 |
| indirect | 48.3 | 75.2 | 55.9 | 55.3 | 79.0 | 31.6 |
| word-div | 37.5 | 47.4 | 74.0 | 49.4 | 87.8 | 45.8 |
| const-div | 36.3 | 65.4 | 43.1 | 38.2 | 90.4 | 36.3 |
| hist-rmw | 59.6 | 53.4 | 69.8 | 47.9 | 57.5 | 43.5 |
| stride-store | 60.6 | 68.3 | 87.8 | 74.0 | 86.0 | 55.8 |
| lib-memcpy | 17.6 | 100.0 | 9.1 | 13.0 | 100.0 | 7.9 |
| crc32 | 31.8 | 45.9 | 53.8 | 36.6 | 40.9 | 35.3 |
| frame-array | 32.2 | 55.6 | 68.9 | 51.3 | 87.6 | 45.2 |

## 8080

### Indexes

| Compiler | Speed index | Size index | Balanced |
| --- | ---: | ---: | ---: |
| sccz80 | 18.0 | 38.0 | 26.1 |
| 80cc | 42.6 | 49.6 | 46.0 |

### Speed preset

| Task | sccz80 | 80cc |
| --- | ---: | ---: |
| byte-sum | 6.0 | 29.2 |
| screen-copy | 5.7 | 46.7 |
| serial-out | 10.5 | 65.2 |
| isort | 27.0 | 42.3 |
| huffman | 18.5 | 30.4 |
| rle | 12.2 | 22.4 |
| switch-op | 22.8 | 50.4 |
| indirect | 20.6 | 54.4 |
| word-div | 33.8 | 44.7 |
| const-div | 35.9 | 43.5 |
| hist-rmw | 21.1 | 66.7 |
| stride-store | 10.0 | 19.3 |
| lib-memcpy | 70.8 | 72.3 |
| crc32 | 15.8 | 61.4 |
| frame-array | 22.0 | 35.9 |

### Size preset

Minsize scores. The size index above is the size preset, not minsize.

| Task | sccz80 | 80cc |
| --- | ---: | ---: |
| byte-sum | 30.9 | 46.0 |
| screen-copy | 38.4 | 38.9 |
| serial-out | 29.1 | 43.2 |
| isort | 42.8 | 54.6 |
| huffman | 32.8 | 36.3 |
| rle | 34.5 | 37.7 |
| switch-op | 45.9 | 64.6 |
| indirect | 57.1 | 86.7 |
| word-div | 38.4 | 39.7 |
| const-div | 36.4 | 59.1 |
| hist-rmw | 63.5 | 73.3 |
| stride-store | 63.4 | 84.9 |
| lib-memcpy | 17.6 | 100.0 |
| crc32 | 35.4 | 44.1 |
| frame-array | 39.0 | 53.1 |

## 8085

### Indexes

| Compiler | Speed index | Size index | Balanced |
| --- | ---: | ---: | ---: |
| sccz80 | 22.0 | 39.8 | 29.6 |
| 80cc | 44.0 | 56.3 | 49.8 |

### Speed preset

| Task | sccz80 | 80cc |
| --- | ---: | ---: |
| byte-sum | 9.2 | 31.1 |
| screen-copy | 7.8 | 44.5 |
| serial-out | 14.4 | 64.6 |
| isort | 29.9 | 46.5 |
| huffman | 22.4 | 36.8 |
| rle | 14.5 | 23.0 |
| switch-op | 25.5 | 47.7 |
| indirect | 23.5 | 49.8 |
| word-div | 40.2 | 47.7 |
| const-div | 44.0 | 49.7 |
| hist-rmw | 34.4 | 68.9 |
| stride-store | 15.3 | 22.4 |
| lib-memcpy | 57.1 | 57.7 |
| crc32 | 14.6 | 62.4 |
| frame-array | 29.5 | 40.8 |

### Size preset

Minsize scores. The size index above is the size preset, not minsize.

| Task | sccz80 | 80cc |
| --- | ---: | ---: |
| byte-sum | 29.6 | 42.9 |
| screen-copy | 38.7 | 42.1 |
| serial-out | 36.4 | 44.4 |
| isort | 43.8 | 61.4 |
| huffman | 34.6 | 43.8 |
| rle | 35.5 | 40.5 |
| switch-op | 45.2 | 66.7 |
| indirect | 56.9 | 84.2 |
| word-div | 42.1 | 44.3 |
| const-div | 43.1 | 64.1 |
| hist-rmw | 54.9 | 60.9 |
| stride-store | 64.5 | 81.6 |
| lib-memcpy | 15.8 | 100.0 |
| crc32 | 38.3 | 45.4 |
| frame-array | 45.6 | 57.3 |

## sm83

sm83 is the gbz80 row. Measured cells use `zcc +gb`, `z80asm -mgbz80` and `ticks -mgbz80`.

### Indexes

| Compiler | Speed index | Size index | Balanced |
| --- | ---: | ---: | ---: |
| sccz80 | 18.0 | 36.5 | 25.7 |
| 80cc | 38.3 | 54.5 | 45.7 |
| zsdcc | 27.2 | 52.2 | 37.7 |

### Speed preset

| Task | sccz80 | 80cc | zsdcc |
| --- | ---: | ---: | ---: |
| byte-sum | 5.6 | 19.4 | 12.7 |
| screen-copy | 7.7 | 47.6 | 11.7 |
| serial-out | 10.2 | 45.9 | 18.5 |
| isort | 25.7 | 42.4 | 38.6 |
| huffman | 22.3 | 35.9 | 24.1 |
| rle | 10.3 | 18.0 | 14.1 |
| switch-op | 20.0 | 44.8 | 24.8 |
| indirect | 20.2 | 44.6 | 25.5 |
| word-div | 30.9 | 36.4 | 33.6 |
| const-div | 31.0 | 40.3 | 40.5 |
| hist-rmw | 27.5 | 63.2 | 44.5 |
| stride-store | 15.2 | 21.5 | 31.5 |
| lib-memcpy | 49.7 | 50.3 | 49.8 |
| crc32 | 15.2 | 61.9 | 30.8 |
| frame-array | 21.5 | 38.8 | 48.7 |

### Size preset

Minsize scores. The size index above is the size preset, not minsize.

| Task | sccz80 | 80cc | zsdcc |
| --- | ---: | ---: | ---: |
| byte-sum | 28.9 | 44.8 | 62.8 |
| screen-copy | 34.3 | 38.1 | 41.1 |
| serial-out | 34.8 | 44.4 | 64.0 |
| isort | 38.3 | 52.6 | 50.5 |
| huffman | 37.4 | 47.7 | 42.3 |
| rle | 27.2 | 34.2 | 32.9 |
| switch-op | 41.1 | 63.8 | 65.1 |
| indirect | 43.5 | 72.9 | 63.0 |
| word-div | 36.2 | 45.5 | 60.7 |
| const-div | 35.7 | 53.1 | 51.5 |
| hist-rmw | 51.7 | 65.2 | 78.4 |
| stride-store | 57.3 | 78.2 | 84.3 |
| lib-memcpy | 12.0 | 100.0 | 13.0 |
| crc32 | 39.3 | 56.5 | 64.9 |
| frame-array | 35.4 | 54.4 | 70.7 |

[^oracle-exception]: This report has 0 oracle exceptions. The budget is the fair speed class. Beating the reference inside the budget is an oracle fault. A size-goal cell smaller than its reference stays an oracle fault.

80cc switch-op and word-div pass with the fixed 80cc from [z88dk/z88dk#3418](https://github.com/z88dk/z88dk/pull/3418) (branch fm/80cc-jt-wordpr, commit 954628436c); earlier runs exposed those two 80cc miscompiles and a serial-out use-after-free, all fixed there.

## Full proof data

The complete proof matrix (every preset, ticks, kernel bytes and image bytes, reference self-checks and comparisons) is in [`misc/optshape/REPORT.md`](https://github.com/z88dk/z88dk-ext/blob/master/misc/optshape/REPORT.md).
