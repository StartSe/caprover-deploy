# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Documentation-only repo: a `README.md` guide for onboarding a new service onto CapRover deploy via GitHub Actions. There is no application code, build, or test to run here.

## Notes

The example workflow in `README.md` installs the CapRover CLI pinned to a specific version (`npm install -g caprover@X.Y.Z`), not latest — a broken upstream release (`caprover-cli` 2.4.0) once silently broke every deploy using it unpinned. Keep the pin when copying this example into a new repo.
