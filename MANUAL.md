# Sysmantic manual

Welcome! This manual shows you how to use Sysmantic on your SysML v2 and KerML models. To install
it, see the [README](README.md).

## Contents

- [Getting started](#getting-started)
  - [Your model](#your-model)
  - [In VS Code](#in-vs-code)
  - [With AI agents](#with-ai-agents)
  - [On the command line](#on-the-command-line)
- [Using Sysmantic](#using-sysmantic)
  - [Check your model](#check-your-model)
  - [Compute values and verdicts](#compute-values-and-verdicts)
  - [Ask questions](#ask-questions)
  - [See it as a graph](#see-it-as-a-graph)
  - [See it in the standard views](#see-it-in-the-standard-views)
  - [Style the views](#style-the-views)
  - [Work in a notebook](#work-in-a-notebook)
  - [Change the model](#change-the-model)
  - [Compare versions](#compare-versions)
  - [Review a pull request](#review-a-pull-request)
  - [Merge versions](#merge-versions)
  - [Export and import](#export-and-import)
  - [Use it from programs](#use-it-from-programs)
  - [Check it in CI](#check-it-in-ci)
- [Reference](#reference)
  - [Commands](#commands)
  - [MCP tools](#mcp-tools)
  - [VS Code commands and settings](#vs-code-commands-and-settings)
  - [Query vocabulary](#query-vocabulary)
  - [Settings](#settings)

## Getting started

Open your model and use it from wherever you work.

### Your model

Your model is a folder of `.sysml` and `.kerml` files, and Sysmantic reads it with no setup.

The standard libraries are built in. One Sysmantic server per model keeps it loaded and current,
so VS Code, agents and commands all see the same model, unsaved edits included, and answer in
milliseconds.

- **The model's folder** is the nearest one upward with a `sysmantic.toml` (it can be empty), or
  else the folder you are in.
- **The server starts and stops on its own:** it starts when needed and stops after 15 idle
  minutes. `sysmantic start` and `sysmantic stop` control it yourself.
- **Staying up to date:** when a newer Sysmantic is out, a command in your terminal says so in one
  line, with how to update. It checks GitHub at most once a day and sends nothing about your
  model; `SYSMANTIC_NO_UPDATE_CHECK=1` turns it off. The VS Code extension updates itself.

### In VS Code

Open your model's folder, and Sysmantic checks it as you type.

You get problems in the Problems view, values and verdicts on hover and inline, navigation,
rename, completion and formatting, the Sysmantic panel for questions, the graph view, and the
standard views. This
manual opens with *Sysmantic: Open Manual*, or the book icon in the panel.

Find a model element by name with **Go to Symbol in Workspace** (⌘T on macOS, Ctrl+T on
Windows/Linux). It searches named SysML and KerML declarations across the workspace, including
unopened files and current unsaved edits. Results show the owner and location; Enter jumps to
the declared name. Matching is case-insensitive and fuzzy, so `spcft` can find `Spacecraft`.
Standard-library bundles do not appear in this search. Use **Go to Symbol in Editor** (⌘⇧O /
Ctrl+Shift+O) to search only the current file, or **Go to Definition** (F12) on a reference.

### With AI agents

Agents can read, compute with and change your model through Sysmantic, on the same live model you
see.

In **VS Code**, agents such as Copilot get Sysmantic's tools with nothing to set up. **Claude
Code** and other agents run the `sysmantic` command, so it must be on your PATH: install it (see
the [README](README.md)), or, if you have the VS Code extension, run *Sysmantic: Install
'sysmantic' Command in PATH*. Then add it once per model:

```sh
claude mcp add sysmantic -- sysmantic mcp --workspace /path/to/model
```

To share it with your team, put this in the model's `.mcp.json`. Other agents take the same
command:

```json
{ "mcpServers": { "sysmantic": { "command": "sysmantic", "args": ["mcp"] } } }
```

Then ask in plain words: "Which requirements fail, and why?"

Agents can also work with **changes**: "What does my uncommitted work do to the model?", "Explain
pull request 42 and draft review comments", "Show me how this change looks in the descent stage",
"What would renaming this part affect?". They compare versions element by element, read and show
the views a change affects, preview edits before making them, and write a pull request's review
page with draft comments that you edit and publish. Two ready-made prompts start these:
*Review a pull request* and *Explain my changes*.

### On the command line

The `sysmantic` command works in any terminal, in your model's folder. The install script puts it
on your PATH; with only the VS Code extension, run *Sysmantic: Install 'sysmantic' Command in PATH*
to use the command it includes.

```sh
sysmantic check      # problems in the whole model
sysmantic help       # every command
```

Other editors with Language Server Protocol support can use Sysmantic too, by running
`sysmantic attach`. For example, Neovim:

```lua
vim.lsp.config('sysmantic', { cmd = { 'sysmantic', 'attach' }, filetypes = { 'sysml', 'kerml' }, root_markers = { 'sysmantic.toml', '.git' } })
vim.lsp.enable('sysmantic')
```

## Using Sysmantic

The things you can do with your model, wherever you work.

### Check your model

Sysmantic checks your whole model for problems: syntax, names that do not resolve, the language's
rules, and constraints or requirements that fail.

- **In VS Code**, problems appear in the Problems view as you type, for every file, open or not.
- **On the command line:** `sysmantic check`, or `sysmantic check <files>` for some files only.
- **Agents** use the `check` tool, and check again after changing the model.

### Compute values and verdicts

Sysmantic computes your model's values, with units, and decides whether constraints and
requirements are met.

- **In VS Code**, hover over an element for its value or verdict, and see values inline
  (`= 2214000 kg`).
- **On the command line:**

  ```sh
  sysmantic evaluate 'Vehicle::mass' --unit kg
  sysmantic verify 'Vehicle::massLimit'
  ```

- **Agents** use the `evaluate` and `verify` tools.

A verdict is **satisfied**, **violated** or **undetermined**, with the reason. Units are checked:
a mass asked for in metres is an error, not a wrong number. To evaluate an expression inside an
element: `sysmantic evaluate 'e1.thrust * 2' --context 'M::Rocket'`.

### Ask questions

Ask your model anything in SPARQL, with values and verdicts in the answers.

```sparql
SELECT ?requirement (eval:verdict(?requirement) AS ?verdict) (eval:why(?requirement) AS ?why)
WHERE { ?requirement a sysml:Requirement }
```

- **In VS Code**, write it at the bottom of the Sysmantic panel and see the answer as a table, a
  chart or a value. Your queries and sessions are kept.
- **On the command line:** `sysmantic query '<query>'`, or `sysmantic query @queries/<name>.rq`.
- **Agents** use the `query` tool, or just ask in plain words.

Queries are easy to write:

- **Familiar names:** classes follow the keywords (`sysml:Part`, `sysml:Requirement`), relations
  the notation (`kerml:typedBy`, `kerml:ownedFeature`).
- **No prefixes to declare:** `kerml:`, `sysml:` and `eval:` are ready.
- **Kinds are understood:** asking for parts finds every kind of part.
- **Shortcuts and functions** such as `sysml:satisfies` and `eval:value` (see
  [Query vocabulary](#query-vocabulary)).

Save queries as `.rq` files in the model's `queries` folder, to keep them with the model.

### See it as a graph

See your model as a graph in VS Code, and explore how its elements relate.

- *Sysmantic: Open Model Graph* draws the whole model, or a file or folder (right-click it in the
  Explorer).
- *Sysmantic: Show in Graph* (right-click in the editor) draws an element and its neighbors.
- *Open as graph* draws a CONSTRUCT or DESCRIBE answer from the panel.
- **Agents** can show you one with the `graph` tool: "show me how the requirements trace to the
  parts".

Hover to highlight neighbors, double-click to open an element, drag to pin. *Save* keeps the
view, layout included, as a query file to commit with the model.

### See it in the standard views

See your model in SysML's standard views, as diagrams in VS Code. Open one from the editor
(right-click on an element) or the Model Explorer (right-click an element), or from the Command
Palette:

| View | Shows | Open it on |
|---|---|---|
| *Open General View* | Definitions, usages and packages, with their compartments, and how they specialize, define, compose, satisfy and depend on one another | A package (its members), an element (it and what it relates to), or a `view` in the model (what it exposes and its filter keeps) |
| *Open Interconnection View* | A part's parts, nested, their ports, and the connections, interfaces, flows and bindings between them | A part definition or usage |
| *Open Action Flow View* | An action's actions, their parameters as pins, the control nodes, and the successions and flows between them | An action, or a state (its `do` action) |
| *Open State Transition View* | A state's states, their entry, do and exit actions, and the transitions between them with their triggers, guards and effects | A state definition or usage |
| *Open Sequence View* | Lifelines and what happens to each, in order: events and the messages between them, or a timeline of timeslices and snapshots | An occurrence or part with events and messages, or with timeslices |
| *Open Grid View* | Tables of a package's elements, a table per kind, with their ids, types, documentation, metadata, values and traces; and matrices of their relationships (satisfy, dependencies, allocation) | A package or definition |
| *Open Geometry View* | Parts as the Geometry library's solids, sized by their dimensions and placed by their coordinate frames, in three dimensions | A part whose parts are shaped (`:> ShapeItems::Cylinder`, …) |

The Sequence View's **Timeline** presentation of timeslices and snapshots is a Sysmantic
extension: shaded bands group snapshots, and cards show values and performed actions. These
bands and cards are not prescribed SysML v2 Sequence View notation. The toolbar identifies
this presentation explicitly and counts lifelines, snapshots, and messages separately. No
message arrows are inferred from snapshot values or performed actions. Long names and card
contents wrap; abbreviated participant breadcrumbs retain their full path in a tooltip.

A `view` you declare in the model opens as it declares: as the standard view it is defined by
(`view propulsion : StandardViewDefinitions::InterconnectionView { expose Rocket; }`), else as
its rendering asks (`render asElementTable;`), of what it exposes. *Open View* opens it so (on
anything else, a General View).

Opened on something it does not show (an Interconnection View of a package), a view lists what it
can show there, to pick from.

**Agents** can show you one with the `show_view` tool ("show me how the spacecraft's interfaces
connect"), and read what one shows with `read_view`, as text or as a picture: "which of these
requirements does nothing satisfy?". To make a point clear, an agent can highlight what matters
(it stands out, the rest steps back, and the view opens on it), say in a note above the view what
to see, and style that view alone; close the note to see the view as usual. `show_view`, and a
picture from `read_view`, need the model open in VS Code; its text, not.

In a diagram: scroll to pan, pinch (or Ctrl/Cmd and scroll) to zoom, **F** to fit, **M** for the
minimap. Hover an element to bring out its relationships; double-click it to open its
declaration, or a package to open its view (**Alt+←** goes back). The element at the cursor in the
editor is selected in the views of its model, and the views follow the model as you edit. Export a
diagram as SVG or PNG, a Grid View's table as CSV, a Geometry View as PNG.

In an Interconnection View, ⊕ on a part opens it in place, to show its definition's parts and
ports (⊖ folds them back). A `view`'s filters keep what they name: by metaclass (`filter
@SysML::PartUsage;`), by metadata (`@Safety`), or by type (`hastype Engine`), with `not`, `and`
and `or`; a filter on an expose (`expose P::*[@Safety];`) keeps what that expose brings in.

In a Grid View, click a column's heading to sort by it and type in *Filter rows* to narrow the
rows; the links in a cell open what they name. In a Geometry View, drag to turn it, right-drag to
move it, and choose *Iso*, *Front*, *Top* or *Side*; *Ortho* shows it without perspective, *Wireframe* as edges only, and *Color* colors the parts
by a value they give (mass, temperature, …), with its scale; *Names* labels the parts, and *Parts* lists
them with their dimensions.

### Style the views

Restyle the standard views with your own CSS.

Set `sysmantic.views.stylesheet` to a CSS file (relative to the model's root, or absolute): it
applies after the views' own style, to every view of the model, and to their exports. Saving it
updates the views.

Every shape is classed for what it shows, so you can style any of it:

| Classes | What they are |
|---|---|
| `.node` | A box; with `.definition`, `.usage` or `.package`, and its kind (`.part`, `.port`, `.action`, `.requirement`, `.state`, …), and `.abstract`, `.library`, `.focus` (what the view is of), `.selected` |
| `.node .body`, `.node .accent` | A box's outline, and the stripe along its top |
| `.node .keyword`, `.node .name` | `«part def»`, and the name (`.label`, then `.suffix`: `: Engine [1]`) |
| `.compartment.attributes` (`.ports`, `.parts`, `.doc`, `.parameters`, …) | A compartment: its `.compartment-title` and its `.line`s |
| `.edge.specialization` (`.definition`, `.composition`, `.satisfy`, `.dependency`, `.connection`, `.interface`, `.flow`, `.binding`, `.succession`, `.transition`, `.message`, …) | A relationship: its `.line`, and its `.edge-label` |
| `.port` (`.in`, `.out`, `.inout`, `.conjugated`, `.pin`) | A port or parameter pin: its `.port-box`, `.port-label` (`.port-name`, `.port-type`) |
| `.node.control` (`.start`, `.done`, `.fork`, `.join`, `.decide`, `.merge`) | A control node or pseudo-state |
| `.seq-band`, `.seq-row`, `.lifeline`, `.seq-card`, `.seq-item` (`.perform`, `.value`, `.event`) | A Sequence View's parts |
| `.grid-table`, `.grid-matrix`, `.mark` | A Grid View's tables and matrices; a matrix's `.row-head`, `.col-head`, `.total` |
| `.col-Rationale`, `.col-dryMass`, `.col-Satisfied-by`, `.col-refinement-to`, `.col-from-refinement`, … | A table's column, by its heading (its `th` and every `td`) |
| `.row-requirement`, `.row-part`, … with `.row-definition` or `.row-usage` | A row, by the kind of element it is (a matrix's columns: `.col-kind-requirement`, …) |

And variables set the colors and sizes. Sizes are measured before the layout, so changing them
lays the diagram out anew:

| Variables | What they set |
|---|---|
| `--accent` | A box's color (each kind sets it: `.node.requirement { --accent: #d1242f; }`) |
| `--font`, `--font-size`, `--name-size`, `--keyword-size` | Type |
| `--node-padding-x`, `--node-padding-y`, `--line-height`, `--node-min-width`, `--node-max-width` | A box's size |
| `--node-spacing`, `--layer-spacing` | The space between boxes, and between rows of them |
| `--edge-corner-radius`, `--port-size` | Edges' bends, ports' size |
| `--canvas`, `--ink`, `--muted`, `--edge`, `--node-fill`, `--node-stroke` | The page's colors (else the theme's) |
| `--solid-1` … `--solid-8` | A Geometry View's colors, a kind of part each |

For example:

```css
/* Requirements in red; no documentation in boxes; types beside ports; square bends. */
.node.requirement { --accent: #d1242f; }
.compartment.doc { display: none; }
.port-label .port-type { display: inline; }
:root { --edge-corner-radius: 0; --layer-spacing: 80px; }
```

To style some views and not others, start a rule with the view's kind or, for a `view` declared
in the model, its name:

```css
.view-grid .col-Values { display: none; }             /* no Values column */
.view-grid tr.row-requirement.row-usage td { background: #fff7e6; }
.view-sequence .seq-card { font-size: 11px; }        /* Sequence Views only */
.view-propulsion .node.part { --accent: #c4610f; }    /* the view `propulsion` only */
```

The kinds: `.view-general`, `.view-interconnection`, `.view-action-flow`, `.view-state-transition`,
`.view-sequence`, `.view-grid`, `.view-geometry`.

At a crossing, a short clearance behind one line distinguishes it from a junction. Shared tree
trunks stay connected. Style the clearance with `.edge .crossing-gap`; its color is `--canvas`
by default. Arrowheads follow the line's color, including when highlighted, and exports embed
their colors for standalone SVG readers.

A stylesheet can change how the views look and what they leave out (`display: none`), not what
they show or where: the layout is the views' own.

### Work in a notebook

Analyze your model in Jupyter or VS Code notebooks: add SysML in cells, query it into tables,
compute values and verdicts in Python, and draw the standard views in the notebook.

Install the `sysmantic` Python package, with what notebooks need:

```sh
pip install "sysmantic[notebook]"
```

It runs the `sysmantic` command: the one on your PATH, the one `SYSMANTIC_PATH` names, or the one
the VS Code extension includes. In the notebook's first cell:

```python
import sysmantic
```

The notebook works on the model of its folder (see [Your model](#your-model)), the same model VS
Code and agents see.

**In cells:**

| Command | What it does |
|---|---|
| `%%sysml [name]` | Adds the cell's SysML to the model, as if it were a file (none is written), and shows what it declares and its problems. Running the cell again replaces it. |
| `%sysml <expression>` | Gives a value: `%sysml Rover::rover.mass` gives `1900 kg` |
| `%sysml check` | Gives the model's problems |
| `%sysml clear` | Removes the SysML the notebook added |
| `%%sparql [-o var] [--no-entailment]` | Gives a query's answer as a table (true or false for an `ASK`). With `-o`, keeps it in `var` instead of showing it. |
| `%viz [--view=V] <element>` | Draws one of the [standard views](#see-it-in-the-standard-views) of an element |

`%viz` options:

| Option | What it does |
|---|---|
| `--view=` | `general`, `interconnection`, `action-flow`, `state-transition`, `sequence`, `grid` or `geometry`; also `tree`, `mixed`, `case`, `state`, `action` and `table`. Without it, the view that suits the element. |
| `--highlight=A,B` | Outlines these elements |
| `--fade` | With `--highlight`, makes the rest step back |
| `--note="…"` | Says above the view what to see |
| `--style="…"` | CSS for this view only, as in [Style the views](#style-the-views): `--style=".col-Documentation { display: none; }"` |
| `--height=` | The view's height, in pixels |

The views work as they do in VS Code: open a package, open a part in place, go back, hover,
export.

**In Python:**

| Function | What it does |
|---|---|
| `sysmantic.evaluate(target, unit=None, context=None)` | A value: a number with its unit (use it as a float; `.unit` gives the unit), a boolean, or text |
| `sysmantic.verify(target)` | Whether a requirement, constraint or `satisfy` holds: `.verdict` is `satisfied`, `violated` or `undetermined`, with `.why`; true if satisfied |
| `sysmantic.query(sparql)` | As `%%sparql`: a pandas table, true or false, or N-Triples for a `CONSTRUCT` |
| `sysmantic.sysml(text, name)` | As `%%sysml`: adds SysML under `name`, replacing what was there |
| `sysmantic.view(element, kind, highlight=[…], fade=False, note=None, style=None, height=None)` | As `%viz` |
| `sysmantic.table(df, formats=None)` | Shows a table as a report does: no row numbers, text left, numbers right; `formats` by column (`{"mass (kg)": "{:.2f}"}`) |
| `sysmantic.model()` | The notebook's model, with these and `check()` and `drop(name=None)` |

A problem (an element that does not exist, a view that does not apply) raises
`sysmantic.SysmanticError` with the reason.

For example, a trade study that writes each candidate into the model, and lets the model compute
its mass and decide its requirement. The model gives the drone's battery mass as a `default`, so a
candidate can change it:

```python
import pandas as pd

rows = []
for pack, kg in [("4S 5000", 0.50), ("4S 8000", 0.78), ("6S 5000", 0.75)]:
    name = "Option_" + pack.replace(" ", "_")
    sysmantic.sysml(f"""package {name} {{
        private import Drone::*;
        private import SI::*;
        part design :> drone {{ part :>> battery {{ attribute :>> mass = {kg} [kg]; }} }}
        requirement mass : TakeoffMass {{ subject :>> d = design; }}
    }}""", name)
    rows.append({
        "pack": pack,
        "takeoff mass (kg)": float(sysmantic.evaluate(f"{name}::design.takeoffMass", unit="kg")),
        "mass requirement": sysmantic.verify(f"{name}::mass").verdict,
    })
sysmantic.table(pd.DataFrame(rows), {"takeoff mass (kg)": "{:.3f}"})
```

```
%viz --view=general Drone::TakeoffMass --highlight=Drone::drone
```

While the notebook runs, the SysML it adds is part of the model everywhere: in VS Code's
problems, Model Explorer and views, and for agents. The views draw when the notebook runs, in
Jupyter or VS Code. Opened elsewhere, a notebook shows its tables and charts, and a placeholder
for each view.

### Change the model

Name what to change, and Sysmantic edits the files for you, touching only that.

`sysmantic update`, and the agents' `update` tool, take a list of changes:

```json
{ "operations": [
  { "op": "create",  "owner": "Vehicles::Vehicle", "text": "part battery : Battery[1];" },
  { "op": "set",     "element": "Vehicles::Vehicle::mass", "property": "value", "value": "1450 [kg]" },
  { "op": "rename",  "element": "Vehicles::Engine", "name": "PowerUnit" },
  { "op": "replace", "element": "Vehicles::Wheel", "text": "part def Wheel { attribute size; }" },
  { "op": "move",    "element": "Vehicles::Spare", "owner": "Vehicles::Storage" },
  { "op": "delete",  "element": "Vehicles::OldPart" }
]}
```

- **create** adds members to an element, next to another (`after`, `before`), or to a file (a
  new file is created).
- **set** changes one property: `value`, `multiplicity`, `typedBy`, `specializes`, `doc`,
  `isAbstract`, and more. `null` removes it.
- **rename** renames an element and every reference to it.
- **replace** rewrites an element from new text.
- **move** moves an element, with its notes, and keeps references working.
- **delete** removes an element and its notes. If something refers to it, Sysmantic stops,
  unless you add `"references": "detach"` (remove them) or `"leave"` (keep them).

Changes apply all or nothing, and the answer shows each file's diff and the problems added or
fixed. `--dry-run` previews them; `--if-version <n>` refuses them if the model changed since.

### Compare versions

See what changed in the model between two versions: elements added, removed, renamed and moved,
and each property that changed, rather than the lines of text.

```sh
sysmantic diff                  # the last commit and the working tree
sysmantic diff main             # a branch, tag or commit and the working tree
sysmantic diff v1.0 v2.0        # two revisions
sysmantic diff old.sysml new.sysml
sysmantic diff --pr 42            # a pull or merge request (see Review a pull request)
```

During a merge, `sysmantic diff` compares as Sysmantic Changes does: a clean merge with its merge
base; each conflicted file's current and incoming changes with their common ancestor.

```
~ changed attribute Rover::battery::mass  rover.sysml:14
    value: 3 [kg] → 3.4 [kg]
+ added part Rover::spareWheel  rover.sysml:22
~ renamed part def Rover::Engine → Rover::Motor (3 references follow)  rover.sysml:5
- removed attribute Rover::Mast::height  rover.sysml:30
```

- Layout, `//` notes and the order of members are not changes, except where order means
  something: the ends of a connection, succession, flow or transition, and the parameters of an
  action or calculation.
- References updated only to follow a confirmed rename or move are grouped under that change.
  Their original and new spellings, files and lines remain available in `referenceUpdates` and
  in VS Code's expandable **N references updated** group. Clicking one opens its exact text diff.
  References can also be grouped for a unique structural rename when its entire matched subtree is unchanged apart from the outer name; the rename remains marked inferred. Fuzzy or ambiguous matches retain independent reference changes.
- Unique explicit short names (`<id>`) take precedence over long names, including cross-file
  moves and swapped names. They are SysML short names, not globally assigned UUIDs. Otherwise,
  matching uses names and conservative structural similarity; inferred matches are flagged.
  Tied or near-tied rename candidates, ambiguous moves and multiple edited unnamed declarations
  remain additions/removals with an identity issue rather than being paired by position.
- References resolve against each version's complete source set and the current workspace's
  configured libraries, shared by both versions. Imported and qualified spellings of the same
  target compare equally, including aliases, quoted names, inherited members and expression
  references. The same spelling resolving to a different target is a real delta. This does not
  equate arbitrary algebraic expressions or convert quantities such as `1[kW]` and `1000[W]`.
- Exact property deltas remain authoritative. A short `summary` describes recognizable changes,
  such as a lower bound changing from `0 [W]` to `1 [W]`, without guessing engineering intent.
- An element whose text did not change but now means something else, because another change
  made the same text resolve elsewhere (`:>> mass` redefining another `mass` once its owner
  specializes another definition), is a **consequence**, listed under that change.
- A reference elsewhere that resolved before and does not now, because a change removed, renamed
  or moved what it names, is listed under that change (**breaks N references**).
- Documentation that changed only to follow a rename is grouped under the rename.
- `--json` includes `complete` and `issues`, with side, file, line, kind and explanation. Syntax
  errors, unsupported conversion, unresolved/ambiguous references and ambiguous identities make
  `complete` false. Zero detected changes in an incomplete comparison is not proof of equality.
  The CLI reports them on stderr. VS Code lists references that resolve in neither version, and
  those the changes broke or fixed, apart from the issues that may hide a change (**Comparison
  issues**), and calls the comparison incomplete only for those.
- The conservative merge driver continues validating written properties and tokens, independently
  of reference-resolution normalization in review diffs.

To have `git diff` show model files this way, in the repository:

```sh
echo '*.sysml diff=sysmantic' >> .gitattributes
echo '*.kerml diff=sysmantic' >> .gitattributes
git config diff.sysmantic.command "sysmantic diff"
```

In VS Code, **Source Control → Sysmantic Changes** updates automatically, including unsaved
model edits. It normally compares with HEAD; during a clean pending merge it compares the
combined result with the merge base. The changes show as a tree of the model, with the Model
Explorer's icons (or by file: **Group Changes by…**). Click a change to see its text in the two
versions with a few lines around it (a move shows where it was and where it is); click one of its
properties for the whole file. **Compare Semantically with…** compares with a branch, tag or
commit you pick (click it again to pick another); the **×** beside it goes back to uncommitted
changes, and **Compare Text** shows a file's text against that revision. Without Git, in the
Explorer: **Select for Semantic Compare** on a model file or folder, then **Compare Semantically
with Selected** on another (or select both and choose it). During conflicts, the tree compares Git's Current and Incoming stages
with their ancestor, without parsing the conflict-marked working file. During rebase, Incoming
is the replayed commit. Competing property changes are explained; text or comment conflicts may
exist even when no declaration changes compete. No files are saved by the comparison.

**Compare View…** on a semantic change finds nearby affected views from the same before/after
snapshots. No saved view definitions are required. It considers the original and new element,
their owners, affected reference contexts, and applicable model-declared views. Empty projections
and scopes with no visible difference are omitted. The picker offers up to 24 ranked candidates;
it is not an exhaustive enumeration of every possible model view.

The selected view uses a read-only comparison presentation: **+ only in** the later version,
**− only in** the earlier one, and **△ changed**. These describe visible content: a moved element can leave one view while still
existing in the model. Graph views keep common elements in one layout; removed context stays visible.
Changed graph nodes have a tinted header, a broad outline that retains its screen thickness
when zooming out, and a corner badge: **+**, **−**, or **Δ**. Unchanged context has neutral accents.
Grid views show a Change column and old → new cell values, and retain removed matrix marks.
Sequence views compare lifelines, events, snapshot values, and declared messages. These markers
are Sysmantic comparison annotations, not additional SysML notation. Comparison exports include
a legend. The view marks the selected change; other differences show as in the later
version. **Show All Changes in This View** (in the editor's title bar) marks every visible
difference in its scope. Reopen Compare View from the latest tree to capture newer edits.
Geometry comparison is not currently offered. Incomplete comparisons and inferred identity
matches remain explicit.

For PR review, check out the PR with **GitHub Pull Requests**, then open its
**GitHub Pull Request** view. **Sysmantic Changes in Pull Request #N** loads
its semantic changes automatically, with the same grouping picker. The Source
Control pane continues comparing local edits or merge/rebase changes independently.
Click a PR delta to open GitHub's commentable review diff; it never submits a review.
PR discovery uses the checked-out branch association and existing review documents,
or GitHub.com metadata with an existing sign-in (public PRs also work anonymously).
If commits are missing, fetch the PR and its target branch first.

In the local **Sysmantic Changes** tree, hover over a primary delta and choose **Discard
Changes**, or use its context menu. Confirming reverses that delta and its associated
reference updates as one undoable workspace edit. Other changes are preserved. Original
member position and reference spellings are restored where they remain valid. An empty file
created by the discarded change is removed. It is
available against HEAD, including unsaved edits; PR, historical, merge-base and conflict
comparisons remain read-only. Unstage affected files first: discard edits the working model,
not Git's index. If the model changes during confirmation, refresh and try again.
Dependencies or unsupported inverses that cannot be restored safely are refused without
changing files. After applying, save changed buffers normally.

For editor integrations, `sysmantic discard --snapshot-input --json` reads `{before, after,
change}` and returns a read-only plan containing exact before/after file texts and diffs.
The `change` must be a primary delta from the same snapshot comparison.

### Review a pull request

Review a pull request (GitHub) or merge request (GitLab) by what it changes in the model.

**In VS Code**, check out a pull request with the **GitHub Pull Requests** extension: **Sysmantic
Changes in Pull Request** shows its semantic changes, with **Compare View** for each change's
views; click a change to comment on it in the request's diff. For a GitLab merge request, open one
of its changed files in the **GitLab Workflow** extension: **Sysmantic Changes in Merge Request**
(in GitLab's sidebar) does the same. The request's commits must be fetched.

**In a browser**, without checking it out: `sysmantic review` writes one HTML file for the
request, compared from where it branched off its target, as the forge shows it.

```sh
sysmantic review --pr 42        # fetched from the repository's remote
```

It writes `semantic-review-pr-42.html` (`-mr-` for a merge request; or `--output <file>`); open it in a
browser. The page works out everything as you go, from the file alone:

- **Changes**, as a tree of the model: each change's views, marking just that change (**All
  changes** marks the rest), its text, the problems it introduces or fixes, and its
  consequences. Mark each one reviewed (`x` marks it and moves on; `j` and `k` step).
- **Problems** introduced and fixed, each linked to its change; click a location for its lines.
  Code in notebooks and query files (`.ipynb`, `.rq`, `.sparql`) that still names what a change
  removed, renamed or moved, by its old name, is flagged on that change.
- **Verdicts** of requirements and constraints that changed, those violated, and why the rest
  cannot be decided.
- **Comments** on a change or on any line, then **Publish**: one review of the request
  (Comment, Approve or Request changes) with your comments, using a token you create on the
  page's link. Comments on lines the request changes go on those lines; the others in the
  review's text. The semantic summary is not repeated in reviews: CI posts it once (below).

Where the remote does not tell: `--repo <owner/name>`, `--forge github|gitlab`, and `--base
<branch>` for a target other than the default branch. `sysmantic diff --pr 42` gives the same
changes as text.

**Sysmantic Professional.** Reviewing a request, in VS Code or with `sysmantic review`, is free
for a public request on github.com or gitlab.com. Any other (a private or internal repository,
GitHub Enterprise, a self-hosted GitLab) needs a Sysmantic Professional licence key, from
[Modelware](https://www.modelware.io/sysmantic):

- **In CI or a terminal:** set `SYSMANTIC_LICENSE` to the key (a CI secret), or put it in the file
  `~/.config/sysmantic/license` (`%APPDATA%\sysmantic\license` on Windows).
- **In VS Code:** run **Sysmantic: Enter Licence Key**.

`sysmantic license` shows which edition this copy is and until when its key is valid. Comparing
versions (Sysmantic Changes, `sysmantic diff`) never needs a key.

**In GitHub Actions**, the [Sysmantic Review](https://github.com/modelware/sysmantic-review) action
comments the request's semantic summary on each pull request, with a link that opens the review
page in the browser (the comment is updated on each push). Add
`.github/workflows/semantic-review.yml`:

```yaml
name: Semantic Review
on: pull_request
jobs:
  review:
    runs-on: ubuntu-latest
    permissions: { contents: read, pull-requests: write }
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: modelware/sysmantic-review@v1
        # private repositories: with: { license: "${{ secrets.SYSMANTIC_LICENSE }}" }
```

The same, step by step, to adapt: run the command for the run's request; `--summary <file.md>`
also writes the request's semantic summary (its changes, problems introduced and fixed, verdicts
changed) for a comment:

```yaml
on: pull_request
jobs:
  review:
    runs-on: ubuntu-latest
    permissions: { contents: read, pull-requests: write }
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - run: |
          curl -fsSL https://github.com/modelware/sysmantic/releases/latest/download/install.sh | sh
          echo "$HOME/.local/bin" >> "$GITHUB_PATH"
      - run: sysmantic review --pr ${{ github.event.number }} --summary summary.md
        env: { SYSMANTIC_LICENSE: "${{ secrets.SYSMANTIC_LICENSE }}" }   # private repositories
      - id: page
        uses: actions/upload-artifact@v7
        with: { path: "semantic-review-pr-${{ github.event.number }}.html", archive: false }
      - run: |
          awk -v url="${{ steps.page.outputs.artifact-url }}" '{ print } NR == 2 { print "[Open the review page](" url ") to see each change in its views and comment on it."; print "" }' summary.md > comment.md
          gh pr comment ${{ github.event.number }} --edit-last --create-if-none --body-file comment.md
        env: { GH_TOKEN: "${{ github.token }}" }
```

A GitLab CI job in merge request pipelines:

```yaml
semantic-review:
  rules: [{ if: $CI_PIPELINE_SOURCE == "merge_request_event" }]
  variables: { GIT_DEPTH: 0 }
  script:
    - curl -fsSL https://github.com/modelware/sysmantic/releases/latest/download/install.sh | sh
    - ~/.local/bin/sysmantic review --pr "$CI_MERGE_REQUEST_IID" --summary summary.md    # SYSMANTIC_LICENSE as a masked CI/CD variable, for private projects
    - cat summary.md
  artifacts: { paths: [semantic-review-mr-*.html, summary.md], expose_as: Semantic review }
```

### Merge versions

A conservative Git merge driver can resolve text conflicts caused by formatting or independent
edits: different properties edited on each side (even on the same line), and elements added,
removed, renamed or moved on one side while the other side changes different elements, and an
element renamed or moved on one side while the other changes its properties. It
compares each side with the common ancestor, merges tokens (including notes), and checks that
the result has exactly both sides' changes and parses successfully. It does not format the
file: whitespace, line endings and notes are preserved, except where a branch edited them.

Set it up in a repository, with `sysmantic` on your PATH:

```sh
sysmantic merge setup
```

This adds the driver to `.gitattributes` (commit it) and configures this clone: the driver, and
the merge check as the `pre-merge-commit` and `pre-commit` hooks (hooks of your own are left as
they are; add `sysmantic merge check --fix` to them). Each clone runs `merge setup` once; in
VS Code, a clone whose `.gitattributes` already asks for the driver is set up when it opens. The
driver applies to merges (including `git pull --no-rebase`) and `git rebase --merge` (including
`git pull --rebase` when using Git's merge backend). It does not apply to `git rebase --apply`.

Both sides changing the same element differently (different values for one property, a rename
on one side and a removal on the other, …), overlapping text or comment edits, invalid syntax,
duplicate names and ambiguous matches remain conflicts. So do coupled changes: one side changing
a type (or specialization, subsetting, redefinition, direction) and the other a value or
multiplicity of the same element, unless the merged model has no problem either side does not.
A merge that would create a problem neither side has is a conflict too. A conflict is marked as
Git marks one, around the lines in conflict, with the current, ancestor and incoming text; when
the lines themselves would merge but the model would not, the whole file is marked instead.

**Before merging**, see what a merge would do:

```sh
sysmantic merge preview feature/landing-radar
```

It lists what the branch brings in (as `diff` does), the files that would conflict and why, coupled
changes, and the problems the merge would create. It exits 1 if there are conflicts or problems.

**After merging**, the merge check compares the whole merged model with both sides: a problem
neither side has (a reference to an element the other side renamed, in a file only one side
changed) stops the commit. With `--fix`, as the hooks run it, references still naming what one
side renamed or moved are pointed at the new name and left unstaged; review them, stage them and
commit again. Run it yourself with `sysmantic merge check [--fix]`, during or after a merge, or
with two versions: `sysmantic merge check <ours> <theirs>`.

**Resolving conflicts** element by element:

```sh
sysmantic merge conflicts                     # each conflict: what yours and theirs did
sysmantic merge resolve Vehicle.sysml "Vehicle::mass=theirs" "Vehicle::Engine=ours"
```

`merge conflicts` checks each choice in the model: ✓ when taking that side leaves no problem the
other choices do not have, ✗ with the problems it would leave. When only one side is ✓, or a merge
rule decides, it suggests that side. `merge resolve` takes each element in conflict from the side
you choose and merges the rest, then writes the file to check and stage.

**Merge rules** (Sysmantic Professional; free for public repositories) settle conflicts a team
decides the same way every time, in `sysmantic.toml`:

```toml
[merge]
stricter-bounds = true
owners = [{ elements = "Propulsion::**", branch = "propulsion/*" }]
```

- `stricter-bounds`: a value both sides changed, of an attribute a constraint uses as a bound,
  takes the stricter of the two. The direction comes from the constraint, not the name:
  `actual >= minRate` makes `minRate` a lower bound (higher is stricter), `actual <= ceiling` an
  upper bound (lower is stricter). Both values need the same unit.
- `owners`: the elements matched (qualified names; `*` within a name, `**` across names) take
  the side of the branch named (`*` matches any text) when it is one of the two merged.

A file whose conflicts the rules settle merges, each decision said (`took theirs (the stricter
upper bound: 8['%'] over 12['%'])`), and the result is checked as any merge is. `merge preview`
lists the decisions it would make. Rules apply to merges, not rebases (which have no branch
being merged in). In `merge resolve`, `element:=value` sets the element's value after the side
chosen. An agent can do the same over MCP (`merge_preview`, `merge_conflicts`, `merge_resolve`).

Merging model files element by element, the merge check and the reference fixes are free
everywhere. The **Merge** page and the merge rules are part of Sysmantic Professional, and free for
public repositories on github.com and gitlab.com: those whose merge base and incoming branch are
both commits of the public repository. Without either, a merge settles nothing by rule and says
so; `sysmantic merge entitled <branch>` tells whether a merge may use them.

**In VS Code**, merging needs no git commands: **Merge Branch…** (in Source Control's title bar, or
the command palette) opens the **Merge** page for the branch picked, before anything changes. It
shows what the branch brings in, what the merge rules settle and why, the references fixed on the
way, and a card for each decision: the element as it was and as each team left it (each side by
the author of its branch, ✓ or ✗ in the model, **See in a view**), a **Choose** for each side and
the value to keep or enter. **Merge** then merges, applies the decisions and fixes, checks the whole
model and commits (nothing is pushed). A repository not set up yet is set up by the first merge,
its `.gitattributes` committed on its own. A merge started elsewhere that stops on model
conflicts offers the page to finish it (**Finish Merge**). **Sysmantic Merge Conflicts** in Source
Control also lists the conflicts during a merge, with **Take Yours** and **Take Theirs**.

A clean merge is agreement on edits; run `sysmantic check` after integrating changes for the
model's full verdict.

### Export and import

Save your model as standard notation or RDF, and bring models in from RDF or a `.kpar` archive.

```sh
sysmantic export --format text      # each file in the standard style
sysmantic export --format ttl       # the model as RDF (also trig, nq)
sysmantic import model.trig         # add files from RDF or a .kpar archive
```

`//` notes are not part of the model, so exports leave them out. `import` never overwrites your
files unless you add `--force`.

### Use it from programs

Any program can query and change your model over HTTP. In notebooks, the `sysmantic` package
does it for you (see [Work in a notebook](#work-in-a-notebook)).

Run `sysmantic start` first. The server's address is in the model's `.sysmantic/server.json`.

**Queries** go to `/query`, as standard SPARQL. In Python:

```python
import json, requests

url = json.load(open(".sysmantic/server.json"))["url"]
query = "SELECT ?r (eval:verdict(?r) AS ?verdict) WHERE { ?r a sysml:Requirement }"
rows = requests.post(f"{url}/query", data={"query": query},
                     headers={"Accept": "application/sparql-results+json"}).json()
```

In JavaScript, or from the shell:

```js
const res = await fetch(`${url}/query`, {
  method: "POST",
  headers: { "Content-Type": "application/sparql-query", Accept: "text/csv" },
  body: "SELECT ?p WHERE { ?p a sysml:Part }",
});
```

```sh
curl -s "$URL/query" -H 'Accept: text/csv' --data-urlencode 'query=SELECT ?p WHERE { ?p a sysml:Part }'
```

**Keep your queries in the model,** as `.rq` files in `queries/`, and pass values with a
`VALUES` clause added at the end (`VALUES ?name { "dryMass" }`).

**Changes** go to `/update`, as the JSON of [Change the model](#change-the-model). Pass the
version you read from `/inspect`, so a change made meanwhile by someone else is refused:

```python
version = requests.get(f"{url}/inspect").json()["version"]
change = {"ifVersion": version, "operations": [
    {"op": "set", "element": "Vehicle::mass", "property": "value", "value": "1450 [kg]"}]}
requests.post(f"{url}/update", json=change).raise_for_status()
```

Answers come as JSON, CSV, TSV or XML. `/check`, `/evaluate`, `/verify`, `/export` and
`/inspect` work like the commands.

### Check it in CI

Check your model, and its requirements, on every change.

Install Sysmantic in a step (see the [README](README.md)), then:

```yaml
- run: sysmantic check                          # fails on errors
- run: sysmantic verify 'Vehicle::massLimit'    # fails if not satisfied
```

## Reference

Commands, tools, settings and query vocabulary, in one place.

### Commands

Every `sysmantic` command; `sysmantic help <command>` gives the details.

| Command | What it does |
|---|---|
| `check [files]` | Reports problems |
| `evaluate <target> [--context <element>] [--unit <unit>]` | Computes values |
| `verify <target>` | Decides constraints and requirements |
| `query <sparql \| @file.rq> [--format csv]` | Answers a SPARQL query |
| `export [--format text\|ttl\|trig\|nq]` | Writes the model as notation or RDF |
| `update <changes.json> [--dry-run]` | Changes the model |
| `diff [<rev> [<rev>] \| <path> <path> \| --pr <number>]` | Compares two versions of the model |
| `review [--pr <number>]` | Writes a page to review a pull or merge request in a browser |
| `merge <base> <ours> <theirs> <marker-size> <path>` | Git merge driver; writes the result to `<ours>` |
| `import <file> [--force]` | Adds files from RDF or a `.kpar` archive |
| `start`, `stop`, `restart` | Controls the model's server |
| `inspect`, `status` | Shows this model's server, or all servers |
| `attach`, `mcp` | Connects an editor, or an agent |
| `manual [section \| --all]` | Shows this manual |
| `version`, `license` | Shows the version or the license |

Every command also takes `--workspace <dir>` and `--json`.

### MCP tools

The tools Sysmantic gives AI agents.

| Tool | What it does |
|---|---|
| `describe` | Shows an element as notation |
| `export` | Shows a file, or lists the model's files |
| `check` | Reports problems |
| `query` | Answers a SPARQL query |
| `evaluate`, `verify` | Computes values and verdicts |
| `update` | Changes the model |
| `impact` | Says what edits would do to the model, without making them |
| `diff` | Says what changed between two versions, element by element, with problems and verdicts |
| `read_view_diff` | Gives how a change looks in a standard view, before and after |
| `show_view_diff` | Shows you how a change looks in a standard view in VS Code |
| `review` | Writes a pull or merge request's review page, with draft comments for you to publish |
| `graph` | Shows you a graph in VS Code |
| `show_view` | Shows you one of the standard views of an element in VS Code |
| `read_view` | Gives what a standard view shows, as text or a picture |
| `manual` | Gives a section of this manual |

The manual is also available as MCP resources: `sysmantic://manual`, and one per section. Two
prompts, *Review a pull request* and *Explain my changes*, chain the change tools.

### VS Code commands and settings

The extension's commands and settings.

| Command | What it does |
|---|---|
| Sysmantic: Show Query Panel | Opens the panel (⌘Enter or Ctrl+Enter runs the query) |
| Sysmantic: New Session in an Editor Tab | Starts a session in its own tab |
| Sysmantic: Run Query in Sysmantic | Runs the selection or query file |
| Sysmantic: Open Model Graph | Draws the model as a graph |
| Sysmantic: Show in Graph | Draws an element and its neighbors |
| Sysmantic: Open General View (Interconnection, Action Flow, State Transition, Sequence, Grid, Geometry) | Opens that standard view of the element at the cursor |
| Sysmantic: Open View | Opens a `view` declared in the model, as it declares |
| Sysmantic: Open Manual | Opens this manual |
| Sysmantic: Show Model Server | Shows the model's server |
| Sysmantic: Restart Model Server | Restarts it |
| Sysmantic: Show Output | Shows the extension's log |
| Sysmantic: Install 'sysmantic' Command in PATH | Makes the included `sysmantic` command available in terminals and to other agents |

| Setting | What it does |
|---|---|
| `sysmantic.path` | The `sysmantic` command to use (default: the one included) |
| `sysmantic.queriesFolder` | Where the panel saves queries (default: `queries`) |
| `sysmantic.views.stylesheet` | A CSS file that restyles the standard views (see [Style the views](#style-the-views)) |
| `sysmantic.inlayHints.values` | Computed values inline (on) |
| `sysmantic.inlayHints.impliedSpecializations` | What elements specialize implicitly (on) |
| `sysmantic.inlayHints.defaultVisibility` | `private` before imports without one (on) |
| `sysmantic.inlayHints.memberVisibility` | `public` before other members (off) |
| `sysmantic.inlayHints.effectiveNames` | Names that unnamed elements take (on) |

### Query vocabulary

The shortcuts and functions you can use in queries.

| Shortcut | Holds when |
|---|---|
| `kerml:type` | a feature has a type, declared or inherited |
| `kerml:owns`, `kerml:within` | an element is inside another, at any depth |
| `kerml:conformsTo` | a type is a kind of another, at any depth |
| `sysml:performs`, `sysml:exhibits` | an element performs an action or exhibits a state |
| `sysml:satisfies`, `sysml:satisfiedBy` | an element satisfies a requirement |
| `sysml:verifies` | a verification case verifies a requirement |
| `kerml:dependsOn` | an element depends on another |
| `kerml:connectedTo` | two features are connected |

| Function | Gives |
|---|---|
| `eval:value` | the value: a number, Boolean or text |
| `eval:unit` | its unit |
| `eval:text` | the value as shown, or why it cannot be computed |
| `eval:verdict`, `eval:why` | a verdict, and why |
| `eval:name`, `eval:qualifiedName` | an element's name and qualified name |

Each function takes an element, a qualified name or an expression, and optionally the elements
to read it in and a unit.

### Settings

A `sysmantic.toml` at the model's root holds its settings, all optional.

```toml
libraries = ["../sysml.library"]   # other libraries: .kpar archives or folders
exclude = ["build"]                # folders that are not part of the model
port = 7878                        # a fixed address for programs (default: any free port)
idle-minutes = 15                  # how long an idle server keeps running (0: until stopped)

[format]
indent = 4                         # spaces per level, or "tab"
break-conditions = 3               # break and/or chains this long, one condition per line
```

## Refactoring

Refactoring uses the same reference-aware editing engine as `update`, with a review step.
It currently supports `rename` and `move` for SysML and KerML declarations. New diagnostics,
name collisions and references that would silently change target are refused; existing
unrelated diagnostics may remain. This is a structural refactoring, not proof of behavioral
equivalence.

Write a request, for example `rename.json`:

```json
{"operations":[{"op":"rename","element":"Mission::Spacecraft","name":"Vehicle"}]}
```

Preview it (preview is the default; `--dry-run` makes that explicit):

```sh
sysmantic refactor rename.json --dry-run
sysmantic refactor rename.json --dry-run --json > plan.json
sysmantic refactor plan.json --apply
```

The JSON response includes exact before/after texts and patches, a semantic `impact`
comparison (including its completeness and issues), diagnostics, and a `plan` containing
operations, workspace, model version and reviewed document edits. Applying checks the model
version and regenerates the edits under the write lock: a stale or modified plan is refused.
Plans belong to their originating workspace server session; regenerate after restart or edits.
A plan may contain model source text; store it as you would the model itself.

Move operations specify a destination owner by qualified name, or a workspace-relative model
file. References inside and outside the moved declaration are repaired as needed:

```json
{"operations":[{"op":"move","element":"Mission::Vehicle","owner":"Mission::Vehicles"}]}
```

`POST /refactor` accepts the same request and previews by default. To apply, send
`{"plan": <returned-plan>, "dryRun": false}`. Use `dryRun: true` with a plan to revalidate
without applying. The MCP `refactor` tool accepts the same fields. Arbitrary update operations
such as delete or replace are not accepted by this interface.

In VS Code, put the cursor on a declaration and use **Refactor… → Rename/Move…**, or **Sysmantic: Refactor Element…** from the Command Palette. A compact native modal dialog summarizes the element, destination, affected-file count,
reference update count, and validation status. **Apply** revalidates the plan and applies one
undoable workspace edit; **Cancel** leaves files alone. Existing open files stay in editor
buffers; save them normally. Native F2 rename remains available.
