# QA 专业 Agent（中文专业版）

## 使用方式

1. 把专业 agent 放在 `.codex/agents/zh/`（当前已完成）。
2. 在对话中直接点名调用，例如：
   - `请用 all_round_requirements_analyst 做需求拆解并给出风险优先级。`
   - `请用 web_test_case_reviewer 评审这批 Web 用例并列出严重问题。`
3. 选型建议：
   - 不确定选哪个：先用 `all_round_*`
   - Web 业务：`web_*`
   - 移动业务：`mobile_*`
   - 接口/自动化/性能专项：对应 expert

## 给其他人使用时的最小规则

1. 提问时至少说明：做什么功能、涉及什么流程、你想拿到什么结果。
2. 如果有原型、需求文档、接口文档、现有用例，尽量一起给。
3. 如果信息不够，agent 应该明确列出“待确认问题”，而不是自行补全业务规则。
4. 收到结果后，重点看三件事：
   - 结构是不是稳定
   - 风险和优先级是不是清楚
   - 能不能直接继续进入下一步工作

## 推荐提问方式

1. 说清楚角色：比如“请用 `web_test_analyst`”。
2. 说清楚对象：比如“分析登录注册流程”。
3. 说清楚结果：比如“输出测试范围、关键场景、风险和待确认问题”。

## Agent 选型表

| 你现在要做什么 | 建议用哪个 |
| --- | --- |
| 不确定从哪个开始 | `all_round_*` |
| 做需求分析 | `all_round_requirements_analyst` / `web_requirements_analyst` / `mobile_requirements_analyst` |
| 做测试分析或测试计划 | `all_round_test_analyst` / `web_test_analyst` / `mobile_test_analyst` |
| 写测试用例 | `all_round_test_case_writer` / `web_test_case_writer` / `mobile_test_case_writer` |
| 评审测试用例 | `all_round_test_case_reviewer` / `web_test_case_reviewer` / `mobile_test_case_reviewer` |
| 做接口测试分析 | `all_round_api_test_expert` |
| 做接口自动化方案 | `all_round_api_automation_test_expert` |
| 做 UI 自动化方案 | `all_round_ui_automation_test_expert` |
| 做性能测试方案 | `all_round_performance_test_expert` |

## 范围怎么选

| 业务范围 | 建议 |
| --- | --- |
| 纯 Web/H5 | 优先用 `web_*` |
| 纯移动端 | 优先用 `mobile_*` |
| 跨 Web、移动端、后台或多系统 | 优先用 `all_round_*` |
| 你还不确定边界 | 先用 `all_round_*`，再细分 |

## 不要选错的简单原则

1. 你要“分析”，就别先选“用例编写”。
2. 你要“写用例”，就别先选“评审”。
3. 你要“专项方案”，就直接选对应 expert，不用绕到通用角色。

## 清单

1. all_round_requirements_analyst
2. web_requirements_analyst
3. mobile_requirements_analyst
4. all_round_test_analyst
5. web_test_analyst
6. mobile_test_analyst
7. all_round_test_case_writer
8. web_test_case_writer
9. mobile_test_case_writer
10. all_round_test_case_reviewer
11. web_test_case_reviewer
12. mobile_test_case_reviewer
13. all_round_api_test_expert
14. all_round_api_automation_test_expert
15. all_round_ui_automation_test_expert
16. all_round_performance_test_expert
