# YK Skills: what I use to make games, videos and posts

**English** · [Türkçe](README.tr.md)

Made by **Yasir Kaya** ([yasirkaya.com](https://yasirkaya.com)) at **Yeda Games** ([yedagames.com](https://yedagames.com)), a one-person game studio.

The [Claude Code](https://claude.com/claude-code) skills and plugins I use to build small games, make short videos, run social media and polish interfaces, plus the ones I looked at and skipped.

This repository only links to other people's work. No third-party skill files are copied here, and every description is in my own words. Licenses are as shown by each repository at the time of writing (December 2026); check the source before you reuse anything.

## Contents

- [How to install and call a skill](#how-to-install-and-call-a-skill)
- [Game development](#game-development)
- [Video](#video)
- [Social media](#social-media)
- [Interface and design](#interface-and-design)
- [General and ideas](#general-and-ideas)
- [My own project skills](#my-own-project-skills)
- [Looked at, not installed](#looked-at-not-installed)

## How to install and call a skill

A skill is a folder with a `SKILL.md` file that tells the agent how to do one kind of task.

- **With the skills CLI:** `npx skills add <owner/repo>`, then pick what you want ([vercel-labs/skills](https://github.com/vercel-labs/skills)).
- **By hand:** copy the skill's folder into `~/.claude/skills/<name>/` (all projects) or `.claude/skills/<name>/` (one project).
- **Plugins:** add them from the Claude plugin directory, or follow the repository's README.
- **Calling:** most skills load on their own when your request matches their description. You can also type `/<name>`. Where a skill only runs when you type it, the table says so.

Read a skill before you install it, especially if it ships scripts.

## Game development

| Skill | What it does and when to use it | Why I picked it | Source and license |
|---|---|---|---|
| `pixijs` | Reference for PixiJS v8, split by topic. Use it before writing or fixing PixiJS code. | It comes from the PixiJS repository itself, and I only need one engine. | [pixijs/pixijs](https://github.com/pixijs/pixijs/tree/main/skills/pixijs) · MIT |
| `aso` | Audits and improves an App Store or Google Play listing: title, keywords, description, screenshots. Use it when preparing or revisiting a store page. | Store pages need their own checklist. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/aso) · MIT |
| `production-audit` | Checks whether an app is ready to ship, using only local evidence. Use it before a launch or after a big merge. | It does not send the code to an outside audit service. | [affaan-m/ECC](https://github.com/affaan-m/ECC/tree/main/skills/production-audit) · MIT |
| `game-trend-skills` (plugin) | Eight skills for mobile and web games: trend scans, idea generation and evaluation, social trends, metrics, build briefs, launching on no budget. | Made for solo developers with small budgets. | [malicaki/game-trend-skills](https://github.com/malicaki/game-trend-skills) · MIT |

## Video

| Skill | What it does and when to use it | Why I picked it | Source and license |
|---|---|---|---|
| `remotion-best-practices` | Entry point that sends the agent to the right Remotion guide. Start here for any video-in-React task. | All my videos are made with Remotion. | [remotion-dev/skills](https://github.com/remotion-dev/skills) · no license file detected |
| `remotion-create` | Starts a new Remotion video. | Part of the same set. | same repository |
| `remotion-markup` | Animation, effects, timing, audio and transitions. | The one I need most while writing a composition. | same repository |
| `remotion-captions` | Transcribes, shows and animates captions. | Many people watch with the sound off. | same repository |
| `remotion-multimedia` | Working with media files through Mediabunny, such as reading duration or size. | For footage and audio handling. | same repository |
| `remotion-render` | Exports video, stills or an editable timeline. | Last step of every video. | same repository |
| `remotion-studio` | Opens a live preview. | To check and adjust before rendering. | same repository |
| `video-shotcraft` (plugin) | Turns a web page or front end into a product video from shot "recipes", with camera moves and sound design. | A ready library of shots to borrow ideas from. | [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · Apache-2.0 |
| `motion-design` | Timing, easing and the classic animation principles. Use it for anything that moves. | Gives reasons for motion choices, not just presets. | [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) · MIT |
| `choreograph` | Decides the order and overlap when several things move together. | Stops a scene from looking like a pile of separate animations. | [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT |
| `animation-vocabulary` | Finds the proper name of an effect from a rough description. | Naming an effect makes it much easier to ask for. | [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT |

## Social media

Unless noted, these come from [social-media-skills/skills](https://github.com/social-media-skills/skills) (MIT). That repository holds over a hundred skills; I installed only the ones below. Several of them mention a publishing service, which you do not need in order to use the writing advice. They are written with English content in mind.

| Skill | What it does and when to use it | Why I picked it |
|---|---|---|
| `hook-writer` | Writes the first line or first three seconds. | The opening decides whether the rest is seen. |
| `caption-writer` | Writes post captions for each platform. | My default for any post text. |
| `carousel-writer` | Plans a swipeable multi-slide post. | Carousels have their own structure. |
| `story-writer` | Plans Instagram and Facebook Stories. | Stories are a different job from feed posts. |
| `reels-script` | Scripts an Instagram Reel, sound-off first. | My main short video format. |
| `tiktok-script` | Scripts a TikTok. | For platform differences. |
| `youtube-shorts` | Shorts scripts and strategy. | Same reason. |
| `short-form-video-script` | General craft of short vertical video: pacing, retention, endings. | The base the platform skills build on. |
| `scripting-and-storyboarding` | Two-column script, storyboard and shot list. | Planning shots first saves editing time. |
| `storytelling-and-narrative` | Adds tension, change and payoff to a post. | For development updates that need a story. |
| `before-after-and-transformation` | Honest before/after content. | Suits "look how this changed" posts. |
| `viral-reverse-engineering` | Works out why a post did well and what can be reused. | Also useful for critiquing my own finished video. |
| `hashtag-strategy` | A small, relevant hashtag set plus search keywords. | Replaces the old "30 hashtags" habit. |
| `instagram-growth` | Finds where growth is stuck and which skill can help. | A way to pick the next thing to fix. |

From [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) (MIT). I took three of its skills:

| Skill | What it does and when to use it | Why I picked it |
|---|---|---|
| `ig-viral` | Finds posts that beat their own account's usual numbers in a niche. Use it when looking for ideas. | Ranking by outlier beats ranking by raw views. |
| `ig-audit` | Reviews what you already posted. Use it once you have insights data. | To learn what to stop making. |
| `ig-profile` | Scores a profile out of 100 and rewrites weak parts. | Use it when updating the profile. |

**Marketing plugin** by Anthropic ([knowledge-work-plugins/marketing](https://github.com/anthropics/knowledge-work-plugins/tree/main/marketing), Apache-2.0): `brand-review`, `campaign-plan`, `competitive-brief`, `content-creation`, `draft-content`, `email-sequence`, `performance-report`, `seo-audit`. I keep it enabled for the planning, review and reporting work the writing skills above do not cover.

## Interface and design

| Skill | What it does and when to use it | Why I picked it | Source and license |
|---|---|---|---|
| `unslop` | Takes a generic, "AI-looking" interface and gives it its own character, fixing spacing, color, type, copy and motion in order. It is large, so I only call it when needed. | It starts from the product, not from a template. | [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky · CC-BY-4.0 |
| `make-interfaces-feel-better` | Small finishing details: spacing, shadows, hit areas, text wrapping, interaction states. | A short checklist for the last pass. | [affaan-m/ECC](https://github.com/affaan-m/ECC/tree/main/skills/make-interfaces-feel-better) · MIT |
| `animation-performance` | Keeps web animation smooth and finds the cause of dropped frames. | Games and sites have to run well on phones. | [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT |
| `review-animations` | Strict review of animation code. **Runs only when you type `/review-animations`.** | A second, harsher look at motion. | [emilkowalski/skills](https://github.com/emilkowalski/skills) · MIT |

## General and ideas

| Skill | What it does and when to use it | Why I picked it | Source and license |
|---|---|---|---|
| `grill-me` | Interviews you hard about a plan or design. **Runs only when you type `/grill-me`.** | Finds holes before any work starts. | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) · MIT |
| `grilling` | The same interview, which the agent can also start when your request calls for it. | `grill-me` relies on it. | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) · MIT |
| `caveman` | Very short answers with the technical facts kept. Say "stop caveman" to go back. | Saves reading time and usage limit. | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) · Apache-2.0 |

## My own project skills

I also wrote three small skills that live inside one project. They are not published here; this is what they do, in case you want to write your own.

| Skill | What it does |
|---|---|
| Trailer | Takes a video idea through script, footage, Remotion composition, frame checks and MP4. |
| Post | Prepares one social post: text, visual and hashtags, ready for me to publish myself. |
| Weekly plan | Reads what was posted and what changed that week, then proposes a content calendar. |

The pattern that works for me: each one is a short list of steps, reuses existing tools, and stops before anything goes public.

## Looked at, not installed

These are choices for a one-person setup with a limited usage budget, not judgments of quality.

| Skill or pack | Why not (for now) |
|---|---|
| [superpowers](https://github.com/obra/superpowers) | Steps into every coding task with its own process. Good for big features, heavy on usage. I may add it to a single project later. |
| [claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) | For animated story shorts. I will revisit it if I start that kind of project. |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills) | Downloads its rules from the web while it runs. |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | A large package that overlaps with `unslop` and the polish skill. |
| [last30days](https://github.com/mvanhorn/last30days-skill) | Useful for trend research. Reddit and Hacker News work without keys, other sources need setup. Not needed yet. |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Many engines; I only need PixiJS, which has its own skill. |
| [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | A full studio of agents and hooks. Too heavy on usage for my needs. |
| [claude-mem](https://github.com/thedotmack/claude-mem) | Runs a second agent in the background, and I already have memory. |
| [ECC, the whole pack](https://github.com/affaan-m/ECC) | Far more than one person needs. I took two skills from it. |
| [`seo-audit`](https://github.com/coreyhaines31/marketingskills) | The marketing plugin already has one. |
| [`ai-seo`](https://github.com/coreyhaines31/marketingskills) | Too early for me. |
| [`canvas-design`](https://github.com/anthropics/skills) | Poster design. I use Canva. |
| [`find-skills`](https://github.com/vercel-labs/skills) | I ask the agent to do the searching. |
| `ig-reel`, `ig-caption`, `ig-human` from [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | Built around English, and they overlap with `reels-script`, `hook-writer` and `caption-writer`. |
