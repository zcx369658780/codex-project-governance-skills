# Security Policy

These skills are workflow aids. They do not authorize sensitive operations.

## Prohibited Uses

Do not use these skills to:

- Bypass project approval or change-control gates.
- Read, print, copy, or exfiltrate secrets.
- Operate on production databases without explicit authorization.
- Run migrations, restores, destructive commands, or release changes without explicit authorization.
- Perform unauthorized security testing.
- Handle real user data in public prompts, issues, examples, or logs.

## Public Issue Hygiene

Never paste the following into public issues or pull requests:

- Tokens, passwords, cookies, private keys, or `.env` contents.
- Server addresses, internal URLs, IP addresses, or open ports.
- Customer data, test account credentials, private screenshots, or raw UI dumps.
- Private business logic, proprietary algorithms, or product roadmap details.

## Reporting

If you find a security problem in these templates, open a sanitized issue that describes the risk type without including secrets or private project data.
