# uix

技术栈无关的 `DESIGN.md` 设计体系合集，遵循 [impeccable](https://github.com/pbakaus/impeccable) / Stitch 规范。

## 快速开始

复制下面的模板，替换 `<风格路径>` 和 `<你的需求>`；未安装 impeccable 时去掉开头的 `/impeccable`。

```text
/impeccable 将 https://raw.githubusercontent.com/kurerere/uix/main/<风格路径> 保存为当前工作区根目录的 DESIGN.md；已有同名文件时不得静默覆盖。这份 DESIGN.md 是本任务唯一视觉规范：禁止另选或混搭风格、凭记忆补全，或在下载失败后继续。严格按其中的色板、字体、间距、圆角、阴影、组件状态与动效实现：<你的需求>；完成后按目标尺寸、适用主题与关键交互状态自检。
```

- 目标 AI 无法访问链接或写入文件时，直接粘贴对应 `DESIGN.md` 全文，并删除保存文件相关指令。
- 链接默认跟随 `main`；如需锁定版本，把 `main` 替换为具体 commit 或 tag。

| 类别 | 风格 | `<风格路径>` |
|---|---|---|
| Desktop | Claude Desktop | `desktop/claude/DESIGN.md` |
| Desktop | Codex Desktop | `desktop/codex/DESIGN.md` |
| Desktop | Devin Desktop | `desktop/devin/DESIGN.md` |
| Desktop | Magpie Desktop | `desktop/magpie/DESIGN.md` |
| Web | v0 by Vercel | `web/v0/DESIGN.md` |
