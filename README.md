# formal-humanizer

This repository holds formal-humanizer, a Claude skill that rewrites AI-sounding drafts into natural, slightly formal prose. It combines the standard humanizer patterns with eight house style rules that cover sentence length, sentence openings, negation, register, compound sentences, enumerations, the way cause is expressed and, above all, keeping the meaning unchanged.

The patterns follow Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), which a scheduled task rereads every week. `COVERAGE.md` maps each heading of that article to the part of `SKILL.md` that handles it and records the revision last checked. The general instructions and patterns 1 to 26 also follow the open-source [humanizer](https://github.com/blader/humanizer) skill, and the same weekly task folds in each new upstream release, recording the version synced in `COVERAGE.md`. Where either source conflicts with the house rules, the house rules win.

## Install in Claude Code

Clone the repository into your personal skills folder so that Claude Code loads the skill in every project:

    git clone https://github.com/thartin/Writing-Guide ~/.claude/skills/formal-humanizer

After restarting Claude Code, run `/skills` to confirm that it loaded. You can invoke it with `/formal-humanizer` or simply ask Claude to humanize or edit a draft.

If the same skill is also saved to your claude.ai account, Claude Code loads that copy as well. In that case `/formal-humanizer` runs this local copy, while `/anthropic-skills:formal-humanizer` runs the synced one.
