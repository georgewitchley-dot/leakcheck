# LeakCheck: rules for Claude

The owner sets these rules. When the owner states a new rule or changes one, add it to this file in the same change.

## This repository
- Go backend (`backend/`) and static frontend (`frontend/`), run with Docker. Passwords never leave the browser: only the first 5 characters of the SHA-1 hash go to the backend. Never log or send a full password or full hash.

## Checks before every merge
- `cd backend && gofmt -l . && go vet ./... && go test ./...` passes with no gofmt output.

## Rules for every repository
- Every repository has a CLAUDE.md. When the owner states a new rule or changes one, add it to the CLAUDE.md of each repository it applies to, in the same change.
- Never send the owner's or anyone else's personal details (names, emails, phone numbers) to outside services. Keep the owner's email address out of code, commits and pull requests.
- No real customer, client or employee names in code, tests, commits or pull requests. Tests use made-up names such as "Ann Sample" or "Pat Example".
- No AI model names or IDs in code, commits or pull requests.
- Never commit secrets. Do not read hosting variables with a tool that shows their values.
- Never force-push or rewrite history. Stop only the processes you started.
- Work on a branch and open each pull request as a draft.
- **Merging:** when the checks pass and the pull request is mergeable, mark it ready, squash-merge it and confirm the deploy finished.
