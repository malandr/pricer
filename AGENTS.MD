# Purpose
The application is designed to track price changes with various retailers.

# Technology Stack
- Frontend: React Native (using Expo and Metro)
- Backend: Cloudflare Workers on TypeScript
- Database: Database agnostic with adapters for various databases; first production database is Cloudflare D1
- Local Development: Everything hosted inside Docker (wrangler workers and D1)

# Folder Structure
```
README.md
doc/
src/
	api/
	ui/
```

## 1. Git Workflow
- Only suggest or apply changes to feature branches (never `main`).
- Enforce branch naming: `feature/description` or `fix/description`.
- Never generate direct commits to `main`.

## 2. Configuration
- All configuration must be loaded from `.env` (use `python-dotenv`).
- Use sensible defaults for all config values.
- Never hardcode secrets, tokens, or paths.

## 3. Logging
- Use logger in all modules.
- Log at appropriate levels: DEBUG (internal), INFO (user actions), WARNING/ERROR (issues).
- Never use direct console for logging everything must go through logger component.
- Log format: `[TIMESTAMP] [LEVEL] [MODULE] message`.
- Support all log rotation and output strategies described in AGENTS.MD.
- Always log errors before raising.

## 4. Terminal Sessions
- Each user/session must have an isolated pexpect session.
- Track session state and clean up on close.
- Handle terminal resize events.

## 5. Async/Await
- All FastAPI endpoints must be async.
- Terminal operations should be non-blocking (use asyncio).

## 6. Testing
- Ensure unit tests for 100% of functional logic
- Run unit tests

## 7. Security
- Never expose secrets or tokens in code or logs.
- Support all security-related `.env` options (auth, allowed commands, etc).

## 8. Code Structure
- Place new code in the correct module as per the project structure in AGENTS.MD.

## 9. Pre-commit Checklist
- All code must be on a feature branch.
- All tests must pass.
- No hardcoded paths/tokens.
- Branch name must indicate feature/fix.