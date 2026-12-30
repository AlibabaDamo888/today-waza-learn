# today-waza-learn

```yaml
skill: waza-learn
repo: https://github.com/AlibabaDamo888/today-waza-learn
for: Today (todayai.cn) local skill
category: research
what: "六阶段研究流程：从一堆来源到一个能发表的结果（心智模型、参考手册、文章或笔记）。支撑你的思考，不替你想。"
use_when:
  - "要系统研究一个陌生领域"
  - "把零散材料编成一份参考"
  - "要做一份有出处的综述"
not_for:
  - "只是读一个链接（用 waza-read）"
  - "随手查个词"
triggers:
  - "系统研究一下这个领域"
  - "把这些材料编成一份参考"
  - "做个深度调研"
  - "learn 这个主题"
skill_path: ~/.today/skills/user/waza-learn/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-waza-learn.git ~/.today/skills/user/waza-learn
commands:
  - "读 references/upstream-skill.md 的完整流程（tw93/Waza）"
input: "主题 + 材料/链接"
output: "结构化研究产出（带出处）"
runtime: "纯提示词，可联网查资料"
upstream: https://github.com/tw93/Waza
upstream_stars: "7777"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tw93/Waza](https://github.com/tw93/Waza)（2026-12-28：7777 ★ · MIT · 最近更新 2026-12-27）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-waza-learn.git ~/.today/skills/user/waza-learn
```

「用 waza-learn 帮我系统研究这个主题」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[tw93/Waza](https://github.com/tw93/Waza)

## 许可证

MIT，见 `LICENSE`。
