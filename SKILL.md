---
name: waza-learn
description: "六阶段研究流程：从一堆来源到一个能发表的结果（心智模型、参考手册、文章或笔记）。支撑你的思考，不替你想。用户说「系统研究一下这个领域」时用。"
metadata:
  version: "today.1"
  today:
    category: research
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, WebSearch, WebFetch, Write"
---

# waza-learn（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要系统研究一个陌生领域
- **用**：把零散材料编成一份参考
- **用**：要做一份有出处的综述
- **不用**：只是读一个链接（用 waza-read）
- **不用**：随手查个词

## 怎么做

1. 定目标与产出形式，列来源清单。
2. 按六阶段走：扫读 → 提炼概念 → 搭结构 → 交叉验证 → 成稿 → 自查。
3. 每个结论标出处；有冲突的来源并列。
4. 产出成稿并列出没解决的问题。

## 规则

- 来源要标出处，不编引用。
- 区分事实与推断。
- 不替用户下价值判断。
