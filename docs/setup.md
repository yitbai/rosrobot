# 环境搭建

> 状态：草稿 ｜ 最后更新：2026-10-07 ｜ 负责人：待填写
>
> 发行版组合**已拍板**：**ROS 2 Jazzy Jalisco + Ubuntu 24.04**，依据 [ADR-0002](decisions/ADR-0002-ROS2发行版选择.md)。本文与 ADR 不一致时以 ADR 为准。
>
> **当前阶段目标是先跑通仿真**：具体步骤与验收标准见 [simulation.md](simulation.md)。本文只负责环境本身的搭建与排错。

本文回答：**换一台电脑（或换一个队友），怎么把开发环境跑起来**。目标是照做即可复现，不依赖任何人的口头经验。

## 0. 目标环境

| 角色 | 平台 | 系统 | ROS 2 |
| --- | --- | --- | --- |
| 开发机（仿真用） | amd64 | Ubuntu 24.04（noble） | Jazzy |
| 机器人上位机（M4 之后） | amd64 或 arm64 | Ubuntu 24.04（noble） | Jazzy |
| 下位机 | MCU | 无 OS | micro-ROS 固件 |

> **两条约束**（来自 [ADR-0002](decisions/ADR-0002-ROS2发行版选择.md)）：
>
> 1. **必须是 Ubuntu 24.04。** 这是 Jazzy 的 Tier 1 平台；其他版本上 Jazzy 要么不受官方支持，要么需要源码编译。
> 2. **架构尽量一致**（同为 amd64 或 arm64）。开发机与机器人上位机架构不同会显著增加交叉编译的工作量。机器人上位机平台到 M4 硬件选型阶段再定，**仿真阶段不需要**。

## 1. 上位机环境

### 1.1 基础系统

开发机已装好 **Ubuntu 24.04.5 LTS（noble）**，本阶段**不需要动系统**。机器人上位机的系统在 M4 硬件选型阶段再确定，但必须落在 Ubuntu 24.04（Jazzy 的 Tier 1 平台）。

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential python3-pip
```

### 1.2 安装 ROS 2

按官方文档添加源并安装（Ubuntu 24.04 对应 Jazzy）：

```bash
sudo apt install -y ros-jazzy-desktop
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 1.3 项目依赖

```bash
sudo apt install -y \
  ros-jazzy-navigation2 ros-jazzy-nav2-bringup \
  ros-jazzy-slam-toolbox ros-jazzy-robot-localization \
  ros-jazzy-teleop-twist-keyboard \
  ros-jazzy-xacro ros-jazzy-joint-state-publisher \
  python3-colcon-common-extensions python3-rosdep
```

仿真相关（Gazebo 的具体包名取决于 ADR-0002 未验证项中"Classic 还是 `ros_gz`"的结论）：

```bash
# 新版 Gazebo（Harmonic，Jazzy 的配套版本）
sudo apt install -y ros-jazzy-ros-gz
```

**判断标准**：优先用 `rosdep` 让依赖自己解析，而不是照抄上面的包名列表——

```bash
rosdep update
rosdep install --from-paths src --ignore-src -y
```

### 1.4 micro-ROS agent

上位机需要运行 micro-ROS agent 才能与下位机通信。优先采用 linorobot2 提供的方式（Docker 镜像或源码构建脚本），避免手工编译踩版本坑。连接成功时终端会打印 `session established`。

### 1.5 串口权限

```bash
sudo usermod -aG dialout $USER   # 重新登录后生效
```

### 1.6 Git LFS（涉及 CAD 时必装）

```bash
sudo apt install -y git-lfs && git lfs install
```

## 2. 工作区

**仓库根目录就是 colcon 工作区根**，ROS 2 包放在 `src/` 下。

```bash
cd ~/rosrobot          # 仓库根
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install
source install/setup.bash
```

改动 launch/YAML 等非编译文件时，`--symlink-install` 可以省掉反复 `colcon build`；改 C++ 代码仍需重新 build。

**仿真阶段**会把上游 [linorobot2](https://github.com/linorobot/linorobot2) 克隆到 `src/linorobot2/`（已在 [.gitignore](../.gitignore) 中排除，**不要提交**）。它是别人的参考实现，不是本项目的代码，详见 [simulation.md](simulation.md) 第 4 节。

下位机固件是独立的 PlatformIO 工程，放在 [../firmware/](../firmware/README.md)，**不要**放进 `src/`。

## 3. 下位机环境

1. 安装 VSCode + PlatformIO 插件。
2. 打开 `firmware/` 下的工程，安装依赖库（SimpleFOC 等）。
3. 编译并烧录，确认串口能枚举到设备（常见为 `/dev/ttyACM0`）。
4. 上位机启动 micro-ROS agent，确认下位机能被识别为 ROS 2 节点。

> 具体板卡型号、库版本与烧录命令**待硬件选定后补充**，见 [../hardware/bom.md](../hardware/bom.md)。

## 4. 验证清单

搭完环境后逐项确认，任何一项不过都不要往下做：

| # | 检查项 | 命令 | 期望结果 |
| --- | --- | --- | --- |
| 1 | ROS 2 安装成功 | `ros2 --version` | 输出版本号 |
| 2 | 工作区可编译 | `colcon build --symlink-install` | 无 error |
| 3 | 底盘能连上 | 启动 agent + 下位机 | 打印 `session established` |
| 4 | 话题存在 | `ros2 topic list` | 出现 `/odom`、`/imu/data` |
| 5 | 里程计有数据 | `ros2 topic hz /odom` | 频率接近设计值 |
| 6 | 遥控能动 | `ros2 run teleop_twist_keyboard teleop_twist_keyboard` | 机器人按 i/j/l 动作 |
| 7 | TF 树完整 | `ros2 run tf2_tools view_frames` | 生成 `map → odom → base_link` 链 |
| 8 | 雷达有数据 | `ros2 topic hz /scan` | 约 10 Hz |
| 9 | 仿真能启动 | `ros2 launch ... gazebo.launch.py` | Gazebo 出现机器人 |
| 10 | 仿真与实车话题一致 | 对比两种情况下的 `ros2 topic list` | 关键话题名相同 |

## 5. 常用命令

```bash
colcon build --symlink-install            # 编译
source install/setup.bash                 # 生效当前终端
colcon build --packages-select <pkg>      # 只编译单个包
ros2 topic list / hz / echo <topic>       # 看话题
ros2 run tf2_tools view_frames            # 导出 TF 树
ros2 bag record -o <dir> /scan /odom /tf  # 录数据（放 data/raw/）
ros2 launch <pkg> <file>.launch.py        # 启动
```

## 6. 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 找不到 `/dev/ttyACM0` | 未插稳 / 权限不足 / 被其他程序占用 | 检查 `ls /dev/ttyACM*`；加入 `dialout` 组；关掉占用串口的程序 |
| agent 一直不打印 `session established` | 波特率不匹配、下位机未复位、固件未启动 | 重启下位机；核对波特率；重新烧录固件 |
| `target_frame - frame does not exist` | URDF/xacro 有语法错误，或 TF 链断裂 | 检查 xacro 能否单独解析；用 `view_frames` 看断在哪 |
| 改了文件不生效 | 没有重新 `colcon build` 或没 source | `colcon build --symlink-install && source install/setup.bash` |
| SLAM 报 `Message Filter dropping message: frame 'laser'` | TF 时间戳延迟 | 调大 SLAM 配置里的 `transform_timeout` |
| `apt` 找不到 `ros-jazzy-*` 包 | 系统不是 24.04，或未添加 ROS 2 源 | `lsb_release -cs` 应输出 `noble` |
| Gazebo 黑屏 / 极卡（核显） | Intel Arc 核显渲染问题 | 见 [simulation.md](simulation.md) 第 8 节 |
| 雷达/相机驱动装不上 | 厂商只提供旧发行版的包 | 查驱动仓库的 ROS 2 分支；改用官方支持列表内的型号 |

## 7. 环境记录表

每台机器搭好后登记一行，**这是复现问题的前提**（"在我机器上是好的"必须有据可查）。

| 机器 | 角色 | OS | 内核 | ROS 2 | Gazebo | 架构 | 日期 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| t14p | 开发机（仿真） | Ubuntu 24.04.5 LTS | 7.0.0-38-generic | Jazzy（已装） | Gazebo Sim 8.15.0（Harmonic） | amd64 | 2026-10-08 | Intel Arc 核显，Mesa 25.2.8 / OpenGL 4.6，硬件渲染可用无黑屏；30 GB 内存；约 400 GB 可用磁盘 |
