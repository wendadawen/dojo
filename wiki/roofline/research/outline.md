# Roofline

- 描述：用一段计算的主存流量和浮点运算量估计它在给定机器上的性能上界。
- 摘要：Roofline 把每字节主存流量对应的运算数放在横轴，把每秒浮点运算数放在纵轴。给定运算强度，可持续主存带宽和计算峰值共同限定上界。
- 主题：计算机系统
- 标签：推理加速

## 长页

- 开头｜说明浮点计算的速度为何同时受数据供给和处理器限制，引出性能上界。｜100｜paper/roofline.txt L78-L109；paper/roofline.txt L122-L149
- ### 一次运行的运算强度｜定义运算强度，在缓存与主存交界处统计实际流量，说明如何得到横坐标。｜180｜paper/roofline.txt L78-L95；paper/roofline.txt L945-L956
- ### 读出两条上界的交点｜说明可持续带宽和计算峰值哪项更紧；折叠自设算例，求交点、用耗时定位，在交点两侧各读一次上界。｜280｜paper/roofline.txt L96-L119；paper/roofline.txt L122-L159；paper/roofline.txt L458-L460
- ### 适用条件与边界｜解释实测点低于上界时还要查哪些限制，以及更换存储层时两个量的口径。｜140｜paper/roofline.txt L181-L205；paper/roofline.txt L981-L998；paper/roofline.txt L748-L753

## 短页

- ### 每字节主存流量能做多少计算｜用坐标说明 Roofline 如何表达一段浮点计算的性能上界。｜90｜paper/roofline.txt L78-L99；paper/roofline.txt L110-L119；paper/roofline.txt L139-L149
- ### 主存带宽何时限制计算速度｜说明数据供给为何能限制计算速度。｜80｜paper/roofline.txt L122-L151
- ### 把程序放回图上｜用主存流量、浮点运算量和耗时定位实测点，与该横坐标的上界比较。｜155｜paper/roofline.txt L122-L156；paper/roofline.txt L181-L196；paper/roofline.txt L458-L460；paper/roofline.txt L945-L956
