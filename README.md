# yeye-skill-kubai-shockwave-glow

> 在现有产品中加入冲击波光环：由你指定的操作触发（默认是点击 AI 输入框），一道淡淡的光环从指定位置扩散，经过的地方页面轻微弯折并带少量色散。开始前先确认触发条件、发散位置、是否带扭曲和边缘折射、配色，再按你的技术栈提出实现方案。附 4 组配色（深浅模式各一套）和完整数值，网页、iOS、Android、Flutter、Rust 的做法供参考。适用于带 AI 助手的后台、编辑器和浏览器（AI prompt glow, page refraction）。

## 简介与适用场景

本仓库为夜夜原创 AI Skill **$slug** 的独立源码仓库（Single Source of Truth）。完整执行规范、铁律与步骤定义请直接查阅根目录的 [SKILL.md](./SKILL.md)。

## 目录结构

```text
.redskill-installed
SKILL.md
```

## 安装与使用

1. **通过 Orca 插件安装（推荐）**：在右侧边栏打开「夜夜 Agent 工作台 → Skill 管家」，粘贴本仓库地址即可一键安装并同步到本机全部 Agent（Antigravity / Codex / Claude / WorkBuddy / OpenCode）。
2. **手动克隆安装**：将本仓库克隆至对应 Agent 的 skills/kubai-shockwave-glow 目录，对话中通过 `slug` 触发使用。