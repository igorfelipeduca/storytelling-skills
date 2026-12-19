# Storytelling Skills

[![skills.sh](https://img.shields.io/badge/skills.sh-storytelling--skills-black)](https://skills.sh/igorfelipeduca/storytelling-skills)
[![License: MIT](https://img.shields.io/github/license/igorfelipeduca/storytelling-skills)](LICENSE)

Agent skills that make AI-written narration sound like a person telling a story.

Ask a language model for a voiceover script and it usually hands back a list of clipped facts: words dropped to fit the time, every point glued on with "and", each scene written as if the others didn't exist. Read aloud, it sounds like a robot reading bullet points. These skills teach your agent to write narration for the ear instead: complete sentences, beats that cause or complicate each other, and a question at the start that the ending answers.

They came out of making narrated Instagram Reels about Magic: The Gathering in Brazilian Portuguese with a synthetic voice, and they work for any short narrated video in any language.

## Install

Install with the [skills CLI](https://github.com/vercel-labs/skills) from Vercel. It works with Claude Code, Codex, Cursor and [every other agent the CLI supports](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

```sh
npx skills add igorfelipeduca/storytelling-skills
```

| Command | What it does |
|---|---|
| `npx skills add igorfelipeduca/storytelling-skills` | Installs into the current project |
| `npx skills add igorfelipeduca/storytelling-skills -g` | Installs for every project on your machine |
| `npx skills add igorfelipeduca/storytelling-skills -a claude-code` | Installs for one agent only |
| `npx skills use igorfelipeduca/storytelling-skills@narration-script --agent claude-code` | Tries the skill once, without installing it |
| `npx skills update` | Updates your installed skills |

## Use it

Once installed, your agent loads the skill on its own when the task calls for it. Ask in plain words:

- "Write the narration for a 60-second Reel about how sourdough starters work."
- "This voiceover sounds robotic. Rewrite it so it flows."
- "My script is 20 seconds too long. Cut it without making it choppy."

## Skills

### `narration-script`

Writes or rewrites the narration of a short narrated video: Reels, TikTok, YouTube Shorts, explainers, or any voiceover read by a person or a TTS voice.

- **"But" and "therefore", never "and then."** Every beat either complicates the last one or follows from it. This is the rule Trey Parker and Matt Stone use to write South Park.
- **Cut ideas, not words.** When the script runs long, a whole point goes away and the sentences that stay keep their subjects, verbs and connectors.
- **One text first, scenes later.** The narration is written as one continuous piece and only then split into scenes, so the scenes connect.
- **An open loop.** The opening raises a question, the middle re-hooks, and the ending answers it before a single call to action.
- **No AI tells.** A final pass removes the patterns that make a script sound generated: forced triads, "it's not X, it's Y", dramatic one-line closers, stacked fragments.
- **Language notes.** Brazilian Portuguese is covered in [`references/pt-br.md`](skills/narration-script/references/pt-br.md), with before-and-after examples from real videos.

[Read the skill →](skills/narration-script/SKILL.md)

## Before and after

From a Reel about the card Uurg, Spawn of Turg, translated from Portuguese. Both versions are the same length.

**Before:** compressed sentences in a bare list.

> First: his power equals the number of lands in your graveyard. Each land you lose becomes damage. Second: every upkeep, he looks at the top of the library. If it's a land, it goes to the graveyard and grows. If it's a spell, you keep it to draw. Third: black and green, sacrifice a land and gain two life.

**After:** each sentence pulls the next one.

> Uurg's power is equal to the number of lands in your graveyard. So the more lands you lose, the stronger he gets. But how do you fill the graveyard? He starts on his own: in your upkeep, you look at the top card, and if it's a land, you send it to the graveyard. And when you want more, you pay one black and one green, sacrifice a land and gain two life.

## Repository layout

```
skills/
└── narration-script/
    ├── SKILL.md            # the method, the AI-tells table and the checklist
    └── references/
        └── pt-br.md        # notes and examples for Brazilian Portuguese
```

## Contributing

Pull requests are welcome, especially:

- **Notes for another language** as `skills/narration-script/references/<locale>.md`, following the shape of `pt-br.md`: register, connectors, tips for synthetic voices, and before-and-after examples.
- **A new storytelling skill** as `skills/<name>/SKILL.md`, with `name` and `description` in its frontmatter.

## Where the ideas come from

- **"But / therefore":** Trey Parker and Matt Stone, as told by [Cheatsheet](https://www.cheatsheet.com/entertainment/south-park-trey-parker-and-matt-stone-1-rule.html/) and in [Tony Zhou's video essay](https://nofilmschool.com/2015/04/tony-zhou-storytelling-video-essay-f-fake-therefore-but-and-then)
- **Writing for the ear:** [CBC's tips for radio writing](https://www.cbc.ca/radio/docproject/blog/the-craft-of-writing-for-radio-16-tips-from-a-veteran-script-writer-1.3562474), [NPR Training](https://www.npr.org/sections/npr-training/2025/05/30/g-s1-65814/the-journey-from-print-to-radio-storytelling-a-guide-for-navigating-a-new-landscape) and the [University of Florida](https://edis.ifas.ufl.edu/publication/WC193)
- **Natural text for TTS voices:** [Google Cloud](https://cloud.google.com/text-to-speech/docs/chirp3-hd-crafting)
- **Hooks and re-hooks in short-form video:** [Kane Kallaway](https://www.castmagic.io/podcast/rhythm-hooks-and-a-billion-views-kane-kallaways-short-form-video-content-secrets)
- **AI tells:** [blader/humanizer](https://github.com/blader/humanizer) and Wikipedia's "Signs of AI writing"
- **Structure and retention:** [youtube-scriptwriting](https://skills.sh/cdeistopened/skill-stack/youtube-scriptwriting) and [short-form-video-script](https://skills.sh/social-media-skills/skills/short-form-video-script)

## License

[MIT](LICENSE) © Igor Duca
