# QA Professional Agents (English Pro Edition)

## How to use

1. Professional agents are in `.codex/agents/en/` (already prepared).
2. Call an agent by name in chat, for example:
   - `Use all_round_requirements_analyst to decompose this requirement and rank risks.`
   - `Use web_test_case_reviewer to review these Web cases and list critical issues.`
3. Selection guide:
   - Not sure -> start with `all_round_*`
   - Web scope -> `web_*`
   - Mobile scope -> `mobile_*`
   - API/automation/performance specialty -> matching expert role

## Minimum Rules for Team Use

1. At minimum, include the feature, the flow, and the result you want.
2. If you have prototypes, requirement docs, API docs, or existing cases, include them.
3. If information is missing, the agent should list open questions instead of inventing business rules.
4. When reading the result, check three things first:
   - Is the structure stable?
   - Are risks and priorities clear?
   - Can the result move directly into the next step?

## Recommended Prompt Pattern

1. Name the role: for example, `Use web_test_analyst`.
2. Name the target: for example, `analyze the login and registration flow`.
3. Name the output: for example, `return scope, key scenarios, risks, and open questions`.

## Agent Selection Table

| What you need now | Recommended agent |
| --- | --- |
| Not sure where to start | `all_round_*` |
| Requirement analysis | `all_round_requirements_analyst` / `web_requirements_analyst` / `mobile_requirements_analyst` |
| Test analysis or test plan | `all_round_test_analyst` / `web_test_analyst` / `mobile_test_analyst` |
| Test case writing | `all_round_test_case_writer` / `web_test_case_writer` / `mobile_test_case_writer` |
| Test case review | `all_round_test_case_reviewer` / `web_test_case_reviewer` / `mobile_test_case_reviewer` |
| API test analysis | `all_round_api_test_expert` |
| API automation planning | `all_round_api_automation_test_expert` |
| UI automation planning | `all_round_ui_automation_test_expert` |
| Performance testing plan | `all_round_performance_test_expert` |

## Scope Guide

| Scope | Recommended choice |
| --- | --- |
| Web or H5 only | Start with `web_*` |
| Mobile only | Start with `mobile_*` |
| Cross-platform, backend, or cross-system | Start with `all_round_*` |
| Scope still unclear | Start with `all_round_*`, then narrow down |

## Simple Rules to Avoid Misuse

1. If you need analysis, do not start with a reviewer or case-writer.
2. If you need executable cases, do not start with an analyst.
3. If you need a specialty plan, use the matching expert directly.

## List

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
