# Benchmark showcase / "benchmark flex" videos

Source: research from a conversation between Alex and Grok, relayed December 4, 2026, about https://x.com/superalesha/status/2128735068805812656 and follow-ups on CapCut, Linux, and Hermes. Topic: making polished "benchmark flex" / model showcase videos (like the Qwen4 / Strata ones on X), especially CapCut-style, and feasibility on a Hermes agent on Linux.

Tags: video-gen, CapCut, Hermes, Linux, benchmark-videos

## Style

Polished motion graphics, not raw terminal recordings:

- Dark space / particle backgrounds
- Animated numbers counting up
- Growing bar charts
- VRAM usage bars
- Consistent branding and logos

Square 1080x1080 is common for X.

## How people make them

- **CapCut** is the most common tool in the local LLM / X community for quick polished short videos. Features used include text animations, keyframes, particle effects, and templates. Official desktop page: https://www.capcut.com/tools/desktop-video-editor
- **After Effects**, or Envato / Motion Array templates, for more custom branded looks.
- **Programmatic:** Remotion (React to video) for developer-friendly animated stats. https://www.remotion.dev
- **AI-assisted:** generate keyframes with local models then animate, or use full local AI video pipelines.

## Skills in the agent ecosystem

In the agent / OpenClaw / Claude Code / Hermes ecosystem, CapCut-focused skills exist (examples named in the source: bggg-tiktok-capcut style skills, and various MCP servers for CapCut drafts). These can generate or modify CapCut draft folders (JSON structure) from templates, and apply styles, captions, and animations. They are shared as SKILL.md packages or GitHub repos.

There is not one universal "LLM benchmark video skill" yet, but CapCut automation pieces are circulating.

## CapCut on Linux and Hermes agent feasibility

CapCut Desktop is official for Windows and macOS only. There is no native Linux build. Wine/Proton is unreliable. Mobile CapCut works but is not ideal for agent control. The official desktop page lists support for Windows 7 or above (Windows 10 recommended) and macOS 10.14 or above, and does not list Linux: https://www.capcut.com/tools/desktop-video-editor

Practical paths for a Hermes agent on Linux:

**(a) CapCut draft generation.** The agent (with a CapCut skill) builds or clones a draft folder on Linux. The folder is then transferred to a Windows, Mac, or phone device to open in real CapCut for preview and export.

**(b) Fully native Linux** (preferred in the source for hands-off use). Skip CapCut. Use Remotion (https://www.remotion.dev), Blender + Python (https://www.blender.org/), MoviePy + FFmpeg (https://github.com/Zulko/moviepy, docs: https://zulko.github.io/moviepy/), or local AI video generation such as LTX-Video (https://github.com/Lightricks/LTX-Video) and Wan (https://wan.video, GitHub org: https://github.com/Wan-Video/). These are described as more agent-friendly: the agent can write scripts, generate assets, and render MP4 on the Linux box.

LocalCut AI and similar local "prompt-to-video" tools exist that aim for CapCut-like ease without CapCut.

## Recommendation (from the Grok conversation)

- For a CapCut aesthetic plus an existing template: the draft-generation approach (agent on Linux, then open the draft elsewhere).
- For fully hands-off work on a Linux box: Remotion or Blender, described as better for agents.
