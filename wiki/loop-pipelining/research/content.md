# Loop Pipelining

- 描述：在同一条硬件流水线上重叠执行循环的不同迭代。
- 摘要：循环流水化可以让后一轮在前一轮结束前启动。无停顿时，每经过一个启动间隔就能开始一轮。硬件资源和跨轮依赖限制可达到的间隔。
- 主题：计算机系统
- 标签：通用概念

## 资料

- Microchip. SmartHLS User Guide, 2023.1. [Loop Pipelining](https://microchiptech.github.io/fpga-hls-docs/2023.1/userguide.html#loop-pipelining)
- Microchip. SmartHLS Optimization Guide, 2023.1. [Loop Pipelining](https://microchiptech.github.io/fpga-hls-docs/2023.1/optimizationguide.html#loop-pipelining)
- Microchip. SmartHLS User Guide, 2023.1. [Pipeline Result](https://microchiptech.github.io/fpga-hls-docs/2023.1/userguide.html#pipeline-result)

## 短页

### 循环各轮在硬件上重叠

循环流水化把每轮迭代的操作安排到同一条硬件流水线的不同阶段。当一轮移到后面的阶段，首级就有机会接收下一轮。这样，同一个时钟周期里可以有多轮迭代在途。
依据：blog/userguide.txt L3-L7；blog/optimizationguide.txt L1-L8

### 重叠迭代为何能提高吞吐量

顺序执行时，下一轮要等上一轮结束。重叠后，连续两轮之间的等待可以短于一轮做完所需的时间。对于足够长、持续有工作可做的循环，每秒完成的迭代数就可能提高。
依据：blog/userguide.txt L36-L46；blog/optimizationguide.txt L1-L8

### 排出相邻两轮的启动时刻

相邻两轮启动之间相隔的周期数叫作启动间隔（initiation interval，II）。
依据：blog/userguide.txt L36-L43

设每轮依次经过读数级和加法级，各用一拍。两级能同时处理不同轮，次轮读数也不需要首轮的加法结果。第一拍让首轮读数，第二拍让首轮做加法、次轮读数。两次启动相隔一拍。
依据：自行构造

## 长页

循环流水化（Loop Pipelining）用于把程序循环安排到硬件上。不同迭代共用一套分级处理数据的电路。前一轮算到后级时，空出来的前级可以处理后一轮。
依据：blog/userguide.txt L3-L7；blog/optimizationguide.txt L1-L8

### 从启动间隔读出运行时间

在一份循环调度里，相邻两轮启动之间相隔的时钟周期数称为启动间隔（initiation interval，II）。要计算有限轮循环的总周期，还需要一次迭代从启动到结果可用所需的延迟。调度报告将启动间隔与整个循环的延迟分列。
依据：blog/userguide.txt L36-L50；blog/pipeline-report.txt L3-L11

::: 无停顿时，最后一个结果何时可用

1. 设每轮启动后 $L=8$ 个周期产出结果，共运行 $N=4$ 轮，启动间隔 $I=3$ 个周期。令第一次启动的时刻为 $0$，所有时刻都按经过的周期数计。
依据：自行构造

2. 各轮依次在 $0,3,6,9$ 启动，结果在 $8,11,14,17$ 可用。最后一轮启动前经历了 $N-1$ 个间隔。
依据：自行构造

3. 从第一次启动到最后一次产出，经过 $L+(N-1)I=8+3\times3=17$ 个周期。
依据：自行构造

:::

### 端口和依赖怎样限制启动

一个存储端口每周期能接受的访问数有限。若每轮所需的访问超过一个周期可供给的数量，调度器就要把这些访问分摊到多个周期。另一种限制来自跨轮数据依赖，即后续迭代需要使用先前迭代算出的值。即使端口空闲，取用这个值的操作也要等到结果就绪。
依据：blog/optimizationguide.txt L136-L171；blog/optimizationguide.txt L659-L686

::: 同一个循环里的两项下界

1. 设每轮要从同一片存储读取二十个数，该存储每拍最多提供四个数。要持续供应相同的迭代，平均每轮至少需要 $20/4=5$ 拍的端口容量。
依据：自行构造

2. 又设每轮需要在同一个流水级读取前一轮的累积值，从前一轮读取到它产生可供下一轮使用的结果需要七拍。相邻两轮走到这个流水级至少要隔七拍。
依据：自行构造

3. 故启动间隔至少为 $\max(5,7)=7$ 拍。要证明七拍可行，还需排出每次读取和运算占用的具体周期，检查是否冲突。
依据：自行构造

:::

### 适用条件与边界

在生成硬件时，循环调度器可以尝试每拍启动一轮。如果资源或依赖不允许，就要寻找可行的间隔。将一项运算拆成更多流水级，有时可以提高时钟频率。若下一轮要使用这项运算的结果，多经过一级就可能多等一个周期，启动间隔也可能变大。
依据：blog/userguide.txt L36-L50；blog/optimizationguide.txt L647-L689

比较两个调度时可以把间隔换算为每秒启动数。设时钟频率为 $f$（周期/秒），无额外停顿时，每隔 $I$ 个周期启动一轮，对应每秒 $f/I$ 轮。
依据：自行构造
