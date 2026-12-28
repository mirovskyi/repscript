# Design

## Context

- The guideline files are `catalog/references.yaml`, `targets.yaml` and `corridors.yaml`. Their checks
  are `guidelineProblems()` in `schema/guidelines.test.mjs`; `buildGuidelines()` in `core/guidelines.mjs`
  throws only for a shape the count cannot use, and `loadGuidelines()` reads only `targets.yaml` and
  `corridors.yaml`, so the report never depends on the bibliography. `readGuidelineFiles()` in
  `tools/catalog.mjs` reads the files for the tests.
- `catalog/index.yaml` is the precedent for a generated file: `buildIndex()` in `core/catalog.mjs`, a
  script in `scripts/`, and a test that fails when the file is stale and names the script.
- The corridors today: `major_groups` for every program; `hypertrophy.weekly_sets`, `hypertrophy.reps`
  and `hypertrophy.rest`; `strength.reps` and `strength.exercise_sets`, both `main_only`; `power.reps`.
  `muscular_endurance` has none, since `acsm2026` found too little data (Table 6). `health` has only
  `major_groups`, and the `evidence-base` design left the dose of `paga2018` (p. 61) to this change
  because it names a dose that works, not a bound.
- Earlier artifacts expected more of this change: defaults per training status, the screening questions,
  and a mapping from a person's wish to a goal made "with sources" (`program-intent` design, Hints).
  Decisions 6, 8 and 9 say what changed.
- The decisions below were reached in an exploration before this change. Their reasons are recorded here
  so that a later change does not have to reconstruct them.
- Requirements: `specs/training-guidelines/spec.md`. Motivation: `proposal.md`.

The copy read of the new source:

| Key | Copy read | `at` |
|---|---|---|
| `acsm_getp10` | The e-book, without printed page numbers. Table 6.6 is an image in it, read from the page | Chapter, section, table |

## Goals / Non-Goals

**Goals:**
- An agent can write every number that a corridor checks from a default that lies inside it, for every
  goal but `power`, whose sources give no number in a unit of today (decision 4).
- Everything the agent is told comes from cited data, and our own reading is marked as such.
- `spec/TRAINING.md` cannot drift from the data.

**Non-Goals:**
- The agent's instructions, the interview, the screening and the profile (`agent-workflow`).
- Any change to a corridor, the counting, the report or the format.
- Load increments, deloads and numbers per training status (decisions 4 and 6).

## Decisions

### 1. What the sources give

| Claim | Where | Use here |
|---|---|---|
| Progressive overload is fundamental, yet progression is not needed for benefit, only for continued longer-term gains; in some populations, inexperience (and safety) make low loads necessary, and then progression is needed for a meaningful benefit; continued progression can be a personal decision | `acsm2026`, pp. 862–863 (the data cites p. 863, where all but the first clause stand) | Rules `progression`, `health.progression`, `starting_out` |
| A significant improvement and an optimal one are different goals, and people must tell them apart | `acsm2026`, p. 862 | Rule `starting_out`, default `strength.assistance_reps` |
| Strength is measured as 1RM in the mode trained | `acsm2026`, p. 853 | Rule `strength.main_lifts`, as the limit of the strength corridors to main blocks cites it |
| Strength is enhanced by ≥ 80% 1RM, 2–3 sets per session and ≥ 2 sessions a week, with no upper end on frequency; hypertrophy by ≥ 10 weekly sets per muscle group; power by 30–70% 1RM and repetitions × sets ≤ 24; muscular endurance: no data | `acsm2026`, Table 6 | Strength and hypertrophy defaults; the `reading` and citations of `days`; rules `strength.main_lifts` and `goal_from_wish`; no defaults for power |
| Volume is the number of sets per exercise | `acsm2026`, Table 2 | `strength.exercise_sets`, sets per exercise of a workout |
| The conversion %1RM = 100 − 2.5 × RM, by which up to 8 repetitions to failure use at least 80% of 1RM | `currier2023`, Methods: Study selection and data extraction | `strength.reps`, as the corridor's band cites it |
| Every adult does muscle-strengthening activity that involves the major groups on two or more days a week | `who2020`, p. 32; `paga2018`, p. 56 | The lower end of `days`, through the citations of `major_groups`; rule `goal_from_wish` |
| Returns diminish beyond about 2–3 sets per exercise for strength and about 18–20 weekly sets for hypertrophy, read off a meta-regression that is `pelland2026` | `acsm2026`, p. 865 and its reference 187 | Top of `hypertrophy.weekly_sets` |
| From 19 fractional sets a week, each detectable step of growth takes more added sets than below | `pelland2026`, Table 3 | Top of `hypertrophy.weekly_sets` |
| Table 6.6 is most appropriate for a general fitness program, and the most strength and mass need a more rigorous one; raise the load when the top of the range is done with minimal effort; or add sets or days; maintenance needs no progression | `acsm_getp10`, Chapter 6, Muscular Fitness, Progression/Maintenance | Rules `progression`, `health.progression`; the readings and citations of `days` and `strength.assistance_reps` |
| Each major group 2–3 days a week; 60–70% 1RM for novice to intermediate, ≥ 80% for experienced, 40–50% for older or sedentary people starting; 8–12 repetitions for most adults, 10–15 for middle-aged and older people starting, 15–25 for endurance; 2–4 sets for most adults, a single set effective especially for older people and novices; 2–3 min rest; gradual progression of resistance, repetitions or frequency | `acsm_getp10`, Table 6.6 | `days`, `health.reps`, `health.rest`, assistance and endurance defaults; rules `progression` and `starting_out` |
| The sets of Table 6.6, the single set included, are per muscle group: one set each of two exercises for one muscle makes two sets; endurance takes "shorter" rest | `acsm_getp10`, Chapter 6, Muscular Fitness | Why no default counts sets from it; no rest default for endurance |
| One set of 8–12 repetitions of each exercise builds strength; 2 or 3 sets may build more | `paga2018`, p. 61 | `health.reps`, `health.exercise_sets` |
| Hypertrophy is similar across low (> 15 RM), moderate (9–15 RM) and high (≤ 8 RM) loads, with a practical case for prioritizing moderate loads | `iusca2021`, p. 7 | `hypertrophy.reps` |
| Rest of at least 2 min for multi-joint exercises, 60–90 s for single-joint ones | `iusca2021`, p. 11 | `hypertrophy.rest` |
| Powerlifters on a minimum dose report about 9 repetitions on accessory exercises | `androulakis2021`, Table 12 | Context of `strength.assistance_reps`, recommends nothing |
| A load increment, a deload rule | None of the sources read | Nothing (decision 4) |

Every claim above is checked again against its passage before the data is written (task 1.2). A value
that its passage does not support is dropped from the data and the specs, not replaced by another.

### 2. One file, two lists

`catalog/defaults.yaml` is a mapping with `defaults` (numbers) and `rules` (text), and `spec/TRAINING.md`
is generated from it and from the other guideline files, all of it.

| Alternative | Why not |
|---|---|
| A hand-written `TRAINING.md` with generated tables between markers | The prose would need a check for numbers that skips citations such as `Table 6.6`, and its citations would not be data the bibliography test sees |
| A separate `rules.yaml` | A fifth file for five rules. `core/rules.mjs` already names the validator's rules, so the name would mislead |
| Rules written in the generator | Training content in code, under the code's license, out of the review that the data gets |
| Defaults as fields of the corridors | Some defaults have no corridor (`muscular_endurance.reps`, the health defaults), and a corridor can hold two defaults (main and assistance blocks) |

A rule's text holds no number, and the checks report a digit in it. So each number is in a default or a
corridor, with its citation, and a rule that needs one refers to the defaults instead. A rule also names
its sources in words ("the position stand", "the Guidelines"), since every reference key and locator
holds a digit; the document prints the rule's citations next to it. Stripping keys and locators before
the digit check was the alternative, and would let a number hide in a locator-shaped phrase.

### 3. The shape of a default

- **A range with inclusive ends, `min` and `max`, either of them optional.** A program writes `reps: 8-12`
  with both ends included, so a default reads as the agent writes it. The bands' half-open `[from, to)`
  serves values that fall between whole numbers; a default is not placed, it is written. A default
  without `min` starts at 0, and one without `max` has no upper end: `strength.reps` is "up to 8" because
  its source gives only a bound, and no number is invented to narrow it.
- **`within` is required exactly when a corridor checks the default** (see the spec for the rule), so the
  test catches a default that forgets its corridor as well as one that names a wrong one. The range must
  share no value with a band that has a finding: with `[a, b)` a band and `[min, max]` the default, they
  share a value when `a <= max` and `min < b`.
- **`blocks: main | assistance`** only in a unit per block or per exercise of a workout, the units where
  `main_only` exists. `main` means the blocks a `main_only` corridor checks: the marked blocks, or every
  block of a program that marks none (`main-lifts` design, decision 3). `assistance` means the unmarked
  blocks of a program that marks one, which such a corridor never checks, so an assistance default names
  no corridor. A default without `blocks` covers both, so it needs the corridor whenever the corridor
  checks any of its blocks. The rule `strength.main_lifts` tells the agent to mark main lifts.
- **`reading`** on a default or a rule, in the form of `extrapolation` and `main_only_reason`: what it
  takes beyond its sources. The checks require it to be non-empty when present; whether it is needed is
  a matter for review, as with `read` in the bibliography.
- **One default per value.** The corridors' rule, applied to defaults: within a program, one default per
  unit and blocks.
- **A default without a goal stays out of the units of a goal's corridor** (the `within` rule): it
  applies to every program, so a goal's corridor would check it without its naming one. Today `days` is
  the only default without a goal, in a unit that only `major_groups` measures.

### 4. The defaults

| Id | Unit | Blocks | Range | `within` | Cites | `reading` |
|---|---|---|---|---|---|---|
| `days` | `days_involved_per_week` | | 2–3 | `major_groups` | `acsm_getp10` Table 6.6, Progression/Maintenance; `acsm2026` Table 6; for the lower end, the citations of `major_groups`: `who2020` p. 32, `paga2018` p. 56 and p. 61, `acsm2026` p. 862 | Yes |
| `strength.reps` | `reps_per_set` | main | up to 8 | `strength.reps` | `acsm2026` Table 6; `currier2023` Methods: Study selection and data extraction | |
| `strength.exercise_sets` | `exercise_sets_per_workout` | main | 2–3 | `strength.exercise_sets` | `acsm2026` Table 6, Table 2 | |
| `strength.assistance_reps` | `reps_per_set` | assistance | 8–12 | | `acsm_getp10` Table 6.6, Progression/Maintenance; `acsm2026` p. 862; `androulakis2021` Table 12 | Yes |
| `hypertrophy.weekly_sets` | `fractional_sets_per_week` | | 10–20 | `hypertrophy.weekly_sets` | `acsm2026` Table 6, p. 865; `iusca2021` p. 9; `pelland2026` Table 3 | Yes |
| `hypertrophy.reps` | `reps_per_set` | | 9–15 | `hypertrophy.reps` | `iusca2021` p. 7 | |
| `hypertrophy.rest` | `rest_seconds` | | 120 or more | `hypertrophy.rest` | `iusca2021` p. 11 | Yes |
| `muscular_endurance.reps` | `reps_per_set` | | 15–25 | | `acsm_getp10` Table 6.6 | |
| `health.reps` | `reps_per_set` | | 8–15 | | `acsm_getp10` Table 6.6; `paga2018` p. 61 | Yes |
| `health.exercise_sets` | `exercise_sets_per_workout` | | 1–3 | | `paga2018` p. 61 | |
| `health.rest` | `rest_seconds` | | 120–180 | | `acsm_getp10` Table 6.6 | |

Why each reading:
- `days`: the lower end is what every source asks of every adult. The upper end, 3, is Table 6.6's,
  which the Guidelines call most appropriate for a general fitness program (Progression/Maintenance),
  while `acsm2026` (Table 6) gives strength at least two sessions a week and no upper end. Applying 2–3
  to every goal is our reading, as `strength.assistance_reps` applies the same table to assistance work;
  a program may train a group more often, and no corridor objects.
- `strength.assistance_reps`: the Guidelines call Table 6.6 most appropriate for general fitness, with a
  more rigorous program for the most strength and mass (Progression/Maintenance). `acsm2026` (p. 862)
  separates a significant improvement from the optimal one; taking Table 6.6 as the significant one is
  our reading, since neither source links the two. Assistance work does not aim at the optimal strength
  of its own exercise, which is why `main_only` leaves it unchecked, so the significant level is our
  reading of what fits it. `androulakis2021` shows that practice puts accessory work near this range,
  and recommends nothing.
- `hypertrophy.weekly_sets`: the lower end, 10, comes from `acsm2026` (Table 6) and `iusca2021`, which
  count whole sets per muscle group, not fractional sets. Fractional counting adds half sets of indirect
  work, so 10 fractional sets may hold fewer direct sets than these sources mean; taking their number as
  fractional sets is our reading, and the corridor's descriptions already call the comparison rough. The
  upper end, 20, comes from `acsm2026` p. 865, which reads it off `pelland2026`, a meta-regression that
  counts fractional sets, and Table 3 there shows the returns falling from 19 sets: no conversion is
  needed for it. Neither source sets a bound there, and the corridor accepts up to its band with a
  finding at 43, so taking the point of diminishing returns as the top of the default is our choice:
  past it, each added set buys less.
- `hypertrophy.rest`: `iusca2021` allows 60–90 s for single-joint exercises, and the corridor accepts it.
  A program does not say which exercises are single-joint, so the default asks for the longer rest.
- `health.reps`: Table 6.6 gives 8–12 for most adults and 10–15 for middle-aged and older people starting
  out. The program does not state the person's age, and `starting_out` sends people who start into
  `health`, so the default joins both ranges.

Left out, with the reason:
- **`power`**: its sources give load as a share of 1RM and volume as repetitions × sets, and neither is a
  unit today. Repetitions per set do not follow from the load, since power sets stop far from failure
  (`acsm2026` does not count failure among what enhances power). Its program gets `days` only, and
  the agent writes its repetitions inside `power.reps`, which the document shows whole; the power
  section says that no default of its own applies (Goal 1 excepts it).
- **Sets per muscle group in a session** (Table 6.6's 2–4 sets for most adults, ≤ 2 for endurance): no unit
  counts them. Multiplying them by days into weekly sets would be a conversion of our own.
- **Rest for strength**: `acsm2026` found that rest made no difference to strength (Table 4). The 2–3 min of
  Table 6.6 is for general fitness. No default; the agent chooses.
- **Rest and sets for muscular endurance**: Table 6.6 gives "≤ 2 sets" per muscle group, and the section
  text only "shorter" rest.
- **Sets from Table 6.6 for health**: its sets, the single set included, are per muscle group, so
  `health.exercise_sets` rests on `paga2018` alone, which counts sets of each exercise.
- **Load**: every load in the sources is a share of 1RM, which waits for `pct_1rm`.

A program written from these defaults gets no finding from the corridors: the test of `within` proves it
for every default that has a corridor, and task 5.2 runs one program per goal through the report, the
power program with its repetitions taken from the band of `power.reps` without a finding.

### 5. Progression: the rule now, the parameters later

- **The rule** goes into `progression` and `health.progression` (spec). The sources say when and what to
  raise, and give no number, so the rule needs none.
- **The condition is our reading.** `acsm_getp10` raises the load once the top of the range is done with
  minimal effort. A log will record repetitions and load before it records effort (`set-details`), so the
  rule asks for every working set at the top, and `reading` says it stands in for the source.
  `set-details` restates the condition with effort once a program can carry it.
- **The order of the means**: the load is the first of the source's means, and sets or days come only
  while the program stays in bands without a finding, so that progression by volume never takes a
  program past a corridor. The rule refers to the corridors and repeats none of their numbers.
- **What else is ours, and the `reading` says so**: within a range, repetitions rise first and the load
  follows, starting again from the bottom of the range, which is double progression and not in the
  source; and with one number of repetitions, the load rises once every working set reaches it, which
  can mean at every session while the person keeps up.
- **Parameters wait for `progression`**: an increment and a deload rule have no source among those read,
  and they become checkable only when the format has a field for them. NSCA's Essentials is the likely
  source then; this change does not read it.
- **Before that change, who progresses**: the person, by the rule the agent tells them, and the agent, when
  it corrects the program from the log in a new revision (`log-feedback`). The procedure of the
  correction belongs to the agent's instructions, which link to the rule instead of restating it.

| Alternative | Why not |
|---|---|
| Leave progression out until `progression` | The first program would come with nothing to tell the person about what to do next |
| Write increments now, from a book not yet read | Numbers no test can check against a program until the format has the field |
| Ask the person about effort, as part of the rule | Puts a procedure in a rule. The agent may ask anyway; the rule asks only for what the log holds |

### 6. Training status: a starting rule, not numbers

Table 6.6 splits the load by training status (novice to intermediate, experienced, older or sedentary
people starting), but only as a share of 1RM, which the format cannot state. In a unit of today it splits
numbers only for people starting out, and only by age: 10–15 repetitions for middle-aged and older people
who start. Its single set for novices and older people is per muscle group, and a minimum, not a
default. A program carries no status, and the profile that will comes with `agent-workflow`. So the
defaults depend on the goal only, and this narrows the earlier plan of defaults per training status: the
sources give no number per status in a unit of today. The repetitions for older people starting out
enter `health.reps` instead (decision 4).

What remains of training status is the start, and there the sources and the corridors disagree on the
surface: Table 6.6 starts a novice at 60–70% 1RM, which by the conversion of the corridors is 12–16
repetitions, wholly in the finding of `strength.reps`, and gives most adults 8–12 repetitions, of which
9–12 fall in it.
`acsm2026` resolves it: the significant improvement is a different goal from the optimal one, and the
strength corridors encode the optimal one (Table 6, the right column). The format already has a value for
the significant one, `health`, whose description in the schema says that the goal is the training
adaptation and the person's wish goes in `notes`. Hence `starting_out`.

| Alternative | Why not |
|---|---|
| Start with `goal: strength` and lighter loads | Every first program of a novice gets findings that everyone expects, so findings lose their weight; such defaults would also lie in a band with a finding |
| Start with `goal: strength` and ≤ 8 repetitions | Ignores the Guidelines, and `acsm2026` itself says that in some populations inexperience makes low loads necessary |
| Corridors per training status | A program states no status; the `evidence-base` design kept corridors without it |

When the goal changes is the agent's judgment from the log: the Guidelines say only that older people may
move on after a period of adaptation (ch. 6, Muscular Fitness), with no length.

### 7. Assistance work from the Guidelines

`strength.assistance_reps` takes the 8–12 repetitions of Table 6.6 with a `reading` (decision 4). The
main-lift corridors stay unchanged, and an assistance default with no corridor is checked only by review.
The 2–4 sets of the same row are per muscle group (decision 1), so they give no default for an exercise.

### 8. The screening goes to the agent's instructions

The screening questions (`riebe2015`, the same model in `acsm_getp10` chapter 2, and PAR-Q+) are a
procedure: answers decide whether a person needs medical clearance and how hard to start. They are no
default and no rule about the training, and nothing downstream catches a skipped screening, while the
report catches a skipped default. The player copies the agent's instructions to a chat in full and
reaches this document only by link, so the screening goes into those instructions, in `agent-workflow`,
with its sources. That keeps this change to data the tests can check.

What of this document a chat receives at all is a question for `agent-workflow`: `starting_out`, for
one, is no finding the report could show.

### 9. The wish and the goal: a minimal rule

No source read maps a wish to a goal. `acsm2026` defines the outcomes, and `who2020` and `paga2018`
recommend muscle-strengthening activity for the health of every adult. So `goal_from_wish` says only what
the schema's description already implies, and adds one mapping that rests on those guidelines: a wish
that names no adaptation, such as losing weight or feeling better, takes `health`, unless the person also
asks for one. It lists no other wish, cites `acsm2026` (Table 6, the outcomes), `who2020` (p. 32) and
`paga2018` (p. 56), and its `reading` says the mapping is ours. This is less than the `program-intent`
design expected ("with sources"), since none was found.

The other rules cite as the spec lists: `starting_out` the two pages of `acsm2026` and Table 6.6;
`strength.main_lifts` the passages of `acsm2026` that the limit of the strength corridors also cites.

### 10. The document

- **Built by `buildTrainingDoc()` in a new `core/training.mjs`**, pure like `buildIndex()`, from the four
  guideline file texts and the goal values; `scripts/build-training.mjs` reads the files with
  `readGuidelineFiles()` and the goal values from the schema, and writes `spec/TRAINING.md`. `core/` keeps
  no I/O; the player can show the same text later. `npm run spec:training` runs the script.
- **Layout**: a header (generated, do not edit, and one license line, decision 11); how to use it (a
  default is what to write without a reason not to; a corridor is what the report accepts; any departure
  from a default is explained to the person); a section for every program, then one per goal in the
  order of the goal values, each with its defaults, its corridors and its rules; the sources, with
  citation, identifier and `read`. A goal with no corridor besides those for every program says so, and
  so does one with no default of its own (`power`).
- **The section for every program also holds `targets.yaml`**: how a set counts toward a target (the
  weights, their description and citations), each target with its muscle keys, and each major group with
  its targets. Without them an agent cannot count the fractional sets of `hypertrophy.weekly_sets` or
  the days of `days` while it writes.
- **Corridors are shown whole**: unit, targets or groups, extrapolation, the `main_only` limit with its
  reason, and every band with its range, label, finding, description and citations. The document is where
  a reviewer, such as a coach, reads all the data in one place, and the agent explains findings from the
  descriptions.
- **Ranges and bands read differently.** A default's range is written as the agent writes it, both ends
  included: `8–12`, `up to 8`, `120 or more`. A band's upper end is not included, so it reads
  `under 9`, `from 4 to under 43` or `9 or more`; printed as `0–9`, the band of `strength.reps` without
  a finding would tell an agent that 9 repetitions pass, and 9 gets a finding.
- **Numbers only from the data.** The generator's own text holds no digit outside the license line, and
  it computes no number: it prints `to` as the data has it, never `to − 1`, and seconds as seconds. Two
  tests hold this: built from empty data, the document has no digit outside the license line; built from
  data whose numbers all differ, every run of digits in it is a number or part of a string of that
  data, which catches list numbering or a computed number that the empty data never reaches.
- **Errors**: `buildTrainingDoc()` throws naming the file for a shape it cannot render. The full checks
  stay in the tests, as with `buildGuidelines()`.
- **Staleness test**: in the form of the test of `catalog/index.yaml`, comparing with carriage returns
  removed, so a CRLF checkout does not fail it.

### 11. The license of `spec/`

`spec/TRAINING.md` holds the data of `catalog/`, so it is CC BY-SA 4.0. `spec/LICENSE` names it, with the
license's version and address. The document's header has one license line that names CC BY-SA 4.0,
gives the license's address and refers to `spec/LICENSE`, so that a copy of the document alone still
carries its license, as CC BY-SA asks of a copy. That line is the only text of the generator with digits,
and both number tests skip exactly it.

| Alternative | Why not |
|---|---|
| A header that refers to `spec/LICENSE` with no version | A copy of the document alone would carry neither the version nor the address of its license |
| The license line read from `spec/LICENSE` | A fifth input for one line, and the digits would still not come from the guideline files |

`catalog/LICENSE` says that the code elsewhere in the repository is MIT; it gains an exception for
`spec/TRAINING.md`, so that the two notices agree, and the License section of `CONTRIBUTING.md`, which
says what is under which license, names `spec/TRAINING.md` too. The other files of `spec/` come with
`agent-workflow` and take their license there: a format reference with examples that tool authors copy
into code may be better under the code's license, and that is decided with the file.

### 12. The checks

In `guidelineProblems()`, next to the corridor checks, so that a default can be checked against the
corridors it names. `readGuidelineFiles()` returns the fourth text, so every user of `GuidelineFiles` in
the tests changes with it: the `problems` record of `guidelineProblems()`, the `VALID` texts and
`problemsWith()`. The new checks follow the spec: the file's shape, closed fields, ids and their goal
prefix, units, `blocks`, the range, `within` and the bands, one default per value, `reading` not empty,
citations, and digits in a rule's `title`, `text` and `reading`. A key cited only from `defaults.yaml`
counts as cited. The check for a reference cited nowhere runs today only once `targets.yaml` and
`corridors.yaml` were read and no place of citations was lost; `defaults.yaml` joins both conditions, so
a broken `defaults.yaml` is reported once, not again as `acsm_getp10` cited nowhere. A test of the
project's data checks the ids, units, blocks, ranges, corridors and citations of decision 4, and the
ids, goals and citations of the rules.

`acsm_getp10` enters the bibliography: the citation of the 10th edition (Wolters Kluwer, 2018),
`isbn: 978-1-4963-3906-5`, and `read: chapter 6, section Muscular Fitness`, which holds Table 6.6 and
Progression/Maintenance. Every citation of it names Table 6.6 or
`Chapter 6, Muscular Fitness, Progression/Maintenance`. The header of `references.yaml`, which says that
the bibliography holds the sources `targets.yaml` and `corridors.yaml` cite, names `defaults.yaml` too,
and `CLAUDE.md`, which says that only the tests read `references.yaml`, adds the script.

## Risks / Trade-offs

- [The Guidelines date from 2018 and follow the 2011 position stand] → They are used only where
  `acsm2026` gives no prescription (health, muscular endurance, assistance work) and for the upper end of
  `days`, and never against a corridor.
- [A novice who wants strength gets a program with `goal: health`, and the report says nothing about
  strength] → The wish is in `notes`, and the rule allows a later revision once the log shows the
  person has adapted, which the agent judges. Whether the agent makes it is for `log-feedback` to show.
- [`hypertrophy.reps` at 9–15 is narrower than the evidence, which finds loads from 30% to 100% of 1RM
  alike] → It is a default, not a corridor: the agent may depart and explain, and the corridor accepts
  up to 28.
- [A number written in words slips past the digit check] → Review of each rule, as the spec says.
- [The data has no reader until `agent-workflow`] → The tests keep it consistent with the corridors from
  the first commit, as the corridors were before `program-stats`.
- [The document grows long with every band's description] → On the chat path it is reached by link;
  `agent-workflow` decides what a chat gets in full.
- [A default in a unit per target or per group names no targets or groups, while a corridor may cover
  only some] → Harmless today: `hypertrophy.weekly_sets` covers all twelve targets and `major_groups` all
  seven groups. A corridor that covers fewer would need defaults that name theirs, and comes with that
  change.

## Migration Plan

Additive: new files, one bibliography entry, one more file in `readGuidelineFiles()`. No program, report
or fixture changes. Reverting the change removes the files and the entry.

## Open Questions

- Whether `muscular_endurance.reps` should also become a corridor, from the same row of Table 6.6. It
  would add findings to programs of that goal, which no exploration has asked for yet.
