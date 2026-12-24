# claude-skills

Agent skills for video editors and motion designers. They work with Claude Code and other agents that support [Agent Skills](https://agentskills.io).

## In this repo

**[product-video](skills/product-video/SKILL.md)** directs a launch film, product video or UI animation so it looks deliberate instead of generic. It covers brand limits, design before motion, easing, transitions, music tempo and sound, and a working loop from reference to final notes. It includes a [worked example](skills/product-video/references/worked-example-cache.md): the launch film for [Cache](https://github.com/sagarmohansingh02-cloud/cache).

```bash
npx skills add sagarmohansingh02-cloud/claude-skills --skill product-video
```

It decides what the film should be. To build it, pair it with a tool such as [HyperFrames](https://github.com/heygen-com/hyperframes).

## In their own repos

| Skill | What it does |
|---|---|
| [agent-ears](https://github.com/sagarmohansingh02-cloud/agent-ears) | Lets an agent measure sound: hits, tempo, loudness and silence |
| [video-to-after-effects](https://github.com/sagarmohansingh02-cloud/video-to-after-effects) | Measures how a video moves and rebuilds it as an After Effects comp |
| [hyperframes-to-ae](https://github.com/sagarmohansingh02-cloud/hyperframes-to-ae) | Turns a HyperFrames film into editable After Effects layers |
| [cuesheet-to-premiere](https://github.com/sagarmohansingh02-cloud/cuesheet-to-premiere) | Turns a sound cue list into a mix and a Premiere Pro timeline |
| [after-effects-scripting](https://github.com/sagarmohansingh02-cloud/after-effects-scripting) | After Effects scripting traps and their fixes, plus a macOS script runner |
| [edit-engine](https://github.com/sagarmohansingh02-cloud/edit-engine) | Learns an editing style from reference videos and plans new edits in it |

Install any of them the same way:

```bash
npx skills add sagarmohansingh02-cloud/agent-ears
```

## Which one do I need?

- **Planning a product film:** `product-video`
- **Learning how a reference was made:** `video-to-after-effects` for one move, `edit-engine` for a whole style
- **Cutting to music or checking sound:** `agent-ears`
- **Adding sound effects to an edit:** `cuesheet-to-premiere`
- **Working in After Effects:** `hyperframes-to-ae` and `after-effects-scripting`

## Credits

`product-video` builds on ideas from leo ([@leomeethewoo](https://x.com/leomeethewoo)) and Rexan Wong ([@rexan_wong](https://x.com/rexan_wong)), paraphrased and credited in its [sources](skills/product-video/references/sources.md).

## License

[MIT](LICENSE)
