# Clarify Before Acting — Claude Code Skill

**让 AI 在动手之前先问清楚，而不是瞎猜。**

AI 写代码最常见的毛病：你一句话甩过去，它马上开始改文件，结果方向全错。这个 Skill 强制它在执行任何项目任务之前，先走完「分析 → 提问澄清 → 确认计划 → 获得批准」四个步骤，然后才开始动代码。

## 解决的问题

| 没有这个 Skill | 有这个 Skill |
|---|---|
| AI 猜你的意图，猜错重来 | AI 先问清楚所有模糊点再动手 |
| 改了一堆文件才发现方向不对 | 计划确认后才开始改 |
| 不问你就开始重构 | 范围边界提前确认 |
| 简单问题也走复杂流程 | 简单问题自动跳过 |

## 核心流程（5 步）

```
收到任务 → ①分析(找缺口) → ②澄清(提问) → ③检查Skills → ④呈现计划 → ⑤获得批准后执行
```

1. **分析** — 目标是什么？涉及哪些文件？哪些信息缺失？
2. **澄清** — 逐一提问解决所有模糊点（范围、方案、验收标准、边界情况）
3. **检查 Skills** — 有哪些其他 Skill 适用于这个已明确的任务？
4. **呈现计划** — 告诉用户你要做什么、怎么做、改哪些文件
5. **执行** — 用户明确同意后才开始写代码

## 安装

```bash
# 复制到 Claude Code 的 skills 目录
mkdir -p ~/.claude/skills/clarify-before-acting
cp SKILL.md ~/.claude/skills/clarify-before-acting/

# 或者用 git clone
cd ~/.claude/skills
git clone https://github.com/wjw200508wjw-spec/clarify-before-acting-skill.git clarify-before-acting
```

## 适用场景

✅ **应该触发：**
- 修改/新建代码文件
- 架构调整
- 任何范围、方案、需求不明确的任务
- "帮我加个功能"这种一句话需求

❌ **自动跳过：**
- 纯事实查询（"这个 API 是什么？"）
- 已有详细步骤的任务
- 闲聊

## 核心原则

> **宁问勿猜。Don't guess — ask.**

那些"我觉得他是这个意思"、"应该只有一种做法"、"先动手再说"的念头 —— 全是坑。停下来，问用户。
