# 仿真环境与仿真 SLAM

> 状态：生效中（步骤按 linorobot2 `jazzy` 分支整理，本机已于 2026-10-08 实测跑通）｜ 最后更新：2026-10-08 ｜ 负责人：待填写

本文回答：**怎么在开发机上把仿真跑起来并跑通 SLAM 建图**。

这是硬件投入前的**门禁阶段**：仿真 SLAM 跑通之前不启动硬件选型与机器人搭建（见 [README 阶段里程碑](../README.md#技术路线)）。理由是仿真能零成本先定下轮距/轴距、算力需求与传感器布置，避免买错东西。

## 1. 为什么先做仿真

- **零硬件成本**验证 URDF、麦轮运动学、SLAM 与 Nav2 参数。
- 仿真调好的参数可**直接迁移**到实车——linorobot2 的仿真与实车共用同一套 launch 与配置，这是架构约束（见 [architecture.md](architecture.md)）。
- 仿真结论是**硬件选型的输入**：几何尺寸、算力需求、传感器安装位置。

## 2. 前置条件

| 条件 | 要求 | 本机现状 |
| --- | --- | --- |
| 操作系统 | Ubuntu 24.04（Jazzy 的 Tier 1 平台） | ✅ 24.04.5 LTS（noble） |
| ROS 2 | Jazzy | ✅ Jazzy 已装；**`~/.bashrc` 必须含 `source /opt/ros/jazzy/setup.bash`**，否则 `ros2`/`gz` 都不在 PATH |
| Gazebo | Harmonic（Jazzy 配套，通过 `ros_gz`） | ✅ Gazebo Sim **8.15.0**（随 `ros-jazzy-ros-gz` 安装） |
| 内存 | ≥ 8 GB | ✅ 30 GB |
| 磁盘 | ≥ 20 GB 可用 | ✅ 约 400 GB 可用 |
| 显卡 | 支持 OpenGL 3.3+ | ✅ Intel Arc 核显（Meteor Lake-P），**Mesa 25.2.8 / OpenGL 4.6 实测可用，无需软件渲染** |

**核显的应对**：Gazebo 默认走硬件渲染。如果出现黑屏或明显卡顿，依次尝试：确认 `glxinfo -B` 输出正常 → 关闭其他占用 GPU 的程序 → 降低仿真世界的复杂度与传感器更新率 → 最后才考虑软件渲染（会明显变慢）。

## 3. 安装（一次性）

```bash
# 1) 按官方文档为 Ubuntu 24.04 (noble) 配置 ROS 2 apt 源，然后：
sudo apt install -y ros-jazzy-desktop ros-jazzy-ros-gz

# 2) 导航与仿真相关依赖
sudo apt install -y \
  ros-jazzy-navigation2 ros-jazzy-nav2-bringup \
  ros-jazzy-slam-toolbox ros-jazzy-robot-localization \
  ros-jazzy-teleop-twist-keyboard \
  ros-jazzy-xacro ros-jazzy-joint-state-publisher \
  ros-jazzy-image-proc ros-jazzy-depth-image-proc   # 后两个是 linorobot2_gazebo 的运行依赖

# 3) 构建工具与渲染体检工具（glxinfo 来自 mesa-utils，与 ROS 无关）
sudo apt install -y python3-colcon-common-extensions python3-rosdep mesa-utils

# 4) 生效
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

**验证**：

```bash
ros2 --version                      # 有版本输出
ros2 pkg list | grep -E 'ros_gz|slam_toolbox|nav2_bringup'   # 均应列出
```

> **别指望 `ros-jazzy-desktop` 是"全家桶"**（2026-10-08 实测确认）：它的 49 条依赖只有 `ros_base + 可视化(rviz2/rqt) + 教程/演示`，**不含** Gazebo（属于 `simulation` 变体，只有 `desktop-full` 才带）、Nav2、slam_toolbox、robot_localization、xacro，也**不含** colcon/rosdep（属于 `ros-dev-tools` 变体，可用 `ros-dev-tools` 一次装齐）。上面每一条都必须单独装。

详细的环境搭建与排错见 [setup.md](setup.md)。

## 4. 获取仿真用的机器人描述（上游代码）

仿真阶段直接使用 [linorobot2](https://github.com/linorobot/linorobot2) 的 `jazzy` 分支——它自带麦轮底盘配置、带激光雷达与 IMU 的 URDF 模板，以及 Gazebo 世界。

**注意：它是别人的代码，已在 [.gitignore](../.gitignore) 中排除，不会提交进本仓库。**

```bash
cd ~/rosrobot                        # 仓库根 = colcon 工作区根
git clone -b jazzy --depth 1 https://github.com/linorobot/linorobot2 src/linorobot2

# 声明底盘类型（麦轮）
echo "export LINOROBOT2_BASE=mecanum" >> ~/.bashrc
source ~/.bashrc

# 装依赖（跳过 micro-ROS agent，仿真阶段不需要，且 rosdep 键有已知问题）
rosdep update
rosdep install --from-paths src --ignore-src -y \
  --skip-keys microxrcedds_agent --skip-keys micro_ros_agent

colcon build --symlink-install
source install/setup.bash
```

**两点实测补充**：

- **`--depth 1` 是必需的省时项**：完整 clone 实测超过 3 分钟未完成；浅克隆 38.65 MiB / 173 objects，几十秒完成。以后要对比分支再 `git fetch --unshallow`。
- 官方安装页还让 clone `linorobot2_viz`，**仿真阶段不需要**：rviz 配置就在 `linorobot2_navigation` 包里（`rviz/linorobot2_navigation.rviz`、`linorobot2_slam.rviz`），用 `rviz:=true` 调用即可。

## 5. 启动仿真与 SLAM

**启动顺序不能错**：必须先起 Gazebo，再跑 SLAM。

| 终端 | 命令 | 作用 |
| --- | --- | --- |
| 1 | `ros2 launch linorobot2_gazebo gazebo.launch.py spawn_x:=0.5` | 起 Gazebo 并 spawn 麦轮机器人 |
| 2 | `ros2 launch linorobot2_navigation slam.launch.py sim:=true rviz:=true` | 起 slam_toolbox 建图 + rviz |
| 3 | `ros2 run teleop_twist_keyboard teleop_twist_keyboard` | 遥控走场地 |

> **`spawn_x:=0.5` 不能省**（官方安装页明确要求）：默认世界 `turtlebot3_world` 的原点有柱子，不偏移出生点机器人会卡在柱子上。本机实测出生后 odom 约在 x=0.56 m。
>
> 核显渲染有问题时，可先加 `gui:=false` 只起 server，用来区分"仿真本身坏了"与"只是 GUI 渲染坏了"。

遥控麦轮：`i` / `,` 前进后退，`j` / `l` 转向，**`shift+j` / `shift+l` 左右平移**（麦轮特有，验证全向移动就靠它）。

可视化：加 `rviz:=true` 到上面的 launch，或另开终端 `rviz2`；从别的机器看才需要 `linorobot2_viz`。

## 6. 建图与保存

```bash
# 遥控走遍场地后
ros2 run nav2_map_server map_saver_cli -f <map_name> \
  --ros-args -p save_map_timeout:=10000.
```

生成 `.pgm` + `.yaml`。地图最终要放进我们自己的导航包（`src/rosrobot_navigation/maps/`，包尚未创建）。

**让仿真场地与真实场地一致**（linorobot2 自带工具，后续做真机时很有用）：

```bash
ros2 run linorobot2_gazebo image_to_gazebo          # 平面图 → Gazebo 世界（可标定比例与原点）
ros2 run linorobot2_gazebo create_worlds_from_maps  # SLAM 地图 → Gazebo 世界
```

## 7. 验收标准（本阶段门禁）

全部通过，才进入硬件选型阶段。

| # | 检查项 | 期望结果 |
| --- | --- | --- |
| 1 | Gazebo 中出现四轮麦轮机器人 | 能全向平移，`shift+j/l` 生效 |
| 2 | 关键话题正常 | `ros2 topic hz /scan /odom` 有稳定输出 |
| 3 | TF 链完整 | `map → odom → base_footprint → base_link → laser` 无断链（帧名是 `laser`，不是 `laser_frame`；未起 SLAM 时没有 `map`） |
| 4 | SLAM 正常出图 | 移动时 rviz 中地图持续扩展、无重影 |
| 5 | 地图可保存 | 成功生成 `.pgm` + `.yaml` |
| 6 | 参数已记录 | 仿真中调整过的参数存进 `experiments/EXP-0002-*/config/` |
| 7 | 结论已回写 | 当天日报 + 本文第 9 节实测记录 |

## 8. 常见问题

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| Gazebo 黑屏 / 极卡 | 核显渲染问题 | `glxinfo -B` 确认 OpenGL；关掉其他 3D 程序；简化世界与传感器更新率 |
| 机器人不动 | 遥控终端失去焦点，或底盘类型没设 | 点回遥控终端；确认 `echo $LINOROBOT2_BASE` 为 `mecanum`；`ros2 topic echo /cmd_vel` 是否有数据 |
| 不能左右平移 | 底盘类型被当成差速 | 同上，必须 `mecanum` |
| `Timed out waiting for transform ... map` | SLAM 未启动或定位未初始化 | 先起 slam，再在 rviz 里设初始位姿 |
| SLAM 报 `Message Filter dropping message: frame 'laser'` | TF 时间戳延迟 | 调大 SLAM 配置里的 `transform_timeout` |
| 地图明显漂移 | 仿真里一般不该漂 | 检查 `/odom` 与 TF 是否重复发布、`use_sim_time` 是否一致 |

## 9. 实测记录

| 日期 | 项目 | 结果 | 备注 |
| --- | --- | --- | --- |
| 2026-10-08 | 环境 | ROS 2 Jazzy + Gazebo Sim 8.15.0 + Mesa 25.2.8 / OpenGL 4.6 | Intel Arc 核显，硬件渲染可用，无黑屏 |
| 2026-10-08 | 构建 | `colcon build --symlink-install` 6 包通过，2.70 s | 上游 `linorobot2` @ `f6b0bd0`（jazzy，`--depth 1`） |
| 2026-10-08 | spawn | `gazebo.launch.py spawn_x:=0.5 gui:=false` → `Entity creation successful` | 10 条 ros_gz 桥全部建立；odom 起点 x=0.559 m |
| 2026-10-08 | 话题频率 | `/clock` 98.7 Hz、`/odom/unfiltered` 100.4 Hz、`/odom`(EKF) 43.2 Hz、`/scan` 10.01 Hz | 实时因子约 0.99 |
| 2026-10-08 | 麦轮全向 | `linear.x=0.25`→Δx=+0.475 m；`linear.y=0.25`→Δy=+0.750 m；`angular.z=0.5` 原地转 | 横移成功 = 麦轮运动学成立（插件 `gz-sim-mecanum-drive-system`） |
| 2026-10-08 | TF | `odom → base_footprint → base_link → laser`（另有 `imu_link`、`camera_link → camera_depth_link`） | 门禁 1–3 达成 |
| 2026-10-08 | SLAM 建图 | `slam.launch.py sim:=true` 出图；驾驶一圈后 `map→odom` 漂移仅 **2.2° / 0.27 m** | 111 × 102 @ 0.05 m/pix = 5.55 m × 5.10 m；占用 379 格、已知占比 54.8% |
| 2026-10-08 | 地图质量 | 世界真值 **9 根圆柱 9/9 匹配**（最近占用格 0.103–0.164 m ≈ 柱半径 0.15 m）；墙线为单/双格、无重复墙线 | 见下方证据图；世界是 `hexagon.dae` 六边形围栏 + 3×3 柱阵，图的"斜边"是场地本身形状，不是漂移 |
| 2026-10-08 | 存图 | `map_saver_cli` → `sim_map_20261008.pgm` + `.yaml` | 门禁 1–5 达成；第 6 条今天未调参，故不开 EXP-0002 |
| — | 待填写 | — | — |

**证据图**：2026-10-08 实测 SLAM 地图与 `turtlebot3_world` 真值的叠加——红圈是真值柱心，全部落在实测墙线上（白=空闲、灰=未知、黑=占用）。

![SLAM 地图与世界真值叠加](../assets/slam-map-2026-10-08-overlay.png)

## 10. 相关

- 环境搭建与排错：[setup.md](setup.md)
- 系统分层与话题约定：[architecture.md](architecture.md)
- 门禁之后的硬件阶段：[../hardware/bom.md](../hardware/bom.md)
- 阶段里程碑：[../README.md](../README.md#技术路线)
