# Chapter 094 - Configure Production Deployment

Deployment makes a tested application available in an environment where users can reach it. Production configuration differs from a laptop: secrets, database services, TLS, process management, monitoring, backups, and rollback all matter.

## Prepare a production configuration

Keep environment-specific values outside source code. Typical settings include the database URL, allowed origins, public service addresses, and log level. Store credentials in a secret manager or the host platform's protected configuration store. Never commit `.env` files containing real secrets.

Validate required settings at startup so the application fails clearly if a critical value is missing. Use separate credentials and databases for local development, testing, staging, and production.

## Deploy behind a trusted edge

A common production path is:

```text
Browser or client -> HTTPS load balancer / reverse proxy -> app workers -> database and services
```

The edge handles public TLS and forwards requests to the app over an appropriately protected internal network. Restrict direct access to app and database ports. Configure trusted forwarded headers only for proxies that sanitize them.

## Use a release process

A safe release commonly follows these steps:

1. Run tests and checks against the exact code revision.
2. Build an immutable image or artifact and label it with a version or commit ID.
3. Apply reviewed database migrations in a controlled step.
4. Deploy to staging and run health and smoke checks.
5. Shift traffic gradually or deploy according to the platform's release strategy.
6. Monitor errors and latency; roll back the app version if necessary.

Database changes should remain compatible with the old and new application versions during a rolling deployment. A rollback may require a forward-fix migration if data transformations cannot be reversed safely.

## Plan operations

Define health checks, alerts, log collection, metrics, backup schedules, restore testing, scaling, and incident ownership. Keep a documented rollback strategy. Confirm the service can start from a clean environment with only its declared configuration.

## Exercises with answers

1. **Where should production credentials be stored?**  
   **Answer:** In a protected secret manager or deployment platform secret store, not in source code or a committed `.env` file.

2. **Why build an immutable artifact?**  
   **Answer:** It makes the deployed version identifiable and repeatable across environments.

3. **Why do schema changes need to support rolling deployment?**  
   **Answer:** Old and new app versions may run at the same time while traffic shifts.

4. **What should a team do after backups are configured?**  
   **Answer:** Test restoring them; an untested backup may not be usable when needed.

## Coding challenge: write a deployment checklist

A new release adds a nullable `nickname` field and updates one API route. List a minimal safe release sequence.

**Solution:**

1. Run unit and endpoint tests, including the new field behavior.
2. Build and label one immutable image.
3. Apply a backward-compatible migration that adds the nullable field.
4. Deploy the new image to staging and check health and key endpoints.
5. Roll out gradually while monitoring error rate and latency.
6. Roll back the app image if needed; keep the harmless nullable column or use a separately reviewed migration to remove it later.

**Expected behavior:** Both the previous and new app versions can operate while deployment overlaps, and the team can identify exactly which image is running.

## Recap

- Externalize configuration and protect secrets.
- Put the app behind a trusted HTTPS edge and restrict internal ports.
- Test, build, migrate, stage, release, and monitor in a repeatable sequence.
- Plan backups, restores, and rollback before an incident.

## References

- [FastAPI deployment concepts](https://fastapi.tiangolo.com/deployment/concepts/)
