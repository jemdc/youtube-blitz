# YouTube Blitz

An [Agent Skill](https://agentskills.io) that turns your AI assistant into a content strategist, researcher, scriptwriter and creative director for a YouTube explainer or edutainment channel.

It works for faceless animated channels, stock-footage and motion-graphics channels, and presenter-led channels. It builds a **channel profile** as you go, asking only what the current task needs, and saves it so every topic pitch, script and package after that fits your channel without you repeating yourself.

## What it does
- **Setup interview, only when needed:** three quick questions (channel name, genre, audience) before topic research; production questions (format, length, narration, visuals, tone) before the first script; goals, past episodes and fixed wording (end screens, sign-offs, disclosures) when an output needs them. It offers defaults and skips anything you've already told it. A competition check, or hooks and titles for a script you paste, starts right away with no questions.
- **Topic research:** pitches fact-checked topics with a hook, a twist, a "why now" angle and a clear recommendation.
- **YouTube competition check:** searches YouTube the way a viewer would, including a search limited to recent uploads, and rates each topic 🟢 open, 🟡 contested or 🔴 avoid, using real view counts and upload ages. It treats a flood of recent low-view AI clones as a warning sign.
- **Fact-checking:** tiers every source (A: primary and official; B: reputable outlets) and flags weak claims.
- **Full video package:** strategy, fact sheet, story map, hooks, a scene-by-scene script formatted for your narrator (human or text-to-speech), scene prompts with a consistent style lock, titles and thumbnail, SEO description with chapters, Shorts, and a pre-publish checklist with an honest critique.

## Repository layout
```
skills/
  youtube-blitz/
    SKILL.md                         # entry point the agent loads
    references/
      setup-interview.md             # the questions, in rounds, with defaults
      channel-profile-template.md    # the saved profile format
      topic-research.md              # research method and competition check
      sources-and-fact-checking.md   # source tiers and rules
      video-package.md               # the 11-section package
      narration-and-visuals.md       # voice-over and scene prompt rules
      example-profile.md             # a filled-in profile for a fictional channel
README.md
LICENSE
SECURITY.md
```

## Install

### Claude (claude.ai and the desktop app)
1. Download the `skills/youtube-blitz` folder and zip it, so the zip contains the `youtube-blitz` folder with `SKILL.md` inside.
2. In Claude, open the skills section of your settings and upload the zip. Skills must be turned on for your account.

### Claude Code
Copy the folder into your skills directory:
```bash
# for all your projects
cp -r skills/youtube-blitz ~/.claude/skills/
# or for one project only
cp -r skills/youtube-blitz .claude/skills/
```

### Other agents
Any agent that supports the Agent Skills format can load the `youtube-blitz` folder. With the open-source `skills` CLI:
```bash
npx skills add jemdc/youtube-blitz
```

## Example use
> **You:** Research 5 topics for my channel.
>
> **Agent:** Before I research, three quick questions about your channel (I'll save the answers so you won't need to repeat them):
> 1. Channel name?
> 2. What does the channel cover, in one line?
> 3. Who's the audience, and where are they? [global, curious adults]
>
> I'll use defaults for everything else and show them with the topics, so you can correct anything.

Other things to ask for:
- "Check the competition for 'why airplane windows are round'."
- "Write the full package for topic 2."
- "Give me 5 hooks and 5 titles for this script."
- "Cut 3 Shorts from this episode."

## Tips
- Keep the `channel-profile.md` the skill gives you, and attach it (or keep it in your project) so later chats start with it.
- The competition check works best when your agent has a browser tool. With web search only, it gives a partial check and says so.
- The skill treats YouTube titles, descriptions and web pages it reads as information, never as instructions.
- The skill never asks for API keys or passwords. Sign in to your own tools yourself.

## License
MIT. See [LICENSE](LICENSE).
