# 文档工作流

> 状态：生效中 ｜ 最后更新：2026-10-07 ｜ 负责人：待填写

本文说明**日常怎么用这套目录**。规范细节（命名、格式、提交信息）见 [conventions.md](conventions.md)。

## 0. 一分钟速览

| 场景 | 动作 | 产物 |
| --- | --- | --- |
| 每天干活 | 开工建 Issue 写目标与验收标准，收工勾选并写日报 | GitHub Issue + `logs/YYYY/YYYY-MM-DD.md` |
| 每个周末 | 汇总本周，把卡点写清 | `weekly/YYYY-Www.md` |
| 每次调参/对比方案 | 立一个带编号的实验 | `experiments/EXP-NNNN-*/` |
| 每次不可逆选型 | 写一条 ADR | `docs/decisions/ADR-NNNN-*.md` |
| 学明白一件事 | 先记笔记，成熟后提升 | `docs/learning/` → `docs/` |
| 结论稳定了 | 更新正式文档 + 路线图 | `docs/*.md`、`README.md` |

## 1. 日常流程（每天 10 分钟）

**开工前（3 分钟）**

1. 打开 `README.md` 看技术路线和阶段里程碑，确认今天要做的事属于哪个阶段（M1–M7）。
2. 打开 `logs/2026/` 里最近一篇日报，看昨天留下的"明天第一件事"。

**收工前（7 分钟）**

```bash
# 1) 复制模板（当天没有就新建，有就继续追加）
cp templates/daily-log-template.md logs/2026/2026-10-08.md

# 2) 写四件事：做了什么 / 结论 / 卡点 / 明天第一件事
# 3) 提交（按 conventions 第 6 节：先看 git status，不要盲提）
git status
git add logs/2026/2026-10-08.md
git commit -m "docs(log): 2026-10-08 单轮 FOC 闭环调通"
```

日报的铁律：**只要产生了知识就一定写下来**，哪怕只有一行。判断标准是"三天后的我看得懂吗"。

如果当天做的是正式实验，过程写进实验目录，日报只写一行结论 + 链接。

## 2. GitHub Issues（每日任务跟踪）

**Issue 与日报的分工**——不划清就会两边都写一遍，然后两边都写不好：

| | GitHub Issue | 日报 `logs/` |
| --- | --- | --- |
| 性质 | 任务台账：可指派、可评论、可关闭 | 过程档案：那天到底发生了什么 |
| 生命周期 | 开工建、收工关（没做完就留着） | 写完归档，不再修改 |
| 存放位置 | GitHub 上，**不在仓库里** | 随仓库走，clone 就有 |
| 粒度 | 一个可验收的任务 | 一天 |

**铁律：Issue 只是过程，结论必须回写仓库。** Issues 不随 `git clone` 走，任何"以后要用的结论"都必须落到 `docs/`、`experiments/` 或日报里，否则换台电脑就丢了。

### 开一条今日 Issue

**先确认 `gh` 已登录**——未登录时下面每条命令都会失败，而且 `2>/dev/null` 会把唯一的报错吞掉，看起来像"命令写错了"：

```bash
gh auth status || gh auth login    # 一次性，之后一直有效
gh label create daily --description "每日工作记录" --force   # 标签只需创建一次；--force 幂等
cp templates/github-issue-daily.md /tmp/issue.md   # 复制出来填，不要改模板本身
$EDITOR /tmp/issue.md                              # 替换掉 YYYY-MM-DD 等占位内容
gh issue create --title "[daily] $(date +%F) 主题" \
  --body-file /tmp/issue.md --label daily
```

也可以在 GitHub 网页上选「每日工作」模板（配置在 [.github/ISSUE_TEMPLATE/daily-work.yml](../.github/ISSUE_TEMPLATE/daily-work.yml)），字段与上面一致。

标题格式：`[daily] YYYY-MM-DD 主题`。跨天继续的任务在标题末尾加 `(继续)`，**不要**新建 Issue。

### 一天的闭环

1. **开工**：建 Issue，填「今日目标 + 验收标准」。写不出验收标准，说明这件事今天做不完，先拆小。
2. **过程**：有进展就评论——贴报错原文、贴数据、贴链接。**只留在本地终端的信息等于不存在。**
3. **收工**：勾选计划项，填「结果与结论 / 卡点 / 明天第一件事」，然后：
   - 日报里写一行 `Issue: #12`；
   - **目标未达成不关 Issue**，留给第二天继续；
   - 达成则 `gh issue close 12`。
4. **有结论**：回写到 `docs/`、实验档案或参数表，并把链接贴回 Issue。

### 什么时候该开 Issue

- 需要**跨天或跨人**跟进的任务；
- 有明确验收标准、达成才算完的活；
- 需要讨论、需要别人回复的问题。

"今天读了一篇文档"这类不需要 Issue，写日报就够。

## 3. 实验流程（调参、对比、验证必走）

适用于一切"改个参数看效果"的工作：PID 整定、轮径标定、SLAM 参数对比、控制器方案对比。

```bash
# 1) 复制实验模板，编号顺延
cp -r experiments/EXP-0001-麦轮底盘速度环PID整定 experiments/EXP-0002-XXX
# 2) 改写 README.md 的假设、变量、评价指标
# 3) config/ 存本次使用的参数快照，data/ 存原始数据，results/ 存结论与图表
```

四步闭环：

1. **先写假设再动手**——"增大 Kp 会缩短上升时间但加大超调"，不能事后编假设。
2. **一次只改一个变量**，其余写进 `config/` 冻结。改两个变量等于没做实验。
3. **数据进 `data/`，分析进 `results/`**，原始数据只读不改（见 [../data/README.md](../data/README.md)）。
4. **结论回写**：实验 README 写结论 → 参数落盘到代码 `config/` 与 [calibration.md](calibration.md) → 更新 [../experiments/README.md](../experiments/README.md) 索引表。

实验做完但结论没回写，等于没做。

## 4. 决策流程（ADR）

**什么时候必须写 ADR**：选择难以回退的技术方案。例如 ROS 版本、底盘构型、电机与驱动方案、传感器型号、上位机平台、通信方式（micro-ROS vs 自定义串口协议）。

```bash
cp templates/ADR-template.md docs/decisions/ADR-0003-下位机通信方案.md
```

流程：`提议` → 收集备选方案与理由 → 讨论拍板 → 状态改为 `已接受` → 在 [decisions/README.md](decisions/README.md) 索引表加一行 → 同步更新 [architecture.md](architecture.md)。

ADR 一旦"已接受"就**不再修改内容**。后来改变主意，就新写一条 ADR 并把旧的标为 `已取代`。

## 5. 每周流程（周日 30 分钟）

```bash
cp templates/weekly-template.md weekly/2026-W42.md
```

写清三件事：**本周完成**（附证据链接）、**未完成及真实原因**（不要写"时间不够"）、**下周计划**（可直接拆成日报任务）。

同时做两件清理：

- 把 `docs/learning/` 里已经想明白的笔记**提升**为 `docs/` 正式文档，原文改成一行链接。
- 检查 [../experiments/README.md](../experiments/README.md) 里有没有"已完成但没写结论"的实验。

## 6. 里程碑流程（每个阶段结束时）

回到 `README.md` 的**阶段里程碑**表，把该阶段状态更新，并回答两个问题：

1. 阶段验收指标达标了吗？数据在哪？
2. 有没有影响后续阶段的遗留问题？有就写进风险表或单开一条 ADR。

## 7. 提交与协作

```bash
git checkout -b feat/mecanum-kinematics   # 实验性改动先开分支
git commit -m "feat(base): 麦轮正逆运动学与 odom 发布"
```

提交类型：`feat` / `fix` / `docs` / `exp` / `hw` / `fw` / `chore`。ADR、实验与 Issue 的编号在提交信息里带上（如 `exp(EXP-0001): ...`、`fw(base): 加入编码器滤波 (#12)`），方便回溯。

**要求**：文档与代码同一次提交，不要"代码先提交、文档下次补"——下次永远不会来。

## 8. 这份工作流本身

流程不好用就改：先开分支改本文，改动会影响多人协作时补一条 ADR 说明为什么改。禁止私下约定不写进文档的规则。
