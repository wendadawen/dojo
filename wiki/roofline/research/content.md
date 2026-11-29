# Roofline

- 描述：用一段计算的主存流量和浮点运算量估计它在给定机器上的性能上界。
- 摘要：Roofline 把每字节主存流量对应的运算数放在横轴，把每秒浮点运算数放在纵轴。给定运算强度，可持续主存带宽和计算峰值共同限定上界。
- 主题：计算机系统
- 标签：推理加速

## 资料

- Samuel Williams, Andrew Waterman, David Patterson. Roofline: An Insightful Visual Performance Model for Floating-Point Programs and Multicore Architectures. UCB/EECS-2008-134, 2008. [作者技术报告](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/Archive/EECS-2008-134.pdf)

## 短页

### 每字节主存流量能做多少计算

Roofline 是浮点计算的性能上界模型。图的横轴是运算强度，即每经过一个字节的主存读写流量，程序完成多少次浮点运算。纵轴是每秒完成的浮点运算数。同一台机器上，不同程序段可以落在不同的横坐标。
依据：paper/roofline.txt L78-L99；paper/roofline.txt L110-L119；paper/roofline.txt L139-L149

### 主存带宽何时限制计算速度

假如计算需要持续从主存取数，那么每秒能做的运算数还受数据供给限制。运算强度较低时，数据传输可能先达到带宽上限，此时计算吞吐率仍低于峰值。
依据：paper/roofline.txt L122-L151

### 把程序放回图上

对同一次运行，用浮点运算次数除以实际主存流量求横坐标，用浮点运算次数除以运行时间求纵坐标。机器每秒可持续传输的主存字节数乘以横坐标，得到数据供给对应的速度上界。将它与机器在同一精度下每秒最多能完成的浮点运算数相比，较低者就是该处的屋顶。
依据：paper/roofline.txt L96-L119；paper/roofline.txt L122-L156；paper/roofline.txt L458-L460；paper/roofline.txt L945-L956

## 长页

处理器执行一段浮点计算时，需要运算单元完成工作，也需要存储系统及时提供数据。Roofline 把这两种能力画在一张图上，用它们估计给定工作量和主存流量下每秒最多能完成多少次运算。
依据：paper/roofline.txt L78-L109；paper/roofline.txt L122-L149

### 一次运行的运算强度

记浮点运算次数为 $W$，缓存与主存之间实际传输的字节数为 $Q$。运算强度 $I=W/Q$ 的单位是 FLOP/byte，其中 FLOP 表示一次浮点运算。被缓存满足的访问不经过主存。统计 $Q$ 时，经过这一边界的读取和写回均计入流量。可以用处理器记录硬件事件的性能计数器取得实际流量和运算量。
依据：paper/roofline.txt L78-L95；paper/roofline.txt L945-L956

### 读出两条上界的交点

设所用浮点精度下的计算峰值为 $C$（FLOP/s），机器在连续传输时可持续达到的主存带宽为 $B$（byte/s）。图中横轴是运算强度 $I$，纵轴是每秒完成的浮点运算数。每秒可传输的字节数乘以每字节的运算数，得到带宽所允许的速度 $BI$。用 $t$ 表示运行秒数，实测速度 $P=W/t$ 满足 $P\leq\min(C,BI)$。在每个横坐标上，两条上界中较低的一条构成屋顶。交点左侧较低的是带宽给出的斜线，减少同等工作所需的主存流量可以抬高上界。交点右侧较低的是计算峰值给出的水平线。
依据：paper/roofline.txt L96-L119；paper/roofline.txt L122-L159；paper/roofline.txt L458-L460

::: 用一次计时标出实测点，再改变流量

1. 设一台机器的计算峰值为 $24$ GFLOP/s，可持续主存带宽为 $4$ GB/s。G 均按十进制的十亿计。令两条上界相等，交点的横坐标为 $24/4=6$ FLOP/byte。
依据：自行构造

2. 一个程序段做 $12$ GFLOP，实际传输 $6$ GB，用时 $3$ 秒。其横坐标为 $12/6=2$ FLOP/byte，纵坐标为 $12/3=4$ GFLOP/s。此处的屋顶为 $\min(24,4\times2)=8$ GFLOP/s。
依据：自行构造

3. 若保持运算量，设能把传输量降到 $1.5$ GB，则横坐标变成 $12/1.5=8$ FLOP/byte。此时屋顶为 $\min(24,4\times8)=24$ GFLOP/s。新程序的纵坐标要重新计时才能确定。
依据：自行构造

:::

### 适用条件与边界

实测点低于屋顶时，可检查指令之间的数据依赖是否限制了并行执行，或一条指令能否同时处理多个数据。
依据：paper/roofline.txt L181-L205；paper/roofline.txt L981-L998

如果二级缓存能容纳整个工作集，可用二级缓存带宽画斜线。此时计算横坐标也要用访问该缓存的字节数。
依据：paper/roofline.txt L748-L753
