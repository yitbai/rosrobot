# ADR-0002 ROS 2 发行版选择

> 状态：**已接受** ｜ 日期：2026-10-07 ｜ 决策人：yitbai ｜ 影响范围：上位机、依赖、Ubuntu 版本

## 背景

[ADR-0001](ADR-0001-采用ROS2作为上位机框架.md) 已确定采用 ROS 2。ROS 2 的发行版与 Ubuntu 版本**强绑定**，且决定了能用到哪个版本的 Nav2、Gazebo 和传感器驱动。

本项目采用**仿真先行**：先在开发机上跑通 Gazebo 仿真与 SLAM，之后才做硬件选型与机器人搭建。因此当前阶段的选型约束是：**今天就能在现有开发机上装起来、并且遇到问题时最容易找到答案**。支持期长短是次要因素。

需要决定的是：**用哪个 ROS 2 发行版，配哪个 Ubuntu**。

## 候选方案

| 发行版 | 发布 | EOL | Tier 1 平台 | 配套 Gazebo | 参考项目分支 |
| --- | --- | --- | --- | --- | --- |
| **Jazzy Jalisco（选中）** | 2024-05 | 2029-05 | Ubuntu 24.04（noble） | Harmonic | linorobot2 `jazzy`（主力维护） |
| Lyrical Luth | 2026-05 | 2031-05 | Ubuntu 26.04（Resolute） | Jetty | linorobot2 `lyrical`（CI 通过） |
| Humble Hawksbill | 2022-05 | **2027-05** | Ubuntu 22.04 | Fortress / Classic | linorobot2 `humble`（旧维护线） |

三个关键事实（来源见文末）：

1. **开发机是 Ubuntu 24.04.5 LTS（noble）**，而 Jazzy 在 24.04 上是 Tier 1——不需要重装系统，也不需要源码编译。
2. **Lyrical 在 Ubuntu 24.04 上只有 Tier 3**，必须**从源码编译整个 ROS 2**；它要求 Ubuntu 26.04 才是 Tier 1。
3. **Humble 到 2027-05 就 EOL**，从 2026-10 起算只剩约 7 个月支持期，项目做到一半就要迁移。

## 决策

采用 **ROS 2 Jazzy Jalisco（`jazzy`）+ Ubuntu 24.04（noble）**。

前提条件：开发机（及后续的机器人上位机）使用 Ubuntu 24.04。**该条件已满足**。

决策理由：

1. **零迁移成本**：开发机已是 Ubuntu 24.04.5，Jazzy 在该平台 Tier 1，二进制包齐全，装完就能开工；选 Lyrical 则需要重装系统或源码编译整个 ROS 2。
2. **符合"仿真先行"的阶段目标**：仿真阶段最需要的是"遇到问题搜得到答案"。Nav2、SLAM Toolbox、Gazebo 的教程与社区问答绝大多数围绕 Humble / Jazzy 展开，卡住时能快速定位，而不是自己读源码。
3. **与上游一致**：linorobot2 的当前主力维护分支就是 `jazzy`，麦轮仿真配置、Gazebo 集成与后续修复都跟这条线。
4. **支持期够用**：EOL 2029-05，覆盖 1–2 年的项目周期。
5. **不堵死后续硬件路线**：Ubuntu 24.04 是嵌入式平台普遍可用/可选的系统版本，硬件选型阶段不会被系统版本卡住（对比：Lyrical 要求 26.04，会直接排除掉 Jetson 一类平台）。

## 未采纳方案及原因

| 方案 | 优点 | 未采纳原因 |
| --- | --- | --- |
| Lyrical Luth + Ubuntu 26.04 | 支持期到 2031-05（多两年） | 开发机是 24.04，用它需重装系统；且在 24.04 上属 Tier 3，要源码编译整个 ROS 2。仿真先行阶段优先"生态成熟、问题好搜"，为长两年的支持期付出这个代价不划算 |
| Humble + Ubuntu 22.04 | 教程最多、资料最老 | 2027-05 EOL，项目中途必须迁移 |

## 后果

**正面**

- 不用重装系统、不用源码编译，**今天就能开始装 ROS 2 并进入仿真阶段**。
- 仿真阶段排错成本最低：Gazebo、slam_toolbox、Nav2 的现成教程与问答基本都覆盖 Jazzy。
- 与 linorobot2 主力分支对齐，仿真配置可直接用。
- 硬件阶段保留更大选择空间（含 Jetson 一类嵌入式平台，最终以选型时确认的板卡系统支持为准）。

**负面 / 必须接受的代价**

1. **支持期比 Lyrical 短两年**。若项目延续到 2029 年之后，需要做一次发行版迁移。当前判断：项目周期 1–2 年，不构成问题。
2. **吃不到新基线**：Gazebo Harmonic 而非 Jetty，C++17（Humble/Jazzy 基线）而非 Lyrical 要求的 C++20。当前技术路线中没有必须用新特性的需求。
3. **Ubuntu 26.04 上的新硬件/新驱动可能反向不兼容 24.04**。选型时仍需逐个确认驱动可用性。

## 未验证项

- [ ] 开发机安装 ROS 2 Jazzy + Gazebo Harmonic，跑通仿真与 SLAM（**当前阶段的主要工作**，见 [../simulation.md](../simulation.md)）
- [ ] 确认核显（Intel Arc / Meteor Lake-P）在 Gazebo Harmonic 下的渲染性能可接受
- [ ] 确认 linorobot2 `jazzy` 分支依赖能被 `rosdep` 完整解析
- [ ] 硬件阶段：确认所选上位机平台可运行 Ubuntu 24.04（若选 Jetson，确认对应 JetPack 的 Ubuntu 版本）
- [ ] 硬件阶段：确认所选激光雷达/相机在 Jazzy 上有可用驱动

## 修订记录

| 日期 | 修改 | 原因 |
| --- | --- | --- |
| 2026-10-07 | 状态 `提议` → `已接受` | 决策人拍板 |
| 2026-10-07 | 结论订正为 **Jazzy Jalisco + Ubuntu 24.04**（此前误记为 Lyrical Luth + Ubuntu 26.04） | **订正误记，不是决策变更**：原记录系决策人笔误。经核实开发机为 Ubuntu 24.04.5，且项目确认为"仿真先行、先跑通仿真 SLAM 再做硬件"，Jazzy 才符合需求。因当天发现、且无任何代码或硬件依据原记录行动，故就地订正并留此记录；规则见 [README.md](README.md) 第 3 节 |

## 来源

- [ROS 2 发行版列表与 EOL 日期](https://docs.ros.org/en/rolling/Releases.html)（Humble EOL 2027-05、Jazzy EOL 2029-05、Lyrical 2026-05 发布且 EOL 2031-05）
- [Lyrical 支持平台](https://docs.ros.org/en/lyrical/Releases/lyrical/supported-platforms.html)（Ubuntu 26.04 为 Tier 1，Ubuntu 24.04 为 Tier 3，Gazebo Jetty，C++20，Python 3.12–3.14）
- [linorobot2 仓库](https://github.com/linorobot/linorobot2)（`jazzy` 为当前主力维护分支，另有 `lyrical` 分支）
