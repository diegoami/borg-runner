# borg-runner

**A language model plays Angband from the screen, one key at a time, and the
run is recorded so it can be replayed or taken over by a person.**

It exists to produce something that does not exist yet: **deaths and descents
of a player that reads the manual.** Angband's built-in Borg has a knowledge
problem that is hard to study from its own games — with its munchkin start off
it stops descending, and with it on its deaths are of a mode nobody wants to
keep. A model that reads the manual descends, dies, and can say why.

Those runs are the input for [borg-agent](https://github.com/diegoami/borg-agent)'s
death analyser and, through it, for the Rust
[borg-rs](https://github.com/diegoami/borg-rs).

## Running one

Two files are the entry points. Hand either to any harness — Codex, a Claude
session, a terminal — as one line, with the placeholders filled in:

```
Follow the prompt in /home/diego/projects/borg-runner/PLAYGAME.txt — RUNNAME=codex-1, AGENT=codex
Follow the prompt in /home/diego/projects/borg-runner/PLAYGAME.txt — RUNNAME=gnome-1, AGENT=sonnet, RACE=Gnome, CLASS=Mage
Follow the prompt in /home/diego/projects/borg-runner/CONTINUEGAME.txt — FROM=minimaxflash-1.2, AGENT=minimax
```

`AGENT` is which agent is playing, as a model family: it names
[agents/&lt;family&gt;/](agents/), the directory that family keeps for its own
next session. The run reads it before its first keypress and writes back to it
before it stops.

[PLAYGAME.txt](PLAYGAME.txt) starts a new game: the reading, the loop, the
rules and what to run when it stops. Give it a `SEED` as well to play a
dungeon another run has played, or leave it out and it picks an unused one and
records which. Give it a `RACE` or a `CLASS` to test one deliberately — a
class no run has drawn, say — and the record marks the character as chosen
rather than drawn, and says whether the player managed to be born as asked.
Omitted, the character is drawn, which is the default for a reason: a model
left to choose picks the class it reasons best about every time, and its notes
then read as general when they are one class's. [CONTINUEGAME.txt](CONTINUEGAME.txt) carries a stopped run on
from where it left off, with that character's level, gear, wounds and notes —
and with **its own history**. A lineage is `<base>.<generation>` —
`rogue-1`, `rogue-1.2`, `rogue-1.3` — and `carry-on` picks the next name
itself, so nobody types `-again-again`. The base names the character for its
whole life. Its history: `borg_runner history --run X` lists every run
the character has lived through, oldest first, and the continuation is told to
read each of their write-ups. The notebook carries what a character learned;
the write-ups carry what it *did*, and nothing else records that.

**Runs do not interfere.** Each owns its directory, game process, seed,
character and notebook; several play at once, and that is how a claim gets a
second witness (D15). The names must differ, or the tool refuses and says
which run holds the name.

When a run stops it publishes itself — the prompts end with the five commands
that do it:

```sh
.venv/bin/python -m borg_runner stop --run runs/mine               # it saves and quits
.venv/bin/python -m borg_runner record --run runs/mine --played-by … --model …/… --playbook …
.venv/bin/python -m borg_runner keep --run runs/mine        # its notes into knowledge/
.venv/bin/python -m borg_runner archive --run runs/mine     # keys, notes, and its replay page
.venv/bin/python -m borg_runner overview                    # the dashboard, all three files
git add records knowledge agents index.html && git commit -m … && git pull --rebase && git push
```

Before those, two files the player writes itself: `REPORT.md`, and its own
`agents/<family>/` pages. Both prompts put them **before** the commands,
because a step after `archive` is a step that does not happen — one run wrote
its report after archiving and the archive never had it.

`archive` generates that run's replay; `overview` rebuilds
`records/OVERVIEW.md`, `index.html` and `records/overview.html` from the
records; the push is what puts it on the site. To rebuild every replay after
changing the page itself, `borg_runner report --all`.

While they play, from anywhere:

```sh
.venv/bin/python -m borg_runner status     # depth, asks, pace, dead or alive
.venv/bin/python -m borg_runner overview   # the characters, then every archived run
```

The list and the table are also a page:
**<https://diegoami.github.io/borg-runner/>**, where each character links to
its lives and each run to a replay you can step through, screen by screen.

By hand, the whole of it is:

```sh
.venv/bin/python -m borg_runner play --seed 7 --name mine
.venv/bin/python -m borg_runner wait --run runs/mine
.venv/bin/python -m borg_runner answer 1 ' ' --run runs/mine --reason "past the splash"
```

## The loop

```
          the game asks for a key
                    │
          the screen, 80x24, verbatim      ← nothing is parsed for the agent
                    │
             the agent decides             ← the manual, and its own memory
                    │
          a string of keys, and its        → recorded
          updated memory of the world
                    │
    the keys are fed until the game asks again
```

Four parts, and nothing else:

1. **Play** — the agent sees the screen and sends keys. It reads the game's
   manual and a strategy manual, and it keeps its **own** memory of what it
   carries, what it has learned and what it is trying to do. Nothing here
   remembers anything on its behalf.
2. **Record** — the seed, the build, and **every key**. That is the whole
   recording; it needs nothing else to be exact.
3. **Replay or take over** — play the keys back, stop at any turn, and hand
   the keyboard to a person in a real terminal.
4. **Report** — one page per run: what happened, what it believed at the time,
   and what it would do differently.

One of the runs in `records/` was **played by a person** (`diego-1`, a Kobold
Priest), converted from a borg-rs recording by
[tools/replay_from_borg_rs.py](tools/replay_from_borg_rs.py) so that it sits in
the same table and the same viewer as the model runs. It is marked
`none/human` and its `source.json` says what it is and what it is not: a
different build, no seed-and-keys recording, so this repository cannot replay
it — the screens in its replay are the recording reconstructed. Comparing a
person with a model on the same game is the point of keeping it.

Two things are **kept in git**, and the run directory is not one of them:
`records/` holds each run's seed, **every key**, the reasons and the notes —
everything that cannot be regenerated. The screens are left out because
`replay` reproduces them byte for byte from the seed and the keys, which is
the whole claim of D6. And `knowledge/`. A run directory is scratch — git
ignores it, and the seed plus the keys reproduce it exactly. The **notebook**
is the only part that is not reproducible, because it is what the player
worked out, so `keep` promotes it into `knowledge/` with its provenance: the
seed, the build, the depth reached and the hashes. A later run starts from it
with `play --notebook`, and then the question is whether it gets deeper.

And a third thing is kept: **[agents/](agents/)**, one directory per model
family, written by that family for its own next session —
`agents/<family>/COMMON.md` and a page per class. `knowledge/` is the
repository's memory, where a line is weighed by how many runs saw it;
`agents/` is one player's, where the line may be *"I keep losing track of what
I am carrying because I will not spend an ask on `i`"*. Both prompts name the
family as `AGENT`, the run reads those pages first and writes back to them
last, `record --playbook <family>` puts it in the record, and `archive` says
whether the run wrote back or left the next session where it started.
Most of a playbook is one player's account and cannot be checked, but a
spell's mana and the shape of its dice are facts: `playbook --check` reads
those against the pinned `class.txt`, because `agents/minimax/MAGE.md` gave
Magic Missile a damage bonus it does not have and the wrong number travelled
into a brief before anyone noticed.

### Where a tip lives, and why it is never the prompt

A prompt is handed to one player and then thrown away. The page is read by
every player before its first keypress, for ever. So **nothing may be said
only in a prompt**: a brief that carries a number nobody put on the page has
left it in the one place no later run will look. [prompts/](prompts/) keeps
the briefs worth running twice, and the rule is checked:

```sh
.venv/bin/python -m borg_runner prompts             # the templates and the briefs
.venv/bin/python -m borg_runner prompts draft.txt   # before handing a new one over
```

A labelled claim in a prompt must carry an anchor - a source citation or a
`run#ask` - and that anchor must be on the page as well; a quoted section of
the page must still exist there; a brief must say which template it is added
to. The first brief kept this way,
[prompts/mage-shuttle-to-level-5.txt](prompts/mage-shuttle-to-level-5.txt),
started life as a chat message holding the experience ladder, the kill
arithmetic and a correction to a spell's damage - none of which a later mage
would ever have seen. They are in section 1 and section 9 of the page now, and
the check is what stops it happening again.

## Tools runs write, kept for the next run

The screen is all a player has, so runs write code to read it — and the first
one to write a breadth-first map search had it written again by the next life
of the same character. [tools/screen/](tools/screen/) is the shared library
that stops the third: plain scripts that take a screen dump and print, no key
pressed, no decision made.

```sh
.venv/bin/python -m borg_runner tools        # the library, and what runs wrote
python3 tools/screen/explore.py m-screen.txt  # press M: the level, and where to aim
python3 tools/screen/look.py runs/mine/ask/screen-42.txt --map   # what is drawn
python3 tools/screen/aim.py  runs/mine/ask/screen-42.txt --to '>'  # keys to walk
python3 tools/screen/diff.py screen-41.txt screen-42.txt  # did anything change?
```

A run's own tools stay in `runs/<run>/tools/` and are archived with it, because
a run played with a pathfinder it wrote is measuring its code as well as
itself. When one is worth keeping, `tools --adopt runs/mine/tools/x.py --from
mine` copies it into the library with a header naming the run, leaving the
run's copy exactly as it played it. `tools --check` holds that each one parses,
says where it came from, and runs in a bare checkout.

The rule in the library's [README](tools/screen/README.md) is the one the
corpus taught: **check the game first.** An aimed cursor plus `g` walks 17 to
44 tiles in one ask through ground never seen; `aim.py` exists to use that, not
to replace it.

## What goes out: the export

One document is written **outward**, for the consumer rather than for the next
player: [ACCUMULATED_KNOWLEDGE.md](ACCUMULATED_KNOWLEDGE.md), a distillation
of every run's **report** with the evidence attached and the confidence
stated, for **Parametrized-Borg**, the Angband Borg tuned for survivability and long-term play, and for anyone
who wants what the runs learned without reading ten reports.

```sh
.venv/bin/python -m borg_runner export            # the corpus, and what is new
.venv/bin/python -m borg_runner export --inputs   # what to read for the next edition
.venv/bin/python -m borg_runner export --check    # an edition line, real runs, real asks
```

It is rewritten **from time to time**, not per run: one run rarely changes
what the corpus knows, and `export` says which reports no edition has read
yet. Staleness is deliberately not a failure.

**No player reads it.** A run is denied exactly one thing (D9) — another run's
account of the seed it is playing — and the export is that thing in
concentrated form, so neither prompt mentions it and a test holds that.
[docs/EXPORT.md](docs/EXPORT.md) is the process, [D16](docs/DESIGN.md) the
reasoning, and [docs/CONSOLIDATE.md](docs/CONSOLIDATE.md) its inward
counterpart: notebooks into the page a player reads.

## Why the screen, and why keys

Both were decided by the owner on 2026-11-09 after a model played a full game
through borg-agent's primitive layer, and the layer turned out to be the thing
shaping the play:

- **Four of five commands it issued were a single `walk` step.** The cost of
  this game is traversal, and the game already answers it: Run (`.`) and the
  pathfinding commands walk many squares for one key, with the *game* deciding
  when to stop. Anything that walks for you cannot use them.
- **29% of that run was lost to one tie** broken by the direction order of our
  breadth-first search — our bug, reported as if it were gameplay.
- Monster health and sleep came through as `null`, the level feeling arrived as
  prose rather than the `LF:` digit the strategy manual asks for, and there was
  **no `fire` command at all**, so a launcher was unreachable. On the screen
  all three are simply there, and `f` is simply a key.

So: no primitives, no executor, no observation schema. The screen is the state,
the keyboard is the action, and every judgement belongs to the model.

## Status

**Being set up (2026-11-09).** See [PLAN.md](PLAN.md) for what exists, and
**[docs/HANDOVER.md](docs/HANDOVER.md)** for where the work stands today: the
thirteen runs, the four places knowledge lives, every check and how to run it,
and what the next session should pick up.
