# Proposal

## Why

The program report checks a program against corridors, but nothing tells the agent what to write in the
first place. An agent without defaults guesses its numbers, and the report then catches them one finding
at a time. `agent-workflow` needs a document the agent can
follow, and that document has to come from the same cited data as the corridors, so that a program
written from the defaults gets no finding.

Reading the sources for this change narrowed what it can honestly deliver:

- **Progression is a principle in the sources, not a number.** `acsm2026` and the ACSM's Guidelines
  (10th edition) say when and what to raise. Neither gives a load increment, and `acsm2026` adds that
  progression is not needed for benefit, only for continued gains.
- **The sources split the load by training status only as a share of 1RM**, a unit the format cannot
  state; in a unit of today they split numbers only for people starting out, by age. The ACSM's
  Guidelines start novices at 60–70% of 1RM, and older or sedentary people lighter still and with more
  repetitions, and `acsm2026` notes that in some populations inexperience makes low loads necessary.
  Such a start for
  `goal: strength` falls in the findings of the strength corridors.
- **That is not a conflict between the sources.** `acsm2026` says that a significant improvement and an
  optimal one are different goals. The strength corridors encode the optimal one. The Guidelines'
  prescription for people starting out describes the significant one, which the format already has a
  value for: `health`.

## What Changes

- **`catalog/defaults.yaml`**, new, with two lists:
  - `defaults`: numbers per goal, or for every program, each in one of the six units the corridors use,
    as a minimum, a maximum or both. A default names the corridor that checks it in `within` and must lie
    in that corridor's bands without a finding. A default in a unit no corridor checks for its goal names
    none. In a strength program a default may be for main blocks or for assistance blocks. A default
    that takes more than its sources say states that in `reading`, as `extrapolation` and
    `main_only_reason` do.
  - `rules`: what the agent does that is not a number (progression, starting out, main lifts, a person's
    wish and the goal), each in our words, cited, and with no number in its text, so it names its
    sources in words.
- **The defaults**, from sources already in the bibliography plus one new one, `acsm_getp10`: for
  `strength`, repetitions and sets of main blocks and repetitions of assistance blocks; for
  `hypertrophy`, weekly sets, repetitions and rest; for `muscular_endurance`, repetitions; for `health`,
  repetitions, sets and rest; for every program, days a week per major group. `power` gets no default of
  its own: its sources give load as a share of 1RM and volume as repetitions times sets, neither a unit
  of today.
- **The rules:**
  - progression: within a range, add repetitions until every working set reaches the top, then raise
    the load; more sets or days only within the corridors. The condition stands in for the source's
    "with minimal effort", which the log cannot hold until effort is recorded, and the order within a
    range is ours; the rule's `reading` says both;
  - for `health`, progression is optional once the person wants only to keep what they have, except when
    the program starts light because the person is inexperienced;
  - a person who is new to resistance training, older or deconditioned starts with `goal: health` and
    its defaults, and a later revision may change the goal once the log shows the person has adapted,
    as the agent judges;
  - a strength program marks its main lifts with `main: true`, so that assistance work at its own
    defaults is not checked against the main-lift corridors;
  - a person's wish goes in `notes`, and the goal is the adaptation that serves it.
- **`spec/TRAINING.md`**, new, generated from the four guideline files (`defaults.yaml`,
  `corridors.yaml`, `targets.yaml` for how sets count and what the targets and groups are, and
  `references.yaml`) by `node scripts/build-training.mjs`, as `catalog/index.yaml` is from the entries.
  A test fails when it is out of date. Every number in it comes from the data, except its license line.
  Bands read so that their excluded upper end cannot be taken for an accepted one. `spec/LICENSE` puts it
  under CC BY-SA 4.0, since it holds the catalog's data, and the document's license line says so too.
- **Checks** for both lists in the guideline tests: closed fields, ids, units, ranges, `within` against
  the corridor's bands, one default per value, citations, and no digits in a rule's title, text or
  reading.
- **Recorded in the design and left out:** load increments and deloads (`progression`), numbers per
  training status (with a share of 1RM as a unit), the screening questions (`agent-workflow`, in the
  agent's instructions, which a chat receives in full), defaults for `power`, and sets per muscle group
  in a session as a unit.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `training-guidelines`: a fourth guideline file with defaults and rules, their checks, the project's
  defaults and rules, and the generated training document with its license.

`program-stats` needs no delta: the report does not read the defaults. `program-format` needs none: no
field changes.

## Impact

- **Data:** `catalog/defaults.yaml` (new), `catalog/references.yaml` (one entry, and its header),
  `catalog/LICENSE` (names the new file, and excepts `spec/TRAINING.md` from its line on the code's MIT
  license).
- **Document:** `spec/TRAINING.md` and `spec/LICENSE` (new).
- **Code:** `core/training.mjs` (new, builds the document's text), `scripts/build-training.mjs` (new),
  `tools/catalog.mjs` (`readGuidelineFiles` reads the new file), `package.json` (a script).
- **Tests:** `schema/guidelines.test.mjs` (checks of defaults and rules, the project's data), a new test
  of the document. No report, fixture or validator output changes.
- **Docs:** `CLAUDE.md` and `CONTRIBUTING.md`, where they list the guideline files, and the License
  section of `CONTRIBUTING.md`.
- **Earlier decisions narrowed:** `evidence-base` planned defaults per training status, and the screening
  questions and the wish-to-goal mapping in `spec/TRAINING.md`. The design says what moved and why.
- **Later changes:** `agent-workflow` links to `spec/TRAINING.md` and holds the screening;
  `progression` adds increments with their sources; `set-details` tightens the progression condition
  once effort is recorded.
