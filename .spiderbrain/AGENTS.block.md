<!-- spiderbrain:start v=1 fp=8a5583479440c222 commit=unknown -->
## Repo understanding (SpiderBrain)

This repo carries a committed brain in `.spiderbrain/`: a deterministic, source-free map of its
structure, dependencies, and blast radius (4628 files, 1084 edges). Consult it before
reading files, to know what matters and what a change reaches.

Fastest use (an MCP server for this repo, no SpiderBrain install, no account):
    npx spiderbrain mcp
One-off:
    npx spiderbrain blast <path>     # what a change to <path> reaches
    npx spiderbrain keystones        # the load-bearing files

Keystones (top by reach, precomputed so you get value without installing anything):
- spiderbrain-engine/core/lib/ingest/provenance.mjs  (reaches 54 files)
- spiderbrain-app/src/graph/types.ts  (reaches 47 files)
- spiderbrain-app/src/auth/supabase.ts  (reaches 43 files)
- spiderbrain-app/src/workbench/registry.ts  (reaches 35 files)
- spiderbrain-engine/core/lib/decision/signing.mjs  (reaches 35 files)
- spiderbrain-engine/core/lib/decision/identity.mjs  (reaches 34 files)
- spiderbrain-engine/server/supabase.mjs  (reaches 34 files)
- spiderbrain-app/src/canvas/diagram.ts  (reaches 30 files)

The why (decisions, reasoning, always-fresh scores) is the cloud layer. Set SPIDERBRAIN_API_KEY
(get one at https://spiderbrain.ai/dashboard?tab=keys) and any command above also returns fresh
scores, semantic search, and `why <path>` (the decision behind a file).

Deterministic: regenerates byte-identically from commit unknown (fingerprint 8a5583479440c222). Do not hand-edit between the markers.
<!-- spiderbrain:end -->
