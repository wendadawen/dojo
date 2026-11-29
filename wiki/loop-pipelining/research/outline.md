# Loop Pipelining

- 描述：在同一条硬件流水线上重叠执行循环的不同迭代。
- 摘要：循环流水化可以让后一轮在前一轮结束前启动。无停顿时，每经过一个启动间隔就能开始一轮；硬件资源和跨轮依赖限制可达到的间隔。
- 主题：计算机系统
- 标签：通用概念

## 长页

- 开头｜定义硬件循环流水化，说明重复执行循环时利用同一套硬件的不同阶段。｜85｜blog/userguide.txt L1-L7；blog/optimizationguide.txt L1-L8
- ### 从启动间隔读出运行时间｜定义启动间隔，折叠自设的无停顿循环，用给定的单轮延迟和轮数推算末轮产出时刻。｜235｜blog/userguide.txt L36-L50；blog/pipeline-report.txt L3-L11
- ### 端口和依赖怎样限制启动｜区分端口不足和跨轮数据依赖，折叠一个同时受两者约束的自设循环，只计算必要下界。｜270｜blog/optimizationguide.txt L136-L171；blog/optimizationguide.txt L647-L689
- ### 适用条件与边界｜说明目标间隔受可行调度约束，比较时钟频率改变后每秒可启动的迭代数。｜135｜blog/userguide.txt L44-L50；blog/optimizationguide.txt L647-L689；blog/optimizationguide.txt L789-L810

## 短页

- ### 循环各轮在硬件上重叠｜解释同一套流水级如何承载不同轮的工作。｜80｜blog/userguide.txt L1-L7
- ### 重叠迭代为何能提高吞吐量｜说明长循环如何用重叠提高单位时间的产出。｜80｜blog/userguide.txt L36-L46；blog/optimizationguide.txt L1-L8
- ### 排出相邻两轮的启动时刻｜在资源与依赖允许时，把后一轮放入前一轮腾出的首级，读出相邻两轮的启动间隔。｜140｜blog/userguide.txt L3-L7；blog/userguide.txt L36-L50；blog/optimizationguide.txt L1-L8
