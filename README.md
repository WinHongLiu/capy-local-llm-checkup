# Local LLM Checkup (Capy plugin)

A pure-Skill Capy plugin that answers one question: can this machine
run a local LLM, and if so, which model and which engine?

It runs read-only checks (GPU/VRAM, RAM, disk, Docker, ports,
existing runtimes), judges a capability tier from VRAM with KV-cache
headroom included, and reports a concrete Ollama or vLLM plan.
It installs and downloads nothing without asking.

## Layout

- `plugin.json` - Agent Plugins manifest (skills only, so it is
  eligible for the public Capy marketplace)
- `skills/local-llm-checkup/SKILL.md` - the checkup workflow

## Install (before marketplace listing)

Settings → MCP & plugins → Add your own → GitHub repository, or use
the direct link once this is pushed to GitHub:

https://capy.ai/settings/mcp?github=https://github.com/<owner>/<repo>

## Status

v0.1.0 skeleton. TODO: test on a Windows NVIDIA machine and a Linux
box, add an icon, then push to GitHub and submit for the marketplace
via Capy Support.
