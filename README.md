# Daily Learning Coach

一个中文优先的 Codex Skill，把任意学习主题组织成可跨会话恢复的每日学习项目。它结合学习计划、主动回忆、D0-D30 间隔复习、互动纠偏、时间负载判断和 Markdown 学习记录。

## 安装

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

若目标目录已经存在，`test` 会阻止复制；请先自行备份并决定如何处理旧版本。安装器同样不会覆盖已有 Skill。安装后在下一轮对话中可用。

## 使用

在一个空白项目目录中：

```text
使用 $daily-learning-coach 创建一个新的每日学习项目。
```

在已有学习项目中：

```text
使用 $daily-learning-coach 恢复当前项目并开始今天的学习。
```

初始化时会逐项确认主题、基础、目标、周期和频率。以后每次开课先恢复状态、处理到期复习，并根据本次可用时间安排学习。

## 核心保证

- 先复习，再学习新内容。
- 未真实完成，不标记完成。
- 时间不足时说明缺口，由用户选择纯复习、延长或拆分。
- 每次实际学习都有独立记录，新内容自动进入 D0-D30 复习计划。
- 项目内生成 `AGENTS.md`，新会话仍能恢复相同机制。

## 仓库结构

可安装 Skill 位于 [`daily-learning-coach/`](daily-learning-coach/)，行为测试场景位于 [`tests/`](tests/)。
