# Row Patrol

**Fast SQL, keyboard first.** A native SQL client for Postgres, MySQL, AWS RDS and your coding agents.

[Download](https://rowpatrol.app/?ref=github#get) · [Docs](https://rowpatrol.app/docs/?ref=github) · [Watch the 30-second demo](https://rowpatrol.app/?ref=github#demo) · [Pricing](https://rowpatrol.app/?ref=github#pricing)

![Row Patrol with a SQL draft and its result docked beside it](https://rowpatrol.app/img/hero-prod-1280.webp)

A desktop SQL client for macOS, Windows and Linux, about a 10 MB download. It works with
PostgreSQL, MySQL, MariaDB, TiDB, SQLite, DuckDB, SQL Server, CockroachDB, Amazon Redshift,
ClickHouse, Turso and Valkey / Redis.

- **Fast from the keyboard.** Ctrl+P runs any action, Ctrl+T jumps to a table or a row by its ID.
  Table pages come in under 55 ms, and it sits at 0% CPU when you leave it open.
- **AWS without scripts.** From AWS… finds your RDS, Aurora and Redshift databases, opens the SSM
  tunnel (through an EC2 instance, or an ECS task it starts and stops) and signs in with IAM, with TLS verified.
- **CloudWatch next to your queries.** On RDS and Aurora, Sessions charts CPU, latency, IOPS,
  replica lag and more, with restarts and failovers marked, and the agent can diagnose a spike.
- **One gateway for coding agents.** Claude Code, Codex and Cursor connect over a local MCP
  gateway on 127.0.0.1. Production starts at schema only, and every write waits for your approval.
- **Read-only until you switch.** Connections open read-only, and a write shows
  "Matches 16,722 of 180,000 rows" before anything commits.
- **No telemetry**, offline license keys, credentials only in your OS keychain.

Free for 2 saved connections. Personal is $59 once, or $39 at the founder price until 300 people
have bought Personal or Team.

### Guides

- [Give Claude Code read-only access to production Postgres](https://rowpatrol.app/docs/claude-code-postgres.html?ref=github)
- [Connect to private RDS with IAM auth through SSM, without scripts](https://rowpatrol.app/docs/rds-iam-ssm.html?ref=github)

Support: [support@rowpatrol.app](mailto:support@rowpatrol.app)

## Report a bug or request a feature

Open an issue here: [Report a bug](https://github.com/RowPatrol/rowpatrol/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/RowPatrol/rowpatrol/issues/new?template=feature_request.yml).

The quickest way is from the app: **Report a bug...** or **Request a feature...** in the command palette fills in the form for you, with the version, system and diagnostics you choose to include. Nothing is sent until you submit it on GitHub.

Please don't post passwords, connection strings or private data in issues. Report security problems privately to [support@rowpatrol.app](mailto:support@rowpatrol.app).

This repository holds the public issue tracker; Row Patrol's source code is not published here.
