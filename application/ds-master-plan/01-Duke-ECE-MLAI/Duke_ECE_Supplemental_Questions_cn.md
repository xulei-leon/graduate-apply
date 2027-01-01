# 杜克大学电子与计算机工程硕士补充问题

*Hongyi Xu | Duke University | M.S. in Electrical and Computer Engineering | Machine Learning & AI | Fall 2027*

[官方题目与申请要求](https://gradschool.duke.edu/academics/programs-degrees/electrical-and-computer-engineering-ms/)

## Q1. 本科毕业后的工作经历

> For applicants with work experience post-undergraduate studies, please describe how your work experience prepares you for graduate studies in ways not reflected by your undergraduate academic record.

不适用。我目前正在多伦多大学攻读物理学荣誉理学学士学位，预计于 2027 年 6 月毕业，尚无本科毕业后的工作经历。

## Q2. 编程语言及熟练程度

> List programming languages you have used in the past and your proficiency level with each.

**Python — Proficient（熟练）**

Python 是我进行科学计算和机器学习研究的主要编程语言。在多伦多大学，我通过课程学习了数据结构、面向对象编程、数值方法和神经网络。我使用 NumPy 进行多维数组运算和数值分析，使用 PyMC 进行贝叶斯建模。

在 MaNGA 研究中，我独立开发了一套 Python 分析流程，处理 620 个星系的旋转曲线。我使用 PyMC 进行马尔可夫链蒙特卡洛采样，评估采样的收敛性，再综合各星系的后验样本进行总体参数推断。为了便于他人复现，我还整理了代码并记录了分析步骤。

在与伦敦大学学院教授合作的研究中，我用 Python 编写程序，从模拟希格斯事件中提取运动学特征，训练多层感知机，并比较不同特征组合和随机种子下的模型表现。

## Q3. 从物理学转向电子与计算机工程的动机

> For applicants with backgrounds in fields other than Electrical or Computer Engineering, please describe your motivation in changing fields.

我最初选择物理专业，是想通过数学和实验理解自然现象。利用 MaNGA 巡天数据研究暗物质晕，是我第一次长时间独立开展计算建模。我发现，把物理问题转化为程序、检验模型背后的假设，和研究星系本身一样吸引我。

后来，在训练神经网络筛选模拟希格斯事件时，我开始思考，输入特征的选择会怎样影响网络能学到的信息。例如，如果我已经向网络提供了四个轻子各自的运动信息，再加入一个描述它们整体运动的特征，能给网络带来什么？

PHY359H1（Understanding Neural Networks using Physics）让我看到了两个领域之间的另一层联系。在研究中，我用神经网络研究物理系统。在课堂上，我看到物理学中的思想也能启发优化算法和神经网络架构的设计。

这段经历让我对电子与计算机工程产生了兴趣。我希望结合信号处理、机器学习和优化方法的训练，学习如何判断哪些物理关系适合用输入特征来表达，哪些适合直接融入模型结构，哪些可以交给模型从数据中学习。

完成硕士学业后，我计划继续攻读机器学习方向的博士学位。我希望为不同科学领域开发专用模型，并检验在什么条件下融入物理知识能帮助模型可靠地泛化到新环境。

## Q4. 电子或计算机工程课程（如有）

> Name and briefly describe the content of the three Electrical or Computer Engineering courses you have taken, if any, that were the most advanced or had the greatest impact on your interest in our graduate program.

我在多伦多大学攻读 Physics Specialist，本科期间没有正式修读过 ECE 课程。与这一领域最相关的训练来自以下三门物理课。

PHY250H1（Electricity and Magnetism）涵盖电场、磁场和电磁感应。PHY350H1（Electromagnetic Theory）在此基础上进一步讨论了介质中的麦克斯韦方程组和电磁波。通过 PHY424H1（Advanced Physics Laboratory），我积累了实验测量、数据采集和不确定性分析方面的实践经验。

## Q5. 三门相关技术课程

> Name and briefly describe the content of the three courses you have taken in related technical areas (Computer Science, Mathematics, Statistics, Physics, etc.) that were the most advanced or had the greatest impact on your interest in our graduate program.

**1. CSC148H1 — Introduction to Computer Science**

这门课程涵盖抽象数据类型、数据结构、面向对象编程、封装、递归及程序运行效率分析。编程作业让我学会将复杂问题拆分为多个模块，并为每项任务选择合适的数据结构。

后来在科研中，我把数据处理、模型训练和统计分析分别写成可复用的模块，以便单独测试每个环节。

**2. PHY407H1 — Computational Physics（2026 年秋季修毕，成绩待发布）**

这门课程使用 Python 解决不同物理领域中的计算问题，内容涵盖数值积分与微分、线性与非线性方程求解、特征值问题、傅里叶分析、常微分方程与偏微分方程的数值求解，以及蒙特卡洛方法。

比较不同数值方法时，我学会了权衡计算精度、稳定性和计算成本。现在我也从这个角度思考机器学习问题，尤其关注为训练模型投入更多计算资源，能否带来有实际意义的性能提升。

**3. PHY359H1 — Understanding Neural Networks using Physics（2026 年秋季修毕，成绩待发布）**

这门课程结合解析推导与数值方法，研究神经网络如何学习。课程内容包括全连接网络的分类与回归、残差网络、Transformer、归一化流和扩散模型。

我尤其感兴趣的是受物理学启发的优化器和激活函数。它们让我开始区分网络在结构上能够表示的关系，以及采用特定优化方法时，网络实际从数据中学到的关系。
