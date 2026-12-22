<p align="center">
  <img src="docs/assets/banner.svg" alt="agent-maintenance: find overlapping agent skills, merge them, archive the originals. Completed project, 2026, by Lazaros Varvatis." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-completed-d6a94f" alt="Status: completed">
  <img src="https://img.shields.io/badge/final_version-0.3.0-5fc3b8" alt="Final version: 0.3.0">
  <img src="https://img.shields.io/badge/python-3.11_%7C_3.12-3776ab" alt="Python 3.11 and 3.12">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-lightgrey" alt="License: MIT"></a>
</p>

> [!NOTE]
> **This project is complete and no longer maintained.**
> It was built between March and July 2026, when skill libraries for coding agents were still curated by hand. Today's agents load skills on demand and can rewrite them themselves, so the tool is no longer needed. It stays here as a record of that work. The code still runs and its tests pass.

`agent-maintenance` is a local command-line tool for people who had collected too many skill files for their coding agents. It finds skills that overlap, merges each group into one, and moves the originals into a dated archive. Nothing is ever deleted.

Its companion project, [skill-refine](https://github.com/LAKITALKS/skill-refine), looks at the quality of a single skill. This one looks at the whole library.

## How it works

```mermaid
flowchart LR
    A["Skill library<br/>flat .md files and<br/>SKILL.md folders"] --> B["Compare<br/>text embeddings"]
    B --> C["Group<br/>overlapping skills"]
    C --> D["Merge<br/>Claude, Ollama or<br/>rule-based"]
    D --> E["One skill<br/>per group"]
    D --> F["Originals in<br/>.archive/YYYY-MM-DD/"]
```

| Command | What it does |
|---|---|
| `forge status` | Shows the state of a library without changing it |
| `forge scan` | Lists overlapping skills and merge groups |
| `forge run` | Merges the groups and archives the originals (`--dry-run` for a preview) |
| `loadout prepare` | Picks the most relevant skills for one task and writes them to `CONTEXT.md` |

## A real result

The file [`react_component_lifecycle__merged_3_skills.md`](examples/skills/react_component_lifecycle__merged_3_skills.md) was produced by the tool in March 2026. Three React skills on lifecycle, `useEffect` patterns and hook debugging became one. The header records where it came from:

```yaml
source_skills:
- react_component_lifecycle
- react_useeffect_patterns
- react_hooks_debugging
merged_by: agent-maintenance
merge_method: llm
```

## Design decisions

**Refuse rather than guess.** Without an embedding model, the tool falls back to placeholder similarity scores that mean nothing. Since v0.3.0 it refuses to merge on that basis:

<p align="center">
  <img src="docs/assets/refused-merge.svg" alt="Terminal output: forge run stops with an error because placeholder embeddings are active, and explains how to install real ones." width="820">
</p>

**Archive, never delete.** Originals are moved to a dated folder. A skill that is a folder moves as a whole, with its scripts and reference files.

**Work without an API key.** Merging uses Claude if a key is set, a local Ollama model if one is running, and a rule-based merge otherwise.

## What time overtook

- **Choosing skills for a task.** `loadout` picked skills before a session started. Agents such as Claude Code now do this themselves, during the session.
- **Merging skills into one text.** Skills grew from single text files into folders with scripts and references. A merge that writes one Markdown file cannot carry those over.
- **Similarity as the signal.** Two skills can read alike and still be separate on purpose. Deciding that takes judgement, not a similarity score.

## Timeline

| Date | Version | Milestone |
|---|---|---|
| 28 March 2026 | 0.1.0 | Scan, merge, archive and task loadouts |
| 30 March 2026 | 0.2.0 | Local models through Ollama, better rule-based merge, `forge status` |
| 7 July 2026 | 0.3.0 | Folder skills (`SKILL.md`), refusal of unsafe merges |
| December 2026 | – | Project closed |

## Reference

<details>
<summary><b>Installation</b></summary>

`agent-maintenance` was never published on PyPI. Install it from the repository:

```bash
git clone https://github.com/LAKITALKS/agent-maintenance
cd agent-maintenance
pip install -e .
```

**Optional extras:**

```bash
# Semantic similarity via local sentence-transformers (~80 MB model download)
pip install -e ".[embeddings]"

# LLM-compressed meta-skills via Anthropic Claude
pip install -e ".[llm]"

# Everything
pip install -e ".[embeddings,llm]"

# Development (tests, linting, type-checking — includes pytest + pytest-cov)
pip install -e ".[dev]"
```

Run the test suite with `pytest` once the `[dev]` extra is installed.

> **Safety note:** without the `[embeddings]` extra the tool falls back to
> deterministic *stub* embeddings whose similarity scores are **not** semantically
> meaningful. `forge scan` and `forge run --dry-run` still work (and label their
> output as stub-based), but a destructive `forge run` is **refused** unless you
> pass `--allow-unsafe-stub-merge` (intended for tests/demos only).

</details>

<details>
<summary><b>Quickstart</b></summary>

```bash
# Health overview — read-only snapshot of your library
agent-maintenance forge status --skills-dir ./skills

# Scan — see what's redundant and which skills could be merged
agent-maintenance forge scan --skills-dir ./skills

# Dry run — preview what forge run would do, without touching files
agent-maintenance forge run --skills-dir ./skills --dry-run

# Full forge pass — merge, archive, write meta-skills
agent-maintenance forge run --skills-dir ./skills --archive-dir .archive

# Prepare a focused loadout for a specific task
agent-maintenance loadout prepare \
  --task "Refactor the authentication module" \
  --skills-dir ./skills \
  --top-k 5
```

</details>

<details>
<summary><b>Skill file format</b></summary>

Two on-disk layouts are supported and can be mixed freely in one directory:

**1. Legacy flat skills** — a standalone Markdown file `skills/<name>.md`:

```markdown
---
name: react_useeffect_patterns
description: Correct patterns for useEffect — dependencies, cleanup, and avoiding stale closures
tags: [react, hooks, useeffect, typescript, frontend]
version: "1.0"
---

# React useEffect Patterns

...content...
```

**2. Folder skills** — the standard Agent Skills layout `skills/<name>/SKILL.md`,
optionally alongside scripts, references, or assets in the same folder:

```
skills/
├── code_review.md                 # flat skill
└── react_useeffect_patterns/      # folder skill
    ├── SKILL.md                    # parsed as the skill
    ├── reference.md               # travels with the skill when archived
    └── scripts/check.py
```

`SKILL.md` needs only minimal frontmatter (`name` and `description`); `tags` are
optional and their absence is never an error. If `name` is omitted it defaults to
the folder name. When a folder skill is archived, **the entire folder** is moved —
scripts and assets included — never just the `SKILL.md`.

Discovery is one level deep: only `skills/*.md` and `skills/<name>/SKILL.md` are
picked up. Hidden folders (including `.archive/`) and more deeply nested
`SKILL.md` files are ignored.

Skills without frontmatter are accepted — name defaults to the filename (or folder)
stem, description is inferred from the first heading.

</details>

<details>
<summary><b>Configuration file</b></summary>

Create `agent-maintenance.toml` in your project root to set defaults:

```toml
# agent-maintenance.toml
skills_dir = "skills"
archive_dir = ".archive"
output_dir  = "loadout"
top_k       = 5
similarity_threshold = 0.75

# LLM model for forge merges (default: claude-haiku-4-5-20251001)
# llm_model = "claude-sonnet-4-6"

# Embedding model for similarity (default: all-MiniLM-L6-v2)
# embedding_model = "all-MiniLM-L6-v2"
```

CLI flags always override the config file.

</details>

<details>
<summary><b>LLM providers</b></summary>

`forge run` resolves the best available LLM in this order:

| Priority | Provider | Requires |
|---|---|---|
| 1 | **Anthropic Claude** | `ANTHROPIC_API_KEY` + `pip install agent-maintenance[llm]` |
| 2 | **Ollama** (local) | Ollama running at `localhost:11434` — no API key, no extra install |
| 3 | **Structural fallback** | always available |

**Anthropic:**

```bash
pip install agent-maintenance[llm]
export ANTHROPIC_API_KEY="sk-ant-..."
agent-maintenance forge run --skills-dir ./skills
```

**Ollama:**

```bash
# Install Ollama: https://ollama.com
ollama pull llama3.2
ollama serve
# agent-maintenance auto-detects it — no config needed
agent-maintenance forge run --skills-dir ./skills
```

Override the Ollama server or model via environment variables:

```bash
export OLLAMA_HOST="http://myserver:11434"
export OLLAMA_MODEL="mistral"
```

The model can also be set via `llm_model` in `agent-maintenance.toml`.

</details>

<details>
<summary><b>Safety guarantees</b></summary>

| Guarantee | How |
|---|---|
| Originals never deleted | `forge run` moves files to `.archive/YYYY-MM-DD/`, never `rm` |
| Folder skills stay intact | Folder skills are archived as whole folders — scripts and assets included, never just `SKILL.md` |
| No merge on meaningless data | Destructive `forge run` is refused under stub embeddings unless `--allow-unsafe-stub-merge` is passed |
| Preview before committing | `--dry-run` flag on every destructive command |
| Fallback on missing provider | Stub providers keep the tool functional without any API key |
| No key leakage | API keys are never logged, printed, or included in exceptions |

</details>

<details>
<summary><b>Project layout and tests</b></summary>

```
src/agent_maintenance/
├── cli/          # Typer-based commands: forge status, forge scan, forge run, loadout prepare
├── core/         # Shared: Skill model, Markdown+YAML parser, AppConfig
├── forge/        # reader · normalizer · comparator · clusterer · merger · archiver · writer
├── loadout/      # ranker · selector · writer
└── providers/    # Pluggable: EmbeddingProvider, LLMProvider (Anthropic, Ollama, stub) + factory
```

The test suite has 141 tests. It ran on Python 3.11 and 3.12 in GitHub Actions, together with `ruff`.

</details>

## Author

Designed and built by **Lazaros Varvatis** ([@LAKITALKS](https://github.com/LAKITALKS)).

Released under the [MIT License](LICENSE). © 2026 Lazaros Varvatis
