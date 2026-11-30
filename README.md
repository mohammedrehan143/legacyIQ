# LegacyIQ

> **AI-assisted legacy code modernization with executable verification and human approval.**

LegacyIQ is an enterprise-oriented modernization workbench designed to help engineering teams understand, translate, test, and review legacy software modules. It combines repository intelligence, Google Gemini-assisted analysis, isolated execution, behavioural comparison, source traceability, and human-in-the-loop approval.

**Core principle:** generated code is a proposal—not proof of equivalence. LegacyIQ distinguishes AI-generated suggestions from results that have actually been compiled, executed, and checked.

> **Project status:** Initial project specification / implementation scaffold. Features described as planned are not represented as already implemented. Update this status as working capabilities are delivered and tested.

---

## Contents

- [1. Problem](#1-problem)
- [2. Product vision](#2-product-vision)
- [3. Intended users](#3-intended-users)
- [4. Product capabilities](#4-product-capabilities)
- [5. Supported modernization workflow](#5-supported-modernization-workflow)
- [6. Architecture](#6-architecture)
- [7. Technology stack](#7-technology-stack)
- [8. Repository structure](#8-repository-structure)
- [9. Verification and evidence model](#9-verification-and-evidence-model)
- [10. Security and enterprise controls](#10-security-and-enterprise-controls)
- [11. Local development](#11-local-development)
- [12. Configuration](#12-configuration)
- [13. API design](#13-api-design)
- [14. Data model](#14-data-model)
- [15. Testing and evaluation](#15-testing-and-evaluation)
- [16. Delivery roadmap](#16-delivery-roadmap)
- [17. Operational considerations](#17-operational-considerations)
- [18. Limitations and non-goals](#18-limitations-and-non-goals)
- [19. Contributing](#19-contributing)
- [20. Licence](#20-licence)

---

## 1. Problem

Organizations depend on long-lived applications written in languages and platforms such as COBOL, PL/I, RPG, older Java, and database stored procedures. These systems often contain critical business rules that are poorly documented and difficult to change safely.

Modernization is not simply a syntax-conversion exercise. A generated replacement can compile and still behave differently in important ways, including:

- Decimal precision, rounding, and numeric overflow.
- Date parsing, date arithmetic, and timezone assumptions.
- Fixed-width records, padding, truncation, and encoding.
- Null handling, defaults, and data conversion.
- Error handling, return codes, and exceptional control flow.
- File layouts, record ordering, and database transaction behaviour.

A migration process that cannot explain and test these behaviours leaves reviewers with substantial uncertainty.

## 2. Product vision

LegacyIQ aims to turn a legacy module into a **reviewable modernization change supported by repeatable execution evidence**.

The platform is designed around five principles:

1. **Understand before changing:** inspect the selected module, its inputs, dependencies, and business rules.
2. **Generate with traceability:** retain links between generated suggestions and their originating source locations.
3. **Execute both sides:** run the original and candidate implementations in controlled environments where feasible.
4. **Report what was checked:** make test results, mismatches, limitations, and uncertainty visible.
5. **Keep people in control:** require an authorized human to approve changes before they are exported or proposed for merge.

### Product outcomes

- Reduce time spent understanding undocumented modules.
- Make candidate translations easier to inspect.
- Find behavioural differences earlier.
- Improve characterization-test coverage.
- Give reviewers a reproducible evidence package.
- Avoid unsupported claims of guaranteed equivalence.

## 3. Intended users

| User | Primary need | LegacyIQ support |
|---|---|---|
| Modernization engineer | Translate a bounded legacy module | Analysis, candidate generation, execution |
| Application developer | Understand unfamiliar code | Explanations, business-rule extraction, traceability |
| QA engineer | Capture and compare existing behaviour | Test generation, repeatable runs, mismatch reports |
| Business analyst | Understand rules embedded in code | Source-linked rule documentation |
| Solution architect | Understand module boundaries and dependencies | Repository inventory and dependency insights |
| Application owner / reviewer | Control risk before accepting changes | Evidence review, approval history, export controls |

## 4. Product capabilities

The product is organized into the following capability areas. Their implementation status must be tracked in the project issue board and release notes.

### 4.1 Repository and source intake

- Connect a GitHub repository using least-privilege authorization.
- Support individual source-file uploads.
- Select a branch, commit, directory, and target module.
- Record repository URL, commit SHA, file path, and content digest for provenance.
- Detect supported file types and flag unsupported inputs.
- Exclude secrets, generated binaries, dependency directories, and oversized files from analysis by policy.

### 4.2 Repository intelligence

- Inventory files and languages.
- Identify candidate legacy modules.
- Extract include/copybook references where supported.
- Build module-level dependency relationships.
- Identify entry points and external I/O boundaries.
- Keep analysis bounded to a user-selected scope.

### 4.3 Gemini-assisted understanding

- Summarize module purpose and control flow.
- Extract candidate business rules.
- Identify inputs, outputs, side effects, and error paths.
- Produce structured analysis with source-line references.
- Generate modernization proposals.
- Record model identifier, prompt/template version, request metadata, and token/cost measurements where available.

Gemini output is untrusted generated content. It must be validated against schemas and must never be treated as executable authority.

### 4.4 Modernization

- Generate a candidate implementation for a selected target language.
- Display source and candidate code side by side.
- Show a reviewable diff.
- Preserve source references for generated sections where possible.
- Record each generation attempt and its inputs.
- Allow a reviewer to edit, accept, or reject proposed changes.

Initial scope should prioritize one reproducible path, such as a small COBOL batch module translated to Java or Python. Additional language pairs should be added only with fixtures and evaluation evidence.

### 4.5 Verification

- Compile or validate candidate code.
- Execute original and candidate programs with the same test inputs where compatible.
- Normalize only explicitly configured output differences.
- Compare output records and exit status.
- Report mismatches and test failures.
- Preserve logs, tool versions, input fixture digests, and execution metadata.
- Mark checks that could not be performed as **not run**, not as passed.

### 4.6 Repair assistance

- Summarize a failed check.
- Provide bounded, model-assisted repair suggestions.
- Require a new execution and verification run after each repair.
- Track all attempts, including failed retries.
- Enforce maximum attempts, timeouts, and token budgets.
- Never automatically approve or merge a repaired result.

### 4.7 Review and evidence

- Show generated changes and source references.
- Show test cases, outputs, mismatches, and execution logs.
- Display risk flags and unresolved questions.
- Support accept, edit, and reject decisions.
- Produce a machine-readable and human-readable evidence report.
- Optionally export approved changes to a new Git branch or draft pull request.

---

## 5. Supported modernization workflow

\`\`\`mermaid
flowchart TD
    A[Connect GitHub repository or upload files] --> B[Select module and immutable source revision]
    B --> C[Inventory, parse and inspect dependencies]
    C --> D[Gemini-assisted analysis and rule extraction]
    D --> E[Generate candidate implementation]
    E --> F[Compile and validate candidate]
    F --> G[Execute original and candidate in isolated runners]
    G --> H[Compare outputs and test results]
    H --> I{Checks acceptable?}
    I -->|No| J[Show mismatch and optional repair suggestion]
    J --> E
    I -->|Yes| K[Create evidence package]
    K --> L[Human review and decision]
    L -->|Edit / reject| M[Revise or close proposal]
    L -->|Approve| N[Export patch or create draft pull request]
\`\`\`

The workflow is module-scoped. A repository can be the intake mechanism, but the initial modernization and evaluation should operate on a selected module with clearly defined inputs and outputs.

---

## 6. Architecture

### 6.1 Logical architecture

\`\`\`mermaid
flowchart TB
    U[Engineer / Reviewer] --> UI[Next.js Web Application]
    UI --> API[FastAPI Application]
    API --> AUTH[Authentication and Authorization]
    API --> ORCH[Workflow Orchestrator]

    ORCH --> REPO[Repository Intake Service]
    ORCH --> ANALYSIS[Static Analysis and Rule Extraction]
    ORCH --> AI[Gemini Integration]
    ORCH --> MOD[Modernization Service]
    ORCH --> VERIFY[Verification Coordinator]

    REPO --> GH[GitHub API]
    AI --> GEMINI[Gemini API / Vertex AI]
    VERIFY --> QUEUE[Job Queue]
    QUEUE --> RUNNER[Isolated Execution Workers]
    RUNNER --> COMP[Compilers and Language Runtimes]

    API --> DB[(PostgreSQL)]
    ORCH --> ART[Evidence and Artifact Storage]
    VERIFY --> ART
    API --> AUDIT[Audit Events]
\`\`\`

### 6.2 Service boundaries

| Component | Responsibility | Trust boundary |
|---|---|---|
| Web application | User experience and review UI | Browser is untrusted |
| API | Authentication, authorization, validation | Enforces tenant and project access |
| Workflow orchestrator | Coordinates long-running jobs | No direct arbitrary code execution |
| Repository intake | Fetches approved repository content | Treat repository content as untrusted |
| Gemini adapter | Structured model requests and response validation | Model output is untrusted |
| Static analysis | Language-aware inspection | Parser failures are expected |
| Execution workers | Compile and run source/candidate programs | Strongly isolated, least privilege |
| Verification coordinator | Runs comparison policies | Reports only checks actually performed |
| PostgreSQL | Durable application metadata | Tenant-scoped access |
| Artifact storage | Logs, fixtures, evidence bundles | Private by default |
| Audit service | Records sensitive actions | Append-oriented audit trail |

### 6.3 Architectural requirements

- Keep long-running analysis and execution outside synchronous web request handlers.
- Use durable job state and idempotency keys.
- Make retries bounded and observable.
- Persist immutable source revision identifiers.
- Separate model generation from execution and verification.
- Use a worker queue for compilation and test jobs.
- Store large logs and evidence artifacts outside relational rows.
- Apply tenant and project authorization on every object access.
- Make execution-worker network access disabled by default.

---

## 7. Technology stack

The following is the proposed stack. Pin exact versions during implementation and document upgrades.

| Layer | Proposed technology | Purpose |
|---|---|---|
| Frontend | Next.js, React, TypeScript | Product dashboard and review experience |
| Styling | Tailwind CSS | Consistent UI system |
| Backend | Python, FastAPI | API and application services |
| AI | Google Gemini API; Vertex AI as an optional deployment path | Code understanding and candidate generation |
| Agent orchestration | Google ADK, if multi-step agent workflows justify it | Explicitly bounded agent workflows |
| Database | PostgreSQL | Users, projects, jobs, reviews, metadata |
| Database platform | Supabase, if selected | Managed PostgreSQL and supported auth/storage features |
| Repository integration | GitHub REST API / GitHub App | Repository and pull request operations |
| Execution | Docker or hardened isolated workers | Controlled compilation and execution |
| COBOL toolchain | GnuCOBOL | Compile and run supported COBOL fixtures |
| Candidate runtimes | Java and Python | Initial target runtimes |
| Frontend hosting | Vercel | Web application hosting |
| Backend hosting | Container-capable service such as Render or Cloud Run | API and worker hosting |
| Observability | Structured logs, metrics, traces, error reporting | Operational visibility |
| CI | GitHub Actions | Lint, test, build, and security checks |

Do not add a technology merely for presentation value. Every dependency should have a defined responsibility and an operational owner.

---

## 8. Repository structure

A proposed monorepo layout:

\`\`\`text
legacyiq/
├── apps/
│   └── web/                    # Next.js frontend
├── services/
│   ├── api/                    # FastAPI application
│   ├── worker/                 # Asynchronous job worker
│   └── execution-runner/       # Isolated compile/run adapter
├── packages/
│   ├── contracts/              # Shared API schemas and event contracts
│   ├── prompts/                # Versioned Gemini prompt templates
│   └── evaluation/             # Benchmark and comparison utilities
├── fixtures/
│   ├── cobol/                  # Licensed/public or self-authored samples
│   ├── inputs/                 # Synthetic test inputs
│   └── expected/               # Expected outputs and golden fixtures
├── infra/
│   ├── docker/                 # Container definitions
│   ├── migrations/             # Database migrations
│   └── deployment/             # Deployment configuration
├── docs/
│   ├── architecture/
│   ├── security/
│   ├── adr/                    # Architecture decision records
│   ├── evaluation/
│   └── runbooks/
├── scripts/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── CONTRIBUTING.md
├── SECURITY.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── README.md
\`\`\`

This is a target structure, not a claim that all directories and services have already been implemented.

---

## 9. Verification and evidence model

Verification is the product's central differentiator.

### 9.1 Evidence categories

Each check should have one of the following explicit states:

- \`passed\`: the defined check ran and met its acceptance condition.
- \`failed\`: the check ran and did not meet its acceptance condition.
- \`not_run\`: the check was not executed.
- \`inconclusive\`: the check ran but could not establish a reliable result.
- \`blocked\`: the check could not run because a prerequisite failed.

Never convert missing evidence into a pass.

### 9.2 Initial comparison strategy

For a selected module:

1. Pin the source repository commit and module content digest.
2. Define a repeatable input fixture set.
3. Execute the original program in a controlled environment.
4. Execute the candidate program with equivalent inputs.
5. Capture stdout, stderr, exit code, and output files.
6. Apply only documented normalization rules.
7. Compare outputs and report record-level mismatches.
8. Preserve toolchain versions and run metadata.

### 9.3 Important edge cases

Test where relevant:

- Positive, negative, zero, and boundary numeric values.
- Decimal scale and rounding.
- Maximum and minimum field widths.
- Empty, missing, malformed, and oversized records.
- Date boundaries and invalid dates.
- Duplicate and out-of-order records.
- Error paths and non-zero exit codes.
- Encoding and whitespace behaviour.

### 9.4 Evidence report contents

A report should include:

- Project and modernization job identifiers.
- Source repository, branch, commit, and module digest.
- Original and candidate language/runtime versions.
- Model provider, model identifier, and prompt version.
- Input fixture identifiers and digests.
- Compilation and execution results.
- Test-level results and mismatch details.
- Retry and repair history.
- Known limitations and checks not performed.
- Reviewer identity, decision, and timestamp.
- Exported patch or pull request reference, if applicable.

Compilation success alone is not proof of behavioural equivalence.

---

## 10. Security and enterprise controls

LegacyIQ processes source code and executes programs. Security must be part of the architecture, not a later UI feature.

### 10.1 Source and repository access

- Prefer GitHub App installation with the minimum repository permissions required.
- Avoid broad personal access tokens where an app-based flow is suitable.
- Never ask users to paste GitHub passwords or personal access tokens into source files.
- Store credentials in a managed secret store.
- Encrypt sensitive integration credentials at rest.
- Support revocation and token rotation.
- Record the repository revision used for every modernization job.

### 10.2 Execution isolation

Execution workers must be treated as hostile-code environments:

- Run as non-root.
- Use read-only base filesystems where possible.
- Apply CPU, memory, process-count, disk, and wall-clock limits.
- Disable outbound network access by default.
- Do not mount host Docker sockets.
- Do not mount application secrets into the runner.
- Use ephemeral workspaces and clean them after execution.
- Restrict system calls and capabilities.
- Keep runner images minimal and patched.
- Separate worker infrastructure from the API and database network.

A standard Docker container is not automatically a complete security boundary for hostile multi-tenant code. Production deployments should evaluate stronger isolation such as microVMs or dedicated sandbox infrastructure.

### 10.3 AI and prompt-injection safety

- Treat repository comments, README files, source strings, and model responses as untrusted data.
- Do not allow source code to override system policy or tool permissions.
- Do not let the model directly invoke arbitrary shell commands.
- Validate model output against strict schemas.
- Use allowlisted tool operations.
- Require deterministic policy checks before execution.
- Keep API keys and credentials out of model prompts.
- Apply bounded retries and request budgets.

### 10.4 Data handling

- Do not upload confidential customer or employer code to free-tier AI services.
- Make data retention and deletion policies explicit.
- Provide private-by-default artifact access.
- Record data residency and subprocessors for enterprise deployments.
- Use synthetic or public licensed samples for demos and benchmarks.
- Define tenant isolation and backup/restore policies before production use.

### 10.5 Human approval

- No automatic production deployment.
- No silent modification of the source repository.
- Require explicit approval before creating a pull request.
- Prefer draft pull requests for initial releases.
- Preserve review and approval history.

---

## 11. Local development

### Prerequisites

Install the following before development:

- Git
- Node.js LTS and npm
- Python version selected by the backend project
- Docker Engine or Docker Desktop
- PostgreSQL, or a configured Supabase project
- GnuCOBOL for COBOL verification fixtures
- Java runtime for Java candidate execution
- A Google AI Studio Gemini API key for local model integration

### Clone the repository

\`\`\`bash
git clone https://github.com/mohammedrehan143/legacyIQ.git
cd legacyIQ
\`\`\`

### Environment setup

Copy the example environment file and populate values locally:

\`\`\`bash
cp .env.example .env
\`\`\`

Never commit \`.env\` or real credentials.

### Planned development commands

The exact commands should be updated once the corresponding application packages and scripts exist.

\`\`\`bash
# Frontend
cd apps/web
npm install
npm run dev

# Backend (from repository root, after API scaffold exists)
cd services/api
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
\`\`\`

Do not assume these commands are runnable until the corresponding files have been committed and validated.

---

## 12. Configuration

A future \`.env.example\` should document configuration names without containing secrets. Suggested variables:

\`\`\`dotenv
# Application
APP_ENV=development
APP_NAME=LegacyIQ
LOG_LEVEL=INFO
API_BASE_URL=http://localhost:8000
WEB_BASE_URL=http://localhost:3000

# Database
DATABASE_URL=

# Authentication
AUTH_ISSUER=
AUTH_AUDIENCE=
SESSION_SECRET=

# Google Gemini
GOOGLE_API_KEY=
GEMINI_MODEL=

# GitHub App integration
GITHUB_APP_ID=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_PRIVATE_KEY=
GITHUB_WEBHOOK_SECRET=

# Object storage
ARTIFACT_STORAGE_BUCKET=
ARTIFACT_STORAGE_ENDPOINT=
ARTIFACT_STORAGE_ACCESS_KEY=
ARTIFACT_STORAGE_SECRET_KEY=

# Worker limits
EXECUTION_TIMEOUT_SECONDS=30
EXECUTION_MEMORY_LIMIT_MB=512
EXECUTION_CPU_LIMIT=1
MAX_REPAIR_ATTEMPTS=2
MAX_SOURCE_FILE_BYTES=1048576
\`\`\`

Use the secret manager appropriate to the deployment environment. Variable names and authentication flows must be aligned with the chosen providers before implementation. Never place secrets in frontend-exposed variables.

---

## 13. API design

The following is an initial resource-oriented API proposal. It is not a claim that these endpoints are already implemented.

| Method | Endpoint | Purpose |
|---|---|---|
| \`POST\` | \`/api/v1/projects\` | Create a project |
| \`GET\` | \`/api/v1/projects\` | List authorized projects |
| \`POST\` | \`/api/v1/integrations/github/installations\` | Begin GitHub installation flow |
| \`POST\` | \`/api/v1/repositories/import\` | Import an authorized repository revision |
| \`POST\` | \`/api/v1/uploads\` | Create a source upload |
| \`POST\` | \`/api/v1/modules/discover\` | Discover candidate modules |
| \`GET\` | \`/api/v1/modules/{module_id}\` | Retrieve module details |
| \`POST\` | \`/api/v1/analyses\` | Start a module analysis |
| \`POST\` | \`/api/v1/modernizations\` | Generate a candidate implementation |
| \`POST\` | \`/api/v1/verification-runs\` | Start verification |
| \`GET\` | \`/api/v1/jobs/{job_id}\` | Retrieve job status |
| \`GET\` | \`/api/v1/verification-runs/{run_id}\` | Retrieve verification results |
| \`GET\` | \`/api/v1/evidence/{evidence_id}\` | Retrieve evidence metadata |
| \`POST\` | \`/api/v1/reviews/{review_id}/decision\` | Record reviewer decision |
| \`POST\` | \`/api/v1/exports/github-pull-requests\` | Create an approved draft PR |

### API standards

- Version endpoints under \`/api/v1\`.
- Validate request and response schemas.
- Enforce object-level authorization.
- Use pagination for collection endpoints.
- Use idempotency keys for job-creation operations.
- Return stable error codes and correlation IDs.
- Avoid exposing raw secrets or internal stack traces.
- Use asynchronous job resources for long-running work.
- Apply rate limits and request-size limits.

---

## 14. Data model

Proposed core entities:

| Entity | Important fields |
|---|---|
| \`organizations\` | id, name, plan, created_at |
| \`users\` | id, identity_provider_id, email, status |
| \`organization_members\` | organization_id, user_id, role |
| \`projects\` | id, organization_id, name, created_by |
| \`repository_connections\` | id, project_id, provider, installation_id, status |
| \`source_revisions\` | id, project_id, repository_url, commit_sha, digest |
| \`modules\` | id, revision_id, path, language, module_type |
| \`analysis_runs\` | id, module_id, model_id, prompt_version, status |
| \`modernization_runs\` | id, module_id, target_language, candidate_digest, status |
| \`verification_runs\` | id, modernization_run_id, runner_image, status |
| \`test_cases\` | id, verification_run_id, input_digest, result |
| \`mismatches\` | id, verification_run_id, category, details |
| \`evidence_artifacts\` | id, verification_run_id, storage_key, digest |
| \`reviews\` | id, modernization_run_id, reviewer_id, decision |
| \`audit_events\` | id, organization_id, actor_id, action, timestamp |
| \`jobs\` | id, project_id, job_type, state, idempotency_key |

### Data integrity requirements

- Use UUIDs or equivalent non-guessable identifiers for externally visible resources.
- Add foreign keys and appropriate indexes.
- Enforce tenant ownership through application authorization and database controls.
- Store immutable source and artifact digests.
- Use explicit lifecycle states for asynchronous jobs.
- Avoid storing large source files and execution logs directly in relational rows unless there is a justified reason.

---

## 15. Testing and evaluation

### 15.1 Engineering test layers

- Unit tests for parsers, comparison rules, schemas, and policy decisions.
- Integration tests for database, GitHub adapter, and Gemini adapter.
- Contract tests for API and worker events.
- End-to-end tests for a complete sample modernization.
- Security tests for authorization boundaries and execution isolation.
- Failure tests for timeouts, malformed model responses, rate limits, and worker crashes.

### 15.2 Fair benchmark design

Use the same legacy module, test fixtures, target runtime, and evaluation conditions for each comparison.

Compare:

1. A documented manual workflow.
2. A simple AI translation baseline.
3. LegacyIQ's analysis, generation, and verification workflow.

Measure:

- Output parity.
- Test pass rate.
- Line or branch coverage where meaningful.
- Number and severity of behavioural mismatches.
- Manual corrections required.
- Time to reach a reviewable candidate.
- Model token usage and cost.
- Number of retries and failed attempts.

Report every run, including failures. Publish the sample source and licence, test fixtures, scripts, environment versions, and assumptions. Do not report invented performance improvements.

### 15.3 Initial demonstration fixture

A good first fixture is a small, self-authored or permissively licensed COBOL batch program with:

- A documented input record layout.
- Decimal calculations that exercise rounding.
- A date or fixed-width field.
- A deterministic output file.
- Normal, boundary, and invalid input fixtures.
- A known expected-output set.

This creates a repeatable foundation for the verification engine.

---

## 16. Delivery roadmap

| Phase | Deliverable | Acceptance evidence |
|---|---|---|
| 0. Foundation | Monorepo, CI, configuration, architecture decisions | Reproducible setup and passing baseline checks |
| 1. Intake | File upload and GitHub revision import | Source digest and revision provenance |
| 2. Analysis | Module inventory and Gemini-assisted explanation | Source-linked structured analysis |
| 3. Generation | One working legacy-to-target translation path | Candidate code and traceable generation record |
| 4. Execution | Isolated original/candidate runners | Repeatable logs and execution metadata |
| 5. Verification | Output comparator and test report | Known matching and intentionally failing fixtures |
| 6. Repair | Bounded repair suggestions and re-verification | Attempt history; no automatic approval |
| 7. Review | Diff viewer, reviewer decision, evidence export | Auditable accept/edit/reject flow |
| 8. Enterprise hardening | Security controls, observability, deployment runbooks | Documented security and operational tests |

### Initial release acceptance criteria

The first meaningful end-to-end release should:

- Import one public or authorized repository revision, or accept an individual source file.
- Select one supported COBOL module.
- Analyse it with a configured Gemini model.
- Generate one candidate implementation.
- Compile and execute original and candidate programs in controlled runners.
- Compare at least one deterministic output fixture.
- Show a real mismatch when an intentionally incorrect candidate is supplied.
- Produce a source-linked evidence report.
- Require a human decision before export.

---

## 17. Operational considerations

### Reliability

- Use bounded retries with exponential backoff and jitter for transient provider failures.
- Handle rate limits and quota exhaustion explicitly.
- Make jobs resumable or safely retryable.
- Use idempotency keys to prevent duplicate operations.
- Define job timeouts and cleanup policies.
- Track queue depth, job duration, and failure rates.

### Observability

Every job should have a correlation ID and structured lifecycle events. Capture:

- Job state transitions.
- Provider latency and error category.
- Model and prompt version.
- Worker image and runtime version.
- Execution duration and resource usage.
- Verification outcomes.
- Reviewer actions.

Avoid logging credentials, private keys, raw access tokens, or confidential source content by default.

### Deployment

A production deployment should separate:

- Public web application.
- Authenticated API.
- Background orchestration workers.
- Isolated execution workers.
- Database.
- Private artifact storage.
- Secrets management and observability.

A single web-service deployment is not sufficient for safely running untrusted modernization workloads.

---

## 18. Limitations and non-goals

LegacyIQ is an engineering decision-support tool. It does not certify semantic equivalence or guarantee that generated code is production-ready.

Initial scope does not include:

- Automatic full-application migration.
- Guaranteed correctness from AI-generated translations.
- Direct execution of arbitrary repository code in the API process.
- Automatic production deployment.
- Replacement of expert review, formal verification, or business acceptance testing.
- Support for every dialect and compiler variation of every legacy language.

Language and framework support must be stated precisely and backed by fixtures and tests.

---

## 19. Contributing

Contributions should be focused, tested, and documented.

1. Open or select an issue describing the problem.
2. Discuss architectural changes before introducing new infrastructure.
3. Create a feature branch.
4. Add or update tests.
5. Run linting, type checks, and relevant test suites.
6. Update documentation and configuration examples.
7. Open a pull request with a concise description, test evidence, and known limitations.

### Pull request checklist

- [ ] Scope and behaviour are documented.
- [ ] Tests cover the change.
- [ ] No credentials or confidential sample code are included.
- [ ] API and database changes are documented.
- [ ] Security implications are considered.
- [ ] Failure cases are handled.
- [ ] Documentation reflects actual implementation status.

---

## 20. Licence

Choose and add a project licence before public distribution. Until a licence file is added, do not assume that others have permission to reuse, modify, or distribute this repository.

Third-party sample programs and fixtures must retain their original licence and attribution. Do not commit proprietary employer, customer, or hackathon-organizer code.

---

## Project metadata

- **Name:** LegacyIQ
- **Category:** AI-assisted software modernization / developer tooling
- **Primary challenge:** Verified AI modernization of legacy code
- **Initial focus:** Bounded COBOL module modernization with executable comparison
- **AI provider:** Google Gemini
- **Primary users:** Modernization engineers, developers, QA engineers, business analysts, and solution architects
- **Repository owner:** Project maintainer
- **Status:** Specification and implementation scaffold; update as capabilities become functional

---

**LegacyIQ — Modernize with evidence. Review with confidence.**