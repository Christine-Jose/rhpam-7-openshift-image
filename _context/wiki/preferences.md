# Working Preferences — kiegroup-rhpam-7-openshift-image

## Explanation and reasoning

Always explain **what** is being changed and **why** before or alongside making changes.
Do not make changes silently. Prefer clear, concrete explanations over jargon; format (bullets, tables, prose) is secondary.

## Before making any change

1. **Confirm the branch.** `main` is RHPAM 7.14 (ubi8, Maven 3.8). `8.1.x-blue` is BAMOE 8.0.9 (ubi9, Maven 3.9). BAMOE work normally targets `8.1.x-blue`.
2. **Read the target image's `image.yaml` and overrides files** — do not speculate about module names, versions or env vars.
3. **Check all seven images.** Decide whether the change belongs in one image or all of them: `businesscentral`, `businesscentral-monitoring`, `controller`, `dashbuilder`, `kieserver`, `process-migration`, `smartrouter`.
4. **Assess cross-repo impact.** Module repos (`cct_module`, `jboss-eap-modules`, `jboss-eap-7-image`, `wildfly-cekit-modules`, `rhpam-7-image`, `jboss-kie-modules`) define what is inside the image. Changing a ref or env var name can affect them.

## Validation approach

- **Validate what you changed.** At minimum check YAML validity and, where available, run `cekit-image-validator-runner <image>/` (as CI does). Build with `make image image_name=<image> ignore_test=true` when CEKit and Docker are available.
- **Report honestly.** State exactly which commands were run and their result. Do not claim an image builds or passes behave tests unless you ran it.
- **Do not hide failures.** Never skip a validator, remove a test, or loosen a check just to get green. If a failure is pre-existing or environmental (network, registry access, missing CEKit), say so.
- **Align with existing patterns.** Match the style and structure of the file being edited. Do not introduce new patterns without a clear reason.

## Code standards

- Keep diffs minimal and local — this repo tracks upstream `rhpam-7-openshift-image`.
- Keep the seven images consistent with one another unless the difference is deliberate.
- `tag-overrides.yaml` must use fixed tags only.
- No secrets, tokens, pull secrets or private registry credentials in code, config or logs.

## Sensitive areas

Treat with extra care and call out any change to:
- Module repository `ref` values in `image.yaml`, `branch-overrides.yaml`, `tag-overrides.yaml`
- Installed module names and versions (`eap-74-latest`, `os-eap7-sso-adapters`, `jboss.container.maven.*`, `ibm-bamoe-8-*` / `rhpam-7-*`)
- Environment variable names in `envs` (public contract with the launch modules)
- `container.yaml`, `content_sets.yml`, `osbs-extra/gating.yaml`, `osbs.repository` (consumed by OSBS release builds)
- Image stream YAML (`rhpam714-image-streams.yaml` on `main`, `ibm-bamoe8-image-streams.yaml` on `8.1.x-blue`)
- `.circleci/config.yml`, `scripts/check-image-version.sh`, `scripts/update-version.py`
- Version labels and the `version` field in each `image.yaml`

## PR workflow

Branch from the correct base. Commit as `[<JIRA-KEY>] - <summary>` using the key the user supplies (history uses `RHPAM-`, `KIECLOUD-` keys). Every commit needs a DCO sign-off: `git commit -s`.
Open PRs using `.github/PULL_REQUEST_TEMPLATE.md` (title `[RHPAM-XYZ] Subject`, Jira link, description, single-ticket scope).

## AI interaction

- **Always read before suggesting.**
- **Flag side effects** on other images, branches or module repos explicitly.
- **Keep changes minimal.** Do not refactor surrounding YAML unless asked.
- **Ask before** large or cross-image changes, porting between `main` and `8.1.x-blue`, deleting files, or rewriting history.
- **Wiki updates need approval.** Offer them after a task; write only once the user agrees.
