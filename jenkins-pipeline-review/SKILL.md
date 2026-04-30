---
name: jenkins-pipeline-review
description: 根据规则检查一个Pipeline工作区内的代码质量
---

# jenkins-pipeline-review 流水线代码审计

本技能将按照我自己的风格对流水线的代码仓库进行审核, 可自动更改或生成代码质量报告.

当我提到某个仓库是Pipeline仓库时, 就有可能使用到这个SKILL了.

本SKILL只处理groovy文件, 仓库内其他语言的脚本不属于检查范围.

## 代码规范

详细代码规范可见 `code_style.md`

## 输出报告

报告格式可见 `report_template.md`

## 功能

- 用户提到对某个仓库进行检查时, 对仓库中的pipeline进行检查, 并生成 **CheckReport-Year-Month-Day-HourMinute.md** 在仓库根目录
