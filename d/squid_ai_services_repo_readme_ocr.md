# SQUID AI — `squid_ai_services` GitLab repository

> **Transcription of 9 screenshots.** Original English preserved. The screenshots show a GitLab group, the `develop` branch of `squid_ai_services`, and excerpts from its `README.md`. Where a line extends beyond a screenshot, this is explicitly noted; no unseen repository content has been invented. Repeated passages across overlapping screenshots have been transcribed once.

## 1. GitLab group and projects

**GitLab breadcrumb:** `grc-cacib / AIFactory / Projects / SQUID AI`

**Group:** `SQUID AI` (private)

**Visible projects:**

| Project | Role shown | Creation date shown |
|---|---|---|
| `squid_ai_services` | Maintainer | Apr 22, 2025 |
| `squid_api_gateway` | Maintainer | Jul 25, 2025 |
| `squid-frontend` | Maintainer | Aug 28, 2025 |
| `squid-grafana-dashboard` | Maintainer | 11 months ago (relative label) |

## 2. Repository files (`develop` branch)

**GitLab breadcrumb:** `grc-cacib / AIFactory / Projects / SQUID AI / squid_ai_services`

**Selected branch:** `develop`

**Visible latest commit:** `fix(core): register main event loop to avoid mixing asyncio loops`  
**Author shown:** BELHOCINE  
**Short commit SHA shown:** `9e44d0b0`  
**Last commit time shown:** `2 weeks ago` (relative label)

### 2.1 File tree (visible root only)

```text
squid_ai_services/
├── .github/
├── ChunkingHandler/
├── DataHandler/
├── DataIngestionAPI/
├── DataParsingHandler/
├── DataTransformer/
├── EmbeddingHandler/
├── GraphTransformer/
├── SQL_scripts/
├── certs/
├── ci-templates/
├── ingestion_notebook/
├── whl_files/
├── .gitignore
├── .gitlab-ci.yml
└── README.md
```

> Only root-level entries visible in the screenshot are listed. Subdirectory contents were not shown.

### 2.2 Last commit details shown in the file list

| Name | Last commit message visible in GitLab | Last update shown |
|---|---|---|
| `.github` | Merge branch 'develop' into 'my_docs' | 1 year ago |
| `ChunkingHandler` | fix(constants): update LLM cert path to u... | 3 weeks ago |
| `DataHandler` | stream config for assignment vector stor... | 1 month ago |
| `DataIngestionAPI` | new cicd pipeline | 1 month ago |
| `DataParsingHandler` | new cicd pipeline | 1 month ago |
| `DataTransformer` | fix(core): register main event loop to avoi... | 2 weeks ago |
| `EmbeddingHandler` | new cicd pipeline | 1 month ago |
| `GraphTransformer` | new cicd pipeline | 1 month ago |
| `SQL_scripts` | comment sql script | 2 months ago |
| `certs` | combined ssl certificate | 3 months ago |
| `ci-templates` | ci(tag): add SSL_CERT_FILE and REQUES... | 2 weeks ago |
| `ingestion_notebook` | fix(constants): update LLM cert path to u... | 3 weeks ago |
| `whl_files` | Fixing redis fallback with new package a... | 11 months ago |
| `.gitignore` | Graph transformer code changes | 1 year ago |
| `.gitlab-ci.yml` | prod resolves tag from artifactory with ro... | 4 weeks ago |
| `README.md` | Merge develop with main | 1 year ago |

> Ellipses (`...`) in the table reflect commit messages actually truncated in the GitLab interface. Times are copied as relative labels from the screenshot, not recalculated.

---

# `README.md` — SquidAI Services – CI/CD Documentation

This README reflects the current GitLab CI/CD setup using a top-level orchestrator pipeline (`.gitlab-ci.yml`) that triggers environment-specific child pipelines. Pipelines are started manually from the GitLab UI (Run pipeline) — they are NOT auto-triggered by pushes or tags but by dropdown triggers. A version tag (semantic) is still recommended to anchor releases.

## 1. Modules

Supported deployable modules (`SELECTED_MODULE`):

- ChunkingHandler
- DataHandler
- DataParsingHandler
- EmbeddingHandler
- DataIngestionAPI
- DataTransformer
- GraphTransformer
- All (matrix builds every module)

Pipeline UI variable name: `SELECTED_MODULE` (previously `MODULE_NAME`). The orchestrator passes `MODULE_NAME` to child pipelines (or a matrix when All is selected).

**Important:**

- The expansion logic for the All option is centralized in the shared template (`.gitlab-squid-common.yml`) via `deploy_parallel_template`.
- When you add a new module you MUST:
  1. Add it to the list above (and to the `options` list in `.gitlab-ci.yml`).
  2. Update the `deploy_parallel_template` in the common template repository so the All selection includes it.
  3. Ensure kustomize overlays exist (`<MODULE_NAME>/overlays/<env>` in the manifests repo) and coverage path matches.

## 2. How Versioning Works

1. You are strongly recommended to create and push a semantic Git tag using command line / Git CLI in your code IDE (e.g. `1.4.2`):

   ```bash
   git tag -a 1.4.2 -m "Release version 1.4.2"
   git push origin 1.4.2
   ```

   > **Note:** Lightweight tags (e.g. `git tag 1.4.2`) do not store metadata like the tagger date, which is required for sorting and selecting the latest tag. Annotated tags are recommended for proper versioning.

2. The orchestrator (stage: `get_git_tags`) fetches all tags and picks the latest by tagger date. If a lightweight tag is present (Created using UI), it will have an empty tagger date and will be placed at the end of the list, effectively being ignored.

3. It creates:

   ```text
   APPLICATION_TAG_VERSION = <LATEST_TAG>_<DDMMYYYY>_<HOUR>
   Example: develop_1.4.2_15092025_13
   ```

4. This value is exported via a dotenv artifact and (for jobs with `forward: pipeline_variables: true`) propagated into child pipelines.

If you do not create a new tag, the previous one is reused with a new timestamp. Create a fresh semantic tag when code changes must be distinguished.

## 3. Starting a Pipeline (Orchestrator)

Steps:

1. Go to CI/CD > Pipelines > Run pipeline.
2. Choose the branch you want (feature / develop / main).
3. Set `SELECTED_MODULE` (single module or All).
4. Run pipeline.

(Workflow rules restrict execution to manual UI runs: `workflow.rules.if: $CI_PIPELINE_SOURCE == "web"`.)

## 4. Branch → Environment Path

| Branch Condition | `SELECTED_MODULE != All` | `SELECTED_MODULE == All` | Resulting Child Pipelines |
|---|---|---|---|
| Feature branch (not main, not develop) | `deploy_in_dev` | `deploy_in_dev_all` | Dev only |
| develop | `deploy_in_int` | `deploy_in_int_all` | Int only (no separate dev here) |
| main (automatic preprod) | `deploy_pprd_prd` | `deploy_pprd_prd` (manual) | Preprod (manual approval) |
| main (manual prod gate) | `deploy_pprd_prd` (manual) | `deploy_pprd_prd_all` (manual) | Prod (manual approval) |

Prod always follows a manual job on main (safety gate).

> **Transcription note:** The `main (automatic preprod)` row contains a mix of “automatic” in the condition and “manual”/“manual approval” in other cells, as displayed in the source screenshot. This apparent inconsistency is preserved rather than resolved by assumption.

## 5. Orchestrator Stages

1. `get_git_tags` (derive `APPLICATION_TAG_VERSION`)
2. `deploy_in_dev` / `deploy_in_dev_all` (feature branches) (auto)
3. `deploy_in_int` / `deploy_in_int_all` (develop) (auto)
4. `deploy_pprd_prd` / `deploy_pprd_prd_all` (main) (manual)

Each stage triggers one of:

- `.gitlab-ci-dev.yml`
- `.gitlab-ci-int.yml`
- `.gitlab-ci-pprd.yml`
- `.gitlab-ci-prd.yml`

## 6. Child Pipeline Summaries

### Dev (`.gitlab-ci-dev.yml`)

Stages: `build → sonar_check → build_docker → deploy_dev`

Behavior:

- Builds module with uv.
- Sonar analysis (quality gate wait disabled).
- Builds image into scratch registry.
- Updates kustomize overlay: `overlays/dev`.

### Int (`.gitlab-ci-int.yml`)

Stages: `build_docker → promote_staging → deploy_int`

Behavior:

- Builds & pushes scratch image.
- Promotes scratch → staging.
- Deploys via kustomize overlay: `overlays/int`.

### Preprod (`.gitlab-ci-pprd.yml`)

Stages: `build → sonar_check → build_docker → promote_stable → deploy_pprd`

Behavior:

- Builds new image.
- Promotes scratch → stable.
- Deploys overlay: `overlays/pre`.

### Prod (`.gitlab-ci-prd.yml`)

Stages: `build → sonar_check → build_docker → promote_stable → deploy_prd`

Behavior:

- Same pattern as preprod (build, sonar, build_docker).
- Promotes scratch → stable.
- Deploys overlay: `overlays/prod`.

## 7. Image Lifecycle

scratch registry (feature build) → staging registry (`promote_staging` on develop) → stable registry (`promote_stable` on main) → consumed by preprod / prod deployments.

## 8. Kustomize Deployment Pattern

Each deploy job:

1. Clones `$K8S_MANIFESTS_REPO_URL`.
2. Navigates to `ige-mais-deploy/<MODULE_NAME>/overlays/<env>`.
3. Runs:

   ```bash
   kustomize edit set image <module-lower>-img=<REGISTRY>/<module-lower>-img:<APPLICATION_TAG_VERSION
   ```

   > **Screenshot limit:** The right end of this command is cut off. The line above reproduces the visible prefix only; the expected closing `>` and any other trailing characters cannot be verified from the image.

4. Commits only if diff exists:
   - Message: `Rollout version <APPLICATION_TAG_VERSION>`

## 9. Quality & Coverage

- Sonar: currently only in dev & preprod & prod pipelines (int has no sonar stage).
- Coverage file path: `<MODULE_NAME>/coverage.xml`.
- `SONAR_SCANNER_OPTS` disables quality gate blocking.

## 10. Semantic Tagging (Recommended Practice)

Use MAJOR.MINOR.PATCH:

- MAJOR – The first number in the version (e.g., `1.0.0`) - breaking changes
- MINOR – The second number (e.g., `0.1.0`) - backward-compatible features
- PATCH – The third number (e.g., `0.0.1`) - fixes
- Feature branch tag should be in the format: `branch_name_0.0.0`
- Dev branch tag should be: `develop_0.0.0`
- Pre and prod branches should use: `release_0.0.0`

Examples:

```bash
git tag develop_2.1.0
git push origin develop_2.1.0
```

Alternatively, Gitlab UI can be utilised. Avoid pre-release identifiers for production (e.g. `1.0.0-beta`).

## 11. Summary

1. Run pipelines manually (web UI).
2. Select module (or All).
3. Version = latest semantic tag + timestamp.
4. Feature → dev; develop → int; main → preprod (auto) + prod (manual).
5. Promote images through registry tiers; deploy via kustomize commits.

## 12. Common Template Abstraction

Abstracted (centralized) pieces:

- `.get_git_tags_job`: Discovers latest tag, builds `APPLICATION_TAG_VERSION`, exports dotenv.
- `.deploy_parallel_template`: Expands the All selection into one child trigger per module.
- `.build_job`: Source code build (uv / deps / tests / coverage export).
- `.sonar_job`: Sonar scan setup and execution.
- `.build_docker_job`: Image build & push to proper registry tier (scratch in dev, etc.).
- `.deploy_job`: Kustomize patch + commit + (optionally) kubectl apply (depending on template logic).
- Promotion helpers (staging/stable) and any future shared scripts.

Thin wrappers in child pipelines (example: `ci-templates/.gitlab-ci-dev.yml`):

- `build` -> extends `.build_job`
- `sonar_check` -> extends `.sonar_job`
- `build_docker` -> extends `.build_docker_job`
- `deploy_dev` -> extends `.deploy_job` (adds `DEPLOY_STAGE`, `OVERLAY_ENV`, registry variable)

Why: Local YAML stays declarative (only environment-specific variables & stage ordering) while behavior stays versioned centrally.

Adding a new module (ALWAYS do all steps):

1. Add module name to Section 1 list.
2. Add to `SELECTED_MODULE` options in root `.gitlab-ci.yml`.
3. Update `deploy_parallel_template` in the shared `.gitlab-squid-common.yml` so All includes it.
4. Ensure kustomize overlays exist: `<module>/overlays/dev|int|pre|prod`.
5. Ensure coverage path `<ModuleName>/coverage.xml` or adjust sonar settings.
6. (If image naming differs) update image mapping logic in the common template.

---

## OCR boundaries

- This is a transcription **only of the portions visible in the nine screenshots**, not a direct download of the real repository.
- README headings 1–12 are represented to the extent shown; duplicated overlapping screenshots were consolidated.
- Some GitLab commit messages are visibly truncated.
- The Kustomize command extends beyond the right side of its screenshot, so its exact ending is not available.
- The project list and repo structure show only the visible screen state; they do not assert that other projects, files or folders do not exist.
