<!-- markdownlint-disable -->

# Hardening Report: wpengine--github-action-wpe-site-deploy/v4.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wpengine--github-action-wpe-site-deploy/v4.0.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This Docker action points runs.image at a mutable tag instead of a SHA256 digest: `image: docker://wpengine/site-deploy:2.0.0`. Whoever controls that tag can change the image the action runs. Pin it as `docker://wpengine/site-deploy@sha256:<digest> # 2.0.0`.

Locations:

- `action.yml:42`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://wpengine/site-deploy:2.0.0@sha256:99f8d989d0199a372de1736bfdf9160924ca6c64d0477b1d04bf94d421503ab4 (digest resolved via registry), keeping the docker:// scheme and the tag inline.

