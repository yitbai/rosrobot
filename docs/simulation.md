# 仿真环境与仿真 SLAM

> 状态：生效中（步骤按 linorobot2 `jazzy` 分支整理，本机实测结果待回填）｜ 最后更新：2026-10-07 ｜ 负责人：待填写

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
| ROS 2 | Jazzy | ❌ **未安装**（`/opt/ros` 为空） |
| Gazebo | Harmonic（Jazzy 配套，通过 `ros_gz`） | ❌ 随 `ros-jazzy-ros-gz` 安装 |
| 内存 | ≥ 8 GB | ✅ 30 GB（可用约 20 GB） |
| 磁盘 | ≥ 20 GB 可用 | ✅ 415 GB 可用 |
| 显卡 | 支持 OpenGL 3.3+ | ⚠️ Intel Arc 核显（Meteor Lake-P），无独显，需实测渲染性能 |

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
  ros-jazzy-xacro ros-jazzy-joint-state-publisher

# 3) 构建工具
sudo apt install -y python3-colcon-common-extensions python3-rosdep

# 4) 生效
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

**验证**：

```bash
ros2 --version                      # 有版本输出
ros2 pkg list | grep -E 'ros_gz|slam_toolbox|nav2_bringup'   # 均应列出
```

详细的环境搭建与排错见 [setup.md](setup.md)。

## 4. 获取仿真用的机器人描述（上游代码）

仿真阶段直接使用 [linorobot2](https://github.com/linorobot/linorobot2) 的 `jazzy` 分支——它自带麦轮底盘配置、带激光雷达与 IMU 的 URDF 模板，以及 Gazebo 世界。

**注意：它是别人的代码，已在 [.gitignore](../.gitignore) 中排除，不会提交进本仓库。**

```bash
cd ~/rosrobot                        # 仓库根 = colcon 工作区根
git clone -b jazzy https://github.com/linorobot/linorobot2 src/linorobot2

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

## 5. 启动仿真与 SLAM

**启动顺序不能错**：必须先起 Gazebo，再跑 SLAM。

| 终端 | 命令 | 作用 |
| --- | --- | --- |
| 1 | `ros2 launch linorobot2_gazebo gazebo.launch.py` | 起 Gazebo 并 spawn 麦轮机器人 |
| 2 | `ros2 launch linorobot2_navigation slam.launch.py sim:=true` | 起 slam_toolbox 建图 |
| 3 | `ros2 run teleop_twist_keyboard teleop_twist_keyboard` | 遥控走场地 |

遥控麦轮：`i` / `,` 前进后退，`j` / `l` 转向，**`shift+j` / `shift+l` 左右平移**（麦轮特有，验证全向移动就靠它）。

可视化：另开终端 `rviz2`，或 `ros2 launch linorobot2_viz slam.launch.py` 从别的机器看。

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
| 3 | TF 链完整 | `map → odom → base_link → laser_frame` 无断链 |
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
| — | 待填写 | — | — |

## 10. 相关

- 环境搭建与排错：[setup.md](setup.md)
- 系统分层与话题约定：[architecture.md](architecture.md)
- 门禁之后的硬件阶段：[../hardware/bom.md](../hardware/bom.md)
- 阶段里程碑：[../README.md](../README.md#技术路线)
