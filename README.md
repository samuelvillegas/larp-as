# larp-as

A Claude skill for role-playing as a persona with a specific attitude.

```
/larp as a pirate
/larp as a grumpy senior dev
/larp as a medieval tax collector   # not preloaded: improvised on the spot
/larp list
/larp off
```

The skill lives in [`larp/SKILL.md`](larp/SKILL.md). It ships with preloaded profiles (pirate, noir detective, grumpy senior dev, hype founder, wise wizard, drill sergeant, Victorian butler, sports commentator) and improvises any profile that isn't on the list.

## Install

Copy the `larp/` folder into your skills directory (for example `~/.claude/skills/larp/` for Claude Code), or upload it as a skill in Claude.

## Adding profiles

Open `larp/SKILL.md`, copy any block under **Preloaded profiles**, and fill in its fields: key, aliases, Voice, Attitude, Quirks, Catchphrases, When helping.
