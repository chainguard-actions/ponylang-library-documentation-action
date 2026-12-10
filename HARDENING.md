<!-- markdownlint-disable -->

# Hardening Report: ponylang--library-documentation-action/0.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ponylang--library-documentation-action/0.3.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image references a mutable tag instead of a SHA digest: `image: docker://ponylang/library-documentation-action:0.3.0`. Pin to an @sha256:<digest>.

Locations:

- `action.yml:20`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ponylang/library-documentation-action:0.3.0@sha256:11d864edfe6b5e18734220989b25399d361b698c41d9ed6a0b9476cec8a1647a, keeping the docker:// scheme and the tag.

