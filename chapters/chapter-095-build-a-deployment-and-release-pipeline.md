# Chapter 095 - Build a Deployment and Release Pipeline

A continuous integration and delivery pipeline automates repeatable checks and release steps. A useful pipeline fails early when code is broken and deploys only an artifact that has passed the required checks.

## Typical stages

A small Python API pipeline may include:

1. check formatting and static rules;
2. install locked or declared dependencies;
3. run unit and integration tests;
4. build a container image or package;
5. scan and publish the immutable artifact;
6. apply reviewed migrations and deploy through a protected environment;
7. run a smoke test and monitor the rollout.

Do not put production credentials in a workflow file. Use a protected environment and short-lived credentials or the hosting platform's secret integration. Grant workflows only the permissions they need.

## Example test workflow

This GitHub Actions example runs tests on pushes and pull requests. It assumes the project has `requirements.txt` and a `tests/` directory.

```yaml
name: API checks

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements.txt pytest
      - name: Run tests
        run: python -m pytest
```

The exact dependency file and supported Python versions should match your project. Keep build and deploy stages separate when they have different permissions. Pin third-party workflow actions to reviewed versions or commit SHAs according to your repository's supply-chain policy.

## Build once and promote the same artifact

Build an image once and tag it with an immutable commit or release identifier. Promote that same artifact from test to staging to production rather than rebuilding different images at each step. This helps ensure the code tested is the code deployed.

A deploy job should depend on successful checks, use protected environment approval where required, and read secrets only at deploy time. Run database migrations as a controlled step before or during rollout according to the migration's compatibility plan.

## Exercises with answers

1. **What should happen before deployment?**  
   **Answer:** Required checks such as tests, code quality checks, and artifact build should pass.

2. **Why promote the same artifact through environments?**  
   **Answer:** It reduces the chance that production runs a different build from the one tested.

3. **Where should deployment credentials live?**  
   **Answer:** In a protected secret store or environment integration, not in the workflow source.

4. **Why limit workflow permissions?**  
   **Answer:** A compromised or misconfigured job then has fewer capabilities to misuse.

## Coding challenge: define release gates

A service deploys when code reaches the production branch. List three required gates before the deploy step and one check immediately after deployment.

**Solution:**

Before deployment:

- run the test suite;
- build the immutable image successfully;
- apply required code review and protected-environment rules.

After deployment:

- call a smoke-test endpoint and confirm the service is healthy, then monitor error rate and latency.

**Expected behavior:** A failed test or build stops the pipeline before deployment. A failed smoke check alerts the team and can trigger the documented rollback process.

## Recap

- Automate checks, tests, artifact creation, and controlled deployment.
- Build once and promote an identifiable artifact.
- Protect secrets and restrict workflow permissions.
- Add post-deployment smoke checks and monitoring.

## References

- [GitHub Actions documentation](https://docs.github.com/en/actions)
