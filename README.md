# Daily Learning Coach

一个中文优先、基于 Agent Skills 开放格式的每日学习教练。它把任意主题组织成可跨会话恢复的学习项目，结合学习计划、主动回忆、D0-D30 间隔复习、互动纠偏、时间负载判断和 Markdown 学习记录。

同一份 Skill 可用于 Codex、Claude Code、CodeBuddy Code 和 WorkBuddy。Skill 本身不包含可执行脚本或第三方连接配置；核心内容只有 Markdown 指令、参考文档和项目模板。

## 发布状态

| 渠道 | 状态 |
| --- | --- |
| GitHub / 手动安装 | 已公开，可直接使用 |
| Claude Code 自建 Marketplace | 已就绪，可按下方命令安装 |
| Codex Plugins Directory | 投稿材料已就绪，等待开发者账号提交审核 |
| Claude Code `claude-community` | 投稿材料已就绪，等待开发者账号提交审核 |
| WorkBuddy 本地上传 | 已就绪，可直接导入 ZIP |
| WorkBuddy SkillHub | 等待腾讯确认社区投稿入口与审核 |

## Codex

使用 Codex 自带的 Skill 安装器：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo MonkeyNull/daily-learning-coach \
  --path daily-learning-coach
```

或者手动安装：

```bash
git clone https://github.com/MonkeyNull/daily-learning-coach.git
test ! -e ~/.codex/skills/daily-learning-coach && \
  cp -R daily-learning-coach/daily-learning-coach ~/.codex/skills/daily-learning-coach
```

新开一轮对话后使用：

```text
使用 $daily-learning-coach 创建一个新的每日学习项目。
```

## Claude Code

推荐通过本仓库提供的 Claude Code Marketplace 安装：

```text
/plugin marketplace add MonkeyNull/daily-learning-coach
/plugin install daily-learning-coach@monkeynull-learning
```

安装后可显式调用：

```text
/daily-learning-coach:daily-learning-coach 创建一个新的每日学习项目
```

也可以继续使用个人 Skills 目录：

```bash
git clone https://github.com/MonkeyNull/daily-learning-coach.git
mkdir -p ~/.claude/skills
test ! -e ~/.claude/skills/daily-learning-coach && \
  cp -R daily-learning-coach/daily-learning-coach ~/.claude/skills/daily-learning-coach
```

个人目录安装后，Claude Code 会自动发现该 Skill，也可以显式调用：

```text
/daily-learning-coach 创建一个新的每日学习项目
```

## CodeBuddy Code

```bash
git clone https://github.com/MonkeyNull/daily-learning-coach.git
mkdir -p ~/.codebuddy/skills
test ! -e ~/.codebuddy/skills/daily-learning-coach && \
  cp -R daily-learning-coach/daily-learning-coach ~/.codebuddy/skills/daily-learning-coach
```

随后通过 `/daily-learning-coach` 调用，或直接描述创建、恢复每日学习项目的需求，让 Agent 根据 `description` 自动选择 Skill。

上述手动安装命令在目标目录已存在时会停止，不会覆盖旧版本；更新前请先备份并自行决定如何合并。

## WorkBuddy

下载 [`daily-learning-coach-workbuddy.zip`](dist/daily-learning-coach-workbuddy.zip)，然后在 WorkBuddy 中：

1. 打开“技能” → “添加技能” → “上传技能”。
2. 选择下载的 ZIP，完成导入并启用“每日学习教练”。
3. 新建任务时选择一个空目录或已有学习项目目录作为工作目录。
4. 输入“使用每日学习教练创建一个新的每日学习项目”，或“恢复当前项目并开始今天的学习”。

WorkBuddy 也可以通过技能选择器显式选择该 Skill。每天继续学习时应选择同一个项目目录，学习状态会从 Markdown 文件恢复。

WorkBuddy SkillHub 尚未收录时，本地上传 ZIP 的功能不受影响。

## 其他 Agent

支持 Agent Skills / `SKILL.md` 的工具，可将仓库中的 `daily-learning-coach/` 整个目录复制到该工具规定的个人级或项目级 Skills 目录。

不支持 Skill 自动发现的 Agent，可以让它完整读取 `daily-learning-coach/SKILL.md` 以及其中引用的 `references/` 和 `assets/`，然后在具有读写权限的学习目录中执行。

`daily-learning-coach/agents/openai.yaml` 只提供 Codex 界面元数据；其他平台可以安全忽略，不影响核心 Skill。

## 每日使用

在空白学习目录中创建项目：

```text
使用每日学习教练创建一个新的每日学习项目。
```

在已有学习项目中恢复：

```text
使用每日学习教练恢复当前项目并开始今天的学习。我今天有 45 分钟。
```

初始化时会逐项确认主题、基础、目标、周期和频率。以后每次开课先恢复状态、处理到期复习，并根据本次可用时间安排学习。

初始化会生成平台中立的 `AGENTS.md`，以及指向该唯一规则源的 `CLAUDE.md` 和 `CODEBUDDY.md`。因此项目即使换用其他 Agent，也能从同一套 Markdown 事实恢复，而不会维护三套相互漂移的学习状态。

## 核心保证

- 先复习，再学习新内容。
- 未真实完成，不标记完成。
- 时间不足时说明缺口，由用户选择纯复习、延长或拆分。
- 每次实际学习都有独立记录，新内容自动进入 D0-D30 复习计划。
- 纯复习不会把旧内容重复注册为一套新复习节点。
- 部分项目只补齐缺失内容，不覆盖已有记录或其他项目指令。

## 仓库结构

可安装 Skill 位于 [`daily-learning-coach/`](daily-learning-coach/)，WorkBuddy 和 OpenAI 上传包位于 [`dist/`](dist/)，行为测试场景位于 [`tests/`](tests/)，各平台投稿资料位于 [`submission/`](submission/)。

采用 [MIT License](LICENSE)。另请参阅[隐私政策](PRIVACY.md)、[使用条款](TERMS.md)和[支持说明](SUPPORT.md)。
