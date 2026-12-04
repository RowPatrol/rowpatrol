# Row Patrol

**Fast SQL, safe by default.** Let your agents near prod, not into it.

[Download](https://rowpatrol.app/?ref=github#get) · [Docs](https://rowpatrol.app/docs/?ref=github) · [Watch the 60-second demo](https://rowpatrol.app/?ref=github#demo) · [Pricing](https://rowpatrol.app/?ref=github#pricing)

![Row Patrol with the Explorer, a SQL draft and a results grid, connected read-only](https://rowpatrol.app/img/hero-1280.webp)

A native desktop SQL client, about 22 MB, for PostgreSQL, MySQL, MariaDB, SQLite,
CockroachDB, Amazon Redshift, SQL Server, Turso and ClickHouse (the last five in preview).

- **Every connection opens read-only.** The database enforces it, not just the UI.
- **Writes show their impact first:** "Matches 16,722 of 180,000 rows" before anything commits.
- **Coding agents under guardrails.** Claude Code, Codex and Cursor connect over a local MCP
  gateway, see schema only on production, and every write waits for your approval.
- **AWS without scripts.** From AWS… finds your RDS and Aurora databases and connects with
  IAM auth through an SSM tunnel, with verified TLS.
- **No telemetry**, offline license keys, credentials only in your OS keychain.

Free for 2 saved connections, with every safety feature. Personal is $59 once ($39 until 1.0).

### Guides

- [Give Claude Code read-only access to production Postgres](https://rowpatrol.app/docs/claude-code-postgres.html?ref=github)
- [Connect to private RDS with IAM auth through SSM, without scripts](https://rowpatrol.app/docs/rds-iam-ssm.html?ref=github)

Support: [support@rowpatrol.app](mailto:support@rowpatrol.app)

## Report a bug or request a feature

Open an issue here: [Report a bug](https://github.com/RowPatrol/rowpatrol/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/RowPatrol/rowpatrol/issues/new?template=feature_request.yml).

The quickest way is from the app: **Report a bug...** or **Request a feature...** in the command palette fills in the form for you, with the version, system and diagnostics you choose to include. Nothing is sent until you submit it on GitHub.

Please don't post passwords, connection strings or private data in issues. Report security problems privately to [support@rowpatrol.app](mailto:support@rowpatrol.app).

This repository holds the public issue tracker; Row Patrol's source code is not published here.
