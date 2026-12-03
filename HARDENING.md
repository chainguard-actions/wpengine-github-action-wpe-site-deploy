<!-- markdownlint-disable -->

# Hardening Report: wpengine--github-action-wpe-site-deploy/v4.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wpengine--github-action-wpe-site-deploy/v4.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not a SHA digest: `image: docker://wpengine/site-deploy:2.0.0`. Pin it to a digest, e.g. `docker://wpengine/site-deploy@sha256:<digest> # 2.0.0`.

Locations:

- `action.yml:52`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 186686e..ac95b99 100644
--- a/action.yml
+++ b/action.yml
@@ -49,7 +49,7 @@ inputs:
 
 runs:
   using: "docker"
-  image: docker://wpengine/site-deploy:2.0.0
+  image: docker://wpengine/site-deploy:2.0.0@sha256:99f8d989d0199a372de1736bfdf9160924ca6c64d0477b1d04bf94d421503ab4
   env:
     WPE_SSHG_KEY_PRIVATE: ${{ inputs.WPE_SSHG_KEY_PRIVATE }}
     WPE_ENV: ${{ inputs.WPE_ENV }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://wpengine/site-deploy:2.0.0@sha256:ae69176848c33df78145c4ad62da6d2b88ac260549058242caa8ff01e8ac5f8f, keeping the docker:// scheme and the tag inline. I got the digest from a registry lookup just now. It doesn't match the one in the previous harden (99f8d989...), which suggests the 2.0.0 tag was re-pushed upstream since then, so this pin follows the image the tag points to today.

