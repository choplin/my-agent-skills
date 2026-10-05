---
name: showcase-pen-annotate
description: >-
  Creates or continues an editable annotation composition in a local pen.dev
  `.pen` file through Pencil MCP tools, hands it to a person for visual
  adjustment, then re-inspects and exports the verified result. For stills
  needing agent-writable layers under repository-adjacent version control.
user-invocable: false
metadata:
  description-role: documentation
---

# Annotate a showcase still in pen.dev

Use a `.pen` file as the local shared artifact between the agent and human editor. Keep the captured screenshot as an unchanged base node and express arrows, labels, highlights, comparison panels, backgrounds, and framing as separate editable nodes.

Access `.pen` contents only through Pencil MCP tools. The format is encrypted: never parse, inspect, search, or patch a `.pen` file with filesystem text tools. Treat it as an opaque artifact for ordinary file operations such as Git status and commit.

## Establish the artifact contract

Require:

- a clean PNG or JPEG and the proof point that must remain visible;
- the pen.dev desktop app running with the exact target `.pen` file open as its active document, or a request for the user to create or open it and reply when ready;
- an explicit edit brief;
- the final frame name, dimensions or aspect ratio, export format, and output directory.

If the source image is not already on the canvas, ask the user to drag it into pen.dev or paste it from the clipboard, select the imported image, and reply when ready. Do not upload a local screenshot to a public URL or replace it with an AI-generated approximation.

Reject a source with preventable secrets, personal data, notifications, or a wrong product state. Return it for re-capture instead of covering the defect with another node.

## Load Pen design guidance

Once per agent session, before the first Pen design task, call Pencil MCP's
`read_skill` without a path and read its design principles and reference index
in full. Reuse that guidance across later turns in the same session; do not
reload it on every turn. Read it again only in a new agent session or when
Pencil reports that the guidance changed.

Before planning annotation layers, use `read_skill` to load every
design-oriented guide from that index that materially applies to the final
composition. For example, use the slides guide for presentation-like callouts,
comparisons, or process framing and the table guide for tabular comparison.
Use a surface-specific guide when the annotation itself must follow that
surface's visual language. Do not load unrelated guides merely because they
exist.

Treat the applicable Pen guidance as required design constraints. Apply its
principles for clarity, hierarchy, readability, spacing, alignment, contrast,
content density, color, and visual purpose to the edit brief, annotation
layers, and final review. When source fidelity or an explicit user constraint
conflicts with a Pen default, preserve the higher-priority constraint and adapt
the Pen principle rather than silently ignoring it.

Operational references such as `pen-schema.md`, `execute.md`, and `generate.md`
remain mandatory when the corresponding Pencil capability requires them, but
reading those procedural references does not satisfy this design-guidance step.

## Inspect before editing

Pencil MCP can operate only the document currently open in the pen.dev desktop app. After the user's readiness confirmation, call `get_app_state` before any design read or mutation. Verify that its returned file path identifies the expected target `.pen` file. If no editor is available or another file is active, do not issue any further Pencil read or mutation; ask the user to open and activate the expected file, then retry `get_app_state`.

Repeat the desktop-app, active-document, and returned-path checks after resuming in a new session and after every pause in which the user may have switched documents. Keep the verified file path and selection as the editing context. Never infer the target from the current selection, a similar filename, or the previously stored path alone.

When the brief does not define a brand or style direction, list and load a suitable archetype with `get_style` as directed by the MCP-provided skill. Use `execute` with focused `Get` calls to identify the imported source and any existing annotation frame, inspect resolved bounds, and find safe canvas space with `FindEmptySpace`. Do not assume node properties or construct mutations from memory; follow the freshly loaded schema and execution instructions.

## Build editable annotation layers

Create or reuse one frame at the planned output dimensions and use stable names:

- `showcase/final/<shot-name>` for the export frame;
- `showcase/source/<shot-name>` for the screenshot base;
- `showcase/annotation/<number-or-purpose>` for each overlay.

Keep the source node aspect-correct and unchanged. Lock it only when the current schema explicitly supports locking; do not invent a lock property. Otherwise avoid targeting it in later mutations. Place annotations above it as separate nodes. Use layout containers for labels and comparison panels, and explicit coordinates for arrows, highlights, and other overlays tied to source pixels.

When creating a new root frame, use `FindEmptySpace` to place it safely, set `clip: true`, and keep `placeholder: true` while constructing it. Apply small, reviewable `execute` calls, give every created node a human-readable `name`, and preserve the returned node IDs. Remove the placeholder state as soon as the frame is complete. Do not use Pencil image-generation operations, reconstructed UI, object removal, or synthetic content for product evidence.

After a complete annotation pass:

1. use `execute` with `Get` visitors and resolved bounds to check the final frame for structural problems;
2. fix clipping, overlap, or sizing problems;
3. render the smallest meaningful final frame with `TakeScreenshot` for visual verification.

## Hand off to the human editor

Give the user the `.pen` path, final frame name, and numbered edit brief. State which source node must remain unchanged and which annotation nodes are safe to adjust. Ask the user to save the `.pen` file and reply when editing is complete, then pause.

Keep the file path and final frame node ID as the resume handle. Do not infer completion from another open file, the current selection alone, or a similarly named node.

## Recover, verify, and export

After the user reports completion, ask them to leave the exact `.pen` file active in the pen.dev desktop app. Repeat `get_app_state` and verify the returned path before resolving the final frame by stored node ID. Reapply the Pen design guidance already loaded for the session, inspect the frame with focused `Get` calls, check structural problems from resolved bounds, and render it with `TakeScreenshot`.

Confirm:

- the source base remains unchanged and aspect-correct;
- every planned edit remains independently editable;
- annotations are readable and do not obscure the proof point;
- comparison panels preserve scale and alignment unless the brief says otherwise;
- dimensions and visual result match the plan;
- no private, synthetic, unrequested, or misleading content appears.

Use `Export` through `execute` with the exact final frame node ID, requested format, scale, and output directory. Inspect the returned image path outside the `.pen` file, return that image to the session, and report the `.pen` path, frame node ID, export path, dimensions, format, and edits verified.

If verification fails, make only the requested structured correction or give the user a concise follow-up brief, then repeat the handoff.
