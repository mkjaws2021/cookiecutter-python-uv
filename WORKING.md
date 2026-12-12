# How this template works

What happens between running `uvx cookiecutter` and getting a finished Python project. For what the
template offers and how to install it, see the [README](README.md).

## The short version

Cookiecutter asks questions, then fills in a folder of files with the answers. Two Python scripts
run around that step:

| Step | What it does | Where it lives |
| --- | --- | --- |
| 1. Ask | Collects answers | [cookiecutter.json](cookiecutter.json) |
| 2. Pre-gen hook | Rejects bad answers | [hooks/pre_gen_project.py](hooks/pre_gen_project.py) |
| 3. Render | Writes the files, with answers filled in | `{{cookiecutter.package_name}}/` |
| 4. Post-gen hook | Turns the files into a working project | [hooks/post_gen_project.py](hooks/post_gen_project.py) |

```mermaid
flowchart LR
    A["Ask<br/>questions"] --> B["Pre-gen hook<br/>validate"]
    B --> C["Render<br/>template files"]
    C --> D["Post-gen hook<br/>set up project"]
    D --> E(["Finished project"])
    B -. "bad answer" .-> X(["Stop and delete<br/>output folder"])
    D -. "step failed" .-> X
```

## Folder structure

Only the contents of `{{cookiecutter.package_name}}/` reach the new project. Everything else in this
repository either drives generation or supports work on the template itself.

```text
cookiecutter-python-uv/
├── cookiecutter.json                   questions and default answers
├── hooks/
│   ├── pre_gen_project.py              runs before files are rendered
│   ├── post_gen_project.py             runs after files are rendered
│   └── test_*.py                       tests for the two hooks
├── {{cookiecutter.package_name}}/      THE TEMPLATE: becomes the new project
│   ├── pyproject.toml, prek.toml, README.md, ...
│   ├── .github/workflows/              copied as is, not rendered
│   ├── tests/
│   ├── {{cookiecutter.package_name}}/  the Python package
│   └── data/                           staging area, deleted by the post-gen hook
│       ├── AGENTS.md
│       ├── .agents/  .claude/  .codex/
│       └── licenses/
├── .claude/, AGENTS.md                 for working on this repository only
├── .github/workflows/test.yml          CI for this repository only
└── pyproject.toml, prek.toml, ...      tooling for this repository only
```

Some files exist twice, once at the root and once in the template. They are separate files and
nothing keeps them in sync. **To change generated projects, edit the copy inside the template
folder.**

### Where the staged files end up

```mermaid
flowchart LR
    subgraph staging["data/ (temporary)"]
        S1["AGENTS.md"]
        S2[".agents/"]
        S3[".claude/"]
        S4[".codex/"]
        S5["licenses/ (all)"]
    end
    subgraph project["New project root"]
        P1["AGENTS.md"]
        P2[".agents/skills/"]
        P3[".claude/settings.json"]
        P4[".codex/hooks.json"]
        P5["LICENSE"]
        P6[".claude/skills"]
    end
    S1 --> P1
    S2 --> P2
    S3 --> P3
    S4 --> P4
    S5 -- "chosen one only" --> P5
    P6 -. "symlink, or a copy if<br/>symlinks are unavailable" .-> P2
```

## Call sequence

```mermaid
sequenceDiagram
    actor User
    participant CC as Cookiecutter
    participant Pre as pre_gen_project.py
    participant Out as New project folder
    participant Post as post_gen_project.py
    participant Tools as uv, git, direnv, prek
    participant GH as GitHub

    User->>CC: uvx cookiecutter gh:OWNER/REPO
    CC->>CC: Clone template, read cookiecutter.json
    CC->>User: Ask questions
    User-->>CC: Answers
    CC->>Out: Create empty folder
    CC->>Pre: Run
    Pre-->>CC: Answers are valid
    CC->>Out: Write rendered files
    CC->>Post: Run
    Post->>Tools: Check required tools are installed
    Post->>Out: Set Python version and license
    Post->>Tools: git init, uv sync, direnv allow, prek install
    Post->>Out: Place agent files, delete data/
    Post->>Tools: Run project checks and tests
    Post->>Tools: Initial commit
    alt github_setup is None
        Post->>Tools: git remote add origin
    else private, internal or public
        Post->>GH: gh repo create and push
    end
    Post-->>CC: Done
    CC-->>User: Project ready
```

Cookiecutter renders the hooks as templates too, so `{{cookiecutter.license}}` in a hook is already
the real answer when the script runs. Both hooks run from inside the new project folder, which is
why their paths are relative to it.

## Pre-gen hook: check the answers

It changes nothing; it only stops generation early. The first failed check ends the run.

```mermaid
flowchart TD
    S(["main()"]) --> A{"package_name is a<br/>valid module name?"}
    A -- yes --> B{"line_length is an<br/>integer, 80 or more?"}
    B -- yes --> C{"python_version is 3.x,<br/>major.minor only?"}
    C -- yes --> D{"github_username valid?<br/>Blank is fine if<br/>github_setup is None"}
    D -- yes --> E{"project_name has no<br/>quotes or backslashes?"}
    E -- yes --> F{"author_name has no<br/>quotes or backslashes?"}
    F -- yes --> OK(["Render the files"])
    A -- no --> X(["ValueError: stop"])
    B -- no --> X
    C -- no --> X
    D -- no --> X
    E -- no --> X
    F -- no --> X
```

Python versions below 3.12 log a warning and continue.

## Post-gen hook: set up the project

`main()` calls these in order:

```mermaid
flowchart TD
    subgraph prepare["Prepare"]
        A["clear_parent_env<br/>check_prerequisites"]
    end
    subgraph fill["Fill in files"]
        B["set_python_version"] --> C["set_license"] --> D["Delete publish.yml<br/>if publish_on_pypi is No"]
    end
    subgraph tools["Set up tools"]
        E["git_init"] --> F["update_dependencies<br/>(runs uv sync)"] --> G["allow_direnv"] --> H["git_hooks<br/>(runs prek install)"]
    end
    subgraph place["Place agent files"]
        I["setup_agent_files"] --> J["remove_data_dir"]
    end
    subgraph finish["Verify and publish"]
        K["verify_generated_project"] --> L["git_initial_commit"] --> M["setup_remote"] --> N["notes"]
    end
    prepare --> fill --> tools --> place --> finish
```

The order matters in a few places:

- `set_license` and `setup_agent_files` read from `data/`, so `remove_data_dir` comes after both.
- `git_init` comes before `git_hooks`, since the hooks are installed into the repository.
- `verify_generated_project` comes before the commit, so any formatting it fixes is included.

## How each answer is used

```mermaid
flowchart LR
    Q1["project_name"] --> Q2["package_name"]
    Q2 --> F1["Folder, package and<br/>repository names"]
    Q3["github_username"] --> Q4["project_url"]
    Q2 --> Q4
    Q4 --> F2["README links,<br/>origin remote"]
    Q5["dependencies<br/>dev_dependencies"] --> F3["pyproject.toml"] --> F4["uv sync:<br/>uv.lock and .venv"]
    Q6["python_version"] --> F3
    Q6 --> F5["CI workflows"]
    Q7["line_length"] --> F3
    Q8["license"] --> F3
    Q8 --> F6["LICENSE"]
    Q9["author_name"] --> F3
    Q9 --> F6
    Q10["publish_on_pypi"] --> F7["Keep or delete<br/>publish.yml"]
    Q11["github_setup"] --> F8["Create a GitHub<br/>repository or not"]
```

`package_name` and `project_url` are only defaults built from earlier answers; either can be typed
over.

### Two kinds of placeholder

| Looks like | Filled by | When |
| --- | --- | --- |
| `{{cookiecutter.license}}` | Cookiecutter (Jinja) | Render step |
| `{python_version}`, `{dependencies}`, `{dev_dependencies}` | Post-gen hook (`read_write`) | After rendering |
| `{year}`, `{author_name}` in `data/licenses/` | Post-gen hook (`set_license`) | After rendering |

The second kind is needed because `.github/workflows` is listed in `_copy_without_render`: GitHub
Actions uses `${{ ... }}`, which Jinja would try to fill in. Dependencies also need reformatting
from a space-separated list into TOML.

## What happens when something fails

A hook that raises an error makes Cookiecutter delete the new folder. Add
`--keep-project-on-failure` to keep it for inspection.

| Problem | Result |
| --- | --- |
| Invalid answer | Stops; folder deleted |
| `uv` or `direnv` missing, or `gh` when `github_setup` is used | Stops; folder deleted |
| `uv sync` fails, for example on a misspelled dependency | Stops; folder deleted |
| `git commit` fails, for example with no git name or email configured | Stops; folder deleted |
| Symlink cannot be created (common on Windows) | Warning; skills are copied instead |
| Generated project fails its own checks or tests | Warning; project kept and committed |
| `project_url` is incomplete | Warning; no remote added |
| `gh repo create` fails | Error logged with a retry command; project kept |

## Where to make a change

| To change | Edit |
| --- | --- |
| A question or its default | `cookiecutter.json` |
| A validation rule | `hooks/pre_gen_project.py` |
| A setup step | `hooks/post_gen_project.py` |
| A file in generated projects | The same file under `{{cookiecutter.package_name}}/` |
| Agent instructions, skills or settings in generated projects | `{{cookiecutter.package_name}}/data/` |

To try a change locally without creating a GitHub repository, run this from the repository root. It
writes the project to `../uv_project`:

```sh
uvx cookiecutter . --no-input -o .. github_username=octocat github_setup=None
```
