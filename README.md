# today-design-sprint

```yaml
skill: design-sprint
repo: https://github.com/AlibabaDamo888/today-design-sprint
for: Today (todayai.cn) local skill
category: design
what: "设计冲刺（Design Sprint）：一周五天——理解 → 草图 → 决定 → 做原型 → 找 5 个真人测试，解决一个具体的产品难题。"
use_when:
  - "「五天能不能验证一个想法」「帮我们排一个设计冲刺」"
  - "有争议的产品决策"
not_for:
  - "长期产品路线图"
  - "用户研究全套（它是快验）"
triggers:
  - "排一个设计冲刺"
  - "五天验证一个想法"
  - "怎么做原型测试"
skill_path: ~/.today/skills/user/design-sprint/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-design-sprint.git ~/.today/skills/user/design-sprint
commands:
  - "读 references/upstream-skill.md 的完整流程（wondelai/skills）"
input: "要解决的挑战"
output: "5 天日程 + 原型范围 + 测试脚本"
runtime: "纯提示词"
upstream: https://github.com/wondelai/skills
upstream_stars: "4,373"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wondelai/skills](https://github.com/wondelai/skills)（2026-12-28：4,373 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-design-sprint.git ~/.today/skills/user/design-sprint
```

说「帮我排一个设计冲刺：验证新用户是否愿意付费」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/case-studies.md
references/facilitation.md
references/friday.md
references/monday.md
references/recruiting.md
references/remote-sprints.md
references/thursday.md
references/tuesday.md
references/upstream-skill.md
references/wednesday.md
```

## 致谢

- 上游：[wondelai/skills](https://github.com/wondelai/skills)

## 许可证

MIT，见 `LICENSE`。
