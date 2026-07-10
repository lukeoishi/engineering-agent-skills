# Engineering Agent Skills

Agent Skills for taking a physical part from concept → parametric CAD → verified
exports → photoreal renders, and for coordinating the agents that do it. Every
practice here was paid for by a concrete failure or near-miss in real use; none of
it is theory.

**License: free for individuals and noncommercial use.** Companies and commercial
use require a paid license — see [LICENSE.md](LICENSE.md) and
[COMMERCIAL.md](COMMERCIAL.md). (PolyForm Noncommercial 1.0.0 — source-available,
deliberately not OSI open source.)

## The skills

| Skill | What it does | Triggers when you're… |
|---|---|---|
| [`hardware-cad-pipeline`](hardware-cad-pipeline/) | Physical part from concept → dimensionally-correct parametric CAD → verified STEP/STL/GLB → photoreal renders. Tool selection (OpenSCAD / build123d / Fusion 360 MCP / Blender), dimension authority, tolerances & DFM, prototyping, artifact verification. Ships three tested scripts (mesh measurement, export verification, Fusion MCP probe). | modeling or dimensioning a part, producing STL/STEP/GLB, rendering a product, connecting to Fusion 360, writing OpenSCAD/build123d/CadQuery, preparing for 3D printing |
| [`agent-orchestration`](agent-orchestration/) | Coordinating multiple AI agents on one project without them corrupting each other's work or shipping unverified output: file-territory scoping, quality gates, verify-the-artifact-not-the-report, model selection by criticality, steering running agents, recovering from agent death. | spawning subagents, planning a multi-agent pipeline, reviewing a subagent's work, recovering a killed agent, staging any long task |

## Install

These follow the **open Agent Skills standard** (a `SKILL.md` plus optional
`references/`, `scripts/`, `assets/`), so they work unmodified in any agent that
supports it — opencode, Codex CLI, Claude Code, Cursor, Gemini CLI, Copilot,
Windsurf, Goose, and 40+ others. Nothing here is tied to one vendor.

**Any agent (recommended)** — installs to every AI tool you have at once:
```
npx skills add lukeoishi/engineering-agent-skills
```
Target a specific tool with `--agent opencode` (or `codex`, `claude-code`, …),
or list what's available first with `npx skills list lukeoishi/engineering-agent-skills`.

**Manual** — copy a skill folder into wherever your agent looks for skills:

| Agent | Location |
|---|---|
| opencode | `.opencode/skill/` (project) or `~/.config/opencode/skill/` (global) |
| Codex CLI | `~/.codex/skills/` |
| Claude Code | `.claude/skills/` (project) or `~/.claude/skills/` (global) |
| others | see your agent's skills documentation |

**Claude Code plugin marketplace** (optional, Claude Code only):
```
/plugin marketplace add lukeoishi/engineering-agent-skills
/plugin install engineering-suite@engineering-agent-skills
```
Single-skill bundles: `hardware-cad@engineering-agent-skills` / `agent-orchestration@engineering-agent-skills`.

## About

I wrote these skills for my own engineering work — designing and dimensioning
physical parts, driving them through CAD and rendering toolchains, prototyping them,
and coordinating the AI agents that help me do it.

They began as private working notes: the practices I found myself re-deriving on
every project, the traps that cost me hours before I understood them, and the
verification scripts I kept rewriting from scratch. Over time they became the thing
I reach for whenever I start something physical — so they're published here in the
hope they're useful to others doing the same.

They are not theory. The failure catalogue in them — phantom duplicate bodies in a
mesh, self-contradictory measurements, cameras rendering from beneath the floor
plane, agents reporting success their own output contradicted, an enclosure
specified too small to contain its own components — is a list of things that
actually happened, each one paid for in time before it was understood.

— Luke Oishi

## Caveats, honestly

- Test before you rely on it: skills steer an agent; they don't guarantee outcomes.
- The Fusion 360 MCP material reflects Autodesk's 2026 behavior (license gating,
  exposed tools) and may drift as Autodesk iterates.
- `hardware-cad-pipeline`'s scripts need `python3` with `trimesh` + `numpy`.

## Commercial use

See [COMMERCIAL.md](COMMERCIAL.md) — licensing is handled case by case and is
deliberately low-friction.
