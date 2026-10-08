# 系统架构

> 状态：草稿（设计态，尚未实现，接口以实测为准）｜ 最后更新：2026-10-07 ｜ 负责人：待填写

本文回答：**系统由哪几层组成、数据怎么流动、接口怎么定义**。硬件参数与选型见 [../hardware/bom.md](../hardware/bom.md)，标定值见 [calibration.md](calibration.md)。

## 1. 分层结构

```mermaid
flowchart TD
  subgraph L4["上位机 · 感知与导航"]
    SLAM[slam_toolbox 建图/定位]
    NAV[Nav2 规划与控制]
    EKF[robot_localization EKF]
    RV[rviz2 / 可视化]
  end
  subgraph L3["下位机 · 电驱电控"]
    BR[rosrobot_base<br/>micro-ROS 桥接]
    MCU[MCU 固件<br/>速度环 + 运动学 + 里程计]
    DRV[SimpleFOC 驱动器 ×4]
  end
  subgraph L2["执行与传感"]
    MOT[无刷电机 + 减速箱 ×4]
    ENC[磁编码器 ×4]
    IMU[IMU]
    LIDAR[2D 激光雷达]
  end
  SIM[Gazebo 仿真<br/>与实车同一套 launch/参数]

  NAV -->|/cmd_vel| BR --> MCU --> DRV --> MOT
  ENC --> MCU
  IMU --> MCU
  MCU -->|/odom /imu| BR --> EKF
  LIDAR -->|/scan| SLAM
  SLAM -->|/map| NAV
  EKF -->|/odometry/filtered + TF| NAV
  SIM -. 硬件无关替换 .-> BR
```

**核心约束：仿真与实车硬件无关。** 同一套 launch 文件与同一份 Nav2/SLAM 参数，既能在 Gazebo 里跑，也能在实车上跑。这条约束决定了所有话题名、坐标系名和参数文件的写法，不允许为仿真单独维护一份配置。

## 2. 软件包结构（规划）

工作区根目录就是 colcon 工作区根（`src/` 下放包）。包划分对齐 linorobot2，便于直接复用其配置与文档。

| 包名 | 职责 | 对应参考 |
| --- | --- | --- |
| `rosrobot_description` | URDF/xacro、网格模型、传感器外参 | `linorobot2_description` |
| `rosrobot_base` | micro-ROS 桥接：下发 `cmd_vel`、转发 `odom`/`imu` | `linorobot2_base` |
| `rosrobot_bringup` | 总启动文件、EKF 与参数配置 | `linorobot2_bringup` |
| `rosrobot_gazebo` | 仿真世界、机器人 spawn、地图转世界 | `linorobot2_gazebo` |
| `rosrobot_navigation` | slam_toolbox 与 Nav2 配置、地图文件 | `linorobot2_navigation` |
| `rosrobot_msgs` | 自定义消息（仅在标准消息不够用时才建） | — |

下位机固件不在 ROS 工作区内，独立放在 [../firmware/](../firmware/README.md)（PlatformIO 工程），通过 micro-ROS 与上位机通信。

## 3. 话题与接口约定

设计目标频率，实测后回写。类型全部使用标准消息，避免自定义消息带来的兼容成本。

| 话题 | 类型 | 发布者 → 订阅者 | 目标频率 | 说明 |
| --- | --- | --- | --- | --- |
| `/cmd_vel` | `geometry_msgs/Twist` | Nav2 或遥控 → `rosrobot_base` | 20 Hz | 底盘速度指令，坐标系为 `base_link` |
| `/odom` | `nav_msgs/Odometry` | 下位机 → EKF、Nav2 | 50 Hz | 轮式里程计，**不带** `map` 定位 |
| `/imu/data` | `sensor_msgs/Imu` | 下位机 → EKF | 100 Hz | 原始 IMU，是否融合磁力计见标定文档 |
| `/scan` | `sensor_msgs/LaserScan` | 雷达驱动 → SLAM、Nav2 | 10 Hz | 2D 激光 |
| `/odometry/filtered` | `nav_msgs/Odometry` | EKF → Nav2 | 50 Hz | 轮式 + IMU 融合结果 |
| `/map` | `nav_msgs/OccupancyGrid` | slam_toolbox → Nav2 | 1 Hz | 建图阶段发布 |
| `/tf`、`/tf_static` | `tf2_msgs/TFMessage` | 各节点 | — | 见下节坐标系 |
| `/joint_states` | `sensor_msgs/JointState` | 仿真或 `joint_state_publisher` | 50 Hz | 仅可视化与仿真需要 |

## 4. 坐标系与 tf 树

采用 REP-105 约定：`map → odom → base_footprint → base_link`。

```mermaid
flowchart TD
  MAP[map<br/>全局固定，由 SLAM/AMCL 发布] --> ODOM[odom<br/>里程计累积，会漂移]
  ODOM --> BF[base_footprint<br/>地面投影]
  BF --> BL[base_link<br/>车体几何中心]
  BL --> LASER[laser_frame]
  BL --> IMU[imu_link]
  BL --> CAM[camera_link<br/>可选]
  BL --> W[四个轮系 link<br/>仅可视化]
```

约定：

- `base_link` 位于车体几何中心、**底面**还是**中心平面**必须一次性定死，并写进 URDF 与 [calibration.md](calibration.md)。当前约定：车体几何中心（离地高度见 URDF）。
- 麦轮布局与转向正方向：`x` 向前、`y` 向左、`z` 向上，`ωz` 逆时针为正。
- 激光与 IMU 的安装位姿是标定量，**不允许**在 URDF 里随手填估值后就不管——见 [calibration.md](calibration.md)。

## 5. 数据流说明

1. **控制下行**：Nav2 或遥控发布 `/cmd_vel` → `rosrobot_base` 做麦轮逆运动学 → micro-ROS 下发四轮目标转速 → 下位机速度环 → SimpleFOC。
2. **状态上行**：编码器与 IMU 由下位机读取 → 正运动学算出 `/odom` → micro-ROS 上传 → `rosrobot_base` 转发。
   逆运动学既可以在上位机做，也可以在下位机做。**当前约定放在下位机**，上位机只转发原始速度指令；理由与取舍见 [decisions/](decisions/README.md) 中相关 ADR。
3. **感知与导航**：`/scan` → slam_toolbox 建图；EKF 融合 `/odom` 与 `/imu/data` → `/odometry/filtered`；Nav2 消费地图与定位输出 `/cmd_vel`。

## 6. 待定项

| 待定问题 | 影响 | 去向 |
| --- | --- | --- |
| ~~ROS 2 发行版~~ **已定：Jazzy Jalisco + Ubuntu 24.04** | 决定 Ubuntu 版本与依赖可用性 | [ADR-0002](decisions/ADR-0002-ROS2发行版选择.md) |
| 机器人上位机平台（x86 / ARM） | 决定算力、功耗与镜像可得性。**仿真阶段不需要，M4 硬件选型时再定** | M4 阶段开 ADR |
| 逆运动学放上位机还是下位机 | 影响 `rosrobot_base` 职责与下位机固件复杂度 | 待开 ADR |
| 通信载体：串口 vs CAN vs UDP | 影响带宽、实时性、断连保护 | 待开 ADR |
| 是否引入深度相机 | 影响代价地图与避障方案 | 待开 ADR |

**规则**：任何影响两个及以上模块的接口决策，必须先写 ADR 再改代码，不允许"先实现再补文档"。
