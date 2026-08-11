# AGENTS.md

## Cursor Cloud specific instructions

This repo is the **Adobe AEM WCM Core Components** library: a Maven multi-module reactor
(Java Sling Models in `bundles/core`, content packages, integration-test modules) plus a
couple of npm modules that own the JS/CSS clientlibs (`content/` and `extensions/amp/content/`).

There is **no runnable local "application"**: the components deploy into Adobe Experience
Manager (AEM), which is proprietary and requires a licensed AEM instance / Cloud Service SDK
that is not available in this environment. The realistic developer inner loop here is
**build + unit test + lint**, which is exactly what CI (`.github/workflows/maven-test.yml`)
runs. Do not attempt to boot AEM to "run the app".

### Toolchain (already provided by the environment/snapshot)
- Java 21 (`java-21-openjdk`), Maven 3.8.7, Node 22, and `google-chrome-stable` are installed.
- CI matrix uses Java 11/17/21 and (historically) Node 14; Java 21 + Node 22 build and test
  fine here.

### Build & unit tests (Java) — canonical command from CI
Run from the repo root (mirrors `maven-test.yml`):

```
mvn -B -U clean install -Pcloud,adobe-public -s ./.github/workflows/settings.xml
```

- The `adobe-public` profile is **required**: it adds the `https://repo.adobe.com` Maven
  repository that hosts AEM dependencies (e.g. `uber-jar`). Without it the build cannot
  resolve dependencies.
- Unit tests use the `aem-mock` framework, so **no running AEM is needed**.
- `-Pcloud` produces cloud-ready artifacts (components under `/libs`); it's what CI uses.

### Fast inner loop for a single component (gotcha)
To iterate on one component's tests, scope with `-pl` and `-Dtest`, but **skip the SpotBugs
gate** — the `spotbugs:check` goal is bound in the build and fails the reactor on the ~11
pre-existing repo-wide findings when you run a bare `test` phase on a single module
(the full `clean install` above passes cleanly). Example:

```
mvn -o test -pl bundles/core -Dtest=TitleImplTest -Dspotbugs.skip=true -Djacoco.skip=true
```

Use `-o` (offline) for speed once the local `~/.m2` cache is warm.

### JS / CSS clientlibs (npm)
Two independent npm packages, run commands from within each directory:
- `content/` — main clientlibs, has lint **and** karma unit tests.
- `extensions/amp/content/` — AMP extension clientlibs, lint only.

Commands (see each `package.json`):
- Lint: `npm run eslint` and `npm run stylelint` (or `npm run lint` for both in parallel).
- Unit tests (only in `content/`): karma with headless Chrome. Set `CHROME_BIN` first:

```
cd content
CHROME_BIN=$(which google-chrome-stable) npm test -- --no-watch --no-progress --browsers=ChromeHeadlessCI --singleRun=true
```

`ChromeHeadlessCI` (defined in `content/karma.conf.js`) passes `--no-sandbox`, which is
required in this container.

### Notes
- `npm install` for the two content packages is handled by the startup update script; the
  Maven build also invokes it via the frontend plugin during `content` packaging.
- Integration test modules under `testing/it/*` compile as part of the reactor but their
  actual execution targets a live AEM instance and is not run in CI or here.

### Cursor Automations (Bugbot / consistency / security)
- Project Bugbot rules: [`.cursor/BUGBOT.md`](.cursor/BUGBOT.md)
- Cloud Agent install for Autofix/Automations: [`.cursor/environment.json`](.cursor/environment.json)
- Dashboard enablement checklist (Bugbot on every PR, consistency Automation, daily
  Vulnerability Scanner → GitHub + Slack):
  [`docs/cursor-automations-setup.md`](docs/cursor-automations-setup.md)
