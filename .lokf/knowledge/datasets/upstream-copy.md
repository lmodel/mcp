---
type: Dataset
id: https://w3id.org/lmodel/mcp/knowledge/datasets/upstream-copy
genre: reference
title: The copy of the upstream
description: "`upstream/`: MCP 2026-07-28's schema.json, schema.ts, 131 examples and the repository's LICENSE, unchanged and pinned by git object hash in `scripts/upstream_pins.tsv`."
resource: upstream
derivedFrom:
  - https://w3id.org/lmodel/mcp/knowledge/references/mcp-specification
sources:
  - id: notice
    resource: NOTICE
    title: Model Context Protocol
    excerpt: "schema/2026-07-28/examples/ (131 files) as the default branch holds them at commit 2bbace5: those of the tag 2026-07-28, commit 5f5440b, with MCP's corrections since."
  - id: test_upstream.py
    resource: tests/test_upstream.py
    title: test_upstream_holds_only_the_pinned_files
    excerpt: assert len(found) == 134
  - resource: scripts/upstream_pins.tsv
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:22:30Z"
status: draft
---

# The copy of the upstream

The files are copied whole and unchanged from commit `2bbace5`, the default branch's holding of the tag `2026-07-28`, commit `5f5440b`, with MCP's corrections since.[^notice]

The folder holds exactly the pinned files, 134 of them, and each matches its pinned hash.[^test_upstream.py]

[^notice]: NOTICE, Model Context Protocol
[^test_upstream.py]: tests/test_upstream.py, test_upstream_holds_only_the_pinned_files
