# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 这是什么

一个 Claude Code skill，帮助用户针对目标 JD 改写简历。核心原则：不编造经历、去 AI 味、两阶段工作流（草稿+质疑清单 → 终稿+HR评价）。

## 修改 Skill

修改完 `SKILL.md` 后，同步到本地 skills 目录生效：

```bash
cp SKILL.md ~/.claude/skills/resume-workhistory/SKILL.md
```

## 设计文档

完整设计规格见 `docs/superpowers/specs/2026-05-04-resume-workhistory-skill-design.md`（在上级目录中，未纳入此 repo）。

## Skill 的核心约束

修改 SKILL.md 时，以下红线不能破：

1. **不编造经历** — 不能添加简历原文中不存在的工作内容、技术栈、成果数据
2. **不假量化** — 不编造数字、百分比、金额
3. **不 emoji**
4. **质疑优先** — 不确定的信息标记 `[待确认]`，不猜测
5. **去 AI 味** — 禁用 spearheaded/leveraged/synergized/optimized/streamlined/championed/orchestrated/revolutionized 等词

## 测试

此 skill 的 eval 用例保存在 `resume-workhistory-workspace/evals.json`（上级目录）。如需重新跑 eval，使用 skill-creator skill 的测试流程。
