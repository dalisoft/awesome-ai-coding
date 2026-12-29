# AGENTS

Contributor & AI-agent guide for `dalisoft/awesome-ai-coding`.

## Automated CI Pre-Flight & Audit Checklist (MUST PASS)

Every external PR is audited automatically by `dalisoft/awesome-ci-action`. Verify **all** items below before opening or updating a PR so CI passes on the first try:

1. **Allowed files:** Edit only `README.md` (1 entry per PR).
2. **Markdown formatting (`rumdl`):** Run `rumdl fmt --config .rumdl.toml README.md` and verify `rumdl check --config .rumdl.toml README.md` exits 0.
3. **Signed commits:** Every commit MUST be GPG/SSH-signed (`git commit -S`).
4. **PR title:** Use Conventional Commits format, e.g. `docs(agents): add ExampleAgent`.
5. **Branch freshness (preferred):** Keep your branch up to date with `master`.
6. **Author eligibility:** GitHub account must be ≥ 60 days old and must have starred `dalisoft/awesome-ai-coding`.
7. **Project / domain age (STRICT):** Domain (RDAP) or GitHub repo must be **≥ 45 days old** (and ≥ 15 GitHub stars for OSS repos). Projects **≤ 15 days old** are strictly rejected and auto-closed.
8. **URL hygiene:** Direct canonical HTTPS URL only — no redirects, no UTM/ref/affiliate params, no URL shorteners, no trailing `/`, and no bottom reference cites.
9. **No duplicates:** Case-insensitive `grep` against `README.md` before adding.

## Content & Section Rules

- **In scope:** AI code editors/IDEs, IDE extensions, AI coding agents, multi-agent orchestrators, coding SaaS/web-app builders, coding LLM proxies/routers/official subscriptions, and AI coding dev tools.
- **Out of scope:** Raw model weights, generic non-coding chatbots, AI code detectors for teachers, UI component kits, CMS, VPS hosts, or dead sites.
- **Subscriptions vs Proxies:** `Providers > Subscriptions` accepts official first-party subscriptions and legitimate official-partnership token passes/plans (e.g., Vercel Token Pass, RouterPlus DeepSeek Pass, Kilo Pass, Cline Pass). Unofficial/shadow reseller proxies belong in `Providers > Proxy services`.
- **Pricing & sorting:** Paid plans must list flat monthly pricing (`$/m`, no yearly discount math) matching the live pricing page, sorted ascending by price. Free/OSS Tools, Coding Agents, Orchestrators, and Resources do not require paid plans.
- **Language:** Website must have an English version.

- **Status badges:** If an entry has a broken link, is in beta/unmaintained/deprecated/EOL, or commercial (matching the `## Status` legend in `README.md`), append the appropriate status badge right after `[Name](url)` (e.g. `⚠️`, `⛔️`, `❌`, `🛑`, `💲`). Never add `✅` (maintainer-only).
