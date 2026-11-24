# AGENTS.md — kiegroup-rhpam-7-openshift-image

Actionable instructions for an AI agent working in the `kiegroup-rhpam-7-openshift-image` repository (BAMOE v8 container images, derived from `jboss-container-images/rhpam-7-openshift-image`).
Read this file before making or suggesting any change.

> Sections marked **(shared)** follow the common v8 repo template. Sections marked **(repo-specific)** describe this repo only.
> This repo is a **CEKit container-image packaging repo**, not a Maven repo. The shared Maven/Jakarta/Java rules from the v8 template do not apply to it and are replaced below.

---

## Start with the wiki (shared)

At the start of each task, check `_context/wiki/index.md` to decide whether wiki context is needed.
Do not read the wiki in full. Use the index and follow links only when relevant to the task.

---

## Repository purpose (repo-specific)

Holds the [CEKit](https://cekit.io/) image descriptors (`image.yaml`, overrides, OSBS files) used to build the seven BAMOE / RHPAM container images for OpenShift. It does not contain product source code. The product binaries and launch scripts come from external CEKit module repositories referenced by the descriptors.

- **Repo type:** packaging (container image descriptors)
- **Origin:** `Athira77/kiegroup-rhpam-7-openshift-image` on `github.ibm.com` (current `origin`), derived from open-source `jboss-container-images/rhpam-7-openshift-image`.
- **Primary outputs:** container images (`ibm-bamoe/bamoe-*-rhel9` on `8.1.x-blue`; `rhpam-7/rhpam-*-rhel8` on `main`), the image stream definition YAML, and quickstart/JDBC example material.

---

## Branches and what each one contains (repo-specific)

| Branch | Content |
|--------|---------|
| `main` | Upstream **RHPAM 7.14** stream. Names `rhpam-7/rhpam-*-rhel8`, version `7.14.0`, base `ubi8`, Maven 3.8, `rhpam-7-*` modules, `rhpam714-image-streams.yaml`, deprecated OpenShift `templates/`. |
| `8.1.x-blue` | **BAMOE 8** stream (the branch name says 8.1, but the descriptors, image streams and tag overrides still say `8.0.9` / `8.0`; check with the user whether a bump to 8.1 is expected). Names `ibm-bamoe/bamoe-*-rhel9`, version `8.0.9`, base `ubi9`, Maven 3.9, `ibm-bamoe-8-*` modules, `ibm-bamoe8-image-streams.yaml`. `templates/` removed; `contrib/` moved to repo root. |
| `7.13.x-blue`, `7.13.x-blue-next` | Older maintenance streams. |
| `create_agent.md` | Branch carrying this file; currently at the same commit as `origin/8.1.x-blue`. |

**Confirm the target branch with the user before editing.** BAMOE work normally belongs on `8.1.x-blue`, not `main`. Do not port changes between the two without being asked, because the module names, versions and base images differ.

---

## Platform baseline (repo-specific)

| Item | `main` (RHPAM 7.14) | `8.1.x-blue` (BAMOE 8.0.9) |
|------|---------------------|----------------------------|
| Base image | `registry.redhat.io/ubi8/ubi-minimal` | `registry.redhat.io/ubi9/ubi-minimal` |
| JDK module | `jboss.container.openjdk.jdk` 11 | `jboss.container.openjdk.jdk` 11 |
| Maven module | `jboss.container.maven.38.bash` 3.8 | `jboss.container.maven.39.bash` 3.9 |
| App server module | `eap-74-latest` (JBoss EAP 7.4) | `eap-74-latest` (JBoss EAP 7.4) |
| SSO adapters | `os-eap7-sso-adapters` `7.5.0-kie` | `os-eap7-sso-adapters` `7.6.12-kie` |
| Package manager | `microdnf` | `microdnf` |
| Container user | `185` | `185` |
| Build tool | CEKit 3.8+ (`--redhat`), Docker | same |

Verify against the `image.yaml` on the branch you are editing. Do not assume these values carry across branches.

---

## Repo facts (repo-specific)

| Item | Value |
|------|-------|
| Own version | `7.14.0` on `main`; `8.0.9` on `8.1.x-blue` (set in each `*/image.yaml`) |
| Parent POM | none (no Maven build) |
| Root packaging | none (YAML descriptors and scripts) |
| Uses GWT / Errai | no |
| Uses Node / frontend build | no |
| `.mvn/extensions.xml` (takari) | no |
| `.ci/` build-chain config | no. CI is `.circleci/config.yml` |
| Migration notes | none (`jakarta_migration_docs/` does not exist here) |
| Python tooling | `scripts/update-version.py` (needs `ruamel.yaml`) |

---

## Directory structure (repo-specific)

Layout on `main` (the `8.1.x-blue` differences are listed below the tree):

```
kiegroup-rhpam-7-openshift-image/
├── Makefile                          # cekit build/test wrapper, list-images, generate_adocs
├── README.md
├── CONTRIBUTING.md                   # DCO sign-off requirement
├── .circleci/config.yml              # template + cekit image.yaml validation
├── .github/                          # PR template, bot files (labels, reviewers, comments)
├── businesscentral/                  # Business Central image
├── businesscentral-monitoring/       # Business Central Monitoring image
├── controller/                       # Controller image
├── dashbuilder/                      # Dashbuilder image
├── kieserver/                        # KIE Server image
├── process-migration/                # Process Instance Migration image
├── smartrouter/                      # Smart Router image
│   └── (each of the 7 image dirs contains:)
│       ├── image.yaml                # main CEKit descriptor: labels, envs, modules, packages, osbs, run
│       ├── branch-overrides.yaml     # module repo refs for current-branch builds
│       ├── tag-overrides.yaml        # fixed tags for rebuilds / CVE respins
│       ├── artifact-overrides.yaml   # plain-artifact replacement (not in process-migration, smartrouter)
│       ├── container.yaml            # OSBS config
│       ├── content_sets.yml          # yum/dnf repos for package install
│       ├── osbs-extra/gating.yaml    # OSBS gating (not in process-migration)
│       └── README.adoc
├── scripts/                          # check-image-version.sh, update-version.py, generate-adocs.sh
├── quickstarts/                      # hello-rules, hello-rules-multi-module, library-process, post-configure-example, router-ext (Maven samples)
├── templates/                        # deprecated OpenShift templates (process/, decision/, docs/, contrib/jdbc/)
├── rhpam714-image-streams.yaml       # image stream definitions (main only)
├── example-app-secret-template.yaml
└── example-credentials.yaml
```

On `8.1.x-blue`: `templates/` is gone, `contrib/jdbc/` sits at the repo root, and the image stream file is `ibm-bamoe8-image-streams.yaml`.

---

## Position in the build chain (repo-specific)

This repo is **not** part of the Maven `build-chain` described in the v8 template. It does not consume or publish Maven artifacts.

Images are assembled by CEKit from these external module repositories, pinned in each `*/branch-overrides.yaml` and `*/tag-overrides.yaml` (and given a floating default in `image.yaml`):

| Module repo | Provides |
|-------------|----------|
| `jboss-openshift/cct_module` | core modules (s2i, maven, jolokia) |
| `jboss-container-images/jboss-eap-modules` | EAP configuration modules (datasources, base config) |
| `jboss-container-images/jboss-eap-7-image` | EAP install modules |
| `wildfly/wildfly-cekit-modules` | WildFly launch/config modules |
| `jboss-container-images/rhpam-7-image` | product binaries modules (`rhpam-7-*` on `main`, `ibm-bamoe-8-*` on `8.1.x-blue`) |
| `jboss-container-images/jboss-kie-modules` | KIE configuration/launch modules |

- Upstream: the six repos above. Their `ref` values decide what ends up in the image.
- Downstream: OSBS builds (`osbs.repository` in each `image.yaml`), the image streams YAML, and the operator that deploys these images.

Changing a module `ref`, an installed module name/version, or an environment variable name can change the behaviour of the built image in ways this repo cannot test on its own. Treat those as cross-repo changes.

---

## Build and test (repo-specific)

Requires CEKit 3.8+, Docker (`BUILD_ENGINE`, default `docker`) and the Red Hat build setup implied by `--redhat`. Run from the repo root.

```bash
# List images
make list-images

# Build and test every image (slow; needs network access to module repos)
make

# Build only / test only
make ignore_test=true
make ignore_build=true

# One image
make image image_name=kieserver
make image image_name=kieserver ignore_test=true
make image image_name=kieserver ignore_build=true

# Use a different overrides file (must exist inside each image dir)
make OVERRIDES=tag-overrides.yaml image_name=kieserver

# Regenerate template docs from jboss-kie-modules (main branch only; needs python and git clone access)
make generate_adocs branch=7.14.x
```

Underlying commands (from [`Makefile`](Makefile)):

```bash
cekit --descriptor=<image>/image.yaml -v --redhat build --overrides-file <image>/branch-overrides.yaml docker
cekit --descriptor=<image>/image.yaml -v --redhat test  --overrides-file <image>/branch-overrides.yaml behave
```

CI ([`.circleci/config.yml`](.circleci/config.yml)) does **not** build images. It runs two validations:
- `cekit-image-validator-runner <image>/` for each of the 7 image directories.
- `openshift-template-validator` on the image streams file (and on `templates/process` and `templates/decision` on `main`).

Version check on a built image: `bash scripts/check-image-version.sh <component-image> <kie-version>` (needs `PROD_VERSION` set and `ENGINE`, default `podman`).

Version bump: `python3 scripts/update-version.py -v X.YY.Z` (dry run) then add `--confirm`. The script's version regexes and image directory list are hard-coded for the 7.x stream; review its diff carefully before keeping it, especially on `8.1.x-blue`.

Rules:
- A full image build was not verified when this file was written. Do not claim an image builds or passes behave tests unless you ran it and saw the result.
- If you cannot run CEKit/Docker, say so and limit validation to YAML syntax and the CI validators you can run.
- Report exactly which commands were run and their result.

---

## Before making any change

1. **Confirm the branch** (`main` = RHPAM 7.14, `8.1.x-blue` = BAMOE 8). See the branch table above.
2. **Read the `image.yaml` and the overrides file** of the image you will touch. Do not guess module names, versions or env var names.
3. **Check consistency across the seven images.** Most changes (JDK, Maven, EAP, SSO adapter versions, module refs, `content_sets.yml`) must be applied to every affected image. Compare with `grep -rn` across `*/image.yaml` and `*/*-overrides.yaml`.
4. **Check the three places a module ref lives:** `image.yaml`, `branch-overrides.yaml` and `tag-overrides.yaml`. They are meant to differ (floating vs. pinned), but a rename must be applied to all.
5. **Check version metadata** that must move together: `version`, labels (`io.k8s.display-name`, `io.k8s.description`), `osbs.repository.name/branch`, image stream YAML.

---

## Code rules (repo-specific)

- **Minimal diff.** This repo tracks upstream `jboss-container-images/rhpam-7-openshift-image`. Keep changes small and local so future merges stay easy. Do not reformat YAML, reorder keys or rename unrelated entries.
- **Match existing style** of the file being edited (2-space YAML indent, quoting style, key order, comments).
- **Do not hand-edit `tag-overrides.yaml`** to point at a branch or floating ref. Tags there must be fixed, reproducible refs.
- **Do not hard-code credentials, tokens or private registry URLs.** `example-credentials.yaml` and `example-app-secret-template.yaml` are examples only.
- **Environment variables in `image.yaml` are public contract.** Each `envs` entry needs a `name`; add `description` and `example` as neighbours do. Do not rename or remove one without checking the consuming modules in `jboss-kie-modules`.
- **Do not add `javax.*`/`jakarta.*` or Java source concerns here.** Quickstarts under `quickstarts/` are the only Java/Maven code; leave them alone unless the task is about them.
- **Deprecated content.** `templates/` is deprecated (README). Do not extend it with new features.
- **Docs.** `templates/docs/` is generated by `make generate_adocs`; do not edit it by hand.
- **No noisy or secret-leaking output** in scripts under `scripts/`.

---

## Git, branches, and PRs (repo-specific)

- Work on a branch from the correct base (`8.1.x-blue` for BAMOE 8). Check `git remote -v`; at the time of writing only `origin` (`github.ibm.com/Athira77/...`) is configured.
- Commit message follows existing history: `[<JIRA-KEY>] - <short summary>`, e.g. `[RHPAM-4721_4770] - update cct_module tag`, `[KIECLOUD-734] - ...`. Merge commits on `8.1.x-blue` look like `Merge 8.0.9.cr5 next (#768)`. Use the Jira key the user gives you. Do not invent one.
- **DCO is required** ([`CONTRIBUTING.md`](CONTRIBUTING.md)): every commit must carry `Signed-off-by: Name <email>`. Use `git commit -s`.
- PR checklist is in [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md): title `[RHPAM-XYZ] Subject`, Jira link, description, single-ticket scope, formatted commits, DCO sign-off.
- Reviewer and label automation lives in `.github/bot-files/`. Do not edit it unless the task is about it.
- Never force-push or rewrite history on a shared branch unless the user asks.

---

## Files not to edit or commit (repo-specific)

| Path / pattern | Why |
|----------------|-----|
| `*/output/`, `*/results/`, `target/`, `*.war`, `*.jar`, `deployments/` | Build or test output (already in `.gitignore`) |
| `my*.yaml`, `my*.yml`, `my*.json` | Local scratch overrides (ignored by `.gitignore`) |
| `.idea/`, `.project`, `.classpath`, `.settings/`, `*.iml`, `.DS_Store`, `venv/` | IDE / local env |
| `templates/docs/**` | Generated by `make generate_adocs` |
| `templates/contrib/jdbc/cekit/modules/kie-custom-jdbc-driver/added/{module.xml,install.properties}`, `.../module.yaml`, `templates/contrib/jdbc/cekit/db-overrides.yaml` | Generated, ignored by `.gitignore` |
| `LICENSE` | Do not modify |
| Credentials, tokens, registry pull secrets | Never write secrets into any file or log |

---

## Repo-specific cautions (repo-specific)

- **Two streams in one repo.** The same file name (`kieserver/image.yaml`) means different products on `main` and `8.1.x-blue`. Always state which branch a change is for.
- **Module `ref` drift.** `image.yaml` uses floating refs (`0.39.x`, `7.4.x`, `eap74-dev`, `main`). `branch-overrides.yaml` and `tag-overrides.yaml` use specific refs (e.g. `cct_module` `0.39.8`, `jboss-eap-modules` `EAP_7412_CR3` on `main`; `0.39.9` and `EAP_7424_CR1` on `8.1.x-blue`). Update overrides when you intend to change what gets built.
- **`rhpam-7-image` ref on `8.1.x-blue` overrides** is `7.13.x-blue` and `jboss-kie-modules` is `7.13.x-blue` in `kieserver/branch-overrides.yaml`. Check this is intended before changing it; it is non-obvious.
- **`process-migration` and `smartrouter`** do not install EAP, Maven or the SSO adapters. Do not copy EAP-related changes into them.
- **`dashbuilder`** installs `jboss.container.jolokia.bash` but not the Maven module; do not assume it matches `kieserver`.
- **Hard-coded `rhpam714` names** appear in `.circleci/config.yml`, the image stream file and templates on `main`. Renaming the version or stream means touching all of them.
- **`scripts/check-image-version.sh`** has per-component logic (WAR manifest, `build.metadata`, smart-router jar, quarkus jar). A new image or a layout change needs a script update.
- **OSBS**: `container.yaml`, `content_sets.yml`, `osbs-extra/gating.yaml` and `osbs.repository` are consumed by the downstream OSBS build. Mistakes show up only after a release build.
- **Quickstarts** are standalone Maven projects (`quickstarts/*/pom.xml`). They are not built by `make` or CI.

---

## Explain changes (shared)

Always explain **what** is being changed and **why**. Do not change files silently.
Flag side effects on other images, branches or module repos explicitly.

---

## Validation before raising a PR (repo-specific)

- [ ] Change is minimal and traces directly to the task
- [ ] Correct base branch (`main` vs `8.1.x-blue`) confirmed
- [ ] Change applied consistently to every affected image directory (or deliberately limited to one, with the reason stated)
- [ ] `image.yaml`, `branch-overrides.yaml`, `tag-overrides.yaml` and image stream file are consistent with each other
- [ ] YAML is valid and passes `cekit-image-validator-runner <image>/` where available
- [ ] Image stream file validated with `openshift-template-validator` where available
- [ ] `make image image_name=<image>` run for the changed image, or the reason it was not run is stated
- [ ] No build output, IDE files, scratch overrides, or secrets staged (`git status` checked)
- [ ] Commit message uses the Jira key, and every commit has `Signed-off-by` (`git commit -s`)
- [ ] PR template checklist completed

---

## Update the wiki (shared)

After completing a task, offer to update `_context/wiki/` if the task produced durable knowledge (non-obvious behaviour, build quirks, architecture decisions, recurring errors). Wait for user approval before writing.
