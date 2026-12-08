# Multipath product overview

Date: December 8, 2026
Status: Provisional. No simulator source inspection or execution has been performed for this workspace.

## Evidence boundary

The historical descriptions below come from PROJECT_HANDOVER.md, section 5, which summarizes earlier discussions. They are not verified implementation specifications. The current operating and export capabilities in the next section were confirmed by the founder in chat on December 8, 2026; they have not been independently inspected. No simulation outputs or sample export packages have been received in this workspace.

## Founder-confirmed operation and output handoff

- The software is currently driven through its web UI only. The founder defines the actual input scenarios and runs the simulations.
- The founder can provide screenshots of simulation output for agents to include in WordPress content.
- The software can generate output packages intended for LLM interpretation. These include the household definition, scenarios defined for that household, and corresponding simulation results.
- Agents can use supplied packages to understand the household and comparisons, interpret actual results, and prepare explanatory WordPress content. Screenshots can provide supporting visuals.

Package format, schema, units, metadata, completeness, and any embedded interpretation remain uninspected. Do not assume API, CLI, MCP, automated execution, or direct simulator access from the existence of this export facility.

## Proposed artifact intake

When the founder provides a sample, inspect its actual contents and identify which screenshots, scenarios, and results belong together. Record available provenance and missing context, preserve original values, and check that publication material contains no identifying household information. Export inspection can support article preparation; it does not independently verify simulator implementation.

## Historically described architecture

| Component | Historical description | Verification |
|---|---|---|
| Frontend | React single-page application | Pending |
| Backend | ASP.NET Core API, .NET 8 | Pending |
| Database | PostgreSQL 16 | Pending |
| Infrastructure | Docker Compose and Nginx | Pending |
| Authentication | Auth0; Google and email/password login; email verification | Pending |
| Access controls | API disclaimer checks and tier-based usage limits | Pending |
| Source location | D:\stuff\cursor\RetirementSimulator | Founder-reported; access not checked or authorized |

## Historically described capabilities

- Households, scenarios, multiple investment accounts, and account-type distributions.
- Monte Carlo simulation and deterministic Plan Preview.
- Two-regime returns with aggressive, balanced, and conservative settings; optional account-specific noise.
- Retirement sustainability, sequence risk, inflation, longevity, depletion, and outcome distributions.
- Canadian taxation and drawdown modelling for RRSP/RRIF, TFSA, and corporate investment accounts; deemed-disposition estimates.
- Comparisons of spending, account withdrawals, pensions, and government benefit commencement, subject to implementation verification.

Historical return parameters are recorded in the handover. They are not validated forecasts or confirmed current defaults and should not be promoted into research assumptions without review.

## Proposed read-only verification

Obtain separate founder authorization before accessing the simulator source. Inventory architecture, data flows, implemented features, and model limitations with source-file references. Establish:

- Return distributions, regime transitions, correlations, fees, account noise, and inflation process.
- Longevity treatment, horizon, time-step conventions, and depletion/failure definitions.
- Tax years and jurisdictions, account rules, withdrawal ordering, and benefit timing.
- Random seed controls, reproducibility, simulation counts, and available exports.
- Existing validation evidence and differences between preview and stochastic execution.

Do not access production databases or modify simulator code for Step 0. Record unavailable evidence as unknown. Transfer verified findings into this document only after an authorized review.
