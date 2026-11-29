# Action Chunking

- 描述：机器人根据一次观测，预测随后要按时间顺序发出的多条动作指令。
- 摘要：动作分块把示范中一段连续的动作作为学习目标。依次执行整块动作能减少一段任务需要的决策次数，也推迟了使用下一次观测的时刻。
- 主题：模型结构
- 标签：模型架构

## 长页

- 开头｜从机器人学习人类示范的场景定义动作分块，说明多步预测的用途。｜95｜paper/act.txt L99-L115；paper/act.txt L426-L445
- ### 把连续动作当作训练目标｜把示范解释为观测和操作者动作的记录，说明块起点与连续动作怎样组成训练样本。｜185｜paper/latex/paper_template.tex L298-L303；paper/latex/paper_template.tex L309-L322；paper/latex/paper_template.tex L707-L711
- ### 一块动作如何执行｜说明整块顺序执行怎样缩短决策链，折叠自设例子，逐个控制时刻列出用哪次观测和哪项动作。｜240｜paper/act.txt L423-L441；paper/act.txt L476-L481
- ### 适用条件与边界｜区分预测块的长度和实际执行步数，说明在途中需要新观测时，整块执行有什么代价。｜145｜paper/act.txt L476-L493；paper/act.txt L851-L868

## 短页

- ### 从一次观测预报一段动作｜给出动作分块在机器人示范学习中的输入与输出。｜85｜paper/act.txt L426-L441；paper/latex/paper_template.tex L298-L303；paper/latex/paper_template.tex L707-L711
- ### 连续决策中的误差会积累｜解释缩短按整块决策的链条为何有助于缓解误差积累。｜105｜paper/act.txt L97-L110；paper/act.txt L153-L156；paper/act.txt L403-L414；paper/act.txt L423-L440
- ### 依次执行块内动作｜从块的第一项执行到块末，再用新观测生成下一段动作。｜125｜paper/act.txt L426-L441
