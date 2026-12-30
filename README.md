# 爆款文案结构分类器 · 协作仓库

> 一个真实的课程/研究协作项目，同时用作 GitHub 多人协作演练。
> 项目基于抖音真实文案数据的量化分析，产出「文案结构分类器」工具与分析报告，并配套小程序码分享入口。

![小程序码](assets/miniprogram-code.png)

## 项目是什么

把抖音视频的互动指标（点赞/评论/收藏/转发）经**账号内相对归一化**转成「爆 / 平 / 冷」定序标签，再用内容分析法对文案的结构与表层特征编码，训练模型回答「**哪些写法与爆款更相关**」，最终做成一个可交互的分类器工具。

核心结论：账号内相对化 > 堆词；决定超额表现的主要是文案字数、句长、首句长度、大写/数字占比等结构与节奏特征，而不是简单堆关键词。

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| [app/copy_structure_classifier.html](app/copy_structure_classifier.html) | **最终版工具**（双模式）：①选视频类型推荐 A–F 文案结构 + 58 组真实高表现范例；②贴文案判结构 |
| [docs/分析报告.html](docs/分析报告.html) | 建模分析报告（标签构造、模型对比、系数、混淆矩阵、案例对照、结论） |
| [docs/编码表与标注规则.md](docs/编码表与标注规则.md) | 采集字段、标签构造、文案特征编码表、建模与信度纪律 |
| [data/samples_three_types.csv](data/samples_three_types.csv) | 三类定向样本（知识成长 / 文旅民族 / 其他，共 2232 条、68 博主） |
| [data/report.json](data/report.json) | 模型评估指标与特征重要性 |
| [assets/miniprogram-code.png](assets/miniprogram-code.png) | 小程序分享码 |
| [docs/任务分配.md](docs/任务分配.md) | **协作任务分工（T1–T4）** |
| [docs/讨论记录.md](docs/讨论记录.md) | **协作讨论与决策记录** |
| [docs/协作流程.md](docs/协作流程.md) | Issue → 分支 → PR → Review → 冲突解决 操作指引 |

## 协作成员

| 角色 | 账号 | 职责 |
| --- | --- | --- |
| 仓库所有者 | `@yc0715-nq` | 建 Issue、工具与报告主开发、Review、合并、打 Tag |
| 协作者 | 受邀成员（`baozaoyjy@hotmail.com` 对应账号） | 认领 Issue、样本标注与校对、提 PR、Review |

## 协作约定

- 禁止直接 push 到 `main`，所有改动走 **Issue → 分支 → PR → Review → 合并**。
- 具体分工见 [任务分配.md](docs/任务分配.md)，讨论与决策留痕见 [讨论记录.md](docs/讨论记录.md)，操作步骤见 [协作流程.md](docs/协作流程.md)。
