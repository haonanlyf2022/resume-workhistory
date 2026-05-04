# resume-workhistory

一个 Claude Code skill，帮你针对目标 JD 改写简历，让每份投递都精准匹配。

## 它能做什么

1. **读取你的简历 PDF + 目标 JD**，逐条对标映射
2. **改写 bullet points**，突出和 JD 最相关的经历，不强改无关内容
3. **不编造任何经历**——不确定的地方会先问你，确认后再修改
4. **去 AI 味**：禁 buzzword（spearheaded/leveraged 等）、禁假量化、禁 emoji、尽量用中文
5. **两阶段工作流**：先出草稿 + 质疑清单，你确认后出终稿 + HR 评价
6. **HR 视角评价**：匹配度总评、逐条竞争力分析、风险点、面试追问预测
7. **多语言输出**：默认中文，可指定英文或日文（出中英/中日双语版）

## 触发方式

- **关键词**：改简历、美化简历、简历优化、简历定制、tailor resume
- **手动命令**：`/resume`

## 安装

把 `SKILL.md` 放到 `~/.claude/skills/resume-workhistory/` 目录下即可。

```bash
mkdir -p ~/.claude/skills/resume-workhistory
cp SKILL.md ~/.claude/skills/resume-workhistory/
```

## 使用示例

```
帮我改简历，投字节跳动的后端开发岗

[上传简历 PDF]
[粘贴 JD]
```

Skill 会自动执行两阶段流程，最终生成 `简历-字节跳动-2026-05-04.md`。

## 文件结构

```
resume-workhistory/
├── SKILL.md    # Skill 主文件
└── README.md   # 本文件
```
