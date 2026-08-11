# Bugbot rules — AEM WCM Core Components

Review PRs against the conventions of this Adobe Experience Manager Core Components
library. Prefer high-confidence, actionable findings grounded in the diff. Do **not**
invent AEM-runtime issues that cannot be verified without a live AEM instance.

## License headers

Every new or materially changed source file (Java, HTL/HTML, JS, LESS/CSS, `.content.xml`)
must carry the Apache License 2.0 header used throughout the repo. Flag missing or
incorrect headers.

## Public API vs internal implementation

- Public Sling Model contracts live under `bundles/core/src/main/java/com/adobe/cq/wcm/core/components/models/` as `@ConsumerType` interfaces (often with `default` methods).
- Implementations belong only under `.../internal/models/vN/*Impl.java`.
- Do not expose `internal` types from public API surfaces or from HTL.

When a public interface gains methods/constants, or signatures change/remove, the matching
`package-info.java` `@Version` must be bumped (MINOR for additive defaults/constants;
MAJOR for breaking signature changes).

## Sling Models

Implementations should follow the established pattern:

- `@Model(adaptables = SlingHttpServletRequest.class, adapters = {Iface.class, ComponentExporter.class}, resourceType = …)`
- `@Exporter(name = ExporterConstants.SLING_MODEL_EXPORTER_NAME, …)` where JSON export applies
- `RESOURCE_TYPE` must equal the JCR path form `core/wcm/components/<name>/vN/<name>` and match the content tree under `content/src/content/jcr_root/apps/core/wcm/components/...`

## HTL / content packages

- HTL must `data-sly-use` the **public interface** FQCN, never an `...internal...Impl` class.
- Prefer HTL over JSP.
- Versioned folders (`v1` / `v2` / …) are the markup API: incompatible HTL, CSS, or dialog-tab changes need a new `vN` folder rather than breaking an existing version in place.
- Component `.content.xml` should use `jcr:primaryType="cq:Component"`, `componentGroup=".core-wcm"`, and a versioned `jcr:title` (e.g. `Title (v3)`). Keep `_cq_dialog` / `_cq_design_dialog` and component `README.md` in sync when dialog or policy props change.

## Clientlibs, BEM, and frontend

- BEM under the `cmp` namespace: blocks/elements/modifiers like `cmp-title`, `cmp-title__text`, `cmp-accordion__button--expanded`.
- JS hooks via `data-cmp-*` / `data-cmp-is` / `data-cmp-hook-<name>`.
- Clientlib categories are versioned with the component: site `core.wcm.components.<component>.vN`, editor `….vN.editor`, typically under `clientlibs/site|editor|editorhook`, with `allowProxy="{Boolean}true"` on site libs.
- Clientlibs used outside the Page Editor must not depend (directly or transitively) on `cq.authoring.editor.core` (see `content/test/guardrails/clientlibDependencies.js`).
- Respect existing ESLint / Stylelint expectations (4-space indent, double quotes, `"use strict"`, no `!important`, no type/ID/universal selectors in Stylelint scope).

## Tests

For model or behavior changes in `bundles/core`:

- JUnit 5 with `@ExtendWith(AemContextExtension.class)`
- `CoreComponentTestContext.newAemContext()`
- Fixtures under `bundles/core/src/test/resources/<component>/vN/`
- When JSON/model export changes, update/add exporter fixtures and use `Utils.testJSONExport(...)`

Frontend changes under `content/` should keep lint and karma tests green; do not disable guardrails without justification.

## SpotBugs / excludes

Prefer fixing findings over widening `findbugs-exclude.xml`. Call out unjustified new excludes.

## Comment style

- Inline comments for concrete violations with file/line context.
- Skip speculative AEM authoring/runtime behavior unless clearly evidenced by the diff.
- If nothing material, a short top-level acknowledgment is enough (or no comment).
