# AI Workflow Skills

我在真实业务里自建并持续使用的 AI 工作流 Skill。每个 Skill 都是一套写给 AI 的“操作规范”：告诉它这类任务怎么做、做到什么标准、交付前怎么自查。

适用于 Claude（Claude Code / Claude 应用的 Skills 功能），思路也可以迁移到其他大模型。

## 目录

| Skill | 解决什么问题 | 状态 |
|---|---|---|
| [ppt-director](./ppt-director) | 把一份材料变成能直接上台的路演 PPT | v2.0 |
| [customer-lifecycle](./customer-lifecycle) | 按客户所处阶段，生成对应的触达与运营动作 | 在用 |
| [brand-design](./brand-design) | 按统一品牌规范产出海报、资料页等视觉物料 | V0.2 |

## ppt-director · v2.0

- 一份 34 页的可部署规范，覆盖内容、结构、视觉、交付四层审核。
- 我独立设计的路演 PPT 有多套，代表作 4 套、共 78 页，后期都用这套规范校对。

## customer-lifecycle

- 来自觅芝英自习室和灵芝项目的私域运营经验：把客户分成入会、首日、日常、续费 / 复购等阶段，每个阶段给出触达时机、话术框架和要看的指标。
- 背后的实践：灵芝项目私域客户 3000+、私域成交率约 40%；自习室会员生命周期系统已在店内使用。

## brand-design · V0.2

- 核心原则：“一个画面，只允许一个主角”。
- 9 套版式母版、7 个验证案例；已落地 11 页实拍客户资料《来之前，先看看》。

## 使用方法

1. 把对应文件夹放进你的 Skills 目录（Claude Code：`~/.claude/skills/`），或在 Claude 应用里上传为 Skill。
2. 对 AI 说出任务，比如“用 ppt-director 把这份材料做成 10 页路演稿”。

## 说明

- 文件夹里的示例都已去除客户隐私和商业数据。
- 欢迎提 Issue 交流；转载请注明出处。

作者：崔祚鸣 · [主页](https://github.com/PinkmanCui)
