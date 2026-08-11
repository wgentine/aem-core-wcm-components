# Cursor Automations setup — Adobe demo

In-repo guidance for enabling Cursor differentiators on
[`wgentine/aem-core-wcm-components`](https://github.com/wgentine/aem-core-wcm-components).

Automations are configured in the **Cursor dashboard**, not as GitHub Actions YAML.
This document is the copy-paste checklist. Related in-repo files:

- [`.cursor/BUGBOT.md`](../.cursor/BUGBOT.md) — Bugbot project rules
- [`.cursor/environment.json`](../.cursor/environment.json) — Cloud Agent install for Autofix / Automations
- [`AGENTS.md`](../AGENTS.md) — Cloud Agent build/test instructions

Existing CI (Maven test, CodeQL) stays unchanged; Cursor layers review, consistency, and security on top.

---

## Prerequisites

Complete these before enabling Automations:

1. **GitHub App** — [cursor.com/dashboard/integrations](https://cursor.com/dashboard/integrations) → Connect GitHub → grant access to `wgentine/aem-core-wcm-components` (or the org that owns it).
2. **Billing** — Paid Cursor plan with on-demand / Cloud Agent usage enabled ([spending](https://cursor.com/dashboard/spending#on-demand-usage)).
3. **Autofix storage** — Not on Legacy Privacy Mode; storage must be enabled for Bugbot Autofix.
4. **Slack** — Connect Slack from Integrations so the daily Vulnerability Scanner can post summaries to **`#adobe-demo`**.
5. **Merge this PR** (or ensure `.cursor/BUGBOT.md` and `.cursor/environment.json` are on the default branch) so agents see the guidance.
6. **Cloud Environment** — Optionally create/link an environment at [Cloud Agents → Environments](https://cursor.com/dashboard/cloud-agents#environments) pointing at this repo so Autofix uses `.cursor/environment.json`.

---

## 1. Bugbot — full suite on every PR

Open **[Bugbot Automations](https://cursor.com/automations/from-cursor/bugbot)**.

| Setting | Value |
| --- | --- |
| Repository | `wgentine/aem-core-wcm-components` — **Enabled** |
| Automatic reviews | **On** (do **not** use mention-only / manual trigger only) |
| Incremental Review | **Off** (full PR diff every run) |
| Run once per PR | **Off** (re-review on every push) |
| Effort | **High** |
| Draft PRs | Optional On (useful for demos) |
| Autofix | **Create New Branch** |

Optional: in GitHub branch protection for `main`, require the check named **`Cursor Bugbot`**.

Manual re-run on a PR: comment `cursor review` or `bugbot run`.

Project rules are already in `.cursor/BUGBOT.md` (merged automatically into reviews).

---

## 2. Consistency Automation — every pull request

Create at **[cursor.com/automations/new](https://cursor.com/automations/new)** (or Agents Window → `/automate`).

| Setting | Value |
| --- | --- |
| Name | `AEM Core Components — PR consistency` |
| Triggers | **Pull request opened** + **Pull request pushed** |
| Repository | `wgentine/aem-core-wcm-components` |
| Tools | **Comment on Pull Request** (enable; do not enable PR creation for this automation) |
| Model | Default / strongest available for review |
| Permissions | Private or Team Owned as appropriate |

### Prompt (copy-paste)

```text
You enforce repository consistency on this PR for the Adobe AEM WCM Core Components library.

Read AGENTS.md and .cursor/BUGBOT.md. Review only the PR diff. Do not invent AEM-runtime issues that need a live AEM instance.

Check for high-confidence violations of:

1. Apache License 2.0 headers on new/changed Java, HTL, JS/LESS, and .content.xml files.
2. Public API vs internal: interfaces under bundles/core/.../models/; implementations only under .../internal/models/vN/*Impl.java. HTL data-sly-use must reference public interfaces, never *Impl.
3. package-info.java @Version bump when public API changes (MINOR additive, MAJOR breaking).
4. Sling Model @Model / @Exporter patterns; RESOURCE_TYPE equals core/wcm/components/<name>/vN/<name> and matches the content package path.
5. Versioned component folders: incompatible HTL/CSS/dialog changes need a new vN, not silent breaks.
6. BEM cmp-* classes and data-cmp-* hooks; versioned clientlib categories (core.wcm.components.<component>.vN); site clientlibs allowProxy; no cq.authoring.editor.core dependency on non-editor clientlibs.
7. Model/behavior changes include JUnit 5 + AemContextExtension tests and exporter JSON fixtures when JSON export changes.
8. No unjustified SpotBugs exclude widening; frontend changes respect eslint/stylelint expectations.

Actions:
- Post inline PR comments only for high-confidence violations, with a short fix hint.
- If nothing material, leave a brief top-level comment: "Consistency checks: no material issues."
- Do not push code, open fix PRs, or approve/request changes unless explicitly asked.
```

Save and **activate**.

---

## 3. Daily Vulnerability Scanner — GitHub + Slack

Open **[Security Agents](https://cursor.com/automations/from-cursor/security)** → **Vulnerability Scanner**.

| Setting | Value |
| --- | --- |
| Repository | `wgentine/aem-core-wcm-components` |
| Trigger | Scheduled / cron — **`0 9 * * *`** (09:00 UTC daily) |
| Tools | **Create GitHub issue** (and/or **Open pull request**) **and** **Send to Slack** → channel **`#adobe-demo`** |
| Built-in Security Checks | Leave defaults enabled; add custom instructions below |

### Custom instructions (copy-paste)

```text
You are the daily security Vulnerability Scanner for the Adobe AEM WCM Core Components library (Java Sling Models, HTL, OSGi, clientlibs).

Prioritize:
- XSS / unsafe HTML output in HTL or JS
- SSRF, path traversal, and unsafe URL handling
- Injection into JCR queries or request parameters
- Unsafe deserialization / object input
- Secrets, credentials, or tokens committed in source
- Known vulnerable dependency patterns in pom.xml / package-lock.json when evident from the tree
- Privilege / permission mistakes in OSGi or servlet registration

Do not require a live AEM instance. Prefer findings evidenced in source.

Reporting:
1. Open a GitHub issue titled "Daily security scan — YYYY-MM-DD" summarizing actionable findings by severity (Critical / High / Medium / Low). Include file paths and brief remediation. If there are zero actionable findings, open a short issue noting a clean scan (or skip issue creation only if the product UI discourages empty issues — then Slack-only is fine).
2. Send a Slack summary to #adobe-demo: severity counts, top 3 findings, and a link to the GitHub issue (and any fix PR).
3. Open a fix PR only for clear, high-confidence, safe fixes (e.g. obvious secret removal, trivial XSS escape). Do not attempt large refactors. Reference the scan issue in the PR body.

Read AGENTS.md for build context. Do not try to boot AEM.
```

Configure the Slack tool target channel to **`#adobe-demo`**. Save and **activate**.

---

## 4. Optional — Security Reviewer on PRs

For extra demo surface (not required for the three primary goals):

- Same Security Agents page → **Security Reviewer**
- Triggers: Pull request opened + Pull request pushed
- Tools: Comment on Pull Request (and optionally Slack → `#adobe-demo`)
- Reuse a shorter version of the security priorities from section 3

---

## Verification checklist

After dashboard setup:

1. **Bugbot + consistency** — Open a small test PR (non-fork branch on this repo). Expect the `Cursor Bugbot` check and consistency comments (or a clean acknowledgment).
2. **Autofix path** — Confirm Autofix is set to Create New Branch (do not inject buggy code until the separate demo step).
3. **Daily scanner** — Trigger a manual run from the Automations UI if available, or wait for the first cron. Confirm a GitHub issue (or clean-scan note) **and** a Slack message in **`#adobe-demo`**.
4. **Later demo** — Inject deliberate buggy code on a PR; Bugbot should flag it and Autofix should open a **new-branch** fix PR.

---

## Notes

- PR Automations do **not** run on PRs from forks (“Fork pull requests not supported”). Push branches to this repo for demos.
- Bugbot Autofix to an existing PR branch is capped (e.g. max 3 attempts); Create New Branch avoids that loop for demos.
- `.cursor/rules/*.mdc` does **not** apply to Bugbot — use `.cursor/BUGBOT.md` and dashboard rules only.
