<p align="center"><img src="assets/banner.png" alt="Self-Improving Skills: your AI assistant reviews its own work. A cartoon Davor crosses out old notes with a pencil." width="100%"></p>

<p align="center"><b><a href="https://davor.cukeric.com/projects/self-improving-skills">Full write-up</a></b> &nbsp;·&nbsp; <a href="#the-loop">The loop</a> &nbsp;·&nbsp; <a href="#install-it">Install it</a> &nbsp;·&nbsp; <a href="#licence">Licence</a></p>

Most AI assistants make the same mistake on Tuesday that you corrected on Monday.

This is a skill for [Claude Code](https://www.claude.com/product/claude-code) that fixes the habit. At the end of a session you type `/self-improve`. It looks back at the work, checks what it knows and updates its own playbook.

## The loop

```mermaid
flowchart LR
    A["1. Look back<br/>at the session"] --> B["2. Find<br/>the gaps"] --> C["3. Check facts<br/>on the web"] --> D["4. Update<br/>the playbook"] --> E["5. Report<br/>to you"]
    E -. "next session" .-> A
    classDef sky fill:#a9c9f0,stroke:#15171c,color:#15171c
    classDef sun fill:#f5c65b,stroke:#15171c,color:#15171c
    classDef ink fill:#18264f,stroke:#15171c,color:#fff
    class A,B sky
    class C,D sun
    class E ink
```

| Step | What it does |
|---|---|
| **Look back** | What was built, what broke and what you had to correct |
| **Find the gaps** | What did the session need that no skill covered? |
| **Check facts** | Are the current notes still right? It searches for new versions and security notices |
| **Update** | Fixes a skill, adds one or suggests removing one |
| **Report** | Lists every change and the reason, for you to review |

## Two ideas that make it work

> **A lesson has to land where it will be read.**
> Each one names the file or the automatic check that will bring it up next time. A note nobody opens doesn’t count.

> **A repeat outranks anything new.**
> If a problem comes back, the first fix failed. It moves to something stronger, such as a check that runs by itself.

## What it won’t do

- Delete a skill without asking you
- Loosen a security rule without a written reason
- Change anything without telling you

## Install it

```bash
git clone https://github.com/cukeric/self-improving-skills.git
mkdir -p ~/.claude/skills
cp -r self-improving-skills/skill-self-improving ~/.claude/skills/
```

Then, at the end of a working session:

```
/self-improve
```

## What’s in the folder

| File | What it’s for |
|---|---|
| [`SKILL.md`](skill-self-improving/SKILL.md) | The process, start to finish |
| [`references/`](skill-self-improving/references) | A guide for each step |
| [`skill-performance.example.tsv`](skill-performance.example.tsv) | A sample of the running log |

Names such as `enterprise-backend` in the text are examples from my own library. Yours can be called anything.

**Keep your real log private.** It fills up with details of your work, so the `.gitignore` here already leaves it out.

## Licence

[MIT](LICENSE), copyright © 2026 [Davor Cukeric](https://davor.cukeric.com). The banner drawing is mine and isn’t part of that licence.
