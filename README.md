# rosrobot

## 项目目标

完成一个四轮麦克纳姆轮哨兵机器人底盘，完成底盘结构设计、底盘电驱电控、上位机 SLAM 算法。

## 技术路线

总体原则：**仿真先行、分层解耦、逐级验收**。自下而上分四层推进，每层都有可测量的验收指标，而非仅"完成开发"。

```mermaid
flowchart LR
  A["需求与参数定义<br/>轮径 / 轮距 / 载重 / 最大速度"] --> S1["仿真环境<br/>URDF + Gazebo"]
  S1 --> S2["仿真 SLAM 与导航<br/>slam_toolbox + Nav2"]
  S2 -->|"门禁：跑通后才投硬件"| B[结构与机械层]
  B --> C[电驱与电控层]
  C --> D[实车感知定位与导航]
  D --> E[哨兵决策层（扩展）]
  S2 -. "同一套 launch 与参数" .-> D
```

### 1. 结构与机械层

- **布局**：四轮麦克纳姆轮 X 型正交安装（左前/右后辊子同向），实现全向平移与原地旋转。
- **参数先行**：轮径 R、轮距 L、轴距 W 同时决定运动学模型和 URDF。仿真阶段先用参考实现的模板值与设计目标值把流程跑通，**硬件定稿后再回填实测值并重新标定**。
- **材料工艺**：铝型材框架 + 3D 打印/CNC 电机座与连接件。
- **交付物**：三维装配体、加工图与 BOM、实车底盘。
- **验收**：整车重量、离地间隙、实测最大速度、平移直线度。

### 2. 电驱与电控层（下位机）

- **电驱**：无刷电机 + SimpleFOC 闭环（电流环/速度环），磁编码器（AS5600/MT6701）反馈。
- **主控与固件**：STM32/ESP32 + FreeRTOS，任务划分（1 kHz 控制环 / 100 Hz 通信 / 里程计积分）。
- **运动学**：麦轮逆解（底盘速度 → 四轮转速）与正解（轮速 → odom）；PID 整定顺序：单轮速度环 → 四轮同步 → 直线与平移标定。
- **通信**：micro-ROS（串口/CAN）交换 `cmd_vel` / `odom` / `imu`，接口与仿真保持一致。
- **交付物**：单轮闭环 demo → 四轮联动 → 里程计标定报告。
- **验收**：速度阶跃响应超调量、10 m 直线跑偏量、odom 与实测位移偏差。

### 3. 感知、定位与导航层（上位机）

- **平台**：Jetson/RK3588/树莓派 + ROS 2，包结构借鉴 linorobot2：`description`（URDF/xacro）、`base`（micro-ROS 桥接）、`bringup`、`gazebo`、`navigation`。
- **传感器**：2D 激光雷达负责建图与定位，深度相机补充代价地图与避障。
- **建图与定位**：slam_toolbox 建图 → map_saver 保存 → AMCL 定位 → Nav2 全局/局部规划。
- **里程计融合**：robot_localization EKF 融合轮式 odom 与 IMU，抑制麦轮打滑造成的航向漂移。
- **仿真闭环**：Gazebo + ros2_control，与实车共用同一套 topic 与参数，实现"仿真调参、实车复现"。
- **交付物**：场地地图、仿真导航 demo、实车自主导航录像。
- **验收**：定位重复精度、导航到点成功率、建图与实景一致性。

### 4. 哨兵决策层（扩展）

巡逻航点任务、异常检测与重规划、自主返航；若面向 RoboMaster 哨兵，再叠加视觉自瞄、目标状态估计、决策状态机与裁判系统通信。

### 阶段里程碑

| 阶段 | 主要工作 | 交付物 / 验收 |
| --- | --- | --- |
| M0 | 开发机环境：Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic | [setup.md](docs/setup.md) 验证清单前两项通过 |
| M1 | 仿真环境：URDF、Gazebo 世界、麦轮全向移动 | 仿真中遥控全向移动正常 |
| M2 | **仿真 SLAM**：slam_toolbox 建图与地图保存 | 仿真场地地图，无重影与漂移 |
| M3 | 仿真导航：Nav2 自主到点 | 仿真中自主到点 |
| ⛔ 门禁 | **仿真 SLAM 跑通后才启动硬件投入** | [simulation.md](docs/simulation.md) 第 7 节全部通过 |
| M4 | 硬件选型与结构设计 | BOM + 三维模型 + 加工图 |
| M5 | 电驱电控：单电机 FOC → 四轮运动学 | 四轮联动、odom 正常发布 |
| M6 | 实车 URDF 标定与建图 | 实测场地地图 + 标定参数表 |
| M7 | 实车 Nav2 自主导航 | 实车自主到点 |
| M8 | 哨兵决策（可选） | 巡逻/决策 demo |

### 风险与备选方案

| 风险 | 影响 | 对策 |
| --- | --- | --- |
| 麦克纳姆轮打滑、odom 漂移 | 定位发散 | EKF 融合 IMU + 激光；轮速标定；限制加速度 |
| SimpleFOC 低速力矩不足 / 发热 | 爬坡无力、过热保护 | 调整减速比与电流限幅；备选有刷 + 编码器方案 |
| micro-ROS 断连或延迟 | 底盘失控 | 提高波特率或改 UDP 传输；下位机加通信超时急停 |
| 上位机算力不足 | SLAM 掉帧 | 降分辨率、换 Jetson、建图与导航分机部署 |
| 物料采购周期 | 进度阻塞 | 提前下单；先跑仿真不阻塞后续开发 |

## 硬件选型

## 仓库结构

```
rosrobot/
├── README.md                  # 项目目标、技术路线、仓库结构、文档索引
├── docs/                      # 长期有效的结论性文档
│   ├── architecture.md        # 分层架构、话题接口、坐标系与数据流
│   ├── setup.md               # 环境搭建与验证清单
│   ├── calibration.md         # 标定方法、步骤与当前生效参数
│   ├── conventions.md         # 命名、写作与提交规范
│   ├── workflow.md            # 日常 / 每周 / 实验 / 决策流程
│   ├── decisions/             # ADR：不可逆决策及其权衡
│   └── learning/              # 学习笔记（成熟后提升为正式文档）
├── logs/2026/                 # 日报：YYYY-MM-DD.md
├── weekly/                    # 周报：YYYY-Www.md
├── experiments/               # 实验档案：EXP-NNNN-标题/
├── templates/                 # ADR / 实验 / 日报 / 周报模板
├── src/                       # ROS 2 源码（仓库根即 colcon 工作区根）
├── firmware/                  # 下位机固件（PlatformIO 工程）
├── hardware/                  # cad / pcb / wiring / bom.md
├── data/                      # raw（只读原始数据）/ processed（派生数据）
└── assets/                    # 文档引用的图片
```

## 文档索引

| 我想知道 | 去哪看 |
| --- | --- |
| 项目要做什么、分几步、怎么算做完 | 本文[技术路线](#技术路线) |
| 系统怎么分层、话题与坐标系怎么定义 | [docs/architecture.md](docs/architecture.md) |
| 怎么在开发机上跑通仿真与 SLAM | [docs/simulation.md](docs/simulation.md) |
| 换台电脑怎么把环境跑起来 | [docs/setup.md](docs/setup.md) |
| 有哪些量要标定、当前参数是多少 | [docs/calibration.md](docs/calibration.md) |
| 为什么选 ROS 2、为什么用这个发行版 | [docs/decisions/](docs/decisions/README.md) |
| 今天 / 这周干了什么 | [logs/](logs/README.md)、[weekly/](weekly/README.md) |
| 某个参数或结论是怎么试出来的 | [experiments/](experiments/README.md) |
| 文件怎么命名、提交怎么写 | [docs/conventions.md](docs/conventions.md) |
| 每天该怎么记、每周怎么复盘 | [docs/workflow.md](docs/workflow.md) |

## 文档工作流

一句话原则：**结论进 `docs`，过程进 `logs`，验证进 `experiments`，权衡进 `decisions`。**

| 场景 | 动作 | 产物 |
| --- | --- | --- |
| 每天的任务跟踪 | 开工建 Issue 写清目标与验收标准，收工勾选并回写结论 | GitHub Issue（**不在仓库里**，结论要回写） |
| 每天干活 | 收工前 5 分钟写四段式日报 | `logs/2026/YYYY-MM-DD.md` |
| 每个周末 | 汇总日报，写清卡点与下周计划 | `weekly/YYYY-Www.md` |
| 调参 / 标定 / 对比方案 | 先写假设，再开带编号的实验 | `experiments/EXP-NNNN-*/` |
| 不可逆的选型决策 | 写 ADR，写清备选与否决理由 | `docs/decisions/ADR-NNNN-*.md` |
| 结论稳定了 | 回写正式文档与参数表 | `docs/*.md` |

完整流程与命令见 [docs/workflow.md](docs/workflow.md)，命名规范见 [docs/conventions.md](docs/conventions.md)。

## 参考资料

- [linorobot/linorobot2](https://github.com/linorobot/linorobot2)：ROS 2 系统搭建、SLAM 与 Nav2 导航、Gazebo 仿真
- [linorobot/linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware)：硬件选型与下位机电控
- [SimpleFOC](https://simplefoc.com/)：无刷电机 FOC 电驱算法

