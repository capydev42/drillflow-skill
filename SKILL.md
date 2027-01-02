---
name: drillflow-diagrams
description: Generate hierarchical, drill-down diagrams as DrillFlow documents — a process or system modelled across several levels, where a node opens into its own sub-diagram. Use when the user asks for a nested/multi-level flowchart, wants to break a step down into sub-steps, or asks for a diagram they can open, edit and share as a link, or asks for a DrillFlow presentation (a talk walked through step by step, drilling into details). Produces Mermaid for import or native JSON, and can publish a read-only link.
---

# Generating DrillFlow diagrams

DrillFlow is a diagram editor whose defining feature is **drill-down**: a node
can own a whole sub-diagram, and the reader navigates *into* it as its own
canvas, with breadcrumbs and a tree, to any depth. That is what this skill is
for — if the diagram is flat, plain Mermaid in the reply is a better answer than
this skill.

Canonical format reference: <https://drillflow.de/en/format/>
JSON Schema: <https://drillflow.de/schema/drillflow-document.schema.json>

## Choose a path

**Mermaid (default).** Write a `flowchart`, put each level in a `subgraph`, and
let DrillFlow's importer turn every subgraph into a real subflow. Ids, sizes and
layout are handled for you. Use this unless you need something below.

**Native JSON.** Required for colours, layers, rotation, waypoints, notes,
images or freehand ink, and for publishing a link directly. Lossless.

**If the user asked for a link, you must use JSON.** Publishing takes a
DrillFlow document, and the Mermaid importer runs only in the user's browser —
so Mermaid always ends with them pasting it in themselves. Answer with Mermaid
when they want a diagram to look over; answer with JSON when they want something
they can open or send.

## Path 1 — Mermaid

```
flowchart TD
  A[Take order] --> B{In stock?}
  B -->|yes| C[Ship]
  B -->|no| D[Backorder]

  subgraph A[Take order]
    A1[Check customer] --> A2[Validate items]
  end

  subgraph C[Ship]
    C1[Pick] --> C2[Pack] --> C3[Hand to carrier]
  end
```

Each `subgraph` becomes a node in the parent diagram that owns a sub-diagram.
Nest them as deep as the subject deserves. If a subgraph id was already used as
a plain node, that node is promoted into the container rather than duplicated —
which is why `A[Take order]` above appears both as a step and as a subgraph.

Tell the user to import it with **☰ menu → Import → Mermaid…** at
<https://app.drillflow.de> (paste, or open a `.mmd` file).

### Constraints that actually bite

- Node ids must match `[A-Za-z0-9_]+`. No hyphens, dots, spaces or accents —
  put those in the label.
- Shapes: `[(x)]` becomes a database cylinder, `{{x}}` a hexagon and `[/x/]` an
  input/output parallelogram; `((x))` a circle; `{x}` a diamond. `[x]` `(x)`
  `([x])` `[[x]]` `[\x\]` `>x]` all become a rectangle. There is no separate
  stadium shape, and no Mermaid bracket for a person, document or cloud — use
  Path 2 for those.
- **You cannot produce a dashed edge.** A connector containing `.` is dotted;
  everything else, including `==>`, is solid.
- `style`, `classDef`, `class` and `click` are ignored — **no colours or links
  survive the import**. If the user asked for colour, use Path 2.
- An edge between two different subgraphs is lifted to the nearest diagram
  containing both, or dropped if there isn't one. Keep edges within a level and
  connect *containers* to each other, not their innards.
- Not understood: `~~~`, edge ids (`e1@-->`), `A@{ shape: … }`, animations.

## Path 2 — native JSON

Read the format reference first. The shape, in one breath: one JSON object with
`id`, `title`, `rootDiagramId`, `createdAt`, `updatedAt` (epoch **milliseconds**)
and a flat `diagrams` map; each diagram has `id`, `title`, `nodes`, `edges`; a
node has `id`, `type`, `label` — and optionally `x`/`y`, which you can leave
out entirely (see the rules below). Hierarchy is two references, both required:

```json
{ "id": "n1", "type": "rect", "label": "Take order", "x": 0, "y": 0, "childDiagramId": "d2" }
```
```json
{ "id": "d2", "title": "Take order", "parentNodeId": "n1", "nodes": [], "edges": [] }
```

`examples/minimal.json` in this skill is a complete two-level document to copy.

### Rules to hold in mind while writing

- `diagrams` is a **flat map**. Nesting is by reference; never nest the JSON.
- Node ids are unique **within their diagram**, not globally.
- **Both endpoints of an edge must be in the same diagram.** There are no
  cross-diagram edges.
- Omit `anchorDeg` — edges float and re-attach themselves correctly. That is
  what you want. (`anchorRel` exists for one thing only: pointing at a spot
  *inside* an `image`. You will not need it either.)
- `text` and `pin` nodes cannot own a subflow.
- **One edge per pair and direction, unless they carry different things.** If
  several flows run from A to B, write one edge or label each with what it
  carries. When you leave `x`/`y` out, identical arrows are drawn as one and an
  unlabelled `A → B` plus `B → A` as one two-way arrow — write
  `"arrowType": "bidirectional"` yourself, or label each direction.
- **Leave `x`/`y` out and DrillFlow arranges the diagram for you**, top-down,
  following your edges — the same layout an imported Mermaid flowchart gets.
  Prefer this: you know the structure, and the geometry is the one part you
  cannot check from where you are. All or nothing per diagram, though: position
  every node of a diagram or none of them, or it is rejected.
  Place things yourself only when the arrangement carries meaning — swimlanes, a
  deliberate reading order. Then `x`/`y` are top-left corners in px, y downward,
  with roughly 80 px between rows and 48 px between siblings.
  The layout orders each row to keep related branches together and routes long
  edges around the shapes they pass, but it minimises crossings rather than
  promising none — a densely cross-linked diagram may still show a few.
- **Omit `w`/`h` and DrillFlow sizes each shape to its own label**, corners
  included. Prefer this for the same reason you leave `x`/`y` out: you cannot
  see your output, so a size you guessed is a size nobody checked. (Sizes only
  fall back to the flat defaults — rect 140×60, circle/diamond 100×100, text
  140×40, image 200×150 — when there is no label to measure.)
- If you *do* set them, remember a `diamond` needs **twice** the text block on
  both axes and a `circle` about **1.4×**: a question that fits a 140×60 rect
  hangs out of a 100×100 diamond at the top and bottom. Size decision nodes
  generously or leave them unsized.
- Node `lineStyle` allows `double`/`none`; edge `lineStyle` does not.
- **A `rect` can be drawn as something else** with `"shape"`: `person`,
  `component`, `cylinder` (a database), `queue`, `browser` (a web app),
  `mobile`, `document`, `folder`, `note`, `cloud`, `hexagon`, `parallelogram`
  (input/output). It stays a rect in every other way — it can own a subflow,
  take ports, be arranged. Use it where the notation has a symbol (C4 people
  and databases, flowchart documents and I/O); leave it off for plain steps.
- **Show what crosses a subflow's boundary with ports.** Give the parent-level
  edge an `id`; inside the subflow add a `circle` node with
  `"portOf": "<that edge id>"` (no `x`/`y`/`w`/`h`) and an edge from it to the
  step that receives the input (or from the step to the port, for an output);
  set `"showPorts": true` on the subflow. ONE port per neighbour and direction:
  two parent edges from the same node share one port (name either edge). DrillFlow places ports at the edge of
  the level. Without them a reader drilling in cannot see where the arrows from
  above go. Leave ports out of any summary you write — they are the boundary
  showing through, not steps — and copy existing ones through untouched.
- **Boxes inside boxes: write `in`.** To show a "Host system" holding a
  "Sandbox" holding the agent, give each inner node `"in": "<id of the node
  that holds it>"` — same diagram, chain it for deeper nesting. Leave
  `x`/`y` out and DrillFlow lays the members out inside their frame and grows
  the frame around them, label on top. Arrows may cross a frame's border. Do
  NOT fake nesting by drawing a big box behind smaller ones with coordinates:
  Arrange cannot keep that together, and without coordinates it cannot be
  said at all. A frame is on the same level; a subflow (`childDiagramId`) is
  another level the reader drills into — use a frame for "lies inside", a
  subflow for "is made of, in detail".
- **A URL in a label is a link.** Write the address into the `label`
  (`https://…`, `www.…`) and readers can click it. To put a link on other
  text — `Ticket 123` pointing at the tracker — add a run:
  `"labelRuns": [{ "start": 0, "end": 10, "href": "https://…" }]`. Only
  `https`, `http` and `mailto` are accepted.
- Image `src` must be an inline `data:image/…` URI; a remote URL is rejected,
  as is any colour containing `url(...)`.

### Validate before you hand it over

Check against the JSON Schema if you can run a validator. Otherwise walk this
list — the editor refuses the whole document on the first failure. (It does
complete a few omissions rather than refuse them — an edge's `id`, a node's
`type` and `label`, the titles — and `POST /api/doc` returns them in a
`warnings` array. Write them anyway: the ones below are not on that list.)

1. `diagrams[rootDiagramId]` exists.
2. Every `childDiagramId` is a key of `diagrams`, and that diagram's
   `parentNodeId` names the owning node.
3. Every edge's `from.nodeId` and `to.nodeId` exist **in that same diagram**.
   (An endpoint naming a node that is not there is dropped with the edge rather
   than refused — but a diagram missing the arrows you meant to draw is still a
   diagram you got wrong.)
4. Node ids are unique per diagram. Within one diagram, either every node
   has numeric `x` and `y`, or none does — never a mix.
5. `draw` nodes have at least one ink point; `image` nodes have a
   `data:image/…` src.
6. Every `layerId` names a layer of the same diagram, and an edge's layer is not
   earlier than its endpoints'.
7. `createdAt`/`updatedAt` are milliseconds.

## Making a presentation

When the user asks for a **presentation** ("a DrillFlow presentation about X",
"slides", "a walkthrough I can present"), build a normal document with the
rules below and the native JSON path — Mermaid carries no speaker notes. Every
DrillFlow document can be presented: the reader presses **▶ Present** and the
talk walks through it one shape at a time, and a shape that owns a subflow is
followed by the steps inside it. **Drilling in is turning the page.**

- **A level is a slide.** One idea per level, **three to seven** steps. Put the
  details one level down in subflows instead of a crowded level.
- **Short labels, sentences in `notes`.** The label is what the audience reads
  on the shape (a few words); what the presenter says goes into the node's
  `notes`.
- **Tell the story along the arrows.** The automatic order is: a frame before
  what it encloses, then top to bottom and left to right, and every chain of
  connections in one piece. When that is not the order of your story, write it:
  `"presentOrder": ["id1", "id2", …]` on the diagram (that level's node ids).
- **Show things together.** A list inside `presentOrder` is one step:
  `["start", ["client", "server"], "done"]` brings both shapes — and the arrow
  between them — on at once. Use it for a pair that only makes sense together,
  not to cram a level.
- **Scenery gets no step.** A title, a legend or a frame:
  `"presentSkip": true`.
- **Choose the look** on the document:
  `"presentation": { "style": "reveal", "notes": "bar" }`. `reveal` builds the
  picture up step by step — usually right for a story; `spotlight` dims what
  is not current; `plain` only moves the focus. `"notes": "bar"` shows each
  step's notes during the talk — leave it out when the notes are private
  prompts for the presenter.
- Leave `x`/`y` out as usual: the layout follows your arrows, and so does the
  talk.

`examples/presentation.json` is a complete two-level talk to copy. With the MCP
server, pass the look as `presentation` to `publish_diagram` (or put it in the
document). Tell the user how to start it: open the link, press **▶ Present**;
arrow keys or a tap turn the page, Esc ends.

## Publishing a link (optional)

If the user wants a link rather than a file, publish the JSON document:

```bash
curl -X POST https://api.drillflow.de/api/doc \
  -H 'Content-Type: application/json' \
  -d '{"data": { ...document... }}'
```

Returns `{"slug": "...", "url": "https://app.drillflow.de/view/<slug>"}` — a
read-only canvas with working drill-down, no account or install needed.

If you are running with tools rather than a shell, there is an MCP server for
exactly this — `npx -y drillflow-mcp` (free, MIT), with `publish_diagram`,
`publish_mermaid` and `read_diagram`. It carries the same rules as below.

Say these out loud to the user rather than burying them:

- **Anonymous links expire 72 hours after creation** — the response's
  `expires_at` (unix seconds) says exactly when; tell the user. Signing in at
  app.drillflow.de before sharing makes a link permanent and revocable. An
  account on a paid plan can mint an API token there and publish with
  `-H 'Authorization: Bearer dfp_…'` — the link then belongs to that account,
  listable and revocable, with no expiry. A token that has been revoked or has
  expired answers 401; it never falls back to an anonymous link.
- The link is **public to anyone holding it**. Do not publish anything
  confidential without asking first.
- Limits: 10 publishes per minute per IP, 2 MB per document (8 MB on a paid
  plan; paid plans are not on sale yet).

Publishing is a network write of the user's content — ask before doing it, and
prefer handing over the file when the user did not ask for a link.

## Files in this skill

| File | What it is |
|---|---|
| `examples/minimal.json` | Smallest complete document: two levels, one subflow. |
| `examples/order-handling.mmd` | Mermaid with nested subgraphs; the Path 1 example. |
| `examples/order-handling.json` | The same diagram as native JSON. Three levels on the longest path: root → Ship → Pack. |
| `examples/presentation.json` | A diagram made to be presented: notes on every step, a skipped title, an explicit order, a subflow as the second chapter, `presentation` set to build up. |

("Levels" counts canvases, so a root diagram with no subflows is one level.)
