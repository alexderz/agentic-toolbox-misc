# Steady_Alex bookmarks, 2026-12-06

Account @Steady_Alex (default X connector, id 2093905271701590017, confirmed via get_users_me). Folders: Cool tech to try, Moodils, Keep an eye on this, tech updates, TL;DR?, Memes, Cyber.

Two items filed today, both unfiled (not in any of the named folders). 0 memes.

Times below are America/Chicago (CST, UTC-6).

## Morning run (~7:46am CT)

### Unfiled

**Google design toolkit for coding agents (11 resources, @RealMarvelX)**
- Post: https://x.com/RealMarvelX/status/2129124480827957477 (@RealMarvelX, MAIL; Dec 5 2026, 2:03am CT). Full text via note_tweet. Video (19.0 s, 2160×2700): https://x.com/RealMarvelX/status/2129124480827957477/video/1
- What: a long post listing 11 existing Google resources for agents building UI with Gemini, Antigravity, or Claude Code, covering design systems, frontend skills, animations, accessibility, image generation, and video prompting. All 11 t.co links expanded from note_tweet entities and verified at filing.
- Resources (licenses, stars, and dates from the GitHub API or the official pages at filing; dates CT):

1. Gemini Frontend Design — https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design
   - Skill file: https://github.com/google-gemini/demolab/blob/main/skills/gemini-frontend-design/SKILL.md
   - Repo: https://github.com/google-gemini/demolab (`google-gemini/demolab`). Description: "Skills, prompts, and scripts used to build and reproduce Gemini model demos." README title: Gemini DemoLab, "a library of creative, frontend, and experimental agent skills from the Gemini team."
   - SKILL.md front matter: name `gemini-frontend-design`, author "Google Gemini", origin `gemini-original`, version 1.0.0. Description: design and build polished websites and web apps tailored to the brief; layout, color, typography, custom imagery, and motion.
   - The demolab README Performance section states: "Our evaluations found that users prefer frontend designs generated with this skill over frontend designs with no skills 67% of the time, and 75% of the time against popular third-party frontend design skills." The README also states the skill "has been drafted to get the best out of Gemini 4 models for frontend design."
   - License: Apache-2.0 (repo LICENSE and skill front matter). The README states "This is not an officially supported Google product."
   - Stars: 4,887. Created Oct 20 2026, 5:05am CT. The skill path was added in a single commit on Nov 10 2026, 5:38am CT (`dbb8bb45b2`, "feat: add gemini-frontend-design skill and plugin manifests"). No GitHub releases. Last push Nov 27 2026, 7:47am CT.

2. DESIGN.md specification — https://github.com/google-labs-code/design.md
   - Official spec page (repo homepage; `stitch.withgoogle.com` 302 to): https://stitch.google.com/docs/design-md/specification
   - Repo description: "A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system."
   - License: Apache-2.0. Stars: 29,619. Created Apr 10 2026, 12:54pm CT. First release 0.1.0 (Apr 21 2026, 12:29pm CT). Latest release 0.4.0 (Jul 27 2026, 4:15pm CT): https://github.com/google-labs-code/design.md/releases/tag/0.4.0. Last push Nov 17 2026, 8:55pm CT.

3. Atmospheric Glass — https://github.com/google-labs-code/design.md/blob/main/examples/atmospheric-glass/DESIGN.md
   - An example DESIGN.md in the same `design.md` repo (Apache-2.0). Added Apr 11 2026, 1:50am CT in commit `f1cd092727` with two other examples (paws-and-paths, totality-festival). The commit message describes it as a weather-app example using glassmorphism and Inter.

4. /extract-design-md — https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-design/skills/extract-design-md
   - Skill file: https://github.com/google-labs-code/stitch-skills/blob/main/plugins/stitch-design/skills/extract-design-md/SKILL.md
   - Parent repo: https://github.com/google-labs-code/stitch-skills (Apache-2.0, 16,882 stars). Description: "A library of Agent Skills designed to work with the Stitch MCP server." Compatibility stated for coding agents such as Antigravity, Gemini CLI, Claude Code, and Cursor. Homepage (`stitch.withgoogle.com` 302 to): https://stitch.google.com/docs/mcp/setup
   - Skill name `stitch::extract-design-md`. Description: extract a DESIGN.md design system from frontend source code (React, Vue, Svelte, Angular, plain HTML/CSS, or other web frameworks) or from a live website URL.
   - Repo created Jan 16 2026, 11:17am CT. Release v1.0 (May 18 2026, 1:02pm CT): https://github.com/google-labs-code/stitch-skills/releases/tag/v1.0. The extract-design-md path is present from the May 10 2026, 11:18am CT plugin-architecture refactor; last commit on the path Dec 3 2026, 6:16pm CT. Last push of the repo Dec 5 2026, 2:55pm CT.

5. /enhance-prompt — https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-utilities/skills/enhance-prompt
   - Skill file: https://github.com/google-labs-code/stitch-skills/blob/main/plugins/stitch-utilities/skills/enhance-prompt/SKILL.md (same stitch-skills repo, Apache-2.0)
   - Skill name `enhance-prompt`. Description: transforms vague UI ideas into polished, Stitch-optimized prompts.
   - Present from the same May 10 2026, 11:18am CT plugin-architecture commit (only commit on this path).

6. /modern-web-guidance — https://github.com/GoogleChrome/modern-web-guidance
   - Docs (`goo.gle/modern-web-guidance` 302 to): https://developer.chrome.com/docs/modern-web-guidance
   - Description: "Keep your coding agent up to date with the latest web best practices."
   - License: Apache-2.0 for software code; the README states documentation and guide content under `guides/` is CC-BY-4.0.
   - Stars: 29,331. Created Mar 23 2026, 12:49pm CT. Latest release v1.0.3 (Nov 30 2026, 8:55am CT): https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.3. Last push Dec 2 2026, 1:52pm CT.

7. /a11y-debugging — https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/main/skills/a11y-debugging
   - Skill file: https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/skills/a11y-debugging/SKILL.md
   - Parent repo: https://github.com/ChromeDevTools/chrome-devtools-mcp (Apache-2.0, 61,196 stars). Description: "Chrome DevTools for coding agents." Docs: https://developer.chrome.com/docs/devtools/agents
   - Skill name `a11y-debugging`. Description: uses Chrome DevTools MCP for accessibility debugging and auditing based on web.dev guidelines (semantic HTML, ARIA labels, focus states, keyboard navigation, tap targets, and color contrast).
   - Repo created Sep 11 2025, 5:39am CT. The skill path was added Feb 20 2026, 6:34am CT (`b0c6d042e4`). Latest release chrome-devtools-mcp v1.15.0 (Dec 2 2026, 6:51am CT): https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.15.0. Last push Dec 3 2026, 9:55am CT.

8. Nano Banana guide — https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana
   - Google Cloud Blog, "The ultimate Nano Banana prompting guide," March 5, 2026. Authors listed: Khulan Davaajav (Product Marketing Manager, Google Cloud) and Hussain Chinoy. Covers prompting for Nano Banana image-generation models (Gemini 3.1 Flash Image / Nano Banana 2 and Gemini 3 Pro Image / Nano Banana Pro), including generation, editing, web-search-backed images, text rendering, and camera/lighting direction.

9. Veo 3.1 guide — https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
   - Google Cloud Blog, "The ultimate prompting guide for Veo 3.1," October 15, 2025. Same listed authors. The post states Veo 3.1 is stable and generally available for production on Vertex AI, and covers cinematography, audio, image-to-video, ingredients-to-video, first-and-last-frame transitions, and workflows with Gemini 2.5 Flash Image (Nano Banana).

10. Google's AI-era visual identity — https://design.google/library/google-ai-era-visual-identity
    - Google Design article, title "Designing Google for the AI Era" (heading "Google in the AI Era"). Description: "Explore how Google crafted a unified visual language for the AI era, blending hue-shifted colors, dynamic icons, and refined typography." Words: Maggie Zhang. The article page does not state a publication date.

11. Learn Responsive Design — https://web.dev/learn/design
    - Google web.dev course, title "Learn Responsive Design." og:description: "A course exploring all aspects of responsive design. Learn how to make sites that look great and work well for everyone."

- Size/hardware: not stated (skills, docs, and blog posts; no model weights in the list).
- Release/source: post Dec 5 2026, 2:03am CT; the 11 resources are existing Google repos and pages (dates above).

**"20 open-source repositories" for an AI game studio (@RealMarvelX)**
- Post: https://x.com/RealMarvelX/status/2129108022362309051 (@RealMarvelX, MAIL; Dec 5 2026, 12:58am CT). Full text via note_tweet. Video (10.0 s, 1920×1440): https://x.com/RealMarvelX/status/2129108022362309051/video/1
- What: an English-language list of the same 20 open-source repos previously filed from @double_burger_2 in the Afternoon run section of [iris/2026-12-04-steady-alex-bookmarks.md](2026-12-04-steady-alex-bookmarks.md) ([PR #64](https://github.com/alexderz/agentic-toolbox-misc/pull/64)). The 20 t.co links expand to the same GitHub repos, in the same order and the same five groups (game-dev skills and workbenches 1–6, engine and modeling MCPs 7–10, engines, physics, and frameworks 11–14, 3D assets, effects, and music 15–18, automated playtesting and modding 19–20). No repos differ.
- Item 18's t.co expands to https://github.com/ACE-Step/ACE-Step-1.5, which returns HTTP 301 to https://github.com/ACE-Music/ACE-Step-1.5, the URL already recorded in that earlier note. GitHub serves both paths as the same repository (`ACE-Music/ACE-Step-1.5`, MIT, 15,556 stars at this filing).
- Release/source: post Dec 5 2026, 12:58am CT. The earlier list post is https://x.com/double_burger_2/status/2128762823241277481 (Dec 4 2026, 2:06am CT).
