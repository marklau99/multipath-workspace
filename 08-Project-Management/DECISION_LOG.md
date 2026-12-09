# Multipath decision log

Updated: December 9, 2026
Status: Initial record. Entries distinguish founder decisions from proposals.

## Confirmed founder decisions

| ID | Decision | Evidence |
|---|---|---|
| D001 | Bring WordPress forward before public simulator deployment. | Handover sections 2-3 |
| D002 | Use the site for research, education, showcasing Multipath, feedback, and market validation. | Handover sections 2-3 |
| D003 | Defer public simulator deployment pending confidence in demand and product suitability. | Handover sections 2 and 9 |
| D004 | Postpone MCP integration indefinitely. | Handover sections 2 and 9 |
| D005 | Founder owns analytical methodology and final business decisions. | Handover sections 2 and 6 |
| D006 | Use the local folder-associated workspace as the primary execution environment. | Handover section 7 |
| D007 | Approve the proposed Step 0 document layout, with additional folders created as needed. | Founder chat, December 8, 2026: "yes I am good with the document layout" |
| D008 | Use Multipath Retirement as the working brand; a future change remains possible. | Founder notes in chat, December 8, 2026 |
| D009 | Emphasize that website content is not financial advice and presents outputs of a sophisticated calculator. | Founder notes in chat, December 8, 2026 |
| D010 | Founder intends the owner to assume no responsibility for simulation results. Final disclaimer wording and legal effect remain unresolved. | Founder notes in chat, December 8, 2026 |
| D011 | The founder defines actual input scenarios and runs simulations through the current web UI-only workflow; agents may suggest research questions and comparisons. | Founder clarification in chat, December 8, 2026 |

## Founder-confirmed product facts

- F001: Simulation-output screenshots can be supplied by the founder for WordPress content.
- F002: The simulator can generate LLM interpretation packages containing the household definition, its defined scenarios, and corresponding simulation results.

Evidence: Founder clarification in chat, December 8, 2026. No founder-generated screenshot or package has been inspected; export structure was subsequently reviewed in source December 9 (F005). Proposed artifact intake checks remain recommendations.

## Baseline Git authorization

D012 - December 8, 2026: The founder explicitly authorized including PROJECT_HANDOVER.md and all seven foundation documents in a commit pushed to marklau99/multipath-workspace on main. This authorizes this baseline commit and push; unresolved proposals remain proposals. It supersedes the earlier commit/push restriction for this operation only.

## Step 0 closeout authorization and facts

- D013 - December 9, 2026: Founder requested completion of Step 0. This authorizes the remaining local foundation work, README update, status reconciliation, and the isolated read-only fresh-agent acceptance check specified by the handover. It does not approve unrelated website choices or authorize a new commit/push.
- D014 - December 9, 2026: Founder expressly authorized read-only inspection of D:\stuff\cursor\RetirementSimulator for architecture, capabilities, and assumptions, without execution, databases, modifications, or exposing secrets.
- F003 - December 9, 2026: Founder confirmed the GitHub repository is private; no independent API visibility check succeeded.
- F004 - December 8, 2026: Authorized baseline ecd24e5 was committed and pushed to origin/main; remote main matched afterward.
- F005 - December 9, 2026: Local source inventory completed at bdfe881 on llm_assist. Source targets .NET 10 and includes a CLI/API; these facts do not change founder-run web UI operation. See PRODUCT_OVERVIEW.md for inspected evidence, limitations, and differences from historical descriptions.

- D015 - December 9, 2026: Founder approved the working baseline: logical roles/manual handoffs; founder-defined inputs and simulation execution; agents use actual supplied results, check evidence, and draft; independent QA for substantive public analysis; founder approval before publication. Site design, hosting, final disclaimer wording, and first topic remain open.
- F006 - December 9, 2026: Isolated fresh-agent acceptance review passed. One export-inspection wording ambiguity was identified and corrected; see STEP_0_REVIEW.md.

- D016 - December 9, 2026: Founder agreed to add 01-Product/SIMULATION_AND_EXPORT_REFERENCE.md covering adjustable inputs, scope/constraints, AI scenario-change limits, results, export structure, units, and interpretation rules, supported by read-only source inspection. Update overview/navigation and project records accordingly. This does not authorize source changes, execution, or commit/push.
- F007 - December 9, 2026: Supporting source/schema review at bdfe881 confirmed parameter/export contracts and found description/implementation discrepancies (Epsilon, PathOffset, schema/runtime ranges, editor-offset behavior, legacy yield fields). Documented without changing simulator code. No real result artifact was inspected.

- D017 - December 9, 2026: Founder labels the AI scenario-change JSON workflow experimental, is not convinced it is necessarily the best way to use the software, and defers that debate. Record capability without endorsing it as the preferred/default workflow. This classification is specific to scenario changes, not result-interpretation exports.

- D018 - December 9, 2026: Founder authorized committing and pushing the current multipath-workspace closeout documents, including the detailed simulation/export reference and experimental AI scenario-change classification, to origin/main (marklau99/multipath-workspace). This authorization applies to this operation, not simulator code or future pushes.

## Current action constraints

D012 was fulfilled by the December 8 baseline commit/push. It is not standing permission for later pushes. D013-D014 authorize the present local closeout and source inventory. README may now be updated; PROJECT_HANDOVER.md stays historical and unchanged. Further source work needs the applicable scope. No simulator modifications/execution, sibling tax-repository audit, production access, purchases, publication, deployment, or external messages are authorized.

D015 completes founder sign-off on the working operating/editorial baseline. Other explicitly proposed choices remain open. Step 0 is complete; D018 authorizes this closeout commit/push. Git history and the accompanying chat report establish its completion.

## Pending proposals and decisions

| Item | State / next decision |
|---|---|
| Foundation contents and operating rules | Working process approved D015; explicitly marked detailed proposals remain open |
| Expanded README | Updated under D013; local closeout change |
| Simulator source review | Authorized D014 and completed as a scoped source inventory; runtime/numerical validation remains separate |
| Audience, positioning, branding | Working brand and calculator/no-advice positioning confirmed in D008-D010; audience, visual identity, and detailed positioning remain open |
| First research study and scenarios | Undecided; sequence risk suggested |
| WordPress navigation and features | Proposed, not approved |
| Domain, hosting, theme, plugins | Undecided; no purchases authorized |
| Feedback, privacy, disclosures, validation targets | No-advice requirement and responsibility-disclaimer intent confirmed; wording, placement, legal effect, and remaining choices unresolved |
| Role allocation and independent QA | Logical roles, manual handoffs, and independent substantive-analysis QA approved D015; concrete assignments remain open |
| Fresh-agent acceptance test | Passed December 9; minor wording finding resolved |
| Repository privacy and baseline commit/push | Founder confirms private; D012 baseline pushed at ecd24e5. New commit/push authorization required |

## Recordkeeping proposal

Add consequential decisions with date, founder approval evidence, rationale where available, and any superseded decision. Do not infer approval from a draft's presence or from agreement to document layout.
