# Tasks

## 1. The sources

- [ ] 1.1 Read `acsm_getp10`, chapter 6, section Muscular Fitness, in full, with Table 6.6 read from its
  page, since the table is an image in the copy. Check against it each claim that design decision 1
  attributes to it: the rows of Table 6.6, that its sets, the single set included, are per muscle group,
  that Progression/Maintenance calls Table 6.6 most appropriate for a general fitness program, the
  condition for raising the load there, that maintenance needs no progression, and that "shorter" rest
  for endurance is in the text, not the table. Verify by
  reporting the result to the user. If the section does not support a claim, stop and bring that to the
  user before writing any data.

- [ ] 1.2 Check again the passages behind each default and rule in design decisions 1 and 4: `acsm2026`
  p. 853 (strength as 1RM in the mode trained), p. 862 (significant and optimal improvement), p. 863
  (progression, and low loads for inexperience in some populations), p. 865 (diminishing returns, and that
  its reference for them is `pelland2026`), Table 2 (sets per exercise), Table 4 (rest and strength) and
  Table 6 (including at least two sessions a week with no upper end); `currier2023` at
  `Methods: Study selection and data extraction` (the conversion); `pelland2026` Table 3 (returns from 19
  fractional sets); `iusca2021` p. 7 (moderate loads, 9–15 RM), p. 9 and p. 11; `paga2018` p. 56 and
  p. 61; `who2020` p. 32; `androulakis2021` Table 12. Confirm each page against the copy read, as
  `specs/training-guidelines` (Citations) requires. A value that its passage does not support is dropped
  from design decision 4 and from the specs, not replaced. Verify by reporting each passage's result to
  the user.

## 2. The file and its checks

- [ ] 2.1 Add `defaults` to `GuidelineFiles` and to `readGuidelineFiles()` in `tools/catalog.mjs`, and
  create `catalog/defaults.yaml` with its header comment (what defaults and rules are, `within`,
  `blocks`, `reading`, no number in a rule, the license) and two empty lists, so the project's checks pass
  before the data exists. Update every user of `GuidelineFiles` in `schema/guidelines.test.mjs` so that
  `tsc` passes: the `problems` record of `guidelineProblems()` and its order of lines, the `VALID` texts
  (with a minimal valid `defaults` text) and `problemsWith()`; and the two `readGuidelineFiles` tests, to
  four files. Add a test that `loadGuidelines()` succeeds on a copy of the catalog whose `defaults.yaml`
  is not valid YAML (spec: Guideline files, Broken defaults file). Verify that
  `node --test schema/guidelines.test.mjs` and `npm run typecheck` pass.

- [ ] 2.2 In `guidelineProblems()`, check `catalog/defaults.yaml` against the spec requirements from
  Defaults file to Rules: the file's shape; closed fields of a default (`id`, `goal`, `unit`, `blocks`,
  `min`, `max`, `within`, `description`, `reading`, `cites`) and of a rule (`id`, `goal`, `title`,
  `text`, `reading`, `cites`); ids, their uniqueness and goal prefix; units; `blocks` and its units; the
  range; `within` as design decision 3 derives it, including a default without `blocks` that a
  `main_only` corridor checks in part, and no shared value with a band that has a finding; one default
  per value; `reading` not empty; citations through the existing `cites` helper, so a key cited only from
  this file counts as cited; and a digit in a rule's `title`, `text` or `reading`. A check that
  needs the corridors is skipped when `corridors.yaml` gave none, as the other checks do. Add
  `defaults.yaml` to `citingRead`, and set `citesLost` when `defaults`, `rules`, one of their items or a
  `cites` is not the list or mapping it should be, so that a broken `defaults.yaml` is reported once and
  `acsm_getp10` is not also reported as cited nowhere; add a test of that. Add a test per scenario of
  those requirements that the checks decide, each with its expected line. The others are verified as
  follows: "Range" and "Upper end only" by the tests of `within` and the bands, which read the ends that
  way; "Main blocks of an unmarked program" by task 5.2; "Our reading stated" by the review in tasks 3.1
  and 3.2. Verify that `node --test schema/guidelines.test.mjs` passes.

## 3. The data

- [ ] 3.1 Add `acsm_getp10` to `catalog/references.yaml` in key order, with the citation of the 10th
  edition, `isbn: 978-1-4963-3906-5` and `read: chapter 6, section Muscular Fitness` (design decision 12).
  Write the eleven defaults of design decision 4 into `catalog/defaults.yaml`, in the order of the table,
  each with a `description` in our words that says what the default is and where its numbers come from,
  its `reading` where the table has one, worded as decision 4 explains, and the citations of the table,
  with `currier2023` at `Methods: Study selection and data extraction` as the corridor cites it. Copy no
  sentence from a source. Name `catalog/defaults.yaml` in `catalog/LICENSE`, and add `defaults.yaml` to
  the header comment of `catalog/references.yaml`, which says which files cite its sources. Verify that
  `node --test schema/guidelines.test.mjs` passes, which shows that every default with a corridor lies in
  its bands without a finding.

- [ ] 3.2 Write the five rules into `catalog/defaults.yaml`: `progression`, `health.progression`,
  `starting_out`, `strength.main_lifts` and `goal_from_wish`, each with a `title`, a `text` and a
  `reading` as the spec requirements from Rule on progression to Rule on the goal ask, and the citations
  they name. No number in digits or in words, and each source named in words, not by its key or locator
  (spec: No number in a rule). Verify that `node --test schema/guidelines.test.mjs` passes, and read each
  text against its requirement and its sources.

- [ ] 3.3 Add a test of the project's data in `schema/guidelines.test.mjs`: the ids, goals, units,
  blocks, ranges, corridors, the presence of `reading` and the citations of each default, as the table of
  design decision 4 lists them; that no default has `goal: power`; and the ids, goals and citations of
  the five rules, as the spec requirements from Rule on progression to Rule on the goal list them, a
  rule's goal following from its id. Verify that
  `node --test schema/guidelines.test.mjs` passes.

- [ ] 3.4 In `CONTRIBUTING.md`, add `defaults.yaml` to the guideline files that `catalog/` holds, and say
  that the report does not read it. Verify by reading the paragraph against the spec requirement
  Guideline files.

## 4. The document

- [ ] 4.1 Add `buildTrainingDoc(files, goals)` to a new `core/training.mjs`, with JSDoc types, which
  builds the text of `spec/TRAINING.md` as design decision 10 lays it out: header with its license line,
  how to use it, the section for every program (with the counting rule and its citations, the targets
  with their muscle keys and the major groups with their targets), a section per goal in the order of
  `goals` (saying when no corridor, or no default, applies besides those for every program), and the
  sources. Default ranges read `8–12`, `up to 8` and `120 or more`; bands read `under 9`,
  `from 4 to under 43` and `9 or more`; units read as words; no number is computed. It throws, naming the
  file, for a shape it cannot render. Add tests in a new `schema/training.test.mjs`: each kind of range,
  each kind of band, a default for main and for assistance blocks, a corridor with `main_only` and one
  with `extrapolated`, the counting rule, a target and a group, a goal without corridors, a goal without
  defaults, a rule, the sources, the license line, each throw, and the two tests of the spec requirement
  Numbers of the training document: from files with no references, targets, defaults, rules or
  corridors, no digit outside the license line; from files whose numbers all differ, every run of digits
  outside the license line is a number or part of a string of those files. Verify that
  `node --test schema/training.test.mjs`, `npm run typecheck` and `npm run coverage` pass.

- [ ] 4.2 Add `scripts/build-training.mjs`, which reads the guideline files with `readGuidelineFiles()`
  and the goal values from `schema/repscript.schema.json`, and writes `spec/TRAINING.md`; add
  `"spec:training": "node scripts/build-training.mjs"` to `package.json`. Generate `spec/TRAINING.md`. Add
  `spec/LICENSE`, which puts `spec/TRAINING.md` under CC BY-SA 4.0, gives the license's address, and says
  that other files of `spec/` state their own license when they come; the document's license line names
  CC BY-SA 4.0, gives the same address and refers to `spec/LICENSE`. In `catalog/LICENSE`, except
  `spec/TRAINING.md` from the line on the code's MIT license, and name it in the License section of
  `CONTRIBUTING.md`. Add the test that fails when `spec/TRAINING.md` differs from what the script would
  write, comparing with carriage returns removed as the test of `catalog/index.yaml` does, with the line
  `spec/TRAINING.md is out of date: run node scripts/build-training.mjs.` Verify that `node --test`
  passes, that it fails with that line after changing a `max` in `catalog/defaults.yaml` without
  rebuilding, and that it passes on a copy of the document with CRLF line endings.

- [ ] 4.3 Read the generated `spec/TRAINING.md` from start to end as an agent would: each number traced
  to a default, a corridor or `catalog/targets.yaml`, each citation to `catalog/references.yaml`, no
  sentence copied from a source, no band that reads as if its upper end were accepted, and the section
  for every program, the five goals and the rules in the order of the spec requirement Training document.
  Verify by reporting to the user anything that reads wrong, and fixing it
  in the data or in `core/training.mjs` before going on.

- [ ] 4.4 Update `CLAUDE.md`: the command `node scripts/build-training.mjs` with the other commands; the
  Licenses constraint with `spec/TRAINING.md`; the Training guidelines section with `defaults.yaml`, what
  reads it and what does not, that `references.yaml` is now read by the tests and by
  `scripts/build-training.mjs`, and that a change to any guideline file means rebuilding
  `spec/TRAINING.md`, as for `catalog/index.yaml`. Add the same rebuild step to `CONTRIBUTING.md`. Verify
  that each command
  that `CLAUDE.md` names runs as written.

## 5. Integration

- [ ] 5.1 Run `npm run check`, and `node --test` with Node 22 and nothing installed. Verify that both
  pass.

- [ ] 5.2 Write one program per goal from `spec/TRAINING.md` alone, not kept in the repository: a
  strength program with marked main lifts and assistance work, and one each for hypertrophy, muscular
  endurance and health from their defaults, and for power from `days` with its repetitions taken from the
  band of `power.reps` without a finding, since it has no default of its own. Run `node tools/stats.mjs`
  on each. Verify that none gets a finding from a corridor; that the strength program with its marks
  removed gets findings on its assistance blocks, which is what `strength.main_lifts` warns of, and on
  no main block, so a `blocks: main` default holds for every block of an unmarked program; and that the
  counts the report gives for the hypertrophy program match what the document's counting rule and
  targets let an agent work out. Report the results to the user.

- [ ] 5.3 Run `openspec validate training-defaults --strict`. Verify that it passes.

## Workflow follow-up

- Archive the change after review, with `/opsx:archive`.
- `agent-workflow` takes up the screening (design decision 8), what of `spec/TRAINING.md` a chat receives,
  and the license of the other files of `spec/`.
