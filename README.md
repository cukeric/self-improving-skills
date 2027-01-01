# Self-Improving Skills

A skill for Claude Code that reviews a finished work session and updates the assistant's own playbook, so the same mistake is less likely to happen twice.

Run `/self-improve` at the end of a session. It then works through five steps:

1. **Look back.** What was built, what broke, what had to be corrected.
2. **Find the gaps.** What did the session need that no skill covered?
3. **Check what exists.** Are the current skills still right? It searches the web for changes.
4. **Make the change.** Update a skill, add one, or propose removing one.
5. **Report.** List every change and the reason for it, for you to review.

Two rules do most of the work:

- **A lesson has to land where it will be read.** Each one must name the file or hook that will load it next time. A note nobody opens doesn't count.
- **A repeat outranks anything new.** If a problem comes back, the earlier fix failed, so it moves to something stronger, such as an automatic check.

It never deletes a skill without asking, and never loosens a security rule without a documented reason.

## Install

```bash
git clone https://github.com/cukeric/self-improving-skills.git
cp -r self-improving-skills/skill-self-improving ~/.claude/skills/
```

The skill names such as `enterprise-backend` in the text are examples from my own library. Yours can be called anything.

`skill-performance.example.tsv` shows the format of the running log. Keep your real log private: it fills up with details of your work.

## Licence

MIT. Copyright (c) 2026 [Davor Cukeric](https://davor.cukeric.com).
