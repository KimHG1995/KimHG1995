# Hyung Gyun Kim

[한국어](README.md) | [Work history](https://kimhg1995.github.io/work-history/) | [About me](https://work-history-4gn.pages.dev/profile) | [Project notes](https://github.com/KimHG1995/work-history)

I’m a backend engineer working primarily with TypeScript and NestJS. After working on a job marketplace and education services, I now build and run an education platform for public institutions.

When I design a feature, I look at where users get stuck and what the operations team will need to do repeatedly after launch. I choose technologies based on the scale of the service, operating costs, and what the team can maintain over time.

## Building and running services

At a job marketplace with about 300,000 monthly active users and a peak of one million, I built the internal admin system and led the internal tools team. The operations team and I reviewed recurring requests for data changes. I built features that let them manage settlement records and user details without asking a developer for each update.

The education platform I work on today has at least 1.5 million users, excluding dormant accounts. When people cancelled and rebooked a course, we sent them several messages. I compared delivery costs, proposed switching from long text messages to KakaoTalk Alimtalk, and implemented the change. **The cost per message fell by 75%.**

## AI developer tools and automated checks

I use personal projects to test how well coding agents navigate and modify code with different tools.

- [ts-graph-tools](https://github.com/KimHG1995/ts-graph-tools) connects the existing `@ttsc/graph` TypeScript analysis tool to Codex and Claude Code. Agents can inspect callers and types without adding a dependency to the target project.
- With [agent-bench](https://github.com/KimHG1995/agent-bench), I compared how Codex explored files with and without access to a code graph. Across [18 runs on three LogLens tasks](https://github.com/KimHG1995/agent-bench/blob/main/docs/005-codex-adapter/live-benchmark.md), adding the graph reduced tool calls by 25%, increased token usage by 23.9%, and increased runtime by 24.7%.
- [codex-quality-setup](https://github.com/KimHG1995/codex-quality-setup) configures Codex to run type checks, linting, and tests relevant to the files it changed. It helps distinguish new issues from existing ones.

I want to share the tools I build and the lessons I learn from running services in production. My goal is for everyone on the team to be able to verify and deploy changes using the same process.

## Backend side projects

| Project | What it does |
| --- | --- |
| [PaperTrail](https://github.com/KimHG1995/papertrail) | Generates PDFs asynchronously. It records the template version and hashes of the input data and output PDF for verification. |
| [LogLens](https://github.com/KimHG1995/loglens) | Aggregates API logs as they arrive in ClickHouse to report traffic over time, latency by endpoint, and errors. |
| [NetBox Cloud Inventory](https://github.com/KimHG1995/netbox-cloud-inventory) | Converts AWS and NAVER Cloud Platform inventory into a common format and applies approved changes to NetBox. |

## Tech stack

| Area | Technologies |
| --- | --- |
| Languages and runtime | TypeScript, JavaScript, Node.js |
| Backend | NestJS, Express, REST APIs, asynchronous processing |
| Databases and caching | MySQL, PostgreSQL, Redis, DynamoDB, ClickHouse |
| Cloud and infrastructure | AWS, NAVER Cloud Platform, Docker, Nginx |
| Development and operations | GitHub Actions, monitoring, test automation, MCP |
