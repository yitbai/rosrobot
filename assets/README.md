# 资源

> 状态：生效中 ｜ 最后更新：2026-10-07 ｜ 负责人：yitbai

存放**被文档引用的图片**：架构图、接线照片、曲线截图、实物照片、演示动图。

## 使用方式

在 Markdown 中引用：

```markdown
![麦轮布局示意](assets/hardware/mecanum-layout.png)
```

文档里**不要**用外链图片（网盘、图床）——链接会失效，本地文件不会。

## 命名与分目录

```
assets/
├── architecture/     # 架构图、数据流图、框图
├── hardware/         # 实物照片、接线照片、装配图
├── experiments/      # 实验曲线与截图（详细数据仍放实验目录）
└── demo/             # 演示动图与视频封面
```

文件名：`<主题>-<说明>.<扩展名>`，例如 `mecanum-layout.png`、`chassis-mk1-front.jpg`。不要用 `IMG_20261007_183012.jpg` 这种无意义名字。

## 规范

1. **单张图片控制在 500 KB 以内**，截图前先裁剪到有效区域；PNG 截图可用工具压缩。
2. **视频不入库**（走 Git LFS，见 [.gitattributes](../.gitattributes)），文档里放封面帧 + 外部链接，并在 [data/README.md](../data/README.md) 的登记表登记位置。
3. **优先矢量图**：架构、流程图用 Mermaid 直接写在 Markdown 里，比贴图更好维护、可 diff。
4. **实验的原始图表放实验目录**的 `results/`，这里只放被正式文档引用的最终版。
