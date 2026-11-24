# Wiki Index — kiegroup-rhpam-7-openshift-image

This wiki captures the context needed to work effectively in this repository.
Check this index at the start of a task and follow only the links relevant to what you are doing.

## Files

| File | What's in it |
|------|--------------|
| [project.md](project.md) | What this repo is, its image directories, branches, external module dependencies, and build/test specifics |
| [preferences.md](preferences.md) | Working standards, AI interaction preferences, and validation approach |

## Quick orientation

`kiegroup-rhpam-7-openshift-image` is a **CEKit container-image packaging repo** for the BAMOE / RHPAM OpenShift images. It is not a Maven repo and is not part of the Maven `build-chain`.
Branch `8.1.x-blue` holds the **BAMOE 8** images (`ibm-bamoe/bamoe-*-rhel9`, 8.0.9). Branch `main` holds the upstream **RHPAM 7.14** images (`rhpam-7/rhpam-*-rhel8`).
Open-source origin is `jboss-container-images/rhpam-7-openshift-image`.

Read [project.md](project.md) for structure and build context.
Read [preferences.md](preferences.md) before suggesting or making changes.
