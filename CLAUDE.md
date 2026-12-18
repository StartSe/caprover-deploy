# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Documentation-only repo: a `README.md` guide for onboarding a new service onto CapRover deploy via GitHub Actions. There is no application code, build, or test to run here.

## Notes

The example workflow in `README.md` installs the CapRover CLI pinned to a specific version (`npm install -g caprover@X.Y.Z`), not latest — a broken upstream release (`caprover-cli` 2.4.0) once silently broke every deploy using it unpinned. Keep the pin when copying this example into a new repo.

The CapRover panel has 2FA on (APE-3047), so the example deploys with an **App Token** (`caprover deploy --appToken`, enabled per app in the Deployment tab), never with the admin password: password login fails with status 1114. The token only deploys (admin routes such as `appDefinitions/update` reject it with 1106), so env vars are managed in the CapRover panel, not by the workflow. Do not re-add an `update-vars.sh`/`update-envs-prod.sh` step: it needs admin login and sends `appDeployTokenConfig.enabled=false`, which disables the token. With an App Token the CLI does not stream build logs, so a green job only means the upload was accepted.
