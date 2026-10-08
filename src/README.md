# 源码（ROS 2 工作区）

> 状态：草稿（尚未创建包）｜ 最后更新：2026-10-07 ｜ 负责人：待填写

**仓库根目录就是 colcon 工作区根**，ROS 2 包放在 `src/` 下：

```bash
cd ~/rosrobot
colcon build --symlink-install
source install/setup.bash
```

构建产物 `build/`、`install/`、`log/` 已在 [.gitignore](../.gitignore) 中排除，**不要提交**。

## 计划的包

| 包名 | 职责 | 对应参考 |
| --- | --- | --- |
| `rosrobot_description` | URDF/xacro、网格模型、传感器外参 | `linorobot2_description` |
| `rosrobot_base` | micro-ROS 桥接：下发 `cmd_vel`、转发 `odom`/`imu` | `linorobot2_base` |
| `rosrobot_bringup` | 总启动文件、EKF 与参数配置 | `linorobot2_bringup` |
| `rosrobot_gazebo` | 仿真世界、机器人 spawn、地图转世界 | `linorobot2_gazebo` |
| `rosrobot_navigation` | slam_toolbox 与 Nav2 配置、地图文件 | `linorobot2_navigation` |
| `rosrobot_msgs` | 自定义消息（仅在标准消息不够用时才建） | — |

创建包时用 `ros2 pkg create`，并保证 `package.xml` 中的依赖完整——否则别人 `rosdep install` 会漏装依赖。

## 命名约定

| 对象 | 约定 | 示例 |
| --- | --- | --- |
| 包名 | 全小写 + 下划线，前缀 `rosrobot_` | `rosrobot_base` |
| 节点名 | 小写下划线，与功能一致 | `mecanum_driver` |
| 话题名 | 尽量沿用标准名，不要自创同义名 | `/odom`、`/cmd_vel`、`/scan` |
| 参数文件 | 放 `config/`，YAML，按模块命名 | `ekf.yaml`、`nav2_params.yaml` |
| launch 文件 | `<动作>.launch.py` | `bringup.launch.py`、`slam.launch.py` |

**关键约束**：话题名与坐标系名不允许为了仿真而另起一套（见 [../docs/architecture.md](../docs/architecture.md)）。仿真与实车必须共用同一套名字与参数。

## 不要放在这里

- **下位机固件** → [../firmware/](../firmware/README.md)（PlatformIO 工程，构建系统不同）。
- **CAD / PCB** → [../hardware/](../hardware/README.md)。
- **地图与数据集** → 地图放 `rosrobot_navigation/maps/`，大数据放 [../data/](../data/README.md)。
- **上游参考实现** → 仿真阶段的 `src/linorobot2/` 是从上游克隆的参考代码，已在 `.gitignore` 中排除，**不要提交**（见 [../docs/simulation.md](../docs/simulation.md)）。

## 待办

- [ ] 按上表创建包骨架
- [ ] 确定麦轮逆运动学放在上位机还是下位机（影响 `rosrobot_base` 职责，待开 ADR）
- [ ] 确定通信载体（串口 / CAN / UDP，待开 ADR）
