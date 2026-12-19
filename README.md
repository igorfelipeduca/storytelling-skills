# Storytelling skills

Agent skills for writing narration that sounds spoken and tells a story.

They came out of making narrated Reels in Brazilian Portuguese with an AI voice. The scripts the model wrote kept coming out clipped and list-like: words dropped to fit the time, facts chained with "and", every scene written on its own. These skills collect what fixed it.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for any agent it supports (Claude Code, Codex, Cursor and others):

```sh
npx skills add igorfelipeduca/storytelling-skills
```

Add `-g` to install it for every project, or `-a claude-code` to install it for one agent only.

## Skills

| Skill | What it does |
|---|---|
| [`narration-script`](skills/narration-script/SKILL.md) | Writes or rewrites the narration of a short narrated video so it sounds spoken and flows: "but" and "therefore" between beats, cutting ideas instead of words, one continuous text split into scenes, an open loop that the ending closes, and a pass that removes AI tells. Includes notes for Brazilian Portuguese. |

## Where the ideas come from

- Trey Parker and Matt Stone's "but / therefore" rule, as told in [Cheatsheet](https://www.cheatsheet.com/entertainment/south-park-trey-parker-and-matt-stone-1-rule.html/) and [Tony Zhou's video essay](https://nofilmschool.com/2015/04/tony-zhou-storytelling-video-essay-f-fake-therefore-but-and-then)
- Writing for the ear: [CBC's tips for radio writing](https://www.cbc.ca/radio/docproject/blog/the-craft-of-writing-for-radio-16-tips-from-a-veteran-script-writer-1.3562474), [NPR Training](https://www.npr.org/sections/npr-training/2025/05/30/g-s1-65814/the-journey-from-print-to-radio-storytelling-a-guide-for-navigating-a-new-landscape), [University of Florida](https://edis.ifas.ufl.edu/publication/WC193)
- Natural text for TTS voices: [Google Cloud](https://cloud.google.com/text-to-speech/docs/chirp3-hd-crafting?hl=pt-br)
- Hooks and re-hooks in short-form video: [Kane Kallaway](https://www.castmagic.io/podcast/rhythm-hooks-and-a-billion-views-kane-kallaways-short-form-video-content-secrets)
- The AI-tells list draws on [blader/humanizer](https://github.com/blader/humanizer) and Wikipedia's "Signs of AI writing"
- Script structure and retention: [youtube-scriptwriting](https://skills.sh/cdeistopened/skill-stack/youtube-scriptwriting) and [short-form-video-script](https://skills.sh/social-media-skills/skills/short-form-video-script)

## License

[MIT](LICENSE)
