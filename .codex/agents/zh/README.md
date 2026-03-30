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
