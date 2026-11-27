# formal-humanizer

This repository holds formal-humanizer, a Claude skill that rewrites AI-sounding drafts into natural, slightly formal prose. It combines the standard humanizer patterns with six house style rules that cover sentence length, sentence openings, negation, register, compound sentences and enumerations.

## Install in Claude Code

Clone the repository into your personal skills folder so that Claude Code loads the skill in every project:

    git clone https://github.com/thartin/Writing-Guide ~/.claude/skills/formal-humanizer

After restarting Claude Code, run `/skills` to confirm that it loaded. You can invoke it with `/formal-humanizer` or simply ask Claude to humanize or edit a draft.

If the same skill is also saved to your claude.ai account, Claude Code loads that copy as well. In that case `/formal-humanizer` runs this local copy, while `/anthropic-skills:formal-humanizer` runs the synced one.
