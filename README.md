# Vibe Coding 模板

解决一个问题：**不用一点点给 Agent 讲要怎么做、改哪里。**
把要讲的话写进文件，Agent 每次自己读；你只负责定方向、做选择题、看最终效果验收。

## 三个核心文件

| 文件 | 干什么 | 谁写 |
|---|---|---|
| `SPEC.md` | 做什么、不做什么、怎样算完成 | Agent 采访你，你答选择题，它填 |
| `AGENTS.md` | 长期规则：审美、协作方式、禁止事项 | 已预填你的偏好，犯新错就加一条 |
| `TASKS.md` | 任务清单，每项带验收方式 | Agent 拆，你看勾选进度 |
| `DESIGN.md` | 设计规范速查：数值化 UI 参数 + 高级感清单 + huashu-design 风格库（92 种带样张，Fork 在 Arlo511/huashu-design） | 已预填，开工时让 Agent 照着做 |

## 新项目怎么用（5 分钟）

1. 把 `AGENTS.md`、`SPEC.md`、`TASKS.md`、`DESIGN.md` 复制到新项目根目录
2. 按项目类型，再复制 `templates/` 里对应文件夹的内容合并进去
3. 对 Agent 说这句开场白（直接复制）：

```
先读 AGENTS.md 和 SPEC.md。不要写代码，先按 SPEC.md 里的采访清单问我问题，
选择题为主、每题给推荐选项。我答完你把 SPEC 填好，再拆 TASKS.md 给我确认，
确认后才开始做。做每一步之前先说计划，每步能跑就 git commit。
```

4. 之后你只做三件事：答选择题、选预览图、点一遍验收

## 三种项目类型

- `templates/web-cloudflare/` — 网页，Cloudflare 静态部署（你最常用）
- `templates/miniprogram-app/` — 小程序 / 移动端 App
- `templates/esp32/` — ESP32 嵌入式（有上电安全红线，必看）

## 工具说明

模板工具无关，WorkBuddy / Trae / DeepSeek Harness / Codex 都能用。
如果某个工具不自动读 `AGENTS.md`，开场白里加一句「先读 AGENTS.md 并遵守」即可。
Codex 自动读 `AGENTS.md`；其他工具若有自己的规则文件（如 `.trae/rules`），把 AGENTS.md 内容复制过去或让它引用。

## prompts/

可直接复制的提示词：开新项目采访、改 UI 批量反馈、修 bug 报告、验收检查。
