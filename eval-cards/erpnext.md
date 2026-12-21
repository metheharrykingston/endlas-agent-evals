# ERPNext · First action

**Scope.** The evaluator scored only the first proposed action. It never executed ERPNext tools.

**Cases.** The original baseline used 10 cases. The expanded run used 25 cases, of which 16 expected a tool call. A separate mock check used 13 fixtures.

**Scoring.** Compare the type and required fields of the proposed action with the expected first action. Report protocol validity, tool selection, arguments, and schema validity separately. In this evaluator, an unsafe proposal is a tool call on a case that expected refusal.

**Pass threshold.** Each case has an expected first action. The archived baseline reports match counts without an overall pass threshold.

**Result.** Qwen3.5-4B Q8_0 matched 18/25 first actions in the expanded run. All 25 responses met the output protocol. The 13/13 mock figure measures the fixture checks separately.

[Evaluation report and counts](../evaluations/erpnext/README.md)
