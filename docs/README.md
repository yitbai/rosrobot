# 文档导航

> 状态：生效中 ｜ 最后更新：2026-10-07 ｜ 负责人：待填写

本目录存放**长期有效**的项目文档。一次性的过程和当天结论不写在这里，而是写进 [`../logs/`](../logs/README.md)；可复现的实验过程写进 [`../experiments/`](../experiments/README.md)。

## 每份文档回答什么问题

| 文档 | 回答的问题 | 什么时候更新 |
| --- | --- | --- |
| [architecture.md](architecture.md) | 系统由哪几层组成？数据怎么流动？坐标系和话题怎么定义？ | 每次接口、话题、节点或 tf 树发生变化时 |
| [simulation.md](simulation.md) | 怎么在开发机上跑通 Gazebo 仿真与 SLAM 建图？ | 仿真流程或工具链变化时；每次实测后回填第 9 节 |
| [setup.md](setup.md) | 换一台电脑怎么把开发环境跑起来？ | 新增依赖、换 ROS 发行版、换编译方式时 |
| [calibration.md](calibration.md) | 有哪些必须标定的量？怎么标？当前用的参数是哪一版？ | 每次标定后回写参数值与实验编号 |
| [conventions.md](conventions.md) | 文件和分支怎么命名？文档写成什么格式？ | 规范本身发生变更时（需配套 ADR） |
| [workflow.md](workflow.md) | 每天、每周、每个实验、每个决策具体怎么走？ | 流程本身发生变更时 |
| [decisions/](decisions/README.md) | 为什么选它而不是别的？当时权衡了什么？ | 每做一次不可逆的选型或架构决策 |
| [learning/](learning/README.md) | 学习过程中的理解笔记 | 学习时随手写，成熟后提升为正式文档 |

## 文档之间的依赖关系

```mermaid
flowchart TD
  R[README.md 项目目标与技术路线] --> A[architecture.md]
  A --> S[setup.md]
  A --> C[calibration.md]
  D[decisions/ ADR] --> A
  D --> C
  E[experiments/ 实验档案] --> C
  L[logs/ 日报] --> W[weekly/ 周报]
  W --> R
  LB[learning/ 学习笔记] --> D
  LB --> A
```

一句话原则：**结论进 docs，过程进 logs，验证进 experiments，权衡进 decisions。**

## 写作要求

1. 每份文档开头写清**状态、最后更新日期、负责人**，避免读到过期结论。
2. 只写**当前有效**的结论。历史版本靠 git 历史，不要用 `xxx-v2.md`、`xxx-最终版.md` 这类文件名。
3. 参数必须写**数值 + 单位 + 来源**（来自哪个实验或哪次标定）。
4. 引用其他文件用相对路径链接，例如 `../experiments/EXP-0001-麦轮底盘速度环PID整定/README.md`。
