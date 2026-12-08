# Multipath Retirement — Project Handover

**Date:** December 8, 2026  
**Status:** Initial handover; founder review required  
**Current phase:** Step 0 — Project Foundation and Agent Enablement

## 1. Instructions for the receiving agent

This document transfers the context of the founder's earlier ChatGPT discussions into the new local workspace. Read it before proposing or executing project work. Treat confirmed founder decisions as authoritative; recommendations are proposals until approved. Technical descriptions reflect prior discussions, not a fresh source-code audit. Do not assume permissions beyond those explicitly granted. Do not publish, deploy, purchase services, modify the simulator, commit or push changes without appropriate authorization.

## 2. Project history and vision

Multipath Retirement began as an Excel spreadsheet developed by the founder approximately one year ago. It evolved into a web-based Monte Carlo retirement financial planning application. The founder has used it to explore longevity risk, inflation risk, sequence-of-returns risk, retirement capital requirements, withdrawal strategies and published personal-finance case studies.

The long-term ambition is to make rigorous retirement financial risk analysis accessible to individuals and potentially other users. Multipath should distinguish itself through probabilistic analysis, transparent assumptions and meaningful comparisons of financial strategies rather than a single deterministic projection. The founder owns the analytical methodology and final business decisions.

### Original commercialization strategy (historical, not current execution plan)

The original plan was to deploy the application publicly as a freemium service, supported by a WordPress content marketing website. The free tier would limit households, scenarios and simulations; the paid Power tier currently has no such limits. Pricing, future quotas and commercial viability have not been established. Do not treat public deployment or paid-tier implementation as immediate priorities.

### Revised strategy (confirmed)

The founder has decided to bring forward the WordPress stage, before public deployment of the simulator. The website will publish retirement research and demonstrate how Multipath was used to arrive at conclusions. It should solicit feedback and establish whether the software addresses problems potential customers actually want solved. Only once the founder is sufficiently convinced of customer demand and product suitability will public deployment be pursued.

The site is therefore initially a research, education, product-showcase and market-validation platform, not a storefront for an already available SaaS product. The simulator can remain privately operated, with selected outputs used in articles. The founder has indefinitely postponed MCP integration; do not include it in current implementation plans.

## 3. WordPress website purpose

Confirmed objectives:

- Discuss meaningful retirement financial planning questions using quantitative evidence.
- Demonstrate Multipath's capabilities by explaining the methodology and results behind each article.
- Garner exposure and solicit feedback from potential users.
- Inform the eventual decision on whether and how to deploy the software publicly.

Proposed positioning: an independent, Canadian-focused retirement financial risk research and education website. Lead with questions readers care about rather than lists of software features. Potential audiences include financially engaged pre-retirees and retirees, self-directed investors and possibly financial professionals. The primary audience and branding have not yet been formally selected.

Proposed initial information architecture: Home, Research/Articles, About Multipath, Methodology, Feedback and Contact. An early-access interest list could help assess demand. These are recommendations, not approved specifications. WordPress hosting, domain, theme, plugins, analytics and feedback mechanisms remain undecided.

Proposed success measures: qualified reader engagement, substantive feedback, requests for personal scenario analysis, recurring interest in particular capabilities, early-access interest and evidence of willingness to pay. Traffic alone does not demonstrate product-market fit. Establish numerical targets and privacy-conscious measurement later with founder approval.

## 4. Research and editorial agenda

| Topic | Illustrative research question |
|---|---|
| 4% withdrawal rule | Under what market, inflation and longevity assumptions does an inflation-adjusted initial 4% withdrawal remain sustainable? |
| Retirement capital requirements | Is the frequently cited $1.7 million target meaningful across different households and pension arrangements? |
| Sequence-of-returns risk | How do different return sequences affect identical starting portfolios and spending plans? |
| Conventional planning | When do deterministic projections materially understate downside risk compared with stochastic analysis? |
| Lifetime taxation | What proportion of gross income is paid in taxes over retirement, and how does it depend on drawdown strategy? |
| Non-residency | How do Canadian withholding taxes, potentially up to 25% on relevant RRSP/RRIF payments, interact with treaty provisions, destination-country taxation and alternative withdrawal strategies? |
| Inflation | How sensitive is retirement sustainability to sustained higher inflation? |
| Longevity | How do longer planning horizons affect the probability of portfolio depletion? |
| Published case studies | Independently examine questions from the Globe and Mail and National Post, such as whether a household can retire in five years. |
| Withdrawal optimization | Compare account drawdown sequences, pension commencement and government benefit timing where supported by the model. |

The founder is interested in testing whether financial planners' advice is overly optimistic when sequence risk is ignored. Treat this as a research hypothesis, not an established industry-wide conclusion. Different planners use different methodologies. Similarly, withholding tax is not necessarily final worldwide tax; verify treaties, residency rules, payment types and destination-country taxes for each analysis.

Editorial recommendations: use reproducible assumptions, actual simulation results, meaningful sensitivity tests and clear charts. Distinguish model outputs from predictions, and explain uncertainty, limitations and alternative interpretations. Cite original research and current authoritative tax sources. Do not reproduce copyrighted newspaper articles; independently analyze appropriately attributed facts. Avoid individualized financial advice and unsupported claims. Develop suitable disclosures with founder review before public release.

## 5. Existing product — provisional technical overview

The following reflects earlier project discussions and requires verification against the current code and documentation before being represented as a definitive specification.

| Component | Previously described implementation |
|---|---|
| Frontend | React single-page application |
| Backend | ASP.NET Core API, .NET 8 |
| Database | PostgreSQL 16 |
| Deployment infrastructure | Docker Compose, Nginx |
| Authentication | Auth0, Google and email/password login; email verification for email/password registration |
| Access control | API-level disclaimer acceptance checks and tier-based usage limits |
| Environments | Development and production databases previously named retirement_simulator and retirement_simulator_prod |
| Source repository location | D:\\stuff\\cursor\\RetirementSimulator (reported by founder in prior discussion) |

Previously described analytical capabilities:

- Household and scenario management, multiple investment accounts and account-type distributions.
- Monte Carlo simulation and deterministic Plan Preview.
- Two-regime investment return model with aggressive, balanced and conservative settings; optional account-specific return noise.
- Analysis of sequence risk, longevity, inflation, portfolio depletion and distributions of financial outcomes.
- Canadian retirement taxation and account drawdown modelling, including RRSP/RRIF, TFSA and corporate investment accounts as previously discussed; RRSP deemed-disposition estimates.
- Comparison of retirement spending, withdrawal strategies, pension and government benefit commencement assumptions, subject to verification of current implementation.

Previously discussed illustrative annual return regime parameters (mean/standard deviation): aggressive 10%/14% and -8%/18%; balanced 7%/10% and -5%/12%; conservative 4%/5% and -2%/6%. Account-specific noise settings discussed included 0% and 3% standard deviation. These are historical model settings, not validated forecasts or necessarily current defaults. Regime transition probabilities, correlations, return distributions, inflation process, tax details, random seed controls, failure definitions and other implementation details must be confirmed through read-only code inspection or founder documentation. Do not fabricate missing specifications.

Recommended next action for product documentation: ask Codex, in the existing simulator project with read-only authorization, to inventory architecture, features, data flows, model assumptions and limitations, with source-file references. Transfer the approved summary to this workspace. No changes to application code are required for Step 0.

## 6. Agentic approach

The founder wants to learn how to use AI agents while building the WordPress site. Avoid turning agent infrastructure into a separate major software project. Begin with specialized roles, persistent instructions and manual handoffs; automate only after workflows prove useful. Roles are logical responsibilities, not a requirement for separate models, applications or concurrent agents.

| Proposed role | Mandate | Deliverables |
|---|---|---|
| Founder | Own vision, financial methodology and decisions | Approved strategy, simulation methodology, publication authorization |
| Project manager agent | Coordinate priorities, dependencies and handoffs | Task register, status, decision log, implementation plans |
| Website agent | Design and implement the WordPress site | Information architecture, staging site, configuration and testing |
| Research agent | Formulate questions and design analytical experiments | Research briefs, literature reviews, scenario specifications |
| Editorial agent | Communicate validated results | Article drafts, charts, explanatory text and references |
| Quality assurance agent | Independently challenge accuracy and quality | Numerical checks, source verification, methodological and website review |
| Marketing agent | Develop audience and feedback mechanisms | SEO proposals, distribution plans, feedback summaries and validation metrics |

Initially, the founder should approve scenario designs and run Multipath simulations manually, providing actual outputs to agents. Agents must not invent results. A proposed article workflow is: research question → research brief → founder-approved scenario design → simulation outputs → interpretation and draft → independent QA → SEO and formatting → WordPress draft → founder approval → publication and feedback review.

ChatGPT can support planning, research and writing; Codex can support local workspace and technical implementation. Work may be useful when it has appropriate filesystem and tool access. No agent framework has been selected. No automated handoff, direct WordPress access or autonomous publishing capability has been verified.

## 7. Workspace and GitHub

Confirmed by the founder: the directory `D:\stuff\agent_zone\multipath-workspace` has been created and checked into GitHub. The founder created a new local-folder ChatGPT project by opening that directory directly and successfully read its contents there. The older discussion project could not access the directory in earlier tests. The exact permission model has not been independently verified.

Use the new folder-associated project as the primary execution environment. The old project is historical context; the local repository should become the durable source of project knowledge. GitHub repository URL, visibility, current branch, remote configuration, working tree status and write access have not been independently verified. A private repository is recommended.

Proposed structure (not yet verified or created):

```text
multipath-workspace/
  README.md
  AGENTS.md
  PROJECT_HANDOVER.md
  .gitignore
  00-Project/
    PROJECT_VISION.md
    WEBSITE_STRATEGY.md
  01-Product/
    PRODUCT_OVERVIEW.md
  02-Website/
  03-Research/
    RESEARCH_AGENDA.md
  04-Content/
    EDITORIAL_STANDARDS.md
  05-Marketing/
  06-Agents/
    AGENT_ROLES.md
  07-Assets/
  08-Project-Management/
    DECISION_LOG.md
    PROJECT_STATUS.md
```

Markdown is recommended for human and agent readability and Git diffs. Use root AGENTS.md for operating instructions; Codex supports this convention, while other agents may need explicit directions to read it. README should explain document navigation. The structure is a starting proposal and can be simplified with approval. Git does not track empty directories; create them as needed or use appropriate placeholder files.

### Governance and security proposals

- Founder-approved decisions supersede historical discussions and drafts. Approved strategy documents define scope; technical documents establish verified implementation facts. Escalate contradictions rather than silently choosing an interpretation.
- Read relevant project documents before beginning work. Keep deliverables in the appropriate folders and record consequential decisions, assumptions, unresolved questions and changes.
- Distinguish confirmed facts, hypotheses, recommendations and unverified claims. Do not alter approved foundational documents without authorization.
- Restrict filesystem permissions to the workspace. Simulator source access is separate and read-only when authorized. No production database access is required.
- Keep credentials, tokens, private household records and identifying financial data out of the repository. Use anonymized or synthetic research profiles and appropriate secret management. A private repository is not a substitute for secret protection.
- Require authorization for external publication, purchases, deployment, destructive actions and Git pushes. Use branches and pull requests when parallel work makes them useful; initially keep the workflow simple.
- Do not overwrite existing work; inspect Git status and report conflicts. Record test results and limitations. A separate QA review is recommended for substantive public financial analysis.

## 8. Step 0 — Current status and remaining work

| Task | Status |
|---|---|
| Create dedicated local workspace | Founder reports complete |
| Check workspace into GitHub | Founder reports complete |
| Establish folder-associated project and read access | Founder reports complete in new project |
| Verify read/write access, Git status, branch, remote and privacy | Outstanding |
| Transfer this handover | Document prepared; founder to save it in workspace |
| Inspect existing contents and establish structure | Outstanding |
| Prepare foundational documents | Outstanding |
| Verify simulator architecture and capabilities | Outstanding |
| Establish agent instructions, roles and editorial standards | Outstanding |
| Founder review and approved baseline commit | Outstanding |
| Agent acceptance test | Outstanding |

Proposed execution order: inspect workspace without modifying files; confirm access and repository status; agree on initial document layout; draft vision, website strategy, product overview, research agenda and operating rules; review with founder; commit approved baseline and push only with authorization; test a fresh agent's understanding and adherence to scope. Keep the foundation lightweight and evolve it as needed.

Acceptance criterion: a newly introduced agent with no historical conversation context can read the workspace, explain the project vision and revised strategy, correctly identify confirmed decisions and open questions, respect scope and permissions, and propose useful WordPress next steps without requiring the founder to repeat the project history.

## 9. Scope exclusions and outstanding decisions

Confirmed exclusions: public simulator deployment is deferred pending validation; MCP integration is indefinitely postponed. Do not revive the original launch sequence or assume the WordPress site needs live simulator integration.

Outstanding decisions include target audience, positioning and brand, domain and hosting, WordPress architecture, site features, privacy and financial disclosures, first publication topics, measurement and feedback mechanisms, agent platform and division of work, development versus production permissions, repository workflow and commercial validation thresholds. No purchases or implementation choices have been approved merely by appearing in this document.

## 10. Suggested first instruction in the new project

> Read PROJECT_HANDOVER.md in the local Multipath workspace. First inspect the directory and report its contents, Git status, current branch and remote configuration (redact credentials). Verify read/write access with a temporary file only if authorized; remove only that temporary file afterwards. Do not modify existing files, commit or push. Summarize your understanding of the confirmed project vision, current scope, deferred work and outstanding decisions. Propose the Step 0 document structure and sequence for my approval before creating the foundational documents.

## 11. Handover limitations

This briefing consolidates the founder's earlier discussions and assistant recommendations. It has not been validated against the current simulator source code, GitHub repository, local workspace contents or WordPress environment. It is an initial transfer document, not a completed technical specification or approved business plan. The receiving agent should verify the relevant facts and seek founder approval of consequential decisions. This document contains no simulation results presented as fresh evidence and no credentials or personal household financial records.
