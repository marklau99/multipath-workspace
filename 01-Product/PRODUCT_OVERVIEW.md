# Multipath Retirement product overview

Reviewed: December 9, 2026
Status: Read-only source inventory completed; deployed behavior and numerical accuracy have not been independently validated.

For adjustable inputs, strategy constraints, export fields, units, and interpretation rules, use the [simulation and export reference](SIMULATION_AND_EXPORT_REFERENCE.md). Read this overview for orientation; consult that reference when proposing comparisons or interpreting a supplied package.

## Evidence and operating workflow

Reviewed source: D:\stuff\cursor\RetirementSimulator, local branch llm_assist at bdfe881189cdcdcae38da86c883d901ea72ff546, locally 16 commits ahead of its tracking reference. Source working tree was clean before and after inspection. No fetch, build, test execution, database access, simulation, or source modification was performed. This revision is not assumed to be deployed. The sibling IncomeTaxCalculator repository was not inspected.

The founder defines actual input scenarios and runs simulations through the web UI. Agents suggest questions and comparisons, then interpret supplied screenshots and LLM packages for WordPress drafts. CLI/API capabilities in source do not authorize agents to run the software. No actual founder-generated result package or screenshots have been examined here.

## Architecture and flow

Source paths below are relative to the reviewed simulator checkout.

| Component | Finding | Evidence |
|---|---|---|
| Web | React 18 / TypeScript / Vite SPA, Auth0 client, Recharts | RetirementSimulator.Web/package.json:12-26; docs/OVERVIEW.md section 2 |
| API | ASP.NET Core targeting net10.0, JWT authentication, disclaimer filter | src/RetirementSimulator.Api/RetirementSimulator.Api.csproj:27; Program.cs:97,150 |
| Data | EF Core 10, Npgsql PostgreSQL provider, SQLite export dependency | src/RetirementSimulator.Data/RetirementSimulator.Data.csproj:8-24 |
| Core | net10.0 engine; sibling tax-engine dependency | src/RetirementSimulator.Core/RetirementSimulator.Core.csproj:4-8 |
| CLI | Database operations and run export exist; not executed | src/RetirementSimulator.Cli/Program.cs:17-18,202-226 |

Current source targets .NET 10, superseding the historical .NET 8 description for this revision. PostgreSQL server version 16, Docker Compose/Nginx deployment, production settings, live Auth0 providers, and actual tier quotas remain unverified.

Source docs describe web UI -> authenticated API -> household/scenario storage -> background worker -> Core simulation using path sets and tax engine -> stored outputs -> analysis/comparison/report/export. This is an architectural inventory, not an end-to-end runtime test.

## Main capabilities

Current source documentation describes households and scenarios; RRSP, TFSA, non-registered and CCPC accounts; employment/benefit income; spending bands; retirement timing; contribution-room tracking; and scheduled withdrawals with surplus/deficit strategies. Detailed corporate modelling is optional and restricted to specified provinces and simplifying assumptions.

The application provides deterministic Plan Preview, Monte Carlo analysis, scenario comparison, path detail, distribution charts, estimated beneficiary wealth, withdrawal schedule search, print-oriented reports, JSON portability, and user-confirmed AI clipboard workflows. Not every documented feature was traced through its implementation or runtime-tested; availability and entitlements in the founder's running application remain unverified.

Ordinary scenario editors select installed return profiles and path sets. Exported catalogue definitions and metadata are not a promise of arbitrary UI editing. The detailed reference distinguishes household vs scenario scope and the narrower AI scenario-change whitelist. The founder classifies JSON-based AI scenario changes as experimental: whether this is a preferred way to use the software is unresolved and deferred. This classification does not apply to the separate result-interpretation export packages.

## Outputs and interpretation

Source confirms an LLM ZIP with household/scenario inputs, one result JSON per selected scenario, v10 input/results schemas, a guide, README, and manifest linking scenario and run IDs. Completed full simulations must match current input revisions. The package carries compact stochastic summaries plus deterministic yearly detail; it is not every stochastic path's ledger.

Plan Preview is an expected-return deterministic illustration, not the median path. Success means no unresolved spending shortfall within the measured horizon, not guaranteed real-world security. Outputs distinguish gross balances, personal income tax, payroll, internal corporate values, and simplified after-tax beneficiary estimates. Actual artifacts must be checked for version, units, horizon, associations, and privacy before interpretation or publication.

## Material model limitations

These are statements in docs/OVERVIEW.md:489-536, not independently verified tax-law conclusions:

- Non-registered yield can be taxed again on withdrawal because adjusted cost basis is not tracked there.
- Detailed CCPC modelling has province and other restrictions; corporate value at death is excluded from net beneficiary wealth. Salary is not an optimizer lever, and lifetime corporate-tax totals remain future work.
- Documentation flags an effective-dated Ontario dividend-credit limitation and OAS recovery timing based on withholding without liability reconciliation.
- Birth-year age gates approximate benefit timing. Working-years modelling excludes self-employment, QPP/Quebec payroll, pension adjustments, spousal RRSPs, and some registered products.
- docs/OVERVIEW.md:465-487 records coverage gaps. Tests were not executed; no passing-test or numerical-certification claim is made.

The [detailed reference](SIMULATION_AND_EXPORT_REFERENCE.md) records source/documentation discrepancies, including Epsilon, path offsets, schema ranges, and form controls. Raise conflicts with the founder rather than treating exported descriptions as universally authoritative.

Before publishing a study, inspect its actual inputs/results and relevant limitations, and separately scope any required runtime, calibration, numerical, tax-rule, or deployed-version validation. No simulator changes are part of this documentation work.
