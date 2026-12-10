<!-- markdownlint-disable -->

# Hardening Report: ponylang--library-documentation-action/0.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ponylang--library-documentation-action/0.5.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action, and its runs.image points to a mutable image tag instead of a SHA digest: `image: docker://ponylang/library-documentation-action:0.5.0`. Whoever controls that tag can change what it points to. Pin the image by digest instead, e.g. `docker://ponylang/library-documentation-action@sha256:<digest> # 0.5.0`.

Locations:

- `action.yml:20`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ponylang/library-documentation-action:0.5.0@sha256:5bc85c22f9fbc1b48d640a1dcfe815be3fa1a1f6dc136a03b3ae2d43e868f67b (digest from registry lookup), keeping the docker:// scheme and tag inline.

