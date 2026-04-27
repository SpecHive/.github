# SpecHive

**Open-source test reporting for Playwright.**
Flaky test detection, trend analytics, and artifacts on every failure — self-hosted or cloud.

[spechive.dev](https://spechive.dev) · [Try SpecHive Cloud](https://app.spechive.dev) · [Documentation](https://spechive.dev/docs) · [Discussions](https://github.com/orgs/SpecHive/discussions)

![SpecHive Dashboard](https://spechive.dev/_astro/dashboard-overview.BkGss-YI_Z1sOwPg.webp)

## What is SpecHive?

SpecHive is an open-source platform for reporting, analyzing, and triaging Playwright test results across every CI run. Drop the `@spechive/playwright-reporter` package into your `playwright.config.ts` and every test outcome — pass, fail, skip, retry — flows into a searchable dashboard, with screenshots, videos, and traces attached directly to the failures that produced them.

Built for teams that want the depth of a commercial test-reporting tool without vendor lock-in: self-host the entire stack with a single `docker compose up`, or start free on SpecHive Cloud. Same reporter, same dashboard — the only difference is where the data lives.

## Why teams use SpecHive

- **Flaky test detection out of the box** — automatically flag tests that flip between pass and fail across runs, no custom CI logic required
- **Trend analytics for CI health** — pass rate, duration, and flake trends per project, suite, and individual test
- **Playwright artifacts tied to failures** — screenshots, traces, and videos attached to each failed attempt, not buried in CI logs
- **Works with every major CI provider** — GitHub Actions, GitLab CI, Jenkins, CircleCI, Azure DevOps
- **Self-hosted or cloud, your choice** — AGPL-3.0 OSS core, or a managed cloud tier with a free plan

## Projects

[![SpecHive](https://github-readme-stats.vercel.app/api/pin/?username=SpecHive&repo=SpecHive&theme=default)](https://github.com/SpecHive/SpecHive)

- **[SpecHive](https://github.com/SpecHive/SpecHive)** — open-source test reporting platform (NestJS, React, PostgreSQL, Drizzle). AGPL-3.0.
- **[@spechive/playwright-reporter](https://www.npmjs.com/package/@spechive/playwright-reporter)** — the Playwright reporter package on npm. MIT.

## Get involved

- [Discussions](https://github.com/orgs/SpecHive/discussions) — questions, feature requests, show-and-tell
- [Issues](https://github.com/SpecHive/SpecHive/issues) — bug reports and tracked work
- [Contributing](https://github.com/SpecHive/SpecHive/blob/main/CONTRIBUTING.md) — setup, dev workflow, commit conventions
- [Security policy](https://github.com/SpecHive/SpecHive/blob/main/SECURITY.md) — vulnerability reports to `admin@spechive.dev`

## License

SpecHive uses a dual-license model. The platform (`apps/`, server packages) is licensed under [AGPL-3.0](https://github.com/SpecHive/SpecHive/blob/main/LICENSE). Client-facing packages (`@spechive/playwright-reporter`, `@spechive/reporter-core-protocol`, `@spechive/shared-types`) are MIT.
