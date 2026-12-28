# Spec Delta

## MODIFIED Requirements

### Requirement: Guideline files
The guidelines SHALL be four files in `catalog/`: the bibliography `catalog/references.yaml`, the
targets `catalog/targets.yaml`, the corridors `catalog/corridors.yaml` and the defaults
`catalog/defaults.yaml`. Each SHALL be UTF-8 text holding one YAML 1.2 document read with the core
schema, as a catalog file is. The validator SHALL NOT read them, and the program report SHALL NOT read
`catalog/defaults.yaml`.

#### Scenario: Broken corridors file
- **WHEN** `catalog/corridors.yaml` is not valid YAML, and `node tools/validate.mjs` checks a valid
  program
- **THEN** the program's report is the same as before and the command exits with code 0

#### Scenario: File not in UTF-8
- **WHEN** `catalog/targets.yaml` is saved as Windows-1251
- **THEN** the guideline checks fail and name the file

#### Scenario: Broken defaults file
- **WHEN** `catalog/defaults.yaml` is not valid YAML, and `node tools/stats.mjs` reports on a valid
  program
- **THEN** the report is the same as before and the command exits with code 0

## ADDED Requirements

### Requirement: Defaults file
`catalog/defaults.yaml` SHALL be a mapping with two fields: `defaults`, a list of defaults, the numbers
an agent writes into a program unless it has a reason not to; and `rules`, a list of rules, what an
agent does that is not a number.

#### Scenario: No rules
- **WHEN** `catalog/defaults.yaml` has `defaults` and no `rules`
- **THEN** the guideline checks report the file

#### Scenario: List at the top level
- **WHEN** `catalog/defaults.yaml` is a list
- **THEN** the guideline checks report the file

### Requirement: Defaults
A default SHALL have an `id` in the exercise id form, unique among defaults; optionally a `goal`, one of
the program goal values; a `unit`, one of the six units of the corridors; a `description` in our words;
and `cites`, a list of at least one citation. The id of a default with a goal SHALL start with the goal
and a dot, and that of a default without one SHALL NOT start with any goal value and a dot.

#### Scenario: Default for a goal
- **WHEN** a default has `id: health.reps`, `goal: health`, `unit: reps_per_set`, `min: 8`, `max: 15`, a
  `description` and `cites`
- **THEN** the default is accepted

#### Scenario: Unit outside the list
- **WHEN** a default has `unit: sets_per_session`
- **THEN** the guideline checks report the default

#### Scenario: Id of another goal
- **WHEN** a default has `goal: health` and `id: strength.reps`
- **THEN** the guideline checks report the default

#### Scenario: Default without citations
- **WHEN** a default has no `cites`, or `cites: []`
- **THEN** the guideline checks report the default

#### Scenario: Key cited only by a default
- **WHEN** the bibliography has `acsm_getp10`, and only defaults and rules cite it
- **THEN** the key counts as cited

### Requirement: Default range
A default SHALL have `min`, `max` or both, each a number of at least 0, with `min` not above `max`. Both
ends SHALL be inclusive. A default without `min` SHALL stand for every value from 0 up to its `max`, and
one without `max` for every value from its `min` up.

#### Scenario: Range
- **WHEN** a default in `reps_per_set` has `min: 8` and `max: 12`
- **THEN** it stands for 8 to 12 repetitions per set, both included

#### Scenario: Upper end only
- **WHEN** a default in `reps_per_set` has `max: 8` and no `min`
- **THEN** it stands for up to 8 repetitions per set

#### Scenario: Neither end
- **WHEN** a default has neither `min` nor `max`
- **THEN** the guideline checks report the default

#### Scenario: Ends in the wrong order
- **WHEN** a default has `min: 12` and `max: 8`
- **THEN** the guideline checks report the default

### Requirement: Defaults for main and assistance blocks
A default in a unit per block or per exercise of a workout MAY have `blocks`: `main`, for the blocks that
a corridor with `main_only: true` checks, which are the blocks with `main: true`, or every block of a
program that marks none; or `assistance`, for the unmarked blocks of a program that marks one. A default
without `blocks` SHALL be for every block. A default in a unit per target or per group SHALL NOT have
`blocks`.

#### Scenario: Assistance blocks
- **WHEN** a default with `goal: strength` in `reps_per_set` has `blocks: assistance` and no `within`,
  and every corridor for strength or for every program in `reps_per_set` has `main_only: true`
- **THEN** the default is accepted

#### Scenario: Main blocks of an unmarked program
- **WHEN** a strength program marks no block
- **THEN** a default with `blocks: main` is for every block of it, as `strength.reps` checks every block
  of it

#### Scenario: Blocks for a weekly unit
- **WHEN** a default in `fractional_sets_per_week` has `blocks: main`
- **THEN** the guideline checks report the default

#### Scenario: Value outside the list
- **WHEN** a default has `blocks: warmup`
- **THEN** the guideline checks report the default

### Requirement: Default within a corridor
A default SHALL name in `within` the corridor that checks it: the one that measures its unit, has the
default's goal or no goal, and checks at least one of the blocks the default is for, where a corridor
with `main_only: true` checks no assistance block. Without such a corridor it SHALL have no `within`. A
default without a goal SHALL NOT be in a unit that a corridor with a goal measures.

#### Scenario: Corridor of the goal
- **WHEN** a default has `goal: hypertrophy`, `unit: fractional_sets_per_week` and
  `within: hypertrophy.weekly_sets`
- **THEN** the default is accepted

#### Scenario: Corridor not named
- **WHEN** a default has `goal: hypertrophy`, `unit: rest_seconds` and no `within`, and
  `hypertrophy.rest` measures `rest_seconds`
- **THEN** the guideline checks report the default

#### Scenario: Corridor of another goal
- **WHEN** a default has `goal: health`, `unit: reps_per_set` and `within: strength.reps`
- **THEN** the guideline checks report the default

#### Scenario: No corridor in the unit
- **WHEN** a default has `goal: muscular_endurance`, `unit: reps_per_set` and no `within`, and no
  corridor for that goal or for every program measures `reps_per_set`
- **THEN** the default is accepted

#### Scenario: Assistance blocks and a corridor for main blocks
- **WHEN** a default has `goal: strength`, `unit: reps_per_set`, `blocks: assistance` and
  `within: strength.reps`, and `strength.reps` has `main_only: true`
- **THEN** the guideline checks report the default

#### Scenario: Every block and a corridor for main blocks
- **WHEN** a default has `goal: strength`, `unit: reps_per_set`, no `blocks` and no `within`, and
  `strength.reps` has `main_only: true`
- **THEN** the guideline checks report the default, since `strength.reps` checks some of its blocks

#### Scenario: Default for every program in a unit of a goal
- **WHEN** a default has no `goal` and `unit: reps_per_set`, and `hypertrophy.reps` measures that unit
- **THEN** the guideline checks report the default

### Requirement: Defaults without a finding
The range of a default that has `within` SHALL share no value with a band of that corridor that has
`finding: true`.

#### Scenario: Inside bands without a finding
- **WHEN** a default with `goal: hypertrophy` in `fractional_sets_per_week` has `min: 10`, `max: 20` and
  `within: hypertrophy.weekly_sets`, whose bands from 4 to 43 have no finding
- **THEN** the default is accepted

#### Scenario: Top end in a band with a finding
- **WHEN** a default with `goal: strength` and `blocks: main` in `reps_per_set` has `max: 9` and
  `within: strength.reps`, whose band from 9 up has a finding
- **THEN** the guideline checks report the default

#### Scenario: Top end below the band
- **WHEN** a default with `goal: strength` and `blocks: main` in `reps_per_set` has `max: 8` and
  `within: strength.reps`
- **THEN** the default is accepted

#### Scenario: No upper end
- **WHEN** a default without a goal in `days_involved_per_week` has `min: 2`, no `max`, and
  `within: major_groups`, whose band from 2 up has no finding
- **THEN** the default is accepted

### Requirement: One default per value
No two defaults that apply to one program SHALL be in one unit for the same blocks. A default without a
goal SHALL apply to every program, and a default without `blocks` SHALL cover both main and assistance
blocks.

#### Scenario: Main and assistance blocks
- **WHEN** two defaults with `goal: strength` in `reps_per_set` have `blocks: main` and
  `blocks: assistance`
- **THEN** both are accepted

#### Scenario: Every block and main blocks
- **WHEN** two defaults with `goal: strength` in `reps_per_set` have no `blocks` and `blocks: main`
- **THEN** the guideline checks report the second one

#### Scenario: Two goals
- **WHEN** defaults with `goal: health` and with `goal: muscular_endurance` are both in `reps_per_set`
- **THEN** both are accepted

### Requirement: Reading
A default or a rule that takes more than its sources say SHALL state what it takes in `reading`, in our
words, a string that is not empty. Review of each default and rule checks that `reading` is present
where it is needed.

#### Scenario: Our reading stated
- **WHEN** a default for assistance blocks applies a prescription for general fitness to assistance work
- **THEN** it has a `reading` that says so

#### Scenario: Empty reading
- **WHEN** a default has `reading: ''`
- **THEN** the guideline checks report the default

### Requirement: Rules
A rule SHALL have an `id` in the exercise id form, unique among rules, under the id rules of a default;
optionally a `goal`; a `title`; a `text`, what the agent does, in our words; and `cites`, a list of at
least one citation.

#### Scenario: Rule for every program
- **WHEN** a rule has `id: progression`, a `title`, a `text` and `cites`
- **THEN** the rule is accepted

#### Scenario: Rule without citations
- **WHEN** a rule has no `cites`
- **THEN** the guideline checks report the rule

### Requirement: No number in a rule
A rule's `title`, `text` and `reading` SHALL state no number: the guideline checks report a digit in
them, and review checks for numbers in words. They SHALL name a source in words, such as "the position
stand" or "the Guidelines", since a reference key or a locator holds digits and the rule's citations
are in `cites`.

#### Scenario: Digit in the text
- **WHEN** a rule's `text` says to add 2.5 kg
- **THEN** the guideline checks report the rule

#### Scenario: Digit in the title
- **WHEN** a rule's `title` is `Progression in 3 steps`
- **THEN** the guideline checks report the rule

#### Scenario: Reference key in a reading
- **WHEN** a rule's `reading` names `acsm2026`
- **THEN** the guideline checks report the rule

### Requirement: Default for every program
The defaults SHALL include `days`, without a goal, in `days_involved_per_week`, from 2 to 3, within
`major_groups`, with a `reading`.

#### Scenario: Program of any goal
- **WHEN** an agent writes a program with any goal, or with none
- **THEN** the default asks for every major group on 2 to 3 days a week

#### Scenario: Upper end as our reading
- **WHEN** the `reading` of `days` is read
- **THEN** it says that the upper end comes from Table 6.6 of `acsm_getp10`, which the Guidelines call
  most appropriate for a general fitness program, that `acsm2026` gives strength at least two sessions a
  week and no upper end, and that applying the upper end to every goal is our reading

#### Scenario: Citations
- **WHEN** the citations of `days` are read
- **THEN** they hold `acsm_getp10` at Table 6.6 and at
  `Chapter 6, Muscular Fitness, Progression/Maintenance`, `acsm2026` at Table 6, and the citations of
  `major_groups` for the lower end

### Requirement: Defaults for strength
The defaults SHALL include, with `goal: strength`: `strength.reps`, main blocks, up to 8 repetitions,
within `strength.reps`; `strength.exercise_sets`, main blocks, 2 to 3 sets, within
`strength.exercise_sets`; and `strength.assistance_reps`, assistance blocks, 8 to 12 repetitions, with no
corridor and a `reading`. No other default SHALL have `goal: strength`.

#### Scenario: Main lift
- **WHEN** an agent writes a main lift in a strength program from the defaults
- **THEN** the block has `main: true`, 2 to 3 sets in the workout and at most 8 repetitions, and the
  report gives it no finding

#### Scenario: Assistance work
- **WHEN** the `reading` of `strength.assistance_reps` is read
- **THEN** it says that the 8 to 12 repetitions come from Table 6.6 of `acsm_getp10`, which the
  Guidelines call most appropriate for a general fitness program, with a more rigorous one for the most
  strength and mass; that
  `acsm2026` (p. 862) treats a significant improvement and the optimal one as different goals; and that
  taking Table 6.6 as the significant one and applying it to assistance work is our reading
- **AND** its citations hold `acsm_getp10` at Table 6.6 and at
  `Chapter 6, Muscular Fitness, Progression/Maintenance`, `acsm2026` at p. 862, and `androulakis2021` at
  Table 12, which describes what powerlifters report on accessory exercises and recommends nothing

### Requirement: Defaults for hypertrophy
The defaults SHALL include, with `goal: hypertrophy`: `hypertrophy.weekly_sets`, 10 to 20 fractional sets
a week, within `hypertrophy.weekly_sets`, with a `reading`; `hypertrophy.reps`, 9 to 15 repetitions,
within `hypertrophy.reps`; and `hypertrophy.rest`, 120 seconds or more, within `hypertrophy.rest`, with
a `reading`. No other default SHALL have `goal: hypertrophy`.

#### Scenario: Weekly sets
- **WHEN** the `reading` of `hypertrophy.weekly_sets` is read
- **THEN** it says that the lower end comes from sources that count whole sets per muscle group and that
  taking them as fractional sets is our reading; that the upper end is where returns start to diminish
  in a meta-regression that counts fractional sets; and that taking that point as the top of the
  default is our choice, since neither source sets a bound there and the corridor accepts more
- **AND** its citations hold `acsm2026` at Table 6 and p. 865, `iusca2021` at p. 9 and `pelland2026` at
  Table 3

#### Scenario: Rest
- **WHEN** the `reading` of `hypertrophy.rest` is read
- **THEN** it says that the position stand advises shorter rest for single-joint exercises, and that the
  default asks for the longer rest everywhere because a program does not say which exercises are
  single-joint

### Requirement: Defaults for muscular endurance and health
The defaults SHALL include `muscular_endurance.reps`, 15 to 25 repetitions, with no corridor; and, with
`goal: health`, `health.reps`, 8 to 15 repetitions, with a `reading`; `health.exercise_sets`, 1 to 3
sets; and `health.rest`, 120 to 180 seconds; none with a corridor. No other default SHALL have either
goal.

#### Scenario: Repetitions for health
- **WHEN** the `reading` of `health.reps` is read
- **THEN** it says that the range joins the repetitions for most adults with those for middle-aged and
  older people starting out, `acsm_getp10` at Table 6.6, because a program does not state a person's age

#### Scenario: Sets for health
- **WHEN** the citations of `health.exercise_sets` are read
- **THEN** they hold `paga2018` at p. 61 and not `acsm_getp10`, whose sets are counted per muscle group

### Requirement: No defaults for power
No default SHALL have `goal: power`.

#### Scenario: Program for power
- **WHEN** an agent writes a program with `goal: power`
- **THEN** the only default that applies is `days`

### Requirement: Rule on progression
The rules SHALL include `progression`, without a goal, with a `reading`. Its text SHALL say: within a
range of repetitions, add repetitions until every working set reaches the top, then raise the load and
start from the bottom; with one number of repetitions, raise the load once every working set reaches it;
add sets or days only while the program stays in bands without a finding. It SHALL name no load
increment.

#### Scenario: Condition stated as our reading
- **WHEN** the `reading` of `progression` is read
- **THEN** it says that the source raises the load once the top of the range is done with minimal
  effort, that a program's log cannot record effort yet, and that every working set at the top stands
  in for it
- **AND** that the order within a range, repetitions first and then the load from the bottom of the
  range again, and the rule for one number of repetitions are ours

#### Scenario: Citations
- **WHEN** the citations of `progression` are read
- **THEN** they hold `acsm_getp10` at Table 6.6 and at `Chapter 6, Muscular Fitness, Progression/Maintenance`,
  and `acsm2026` at p. 863

### Requirement: Rule on progression for health
The rules SHALL include `health.progression`. Its text SHALL say that a program for health need not
progress once the person wants only to keep what they have, unless it starts at light loads because the
person is inexperienced, when progression is part of the program.

#### Scenario: Citations
- **WHEN** the citations of `health.progression` are read
- **THEN** they hold `acsm2026` at p. 863 and `acsm_getp10` at
  `Chapter 6, Muscular Fitness, Progression/Maintenance`

### Requirement: Rule on starting out
The rules SHALL include `starting_out`, without a goal, with a `reading`. Its text SHALL say that a
person new to resistance training, older or deconditioned starts with `goal: health` and its defaults,
and that a later revision may change the goal once the log shows the person has adapted, which the
agent judges.

#### Scenario: Why health
- **WHEN** the `reading` of `starting_out` is read
- **THEN** it says, naming its sources in words, that the position stand treats a significant
  improvement and the optimal one as different goals, that the strength corridors check the optimal one,
  and that starting with `health` and changing the goal by revision is our reading

#### Scenario: Citations
- **WHEN** the citations of `starting_out` are read
- **THEN** they hold `acsm2026` at p. 862 and p. 863, and `acsm_getp10` at Table 6.6

#### Scenario: Wish kept
- **WHEN** a person who is new to resistance training wants to get stronger
- **THEN** the rule has the program start with `goal: health` and the wish written in `notes`

### Requirement: Rule on main lifts
The rules SHALL include `strength.main_lifts`, with a `reading`. Its text SHALL say that a strength
program marks with `main: true` the blocks of the lifts it is built to raise, and writes the other
blocks from the assistance defaults, and that without marks every block is checked against the
corridors for main lifts.

#### Scenario: Unmarked program
- **WHEN** an agent writes a strength program with assistance blocks and marks no block
- **THEN** the rule tells it that the assistance blocks would be checked as main lifts

#### Scenario: Citations
- **WHEN** the citations of `strength.main_lifts` are read
- **THEN** they hold `acsm2026` at p. 853 and Table 6, which the limit of the strength corridors to main
  blocks also cites

### Requirement: Rule on the goal
The rules SHALL include `goal_from_wish`, without a goal, with a `reading`. Its text SHALL say that the
goal is the adaptation the program trains, that the person's wish goes in `notes`, and that a wish that
names no adaptation, such as losing weight or feeling better, takes `health`. It SHALL list no other
wish.

#### Scenario: Wish without an adaptation
- **WHEN** a person wants to lose weight
- **THEN** the rule has the agent write the wish in `notes` and choose `health`, unless the person also
  asks for an adaptation

#### Scenario: Our reading
- **WHEN** the `reading` of `goal_from_wish` is read
- **THEN** it says that the sources define the outcomes and recommend muscle-strengthening activity for
  the health of every adult, and that mapping a wish to a goal is our reading

#### Scenario: Citations
- **WHEN** the citations of `goal_from_wish` are read
- **THEN** they hold `acsm2026` at Table 6, `who2020` at p. 32 and `paga2018` at p. 56

### Requirement: Training document
`spec/TRAINING.md` SHALL be generated from the four guideline files by `node scripts/build-training.mjs`.
It SHALL hold how to use it; a section for every program, with how a set counts toward a target and its
citations, the targets with their muscle keys, and the major groups with their targets; then a section
per goal in the order of the goal values; each section with its defaults, its corridors and its rules;
and the sources cited, each with its citation, identifier and what was read.

#### Scenario: Section for every program
- **WHEN** the section for every program is read
- **THEN** it holds `days`, the corridor `major_groups`, the rules without a goal, the weights of primary
  and secondary muscles with their description and citations, each target with its muscle keys, and
  each major group with its targets

#### Scenario: Section of a goal
- **WHEN** the section for `strength` is read
- **THEN** it holds the three strength defaults with their ranges, blocks, corridors, readings and
  citations, the corridors `strength.reps` and `strength.exercise_sets` with their bands and limits, and
  the rule `strength.main_lifts`

#### Scenario: Goal without corridors
- **WHEN** the section for `muscular_endurance` is read
- **THEN** it holds `muscular_endurance.reps` and says that no corridor applies to the goal besides those
  for every program

#### Scenario: Goal without defaults
- **WHEN** the section for `power` is read
- **THEN** it holds the corridor `power.reps` and says that no default applies to the goal besides those
  for every program

### Requirement: Ranges in the training document
In `spec/TRAINING.md`, a default's range SHALL read as a program writes it, both ends included: `8–12`,
`up to 8` or `120 or more`. A band, whose upper end is not included, SHALL read `under 9`,
`from 4 to under 43` or `9 or more`, so that no band reads as if its upper end were accepted.

#### Scenario: Ranges of defaults
- **WHEN** the defaults `strength.reps` and `hypertrophy.rest` are read in the document
- **THEN** their ranges read `up to 8` and `120 or more`

#### Scenario: Bands of a corridor
- **WHEN** the bands of the corridor `strength.reps` are read in the document
- **THEN** the band without a finding reads `under 9` and the band with a finding reads `9 or more`

### Requirement: Training document is current
Running `node --test` SHALL fail when `spec/TRAINING.md` differs from what `node scripts/build-training.mjs`
would write, ignoring carriage returns, with a line that names the command.

#### Scenario: Default changed without the document
- **WHEN** a default's `max` changes in `catalog/defaults.yaml` and `spec/TRAINING.md` is not rebuilt
- **THEN** the test fails and says to run `node scripts/build-training.mjs`

#### Scenario: Checkout with CRLF
- **WHEN** `spec/TRAINING.md` matches the data but was checked out with CRLF line endings
- **THEN** the test passes

### Requirement: Numbers of the training document
Every number in `spec/TRAINING.md` SHALL be written as it stands in the guideline files, except in the
license line of the header. The text that the generator adds around the data SHALL hold no digit outside
that line, and the generator SHALL compute no number.

#### Scenario: Document from empty data
- **WHEN** the document is built from guideline files with no references, targets, defaults, rules or
  corridors
- **THEN** it holds no digit outside the license line

#### Scenario: Document from data
- **WHEN** the document is built from guideline files that hold a reference, a counting rule, a target, a
  major group, a default of each kind of range, a corridor with `main_only` and one with `extrapolated`,
  and a rule, each number of them different from the others
- **THEN** every run of digits outside the license line is a number of those files or part of a string
  of them

### Requirement: Training document license
`spec/TRAINING.md` SHALL be licensed under CC BY-SA 4.0, since it holds the data of `catalog/`.
`spec/LICENSE` SHALL name it, state the license and say where the license text is. The header of
`spec/TRAINING.md` SHALL hold one license line that names CC BY-SA 4.0, gives the address of the license
text and refers to `spec/LICENSE`.

#### Scenario: License notice
- **WHEN** someone copies `spec/TRAINING.md` alone
- **THEN** its license line tells them that it is under CC BY-SA 4.0 and where the license text is
