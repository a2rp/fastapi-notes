# Chapter 051: Manage Settings and Environment Variables

## Keep configuration outside route code

Configuration includes values that differ between development, testing, and production: a database address, a feature flag, or the application's public name. Environment variables let the deployment environment provide these values without hard-coding them in the program.

For a small script, Python can read an environment variable:

```python
import os

mode = os.getenv("APP_MODE", "development")
print(mode)
```

The second argument is a default used when the variable is absent. For a larger app, a typed settings class helps validate and centralize configuration. Install the separate settings package required for this example, then use:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    app_name: str = "Reading API"
    debug: bool = False
    database_url: str

    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

settings = Settings()
```

The `database_url` has no default, so application startup fails if it is not configured. That is useful when the app cannot work safely without a database. Environment variables can override values read from a local `.env` file.

## Use a local environment file safely

A development `.env` file can contain:

```text
APP_NAME=Reading API
DEBUG=true
DATABASE_URL=sqlite:///./practice.db
```

Do not commit `.env` when it contains local settings or secrets. Add it to `.gitignore`. Commit a safe example such as `.env.example` with fake values and clear instructions. Set production values through the hosting environment or a secret manager rather than copying a developer's local file.

## Create settings once

A simple app can create one settings object during startup and pass configuration where needed. Avoid repeatedly loading settings from disk or reading arbitrary environment values throughout route code. Centralized settings are easier to validate and override in tests. If the settings object contains secrets, do not print its full representation or include it in error responses.

## Exercises with solutions

### Exercise 1: Provide a fallback

What does `os.getenv("PORT", "8000")` return if PORT is absent?

**Solution:** The string `"8000"`.

### Exercise 2: Required setting

Why might `database_url` have no default?

**Solution:** The application must be configured explicitly; otherwise it should fail clearly instead of silently connecting to an unintended database.

### Exercise 3: Commit local secrets?

Should a real `.env` containing credentials be committed?

**Solution:** No. Ignore it and provide a safe `.env.example` without actual secret values.

## Coding challenge: Validate a service setting

Define typed settings for a service name and an optional debug flag:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    service_name: str = "Notes API"
    debug: bool = False
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

settings = Settings()
print(settings.service_name)
print(settings.debug)
```

Set `SERVICE_NAME=Practice API` and `DEBUG=true` in the environment. **Expected result:** settings read those values and convert `DEBUG` to a Boolean. Keep actual secrets out of source files and logs.

## Recap

Put environment-specific configuration outside route logic. Use typed settings to validate inputs, keep local `.env` files out of version control, and require essential configuration rather than silently using unsafe defaults. Next, manage secrets with stronger care.

## References

- [Settings and environment variables](https://fastapi.tiangolo.com/advanced/settings/)
