# saysheji-os-brand-strategy

A Claude Code skill that fills a second brain's brand pillars: evidence first, one pillar locked at a time, the owner decides.

## Before you install: what this needs

**This skill works inside a vault built by [`my-second-brain`](https://github.com/Say-Sheji-Group-Sdn-Bhd/boss-pa-second-brain), and it ships separately from it.**

That vault's setup writes eight brand pillar stubs into `<Brand>-Brand-Assets/Brand-Strategy/`, each one a door sign saying what belongs there and what its emptiness costs. **This skill is what turns those stubs into answers.** Installed anywhere else it has nothing to read and nothing to write to, and it will say so and stop rather than invent a folder.

⛔ **It also stops before writing anything if that vault's constitution has no `brand-research` family declared in section 8.** It names what is missing, says the amendment is the owner's call, and leaves the doctrine alone.

## Install

```
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-brand-strategy
```

The `-g` installs it for your user, alongside the rest of the house. Without it the skill lands in whatever folder you happened to be standing in.

Then, in a session opened on your vault:

```
run the brand intake
```

Other openings it answers to: `fill in my brand strategy`, `my brand rooms are empty`, `work on my positioning`, `define my brand DNA`, `lock this pillar`.

## What it does

**One end state: the seven pillars hold answers instead of seeds.**

It does the labour and hands you the decisions. Every step opens with research, a draft, and two or three real candidates, each one traced to something already in your vault, and closes with your ruling. **The reason it carries most of the labour is that a blank page does not produce a decision, it produces coping.**

Two phases and a close:

| | |
|---|---|
| **Decode** | The 6Cs research and your own convictions, gathered into dated evidence notes under `<Brand>-Brand-Assets/Brand-Research/` |
| **Design** | Six pillars answered in a load bearing order: **Positioning, DNA, Personality, Proposition, Relationship, Sensory-Cues.** Each narrows what the next can honestly say |
| **Style** | The seventh pillar, last, because it is the concrete spec that renders the cues the sixth chose |

**Default is one pillar per session.** You can ask for several once it has told you what that costs.

**A pillar is written once in its life.** A session that ends half settled leaves the half on a workbench note, not in the stub. Evidence, workbench and answers are three separate objects and never do each other's job.

## What it will not do

- ⛔ **It will not fill a pillar with plausible category-standard content to make it look finished.** A seed is honest and a generic answer is not.
- ⛔ **It will not touch the eighth stub, Customer Journey Mapping.** That one is left exactly as it shipped, and the close says why out loud.
- ⛔ **It will not edit your vault's law.** Amending the doctrine is a different job with a different skill.
- ⛔ **It will not go back and edit a research note.** Those are dated evidence. Revisions change the pillar.
- It is not a copywriter, not a designer, and not a tour of a framework.

## The law lives in your vault, not in this package

Every session reads your own `99_Meta/structure-doctrine.md` live: section 0 for the filing decision tree, section 1 for the brand folder's address, section 8 for the shape of every note it writes.

⛔ **This package carries no copy of it, deliberately.** You may have amended yours, and a second copy of your constitution would start lying the day either one changed.

The same rule covers the door signs: the stubs already say what they hold and what their emptiness costs, so the skill quotes those lines from your vault rather than carrying its own version.

## What is in the package

```
saysheji-os-brand-strategy/
├── SKILL.md                          the session: bearings, routing, the four steps
└── references/                       loaded on demand, not all at once
    ├── decode-process.md             the 6Cs and the Founder Backbone
    ├── design-process.md             the six Design pillars and the closing audit
    ├── style-process.md              the seventh pillar, built here
    └── outputs.md                    note shapes, file names, and the locking protocol
```

## Related

[`my-second-brain`](https://github.com/Say-Sheji-Group-Sdn-Bhd/boss-pa-second-brain) builds the vault this runs inside.

## License

MIT. Built and maintained by [Saysheji](https://github.com/Say-Sheji-Group-Sdn-Bhd).

This skill directs an AI agent running on your machine to read and modify your own files. Review what it proposes before approving it, keep backups of anything you care about, and note that everything here is provided as is, without warranty of any kind (see LICENSE).
