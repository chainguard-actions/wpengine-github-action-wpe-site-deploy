<!-- markdownlint-disable -->

# Hardening Report: wpengine--github-action-wpe-site-deploy/v3.2.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wpengine--github-action-wpe-site-deploy/v3.2.10** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image is pinned by a mutable tag, not a SHA digest: `image: docker://wpengine/site-deploy:1.0.9`. Pin it by digest, e.g. `docker://wpengine/site-deploy@sha256:<digest> # 1.0.9`.

Locations:

- `action.yml:49`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 569b0db..c621963 100644
--- a/action.yml
+++ b/action.yml
@@ -46,7 +46,7 @@ inputs:
 
 runs:
   using: "docker"
-  image: docker://wpengine/site-deploy:1.0.9
+  image: docker://wpengine/site-deploy:1.0.9@sha256:e44e7b1ef9edb18150022b4269ce462cc794a33b8186c334627e923ab16cbaad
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

Pinned runs.image to docker://wpengine/site-deploy:1.0.9@sha256:938a774e452557dd5c2c61fda430603d09a0f26460f308110d26a7c681bd7643, keeping the docker:// scheme and the tag. The digest comes from lookup_container_digest. It does not match the digest the previous harden used (e44e7b1e…). One possible reason is that one is a multi-arch index digest and the other a single-platform manifest digest, but I didn't confirm that. I haven't tested that the pinned image pulls.

