# 硬件

> 状态：草稿（尚未选型）｜ 最后更新：2026-10-07 ｜ 负责人：待填写

本目录存放机械与电气的设计文件与选型记录。选型结论汇总在 [bom.md](bom.md)。

## 目录约定

| 目录 | 放什么 | 格式 |
| --- | --- | --- |
| [cad/](cad/) | 三维模型、装配体、加工图 | `.step`（主）、`.FCStd`/`.f3d` 等源文件 |
| [pcb/](pcb/) | 电路板工程与制造文件 | 工程源文件 + Gerber（`.gbr`/`.drl`） |
| [wiring/](wiring/) | 接线图、线序表、供电拓扑 | 图片放 `assets/`，线序表用 Markdown |
| [bom.md](bom.md) | 物料清单与选型状态 | Markdown 表格 |

## 文件命名

```
cad/
├── rosrobot-chassis-v1.step        # 主要交付格式
├── chassis.FCStd                   # 参数化源文件
└── exports/
    └── rosrobot-chassis-v1.stl     # 3D 打印/仿真用
```

## 铁律

1. **不要用 `最终版`、`v2最终`、`改好的` 这类文件名。** 版本靠 `-v1`、`-v2` 递增 + git 历史。
2. **二进制大文件走 Git LFS**（配置见 [../.gitattributes](../.gitattributes)）。提交前用 `git status` 确认没有把几百 MB 的模型直接加进去。
3. **`.step` 是交付标准**：给加工厂、给队友、给仿真。源文件（FreeCAD/SolidWorks/Fusion）用于改设计，两者都要留。
4. **改了结构必须同步三处**：CAD 模型、[../docs/architecture.md](../docs/architecture.md) 中的几何约定、[../docs/calibration.md](../docs/calibration.md) 中的参数表（轮距轴距变了，标定值就作废）。
5. **每张接线图配一份文字线序表**。只有图没有表，改线时一定会接错。

## 结构设计要点（待细化）

- 四轮麦克纳姆轮**X 型布置**，辊子方向决定运动学符号，装配时逐轮确认。
- `base_link` 的坐标原点和离地高度一次性定死，写进 URDF 与标定文档。
- 电机座、轮毂优先用 3D 打印验证，确认无误后再考虑 CNC。
- 预留雷达与 IMU 的安装位与走线空间；IMU 远离电机与大电流走线。

## 待办

- [ ] 完成选型，填写 [bom.md](bom.md)
- [ ] 输出底盘三维模型与装配图
- [ ] 确定电机、驱动与编码器的接口定义
- [ ] 绘制供电拓扑与接线图
