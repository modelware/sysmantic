<p align="center"><img src="images/sysmantic.svg" width="96" alt="Sysmantic"></p>

<h1 align="center">Sysmantic: SysML v2 Semantic IDE</h1>

<p align="center">
  <a href="https://github.com/modelware/sysmantic/releases/latest"><img src="https://img.shields.io/github/v/release/modelware/sysmantic?label=release" alt="Latest release"></a>
  <a href="MANUAL.md"><img src="https://img.shields.io/badge/manual-read-4C78A8" alt="Manual"></a>
  <a href="examples"><img src="https://img.shields.io/badge/examples-try-59A14F" alt="Examples"></a>
</p>

[Sysmantic](https://www.modelware.io/sysmantic), by [Modelware](https://www.modelware.io), checks, evaluates, queries, reviews and publishes SysML v2
and KerML models, from the command line, VS Code, notebooks, CI and AI agents (MCP). The standard
libraries are built in.

> **Free semantic review of your pull requests.** For public repositories on GitHub, add
> [one small workflow](#ci) and every pull request gets a comment saying what it changes in the
> model, with a review page that shows each change in its views.

## Highlights

- **The whole model checked as you type**: syntax, names, the specification's rules, and the
  constraints and requirements that fail, across every file.
- **Values and verdicts where they are written**: attribute values, roll-ups and units
  computed, and each requirement satisfied, violated or undetermined, with why.
- **Ask anything in SPARQL**: in the editor's panel, as tables, charts and values, with
  completion of the model's classes and properties, and functions that compute values and
  verdicts inside a query.
- **SysML's standard views**: General, Interconnection, Action Flow, State Transition,
  Sequence, Grid and Geometry (3D) views, drawn from the model as you edit, and styled with
  your own CSS.
- **Review what a change does to the model**: compare two versions element by element (added,
  removed, renamed, moved, changed), with each change marked in the views it affects, the
  problems it introduces or fixes, and the requirement verdicts it changes; in VS Code, on the
  command line, and on pull and merge requests (GitHub, GitLab), where reviewers comment on the
  changes and publish their comments as one review.
- **Merge two teams' work as a model**: git merges model files element by element, not line by
  line, each merge is checked as a model, and references follow elements renamed on the other
  branch. In VS Code, the Merge page shows what a merge would do before it changes anything,
  with each remaining decision side by side in the views, and merges in one click. Merge rules
  settle the conflicts your team decides the same way every time.
- **A Model Explorer**: every element of the model, nested as declared, filtered by name or
  kind, and in step with the editor.
- **The model as a graph**: elements and relationships drawn in an editor tab, to explore,
  filter and save with the model.
- **The model as a site, for the whole team**: `sysmantic site` opens the model in the browser,
  by namespace, by kind (stakeholders, requirements, actions, parts…) and by pattern
  (traceability, allocation, decomposition), with how completely the model fills each and what
  is missing; each element on a page of its own, with its relationships, diagrams and text; and
  your method's own pages and notebooks, with live queries. `sysmantic site --output` publishes
  it to GitHub Pages or any web server, with nothing for visitors to install. See
  [Apollo 11's](https://www.modelware.io/apollo-11-sysml-v2). Free for public repositories on github.com and gitlab.com;
  others need Sysmantic Professional.
- **Analysis in Python and notebooks**: SysML in cells, queries as tables, values and verdicts
  in Python, and the standard views drawn in Jupyter and VS Code notebooks.
- **Agents that work on the live model**: MCP tools to read, compute, change and show graphs,
  with every change answered by its diff and the problems it added or removed; and to explain a
  change, read and show it in the views, preview edits before making them, and draft review
  comments for you to publish.
- **One model for everyone**: the editor, agents, the command line, CI and your own programs
  (over HTTP) share one server per model, unsaved edits included, answering in milliseconds.
- **No configuration, no lock-in**: the folder is the model, the files stay the model, and it
  converts to and from RDF.

## Install

### VS Code extension

Install **Sysmantic** (`modelware.sysmantic`) from the Extensions view, from the
[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=modelware.sysmantic), or,
in VSCodium, Cursor and other editors that use it, from
[Open VSX](https://open-vsx.org/extension/modelware/sysmantic). Updates install automatically.

The extension includes the `sysmantic` command it needs. Open a folder with `.sysml` or `.kerml`
files to start.

Without access to a marketplace, download the `.vsix` for your platform from the
[latest release](https://github.com/modelware/sysmantic/releases/latest) (`darwin-arm64`,
`darwin-x64`, `linux-x64`, `linux-arm64` or `win32-x64`) and run **Extensions: Install from
VSIX…**.

### Command line

macOS, Linux:

```sh
curl -fsSL https://github.com/modelware/sysmantic/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
powershell -c "irm https://github.com/modelware/sysmantic/releases/latest/download/install.ps1 | iex"
```

The command goes into `~/.local/bin` (on Windows, `%LOCALAPPDATA%\sysmantic\bin`); set
`SYSMANTIC_INSTALL_DIR` to choose another folder. If that folder is not on your PATH, the installer adds it (on macOS
and Linux, in your shell's startup file; set `SYSMANTIC_NO_MODIFY_PATH=1` to skip that), so new terminals
and editors find `sysmantic`.

### Python (scripts and notebooks)

Install the command line (above), then the Python package, at the same version:

```sh
pip install sysmantic               # scripts
pip install "sysmantic[notebook]"   # notebooks too
```

### AI agents (MCP)

Install the command line (above), then register `sysmantic mcp` with your agent, for example in
Claude Code:

```sh
claude mcp add sysmantic -- sysmantic mcp --workspace /path/to/model
```

Other clients take the same command in their MCP configuration:
`{"command": "sysmantic", "args": ["mcp", "--workspace", "/path/to/model"]}`. If your agent does not
find `sysmantic`, give its full path, such as `/Users/you/.local/bin/sysmantic`.

### CI

**Semantic review of pull requests**, in GitHub Actions: the [Sysmantic Review](https://github.com/modelware/sysmantic-review)
action comments each pull request with what it changes in the model, and links a review page
that shows each change in its views. The page is Sysmantic in the browser: one file, nothing to
install, and the model stays on the reviewer's machine. Add `.github/workflows/semantic-review.yml`:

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
```

Free for public repositories on github.com and gitlab.com; private ones need
[Sysmantic Professional](https://www.modelware.io/sysmantic) (`with: { license: "${{ secrets.SYSMANTIC_LICENSE }}" }`).
The [manual](MANUAL.md#review-a-pull-request) has GitLab CI too.

**The model site on GitHub Pages**, rebuilt on each push (Settings › Pages › Source: GitHub
Actions). Add `.github/workflows/site.yml`:

```yaml
name: Site
on: { push: { branches: [main] } }
permissions: { contents: read, pages: write, id-token: write }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          curl -fsSL https://github.com/modelware/sysmantic/releases/latest/download/install.sh | sh
          echo "$HOME/.local/bin" >> "$GITHUB_PATH"
      - run: sysmantic site --output _site
      - uses: actions/upload-pages-artifact@v3
        with: { path: _site }
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: { name: github-pages }
    steps:
      - uses: actions/deploy-pages@v4
```

**Checks**, in a GitHub Actions workflow (or any CI on macOS, Linux or Windows):

```yaml
- run: |
    curl -fsSL https://github.com/modelware/sysmantic/releases/latest/download/install.sh | sh
    echo "$HOME/.local/bin" >> "$GITHUB_PATH"
- run: sysmantic check
```

To update the command, run the install command again. To pin a version, set
`SYSMANTIC_VERSION=X.Y.Z`.

## Get started

```sh
cd my-model
sysmantic check                                      # problems in the whole model
sysmantic evaluate 'Vehicle::mass' --unit kg         # a value
sysmantic query 'SELECT ?p WHERE { ?p a sysml:Part }' # anything, in SPARQL
sysmantic diff main                                  # what changed in the model since main
```

The [manual](MANUAL.md) covers using Sysmantic in VS Code, with agents, on the command line, in
CI, in notebooks and from programs (its HTTP API): queries, values and verdicts, graphs, the
standard views, changing the model, and settings. Agents read it too, through the MCP tool `manual`, and `sysmantic manual` prints it.

## Examples

[Worked examples](examples), each a model and a notebook that analyzes it, to clone and run:
[CubeSat power](examples/cubesat-power) simulates a 3U CubeSat's battery through a day of orbits
and lets the model decide its requirements.

The [Apollo 11 dashboard](https://www.modelware.io/apollo-11-sysml-v2/) is built with Sysmantic
from Airbus's [SysML v2 model of Apollo 11](https://github.com/airbus/apollo-11-sysml-v2): the
timeline, functions, budgets, requirements, cost and model quality. Each page was made with a
Jupyter notebook that sends SPARQL queries to the model's Sysmantic server and charts the answers
(see the manual's [Work in a notebook](MANUAL.md#work-in-a-notebook)).

## Performance

On [Airbus's Apollo 11 model](https://github.com/airbus/apollo-11-sysml-v2) (28 files, about
7,200 lines, with the standard libraries: about 148,000 facts), on an Apple M4, end to end from
the `sysmantic` command:

| Operation | Cold (server starting) | Warm (server running) |
|---|---:|---:|
| Check the whole model | 129 ms | 24 ms |
| Check after an edit | | 31 ms |
| SPARQL query | 246 ms | 5 ms |

The model stays loaded and current as files change, so the editor, agents and commands answer
in milliseconds.

## Editions

| | Community | Professional |
|---|:---:|:---:|
| Modeling: editor, checks, values and verdicts, queries | ✓ | ✓ |
| SysML's standard views | ✓ | ✓ |
| Notebooks, command line, CI and AI agents | ✓ | ✓ |
| Semantic diff and merge of any two versions | ✓ | ✓ |
| Semantic pull request review | Public repositories | ✓ |
| Semantic merge UI | Public repositories | ✓ |
| | Free | [Talk to us](https://www.modelware.io/contact?topic=sysmantic-professional) |

## Support

Sysmantic is free to use, and its standard support is through [issues](https://github.com/modelware/sysmantic/issues):
report problems, request features and ask questions there. For organizations that need committed
response times, priority fixes or help adopting it, Modelware offers enterprise support
packages: info@modelware.io.

## License

Free to use, including by companies and consultants. Reselling, redistributing or building
products on it needs a license from Modelware (info@modelware.io). See [LICENSE.md](LICENSE.md).
The [examples](examples) are open source, under the Apache License 2.0.
