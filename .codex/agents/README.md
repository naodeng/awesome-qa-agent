# QA Agents (Bilingual)

目录已经升级为双语专业版：

- `zh/`：中文专业版 agents（16个）
- `en/`：英文专业版 agents（16个）

建议：
- 中文团队优先使用 `zh/`
- 英文团队或英文文档优先使用 `en/`

给团队其他人使用时，建议先看这 4 点：

1. 先按业务范围选 agent：
   - 不确定就先用 `all_round_*`
   - Web 业务用 `web_*`
   - 移动业务用 `mobile_*`
   - 接口、自动化、性能用对应 expert
2. 提问时至少给出功能背景、目标流程和你想要的产出。
3. 如果信息不完整，agent 应该列出待确认项，而不是自己编。
4. 结果应当能直接继续流转，比如进入评审、补用例、做测试计划。

快速选型：

| 场景 | 优先选择 |
| --- | --- |
| 不确定选哪个 | `all_round_*` |
| 做需求分析 | `*_requirements_analyst` |
| 做测试分析/测试计划 | `*_test_analyst` |
| 写测试用例 | `*_test_case_writer` |
| 评审测试用例 | `*_test_case_reviewer` |
| 做接口测试分析 | `all_round_api_test_expert` |
| 做接口自动化方案 | `all_round_api_automation_test_expert` |
| 做 UI 自动化方案 | `all_round_ui_automation_test_expert` |
| 做性能测试方案 | `all_round_performance_test_expert` |

范围选择：

| 范围 | 选择方式 |
| --- | --- |
| Web/H5 | `web_*` |
| 移动端 | `mobile_*` |
| 跨端/跨系统/不确定 | `all_round_*` |

详细使用说明见：
- `zh/README.md`
- `en/README.md`
