# Windows 系统与安全开发 · 17 周学习计划

从一段 C++ 代码如何运行出发，逐步理解线程、内存、网络和 Windows 访问控制。每周完成一个可验证的练习，最后把进程事件、权限工具和检测记录整理成能复现的项目。

**[从第 1 周开始](windows-security/week1/第1周学习计划.md)**　·　[查看 17 周日历](windows-security/README.md)　·　[阅读四个月总计划](windows-security/学习计划-4个月.md)

## 怎样使用

- **本地学习**：用浏览器打开根目录的 [资料合集.html](资料合集.html)。可按周勾选任务、查看讲义、展开自测答案。任务进度保存在当前浏览器，不会修改 Markdown。
- **按周阅读**：打开对应周的清单，按周一到周日推进。计划中的日期是示例，可从任意一个周一开始。
- **轻量复习**：用 [Anki 导入说明](windows-security/week1/Anki安装与导入说明.html)配合[第 1 周卡片](windows-security/week1/anki/)和[第 2 周卡片](windows-security/week2/anki/)，每次只导入已学主题。

## 学习路线

| 周次 | 核心问题 | 可以留下什么 |
| --- | --- | --- |
| [01](windows-security/week1/第1周学习计划.md) · [02](windows-security/week2/第2周学习计划.md) · [03](windows-security/week3/第3周学习计划.md) | C++ 对象如何管理资源，线程怎样协作？ | 手写组件、线程池与源码对照记录 |
| [04](windows-security/week4/第4周学习计划.md) · [05](windows-security/week5/第5周学习计划.md) · [06](windows-security/week6/第6周学习计划.md) · [07](windows-security/week7/第7周学习计划.md) · [08](windows-security/week8/第8周学习计划.md) | Windows 如何装载程序、分配内存和判断权限？ | 进程信息工具、PE 解析器、权限查看器 |
| [09](windows-security/week9/第9周学习计划.md) · [10](windows-security/week10/第10周学习计划.md) | 一次异常记录能说明什么？ | 正常与模拟样本的对照报告 |
| [11](windows-security/week11/第11周学习计划.md) · [12](windows-security/week12/第12周学习计划.md) · [13](windows-security/week13/第13周学习计划.md) · [14](windows-security/week14/第14周学习计划.md) · [15](windows-security/week15/第15周学习计划.md) | 如何设计并验证客户端防护实验？ | 设计图、事件记录、稳定性报告与演示 |
| [16](windows-security/week16/第16周学习计划.md) · [17](windows-security/week17/第17周学习计划.md) | 能否独立解释并重复实验？ | 项目索引、七次自测与学习总结 |

## 每周节奏

工作日每天 150 分钟：10 分钟复习、70 分钟算法、70 分钟当天主题。周六实践，周日复现和总结，各安排 8 小时。第 4、8、12 周留出半天复盘，第 17 周做结课自测。

清单覆盖全部 17 周。配套讲义与 CSV 卡片目前覆盖前两周；[课堂笔记](windows-security/合集/课堂笔记-12月13-14日.md)和[薄弱点示例](windows-security/week1/第1周薄弱点清单.md)可用来对照复盘。离线手册还保留了后端工程选修专题，不计入主计划时间。

实验只使用自有程序、授权样本和可恢复的测试环境。报告中分别记录实际观察、模拟结果和未验证的判断。
