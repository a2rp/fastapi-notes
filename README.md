# FastAPI Notes

A beginner-friendly, chapter-based guide to building APIs with FastAPI and Python. It starts with HTTP and application setup, then moves through request validation, dependencies, authentication, databases, testing, security, async work, and production deployment.

The course contains **100 completed chapters**. Each chapter explains the ideas in plain language, shows practical examples, and includes exercises and a coding challenge with solutions.

## Who these notes are for

These notes are for learners who know basic Python and want to build web APIs step by step. You can begin with the first chapter even if you have not built an API before. Later database chapters use SQLAlchemy, and the examples introduce the required patterns along the way.

## What you will learn

- How HTTP requests, responses, methods, status codes, and REST-style routes fit together.
- How to create FastAPI routes and validate path parameters, query parameters, JSON bodies, forms, and uploaded files.
- How to organize an application with routers, dependencies, middleware, lifespan events, and background work.
- How to document APIs and implement authentication and authorization concepts.
- How to connect to relational databases, model data, build CRUD operations, and manage schema migrations.
- How to test endpoints, dependencies, database behavior, WebSockets, and error cases.
- How to make async choices, handle external services, improve security, and prepare a service for production.

## How to use this repository

1. Start with Chapter 001 and study the chapters in order. The sequence moves from foundations to a complete project.
2. Read each explanation, then type and adapt the examples in your own practice project.
3. Attempt each exercise and coding challenge before reading its solution.
4. Run the examples locally and experiment with valid and invalid inputs.
5. Finish with Chapter 100, which combines the main ideas in a small task API.

Examples are learning material. A production application also needs configuration, migrations, authentication decisions, deployment controls, monitoring, and testing that fit its own requirements.

## Prerequisites and setup

You will need Python 3.10 or newer, a terminal, and a code editor. Install the packages used by the introductory examples in a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install FastAPI and Uvicorn:

```bash
python -m pip install fastapi "uvicorn[standard]"
```

Create a small `main.py` file:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/health")
def health():
    return {"status": "ok"}
```

Run it from the folder containing `main.py`:

```bash
python -m uvicorn main:app --reload
```

The `--reload` option is for local development. Chapters introduce additional packages, such as SQLAlchemy and pytest, when they are needed.

## Course contents

The chapters are grouped by learning stage. Open any chapter below; each link points to a Markdown file in this repository.

### Foundations and API basics — Chapters 001–015
- [Chapter 001: Start Your FastAPI Learning Journey](chapters/chapter-001-start-your-fastapi-learning-journey.md)
- [Chapter 002: Understand APIs, HTTP, and REST](chapters/chapter-002-understand-apis-http-and-rest.md)
- [Chapter 003: Python Prerequisites for FastAPI](chapters/chapter-003-python-prerequisites-for-fastapi.md)
- [Chapter 004: Set Up Python and a Project Environment](chapters/chapter-004-set-up-python-and-a-project-environment.md)
- [Chapter 005: Install FastAPI and Run Your First Server](chapters/chapter-005-install-fastapi-and-run-your-first-server.md)
- [Chapter 006: Organize a FastAPI Project](chapters/chapter-006-organize-a-fastapi-project.md)
- [Chapter 007: Create the FastAPI Application Instance](chapters/chapter-007-create-the-fastapi-application-instance.md)
- [Chapter 008: Build Your First Path Operation](chapters/chapter-008-build-your-first-path-operation.md)
- [Chapter 009: Use HTTP Methods Correctly](chapters/chapter-009-use-http-methods-correctly.md)
- [Chapter 010: Design Clear API Paths](chapters/chapter-010-design-clear-api-paths.md)
- [Chapter 011: Understand Path Parameters](chapters/chapter-011-understand-path-parameters.md)
- [Chapter 012: Work with Query Parameters](chapters/chapter-012-work-with-query-parameters.md)
- [Chapter 013: Set Defaults and Optional Parameters](chapters/chapter-013-set-defaults-and-optional-parameters.md)
- [Chapter 014: Validate and Constrain Request Parameters](chapters/chapter-014-validate-and-constrain-request-parameters.md)
- [Chapter 015: Read JSON Request Bodies](chapters/chapter-015-read-json-request-bodies.md)
### Models, responses, and application structure — Chapters 016–050

- [Chapter 016: Model Data with Pydantic](chapters/chapter-016-model-data-with-pydantic.md)
- [Chapter 017: Use Fields, Defaults, and Optional Values](chapters/chapter-017-use-fields-defaults-and-optional-values.md)
- [Chapter 018: Build Nested Request Models](chapters/chapter-018-build-nested-request-models.md)
- [Chapter 019: Validate Lists, Dictionaries, and Sets](chapters/chapter-019-validate-lists-dictionaries-and-sets.md)
- [Chapter 020: Create Custom Data Validation Rules](chapters/chapter-020-create-custom-data-validation-rules.md)
- [Chapter 021: Handle Unions, Enums, and Discriminated Data](chapters/chapter-021-handle-unions-enums-and-discriminated-data.md)
- [Chapter 022: Shape API Output with Response Models](chapters/chapter-022-shape-api-output-with-response-models.md)
- [Chapter 023: Serialize Data and Control Output Fields](chapters/chapter-023-serialize-data-and-control-output-fields.md)
- [Chapter 024: Return Status Codes and Response Headers](chapters/chapter-024-return-status-codes-and-response-headers.md)
- [Chapter 025: Read and Set Headers and Cookies](chapters/chapter-025-read-and-set-headers-and-cookies.md)
- [Chapter 026: Handle Errors and Raise HTTP Exceptions](chapters/chapter-026-handle-errors-and-raise-http-exceptions.md)
- [Chapter 027: Accept Form Data and Form Validation](chapters/chapter-027-accept-form-data-and-form-validation.md)
- [Chapter 028: Upload and Validate Files](chapters/chapter-028-upload-and-validate-files.md)
- [Chapter 029: Return Custom Responses and Files](chapters/chapter-029-return-custom-responses-and-files.md)
- [Chapter 030: Serve Static Files and HTML Templates](chapters/chapter-030-serve-static-files-and-html-templates.md)
- [Chapter 031: Split Endpoints with API Routers](chapters/chapter-031-split-endpoints-with-api-routers.md)
- [Chapter 032: Add Router Prefixes, Tags, and Shared Rules](chapters/chapter-032-add-router-prefixes-tags-and-shared-rules.md)
- [Chapter 033: Compose Applications with Mounts](chapters/chapter-033-compose-applications-with-mounts.md)
- [Chapter 034: Understand Dependency Injection](chapters/chapter-034-understand-dependency-injection.md)
- [Chapter 035: Create and Use Reusable Dependencies](chapters/chapter-035-create-and-use-reusable-dependencies.md)
- [Chapter 036: Compose Sub-Dependencies and Dependency Caching](chapters/chapter-036-compose-sub-dependencies-and-dependency-caching.md)
- [Chapter 037: Use Class-Based Dependencies](chapters/chapter-037-use-class-based-dependencies.md)
- [Chapter 038: Manage Resources with Yield Dependencies](chapters/chapter-038-manage-resources-with-yield-dependencies.md)
- [Chapter 039: Apply Global and Router Dependencies](chapters/chapter-039-apply-global-and-router-dependencies.md)
- [Chapter 040: Override Dependencies for Tests](chapters/chapter-040-override-dependencies-for-tests.md)
- [Chapter 041: Add Middleware and Understand Request Flow](chapters/chapter-041-add-middleware-and-understand-request-flow.md)
- [Chapter 042: Configure CORS for Browser Clients](chapters/chapter-042-configure-cors-for-browser-clients.md)
- [Chapter 043: Manage Startup and Shutdown with Lifespan](chapters/chapter-043-manage-startup-and-shutdown-with-lifespan.md)
- [Chapter 044: Run Background Tasks Safely](chapters/chapter-044-run-background-tasks-safely.md)
- [Chapter 045: Build Real-Time Features with WebSockets](chapters/chapter-045-build-real-time-features-with-websockets.md)
- [Chapter 046: Stream Large or Live Responses](chapters/chapter-046-stream-large-or-live-responses.md)
- [Chapter 047: Create and Handle Webhooks](chapters/chapter-047-create-and-handle-webhooks.md)
- [Chapter 048: Document Callbacks and API Events](chapters/chapter-048-document-callbacks-and-api-events.md)
- [Chapter 049: Customize OpenAPI and API Documentation](chapters/chapter-049-customize-openapi-and-api-documentation.md)
- [Chapter 050: Configure Application Metadata and Docs](chapters/chapter-050-configure-application-metadata-and-docs.md)
### Settings, authentication, and databases — Chapters 051–070

- [Chapter 051: Manage Settings and Environment Variables](chapters/chapter-051-manage-settings-and-environment-variables.md)
- [Chapter 052: Keep Secrets Out of Source Code](chapters/chapter-052-keep-secrets-out-of-source-code.md)
- [Chapter 053: Learn API Authentication and Authorization](chapters/chapter-053-learn-api-authentication-and-authorization.md)
- [Chapter 054: Hash and Verify Passwords](chapters/chapter-054-hash-and-verify-passwords.md)
- [Chapter 055: Protect Routes with Bearer Tokens](chapters/chapter-055-protect-routes-with-bearer-tokens.md)
- [Chapter 056: Understand Password Login and Choose a Safe OAuth2 Flow](chapters/chapter-056-implement-oauth2-password-authentication.md)
- [Chapter 057: Create and Verify JWT Access Tokens](chapters/chapter-057-create-and-verify-jwt-access-tokens.md)
- [Chapter 058: Use Roles and OAuth2 Scopes](chapters/chapter-058-use-roles-and-oauth2-scopes.md)
- [Chapter 059: Use API Keys and Basic Authentication](chapters/chapter-059-use-api-keys-and-basic-authentication.md)
- [Chapter 060: Secure Authentication and Token Lifetimes](chapters/chapter-060-secure-authentication-and-token-lifetimes.md)
- [Chapter 061: Understand Relational Databases and SQL](chapters/chapter-061-understand-relational-databases-and-sql.md)
- [Chapter 062 - Connect to a Database and Manage Sessions](chapters/chapter-062-connect-to-a-database-and-manage-sessions.md)
- [Chapter 063 - Define Database Models and Tables](chapters/chapter-063-define-database-models-and-tables.md)
- [Chapter 064 - Build Database-Backed CRUD Endpoints](chapters/chapter-064-build-database-backed-crud-endpoints.md)
- [Chapter 065 - Model Relationships and Related Data](chapters/chapter-065-model-relationships-and-related-data.md)
- [Chapter 066 - Use Transactions and Handle Database Errors](chapters/chapter-066-use-transactions-and-handle-database-errors.md)
- [Chapter 067 - Manage Schema Changes with Migrations](chapters/chapter-067-manage-schema-changes-with-migrations.md)
- [Chapter 068 - Organize Code with Repository and Service Layers](chapters/chapter-068-organize-code-with-repository-and-service-layers.md)
- [Chapter 069 - Add Filtering, Sorting, and Pagination](chapters/chapter-069-add-filtering-sorting-and-pagination.md)
- [Chapter 070 - Use Async Database Access Carefully](chapters/chapter-070-use-async-database-access-carefully.md)
### Testing, security, and production — Chapters 071–100

- [Chapter 071 - Test FastAPI Applications with pytest](chapters/chapter-071-test-fastapi-applications-with-pytest.md)
- [Chapter 072 - Test Endpoints with the Test Client](chapters/chapter-072-test-endpoints-with-the-test-client.md)
- [Chapter 073 - Test Validation Errors and Response Contracts](chapters/chapter-073-test-validation-errors-and-response-contracts.md)
- [Chapter 074 - Use Fixtures and Override Dependencies in Tests](chapters/chapter-074-use-fixtures-and-override-dependencies-in-tests.md)
- [Chapter 075 - Test Database-Backed Endpoints](chapters/chapter-075-test-database-backed-endpoints.md)
- [Chapter 076 - Write Async Tests and Test WebSockets](chapters/chapter-076-write-async-tests-and-test-websockets.md)
- [Chapter 077 - Measure Test Coverage and Quality](chapters/chapter-077-measure-test-coverage-and-quality.md)
- [Chapter 078 - Understand async, await, and the Event Loop](chapters/chapter-078-understand-async-await-and-the-event-loop.md)
- [Chapter 079 - Choose Between Sync and Async Endpoints](chapters/chapter-079-choose-between-sync-and-async-endpoints.md)
- [Chapter 080 - Avoid Blocking Work in Async Applications](chapters/chapter-080-avoid-blocking-work-in-async-applications.md)
- [Chapter 081 - Create Custom Exception Handlers](chapters/chapter-081-create-custom-exception-handlers.md)
- [Chapter 082 - Log Requests, Errors, and Application Events](chapters/chapter-082-log-requests-errors-and-application-events.md)
- [Chapter 083 - Add Health Checks and Observability](chapters/chapter-083-add-health-checks-and-observability.md)
- [Chapter 084 - Apply API Security and Input Safety](chapters/chapter-084-apply-api-security-and-input-safety.md)
- [Chapter 085 - Prevent Injection and Data Exposure](chapters/chapter-085-prevent-injection-and-data-exposure.md)
- [Chapter 086 - Control Request Size, Timeouts, and Rate Limits](chapters/chapter-086-control-request-size-timeouts-and-rate-limits.md)
- [Chapter 087 - Cache Responses and Expensive Computations](chapters/chapter-087-cache-responses-and-expensive-computations.md)
- [Chapter 088 - Call External Services with HTTP Clients](chapters/chapter-088-call-external-services-with-http-clients.md)
- [Chapter 089 - Improve Performance and Profile Bottlenecks](chapters/chapter-089-improve-performance-and-profile-bottlenecks.md)
- [Chapter 090 - Understand ASGI and Server Processes](chapters/chapter-090-understand-asgi-and-server-processes.md)
- [Chapter 091 - Run Uvicorn and Configure Production Workers](chapters/chapter-091-run-uvicorn-and-configure-production-workers.md)
- [Chapter 092 - Handle Proxies, HTTPS, and Forwarded Headers](chapters/chapter-092-handle-proxies-https-and-forwarded-headers.md)
- [Chapter 093 - Containerize a FastAPI App with Docker](chapters/chapter-093-containerize-a-fastapi-app-with-docker.md)
- [Chapter 094 - Configure Production Deployment](chapters/chapter-094-configure-production-deployment.md)
- [Chapter 095 - Build a Deployment and Release Pipeline](chapters/chapter-095-build-a-deployment-and-release-pipeline.md)
- [Chapter 096 - Use Graceful Shutdown and Production Lifecycle](chapters/chapter-096-use-graceful-shutdown-and-production-lifecycle.md)
- [Chapter 097 - Version APIs and Maintain Compatibility](chapters/chapter-097-version-apis-and-maintain-compatibility.md)
- [Chapter 098 - Design Reliable Idempotent API Operations](chapters/chapter-098-design-reliable-idempotent-api-operations.md)
- [Chapter 099 - Debug Common FastAPI and Deployment Problems](chapters/chapter-099-debug-common-fastapi-and-deployment-problems.md)
- [Chapter 100 - Build a Complete FastAPI Project Capstone](chapters/chapter-100-build-a-complete-fastapi-project-capstone.md)
## Repository structure

```text
fastapi-notes/
├── chapters/    # 100 chapter-by-chapter learning notes
├── LICENSE      # MIT License
└── README.md    # Course overview and chapter index
```

## License

This repository is available under the MIT License. See [LICENSE](LICENSE) for the terms.
