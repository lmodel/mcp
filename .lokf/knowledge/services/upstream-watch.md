---
type: Service
id: https://w3id.org/lmodel/mcp/knowledge/services/upstream-watch
genre: reference
title: The upstream watch
description: "`scripts/check_upstream_release.py`, run weekly by `.github/workflows/upstream-watch.yaml`: it reports a new MCP tag or version folder, a moved tag, a pinned file changed or a file added, and a changed licence, and opens an issue."
resource: scripts/check_upstream_release.py
about:
  - https://w3id.org/lmodel/mcp/knowledge/datasets/upstream-copy
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:22:30Z"
status: draft
---

# The upstream watch

The script lists MCP's repository through GitHub's API and compares git object hashes, so it downloads no file. It pins MCP 2026-07-28 at commit `2bbace5` on the default branch: the tag's own commit `5f5440b`, with the corrections MCP made to the folder since, reworded descriptions and comments, one example fixed and two added. It also holds the hash of the folder's `schema.mdx`, which `upstream/` leaves out. It reports a new tag or version folder, the tag moving, a further file added, changed or deleted at that commit or on the default branch since, and a changed licence. A failed check opens an issue, or comments on the one already open.
