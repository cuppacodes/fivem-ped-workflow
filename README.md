# fivem-ped-workflow

Peds and clothing for FiveM / GTA V Enhanced: streamed vs non-streamed peds, freemode addon clothes (ydd / ytd / ymt /
shop meta), addon peds (`peds.meta`), Sollumz drawable dictionaries, cloth, gen9, and a symptom table. Values follow
Rockstar's own files, not forum lore.

It is packaged as a [Claude Code](https://claude.com/claude-code) skill: [SKILL.md](SKILL.md) is the full manual, and
it reads fine as a plain guide too.

## Install

```bash
git clone https://github.com/cuppacodes/fivem-ped-workflow ~/.claude/skills/fivem-ped-workflow
```

The skill folder must be named `fivem-ped-workflow`.

## Companion skills

These skills point at each other by name; install the ones you need:

- [blender](https://github.com/cuppacodes/blender-skill)
- [fivem-prop-workflow](https://github.com/cuppacodes/fivem-prop-workflow)
- [fivem-vehicle-workflow](https://github.com/cuppacodes/fivem-vehicle-workflow)
- Rivo MLO (the Rivo Toolkit skill, when installed beside this one) for Rivo interiors
- [fivem-weapon-workflow](https://github.com/cuppacodes/fivem-weapon-workflow)
- [fivem-local-harness](https://github.com/cuppacodes/fivem-local-harness)

A full character (fursona, VRChat, master rig) is authored outside GTA, then ported with this skill. Rockstar's way
is the default: check a vanilla asset instead of guessing. Keep game dumps out of repos (they are Rockstar's data).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
