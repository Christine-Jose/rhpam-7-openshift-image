# Project Overview — kiegroup-rhpam-7-openshift-image

## What this repo is

A CEKit container-image packaging repo. It contains the descriptors, overrides and OSBS configuration used to build the seven BAMOE / RHPAM OpenShift images, plus the image stream definition and some example material (quickstarts, JDBC driver extension, deprecated templates on `main`). Product binaries and launch logic live in external CEKit module repositories.

Consumers: OSBS/release builds, OpenShift image streams, and the operator that deploys these images.

Source: current `origin` is `github.ibm.com/Athira77/kiegroup-rhpam-7-openshift-image`; open-source origin is `jboss-container-images/rhpam-7-openshift-image`.

## Branches

| Branch | Product | Notes |
|--------|---------|-------|
| `main` | RHPAM 7.14.0 | ubi8, Maven 3.8, `rhpam-7-*` modules, `rhpam714-image-streams.yaml`, deprecated `templates/` still present |
| `8.1.x-blue` | BAMOE 8.0.9 (branch name says 8.1; files not yet bumped) | ubi9, Maven 3.9, `ibm-bamoe-8-*` modules, `ibm-bamoe8-image-streams.yaml`, `templates/` removed, `contrib/` at repo root |
| `7.13.x-blue`, `7.13.x-blue-next` | older streams | maintenance |
| `create_agent.md` | — | carries the agent files; same commit as `origin/8.1.x-blue` |

## Goals in this stream

- Keep the seven image descriptors valid and buildable with CEKit.
- Keep the seven images consistent with each other (JDK, Maven, EAP, SSO adapter versions, module refs).
- Keep the diff from upstream small so future merges stay manageable.

## Repository structure

See the tree in [`AGENTS.md`](../../AGENTS.md#directory-structure-repo-specific). Each image directory has the same set of files:

| File | Role |
|------|------|
| `image.yaml` | main CEKit descriptor (labels, envs, module repos and install list, packages, osbs, run) |
| `branch-overrides.yaml` | module repo refs for building the current branch |
| `tag-overrides.yaml` | fixed tag refs for reproducible rebuilds / CVE respins |
| `artifact-overrides.yaml` | replaces "non-plain" artifacts with plain ones (CI use); not present in `process-migration` or `smartrouter` |
| `container.yaml` | OSBS container config |
| `content_sets.yml` | yum/dnf repositories for package installation |
| `osbs-extra/gating.yaml` | OSBS gating (not in `process-migration`) |
| `README.adoc` | image documentation |

## Key images

| Directory | `main` image name | `8.1.x-blue` image name | Notes |
|-----------|-------------------|--------------------------|-------|
| `businesscentral` | `rhpam-7/rhpam-businesscentral-rhel8` | `ibm-bamoe/bamoe-businesscentral-rhel9` | EAP 7.4, Maven, SSO adapters |
| `businesscentral-monitoring` | `rhpam-7/rhpam-businesscentral-monitoring-rhel8` | `ibm-bamoe/bamoe-businesscentral-monitoring-rhel9` | EAP 7.4, Maven, SSO adapters |
| `controller` | `rhpam-7/rhpam-controller-rhel8` | `ibm-bamoe/bamoe-controller-rhel9` | EAP 7.4, Maven, SSO adapters |
| `dashbuilder` | `rhpam-7/rhpam-dashbuilder-rhel8` | `ibm-bamoe/bamoe-dashbuilder-rhel9` | EAP 7.4, Jolokia, no Maven module |
| `kieserver` | `rhpam-7/rhpam-kieserver-rhel8` | `ibm-bamoe/bamoe-kieserver-rhel9` | EAP 7.4, Maven, SSO adapters, `jboss-kie-db-drivers` |
| `process-migration` | `rhpam-7/rhpam-process-migration-rhel8` | `ibm-bamoe/bamoe-process-migration-rhel9` | no EAP |
| `smartrouter` | `rhpam-7/rhpam-smartrouter-rhel8` | `ibm-bamoe/bamoe-smartrouter-rhel9` | no EAP |

## Position in the build

This repo is not in the Maven `build-chain`. Images are assembled by CEKit from external module repos:

`cct_module`, `jboss-eap-modules`, `jboss-eap-7-image`, `wildfly-cekit-modules`, `rhpam-7-image`, `jboss-kie-modules`.

Their refs are set in `image.yaml` (floating) and the two overrides files (pinned). OSBS repository per image is set in `osbs.repository` (e.g. `containers/rhpam-7-kieserver` on `main`, `containers/ibm-bamoe-kieserver` on `8.1.x-blue`).

## Platform baseline

Base `ubi-minimal` (ubi8 on `main`, ubi9 on `8.1.x-blue`) · OpenJDK module 11 · Maven module 3.8 (`main`) / 3.9 (`8.1.x-blue`) · JBoss EAP 7.4 (`eap-74-latest`) · CEKit 3.8+. Container runs as user `185`, entry `/opt/eap/bin/openshift-launch.sh` for EAP-based images.
Authoritative values are each branch's `*/image.yaml`.

## Build and test specifics

Run from the repo root. Requires CEKit 3.8+ and Docker (`BUILD_ENGINE`).

| Goal | Command |
|------|---------|
| List images | `make list-images` |
| Build and test all | `make` |
| Build all, skip tests | `make ignore_test=true` |
| Test all, skip build | `make ignore_build=true` |
| One image (build + test) | `make image image_name=kieserver` |
| One image, build only | `make image image_name=kieserver ignore_test=true` |
| One image, test only | `make image image_name=kieserver ignore_build=true` |
| Different overrides | `make OVERRIDES=tag-overrides.yaml image_name=kieserver` |
| Regenerate template docs (`main`) | `make generate_adocs branch=7.14.x` |

- Tests use `cekit ... test behave`. No `.feature` files for the product images exist in this repo checkout other than the JDBC ones under `templates/contrib/jdbc/cekit/tests/features/` (`8.1.x-blue`: `contrib/jdbc/cekit/tests/features/`). The product behave tests come from the module repos pulled in during the build.
- CI (CircleCI) only validates: `cekit-image-validator-runner` on every image directory, plus `openshift-template-validator` on the image streams (and on `templates/process` and `templates/decision` on `main`). It does not build images.
- Version check script: `scripts/check-image-version.sh <component-image> <kie-version>` (needs `PROD_VERSION`; engine from `ENGINE`, default `podman`).
- Version bump script: `scripts/update-version.py -v X.YY.Z [--confirm]` (needs `ruamel.yaml`; regexes are written for 7.x versions, review its output).
- Typical full-build time: not recorded.
- Tests known to be skipped, flaky, or environment-dependent: none recorded. A full build was not run when this wiki was written.

## javax → jakarta migration status

Not applicable. This repo has no Java product code and no `jakarta_migration_docs/`. The images run JBoss EAP 7.4 (Java EE / `javax`). Any Jakarta EE 10 / WildFly 35 baseline from the wider v8 source stream is not configured here.

## Known issues and gotchas

- The same file path means different products on `main` and `8.1.x-blue`. Always state the branch.
- `kieserver/branch-overrides.yaml` on `8.1.x-blue` points `rhpam-7-image` and `jboss-kie-modules` at ref `7.13.x-blue`. Confirm intent before changing.
- `README.md` on `main` mentions "5 repositories" but lists six; and links `rhpam-image-streams.yaml` while the file is `rhpam714-image-streams.yaml`. Documentation only.
- `.circleci/config.yml` hard-codes `rhpam714-image-streams.yaml` on `main`.
- `templates/` is deprecated in favour of the Business Automation Operator (README).
- Open Jira keys: none recorded. Recent history uses `RHPAM-4721_4770`, `RHPAM-4762`, `RHPAM-4682`, `KIECLOUD-734`, `KIECLOUD-700`.
