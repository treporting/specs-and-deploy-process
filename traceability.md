# Traceability

This document describes how a link between two levels stays valid when the parent changes, and
which version every approved object carries. It records the
problem, the options weighed, and the decisions taken. The questions still open are marked as such.
The rules that follow from it stand in harness.md. It is written
for whoever changes a requirement or checks its trace, and for the auditor who looks for the
reasons.

## The problem: the cascade of PROC_13

PROC_13 says a requirement is approved only when "whatever it names as uplink is approved". Read as
a state that must hold at all times, every change above sets off a cascade below. TOOL_9
would check exactly that state, and so it showed the problem:

1. TOOL_3 fails its review and goes to `draft`.
2. SR_1 to SR_8 break PROC_13, because their uplink is no longer approved.
3. The code that names SR_1 to SR_8 fails annotationcheck, because the IDs are no longer
   approved.
4. A small finding on TOOL_3 blocks the whole tool.

The industry knows this trap under the name **suspect links**. DOORS has them built in.

## The options

**Table options** - the ways out that were weighed

| | Option | Core | Advantage | Drawback |
|---|---|---|---|---|
| a) | A status for the link: suspect | A change above marks the links below | common in the industry (DOORS), precise | a new state for links; a tool must find it |
| b) | PROC_13 at the moment of approval | An approval needs approved uplinks; later it does not | simple, no cascade | alone, it does not say what follows a change above |
| c) | Strict cascade | Children follow the status of their parents at once | PROC_13 as written | every small change blocks everything below |
| d) | Computed status | The own status stays; a computed status shows "approved, but an uplink is not" | uses what the model has: an original and a derived value | misses a parent that changed and was approved again |
| e) | Uplink with a revision | The child names the version of the parent it was approved against | precise, like a pinned dependency | every change above needs an update below |
| f) | Only a change of meaning counts | PROC_14 worded with "changes its meaning" | editorial changes set off nothing | eases the problem, does not solve it; who decides "meaning"? |
| g) | Consistency only at the baseline | Between baselines the state may be inconsistent | little load in daily work | gaps stay unnoticed for long |
| h) | A failed review never reaches `main` | Only the result is merged; `main` keeps the approved version | `main` is always consistent | against the rule "failed sets `draft` on `main`"; a successful change still raises the question whether the children fit |
| i) | Check of the children in the same pull request | Whoever changes a parent checks every child in the same pull request | no state in between | large pull requests where a parent has many children |

**Decision**: b) + e) + h) + i).

- **b)** An approval needs approved uplinks at the moment of approval. A later change of an uplink
  does not take the approval back. TOOL_9 checks on every pull request that every approved
  requirement names approved uplinks only.
- **e)** Every link names the version of its parent. A link whose version is outdated is suspect.
- **h)** A change of an approved object whose review failed does not reach `main`. It is taken
  back on the branch; only the review result and the tickets reach `main`. The intended change
  was rejected by its review, so the approved version stands.
- **i)** Whoever changes a parent updates the links of its children in the same pull request where
  that is cheap.

**Why**:

- b) with h) ends the cascade: the drafts of a parent live on its branch. On `main` it stays
  approved until its change passes, so its approved children keep approved uplinks. Git, used here
  as the tool of requirements management, keeps every draft on a branch anyway.
- h) also keeps from `main` a new text under an old version: the version rises only at the
  approval, so PROC_20 would not see such a text. The check of TOOL_9 would.
- e) finds the dangerous case: a parent changes its meaning, is approved again, and a child no
  longer fits it
- updating the version on the link is the record of the check of the child: the commit shows who
  checked the child against which version, and when

**Rejected**:

- c) blocks everything after every small change
- d) alone: it asks only whether the uplink is approved **now**. It misses a parent that changed
  and was approved again (Table d versus e).
- f) eases the problem but does not solve it
- g) alone: gaps stay unnoticed until the baseline
- h) alone: it keeps `main` consistent but does not answer whether the children fit a parent that
  changed with success; e) does
- the new text as `draft` on `main`, and its approved children back to `draft` with it: the
  cascade again, in the case of a failed review
- a) as a state of its own on the link: e) shows the same in the version the link names, and needs
  no state that someone has to set and clear

**Table d versus e** - TOOL_3 changes its text and is approved again; does SR_1 still fit?

| What happens | d) computed status | e) version on the link |
|---|---|---|
| TOOL_3 fails, `draft` | found: "SR_1 approved, uplink not" | found: TOOL_3 changed |
| TOOL_3 is revised and approved again, with another text | **missed**: all approved, SR_1 never checked against the new text | found: SR_1 names an older version |
| TOOL_3 changes only editorially and is approved again | missed, which is right here | found: a short check of the child is due |

## The version a link names

The first idea for e) named a git revision on the link, `TOOL_3@c3`, meaning the last commit that
changed the text of TOOL_3.

**Decision**: every object carries a version of its own, `x.y.z`. A link names the version of its
parent, not a git revision.

**Why**: a revision means a commit everywhere else. On the link it would mean something else: the
last commit that changed the text, not the last commit that changed the object. `TOOL_3@c3` does
not show this. Only a tool could tell when a new revision makes a child suspect and when it does
not. The meaning has to be visible in the data.

**Rejected**:

- a git revision on the link: ambiguous, as above
- a revision computed from git and the review results, with nothing written into the link: no one
  sees in the file which version a child was approved against
- a single number for the text: it says nothing about a change of an attribute such as safety
- a hash of the text, `SYS_9#a1b2`: it changes by itself, but it is hard to read, and it does not
  show which version is newer

## The parts of the version

**Decision**: the version is `x.y.z`.

- **x** changes when the text changes, or an attribute the schema of the kind names for x
- **y** changes when a link is added or removed
- **z** changes when another attribute changes, or a link names another version of the same object

Where the schema of a kind names no attribute for x, x covers the text and `safety`.

**Why**: a child depends on the text of its parent and on what the parent means for safety. It does
not depend on a remark or on the links of its parent. So each part of the version shows in the
data which kind of change happened.

The parts stand in the order of their weight. A link added or removed changes what the object is
derived from, its place in the trace; a change of another attribute, such as a remark or `priority`,
does not. Nor does a link that names a newer version of the same parent: the object stays where it
was in the trace, and only a value changes.

**Rejected**: y for the other attributes and z for the links. The links would stand below a remark.

**Rejected**: y for every change of a link, also for a newer version named. y would then count what
z counts: the change of a value.

**Decision**: the version is set once, at the approval - the act that closes the review. Each part
rises by one where its kind changed since the last approved version; the others stay. While an
object is a draft, its version stays as it is.

**Why**: a child is checked against an approved parent. The working steps of a draft are no state
anyone checks against.

**Rejected**: to raise the version at every change. A draft would count its working steps, and a
child could name a state that was never approved.

**Decision**: the last approved version of an object is its version in the base commit of the pull
request. Where it is not there, the object is new and starts at `1.1.1`.

**Why**: by step 10 of the loop (harness.md), a change of an approved object whose review failed
is taken back on its branch, so it never reaches `main`. A draft on `main` was never approved, or it
is the state `main` holds. So the base commit holds the last approved version, and a check needs no
more than it.

**Rejected**: the last approved version searched in the history of git, with the review results.
It would also hold where a changed draft reached `main`, but step 10 rules that out, and the check
would have to read the history and every review result.

**Decision**: only a change of x sets an approved object back to `draft`, and needs a review. A
change of y or z only - a link added or updated, a remark - leaves it `approved`. Its merge is its approval,
as for a rule, and raises y or z by one. The author checks the child - does it still fit the new
version of its parent? - the first question of the impact assessment (definitions.md), and the
Product Owner confirms it by the merge.

**Why**: x is there to set apart a change of meaning. What does not change the meaning needs no
full review. So updating a link stays cheap, and the cascade stays away.

**Rejected**: every change sets back to `draft` and needs a full review. Every updated link would
be checked again against all criteria.

**Decision**: a link names the full version of its parent: `source_ids: [SYS_9@3.1.2]`.

**Why**: the link shows the exact state the child was checked against.

**Rejected**: only x on the link, `SYS_9@3`. It names what the child depends on, but not the state
the child saw.

**Decision**: the status changes the version only where the schema of the kind names it for x.
Otherwise a change of the status changes nothing.

**Why**: a status that changed z would change the version at every approval.

**Rejected**: the status as one of the other attributes, counted in z.

**Decision**: an approval raises each part by one at most, however many of its attributes
changed - the text and the status as well, where the status counts for x.

**Why**: each part counts how often its kind of change was approved, not how many attributes it
touched.

**Rejected**: to count each changed attribute. One approval would then raise x by as many as it
touched.

**Decision**: each part only counts up. None of them is set back to 0 when another rises:
`3.1.2` becomes `4.1.2`.

**Why**: each part counts, over the whole life of the object, how often its kind of change
happened.

**Rejected**: to set y and z back to 0 when x rises, as SemVer does.

**Decision**: every object that exists today starts at `1.1.1`. Every link that exists today names
`@1.1.1`.

**Why**: an object is in its first version from the moment it is written - a draft as well as an
approved one. The three parts count independently, so each of them is in its first version too:
text, links and other attributes all have their first state.

**Rejected**:

- `1.0.0`, as SemVer starts: it would say the links and the other attributes have no state yet,
  though they have
- `0.0.0`: it would say nothing has a state yet, though the object is approved

**Decision**: a new object carries `1.1.1` by default, as a draft. Its first approval keeps
`1.1.1`: there is no approved version before it to compare with.

**Why**: the draft is its first version. The status changes the version nowhere, so not here
either. No child can name the draft as uplink at its own approval, because an approval needs
approved uplinks.

**Rejected**: `0.0.0` while the object is a draft, and `1.1.1` at its first approval.

- it would make an exception to the rule of the status
- the objects that are drafts today would have to start at `0.0.0`, against the start of today's
  objects at `1.1.1`

**Table cascade** - how far a change reaches; every change ends with its approval

| What happens | UN_PM_1 | SYS_9 | SR_1 |
|---|---|---|---|
| Start | `2.1.1` | `3.2.1`, link `UN_PM_1@2.1.1` | link `SYS_9@3.2.1` |
| The text of UN_PM_1 changes, approved | `3.1.1` | its link names an older x: **suspect** | clean |
| SYS_9 still fits; only its link is updated, approved | | `3.2.2`, link `UN_PM_1@3.1.1` | clean, only z of SYS_9 changed |
| SYS_9 no longer fits; its text changes, approved | | `4.2.2` | its link names an older x: **suspect** |
| A remark on SYS_9 changes, approved | | `4.2.3` | clean, only z of SYS_9 changed |

The cascade reaches only as far as meaning really changes. A child that still fits changes z only,
and its own children stay clean.

## Where a suspect link blocks

A baseline is not the state of `main`. It is the set of versions it is made of (definitions.md,
section Baseline). A release holds its levels and the libraries it delivers; a library holds its
levels and its code.

**Decision**: a suspect link is reported on every pull request. It blocks the baseline that holds
both its ends. It is checked against the version of its parent in that baseline, not on `main`.

**Table baselines** - which baseline a suspect link blocks

| Link | Child in | Parent in | Blocked |
|---|---|---|---|
| SYS_9 → UN_PM_1 | release | release | the release |
| `@implements SR_1` in the code | library | library | the library: its code is not checked against its own SRs |
| SR_1 → SYS_9 | library | release | not the library; the release that delivers the library and holds SYS_9 in its new version |
| HAZC_7 `controls` SYS_11 | release | release | the release |

**Table maintenance** - a fix for an older release, while `main` has moved on

| | specs-and-deploy-product | reporter |
|---|---|---|
| Release 1 | SYS_9 `3.1.2` | library 1.3, SR_1 → `SYS_9@3.1.2` |
| afterwards on `main` | SYS_9 `4.1.2`, for release 2 | |
| Release 1.1, a fix | SYS_9 `3.1.2`, the state of release 1 | library 1.3.1, SR_1 → `SYS_9@3.1.2`: clean |
| Release 2 | SYS_9 `4.1.2` | a library whose SR_1 names `SYS_9@4.x.x`; else blocked |

So a library can still be built on the software requirements approved so far, while the system
requirements change. Only a release that promises the new version waits until its libraries
follow.

**Why**:

- a pull request that blocked would bring the cascade back
- a baseline must not hold a link that no one has checked
- a contradiction exists only where both ends of a link come together. A library on the approved
  software requirements says nothing about a newer system requirement.
- checked against `main`, every fix of an existing library would be blocked

**Rejected**:

- to block the pull request: the cascade would be back
- to block nothing: a release could deliver a library that no one checked against its version
- to block the baseline that holds the child: a changed system requirement would block every
  library, also a fix of an existing one
- to check against `main`: a baseline is not the state of `main`

**Decision**: a missing link blocks nothing. A parent no child names yet is a gap: the trace shows
it, no check fails on it.

**Why**:

- a parent could be approved only once a child names it, and a child names it only once it is
  merged and approved (PROC_12, PROC_13): each would wait for the other
- our files keep uplinks only (section The parts of the version); a parent cannot know its children
- a level is written one after the other, so a gap is the normal state between two levels

**Rejected**: a check that every approved parent is named by a child - each would wait for the
other.

## When a link is suspect

The link names the full version, such as `SYS_9@3.1.2`. The parent may have moved on in y or z
only.

**Table suspect** - a link `SYS_9@3.1.2` against the version SYS_9 has now

| SYS_9 now | What changed | Suspect? |
|---|---|---|
| `3.2.2` | a link of SYS_9 | no |
| `3.1.3` | a remark | no |
| `4.1.2` | the text, or `safety` | yes |

**Decision**: only a different x makes a link suspect. A difference in y or z does not.

A parent changed on its branch keeps its approved version on `main`. Its links turn suspect only
when it is approved with a new x.

**Why**:

- x is defined to cover everything a child depends on: the text, and the attributes the schema of
  the kind names for x. An attribute that matters to the children belongs in x.
- within a tree, our files keep uplinks only. A child writes its parent in `source_ids` (formats.md, section
  Fields are the properties of the gel schema). So y and z of a parent count the changes of its own
  uplinks, and no child depends on them. Updating a link changes the z of the child only, and so
  the cascade ends there.
- so anyone can read from the first number whether a link is suspect

**Rejected**:

- every difference makes a link suspect: z would mean the same as x, and every child would have
  to follow a change of `priority` of its parent. The grandchildren would have to follow every
  update of a link of the child, and the cascade would run to the bottom.
- down-links, a parent that names its children: then a new child would change the parent, and
  every child would see it

## The right side of the V

Code and tests name their requirement in an annotation, not in `source_ids`.

**Decision**: an annotation names the version of its requirement, as a link does:
`// @implements SR_1@3.1.2`. It is suspect by the same rule: when x of the requirement differs.

**Why**:

- one rule for both sides of the V
- the version is visible in the file, as on a link
- updating the line is the record of the check of the code: the commit shows who checked the code
  against which version, and when
- the cascade ends here: nothing lies below code and tests

**Rejected**: a tool that computes from git whether x of the requirement rose after the line was
last changed. No one would have to update anything, but no one would see in the file which version
the code was checked against - the same reason the git revision on a link was rejected.

## Tests

A test has three parts, named as ISO/IEC/IEEE 29119 and ISTQB name them. The test case says what
is verified, and how: its inputs and the result it expects. The test procedure carries test cases
out; our test code is an automated test procedure. The test result is what a run gives. A test
specification is the document that holds test cases. Each part can have a status of its own, or
none. The tables name the options and what each loses.

**Table test case** - how a requirement is verified

| | Option | What is lost |
|---|---|---|
| S0 | none; the knowledge is in the code only | how to verify stands nowhere; the code is checked against nothing; the reviewer guesses the intent from the code |
| S1 | a field in the requirement, such as "positive: …, negative: …" | little; but a change of the test changes x of the requirement and sets it back to `draft` |
| S2 | objects of their own in YAML, with a link to the requirement and a status of their own | nothing; the same form as a requirement; the cost is a new level, one or two objects per requirement |
| S3 | a comment above the test function | test case and test procedure come from the same author at the same moment; only the review of the code checks them |

**Table test procedure** - the test code

| | Option | What is lost |
|---|---|---|
| I0 | no status; the merge approves it | no record per test that it does what its test case says; the review of the pull request checks it |
| I1 | a status per test function in the code | nothing; but every test needs a review, and every change a new one |
| I2 | a status per component, in a list | nothing; but every change needs a review of the whole component; in practice it is waved through |
| I3 | derived: approved where it carries out an approved test case and passes | no one checks that the code does what the test case says; mutation testing can replace part of it |

**Table test result** - what a run gives

| | Option | What is lost |
|---|---|---|
| E0 | the log of the CI only | GitHub deletes the log after 90 days; no record is left for an audit |
| E1 | a test report per baseline, a record with the status `completed`, like `sbom.md` | the runs between two baselines are not kept |
| E2 | a report per run, kept in the repo | nothing; but much noise |

**Decision**:

- the test cases are objects of their own, with a link to their requirement and a status of their
  own (S2)
- the test code has no status of its own; its merge approves it, as for all code (I0)
- every run of the tests gives each test case a result with a verdict, passed or failed. For every
  baseline a test report is made from them; the report is a record with a status of its own (E1)

**Why**:

- a test that passes may still test the wrong thing. Whether it tests the right thing is the hard
  question; the review of the test case answers it. The review of the code then asks only
  whether it does what the test case says; that is no more work than the review of a pull
  request
- code is no information item of ISO/IEC/IEEE 15289. What counts for code is its identification
  and its baseline (ISO/IEC/IEEE 15288, 6.3.5)
- the report keeps the result as long as the baseline; the log of the CI does not

Coverage is a cheap lower bound: code no test runs is surely not tested. Even 100% coverage can
mean that the code does something else than its requirement; a test without an expectation covers
every line it runs.

**Table coverage** - what each check compares

| Check | Checks | Misses |
|---|---|---|
| Coverage | whether the code ran | whether an expectation checks its result |
| Mutation testing | whether a test fails when the code changes | whether that expectation is the one the test case asks for |
| Review against the test case | whether the test does what the test case says | - |

Coverage and mutation testing compare the test with the code, never with the test case.

**Rejected**: the options of the tables not decided, for what each loses. A status per test also
needs a place; which place fits depends on whether a single test or a component carries it:

**Table where the status is kept** - a separate list or the test code

| | A separate list | The test code |
|---|---|---|
| Where the status stands | in a file of its own, like `documents.yaml` | as a comment beside `@verifies` |
| A test added, renamed or removed | its entry follows by hand | it follows by itself |
| A check that list and code match | needed | none |
| Fits | a component; the code has no place for its status | a single test |
| Back to `draft` on a change (PROC_14) | by comparing the content reviewed with the content now | the same |

**Decision**: the parts of a test carry the names of ISO/IEC/IEEE 29119 and ISTQB: test case, test
procedure, test result. A test specification is a document, not a kind of object.

**Why**:

- ISO/IEC/IEEE 29119 and ISTQB name the artifacts test case and test procedure; DO-178C asks for
  verification cases and procedures, ECSS for test cases and test procedures. ASPICE and
  ISO 26262 ask for a specification and results alone
- a verdict belongs to a test case, wherever it is written: in a test specification, or as a
  function in a script. So a result reaches its test case: directly where a person carries the
  case out, through its test procedure where it runs automated
- the split of case and procedure is the practice when testing is let as a work package: the
  customer writes the test cases and gets their results, the contractor delivers the procedures

**Rejected**: test specification and test implementation as the names of two kinds of object. No
standard asks for both under those names; in ISO/IEC/IEEE 29119 the test implementation is an
activity, and the test specification the document that holds the test cases.

**Decision**: a test case and a test procedure are both a test. Three kinds of link join the parts:

**Table links of a test** - from the child to its parent

| Link | From | To | Written as | Mapping |
|---|---|---|---|---|
| verifies | a test | a requirement | `target_ids` of a test case; `@verifies` of a test procedure | n : m |
| implements | a test procedure | a test case | `@implements` | n : m |
| result of | a test result | a test | the run, automated or by hand | n : 1 |

Every link is kept in both directions. So three chains lead from a requirement to a result:

**Table chains** - the parts each way of testing has

| Way | Requirement | Test case | Test procedure | Test result |
|---|---|---|---|---|
| automated, with a test case | x | x | x | x |
| automated, on a level without test cases | x | | x | x |
| by hand | x | x | | x |

No way is laid down. A requirement whose verification method holds `test` is covered where a test
verifies it; where none does, a test is missing. A test case is carried out where it has a result
with a verdict; where it has none, its run is missing.

**Why**:

- a requirement has one or more test cases, a test case none or more test procedures, and one
  procedure can carry several cases. Only a link from the procedure to its cases keeps which
  result belongs to which case
- a level without test cases and a test by hand need no stand-in object: each link says one
  thing, and the test is the one target of `verifies` and `result of`

**Rejected**:

- one fixed chain, requirement → test case → test procedure → test result, with a stand-in
  object where a part is missing - every count would have to leave the stand-ins out
- two branches, requirement → test case and requirement → test procedure → test result - with
  several cases and several procedures on one requirement, it is lost which procedure carries
  which case
- a result only on the test procedure - a test by hand would have no place for its result

## The version in the schema

**Decision**: every object carries its version in a field `object_version`, `x.y.z`. The schema of
its kind requires it.

**Why**: the fields fall into three groups.

**Table groups of fields** - which fields carry the prefix `object_`

| Group | Fields | What they say | Prefix |
|---|---|---|---|
| Place | `organization`, `project`, `system`, `module_id`, `baseline`, `library`, `revision` | where the object lies; all objects of a module share them | no |
| The object itself | `object_id`, `object_key`, `object_text`, `object_title`, `object_hid`, `object_heading` | who it is and what it says; every object has its own | `object_` |
| Attributes | `level`, `feature`, `status`, `safety`, … | properties to filter and compute by | no |

The version belongs to the object itself. Every object has its own, so it is no place. It counts
the changes of the attributes, so it is no attribute. With `object_key` it names one state of the
object, and that is what a link names: `SYS_9@3.1.2` is `object_key@object_version`.

**Rejected**: `version`. Without the prefix it would belong to the place, beside `revision` and
`baseline`: the version of the module or document the object lies in. Both fields could stand
side by side without contradicting each other - which shows that `version` alone leaves open whose
version it is.

**Decision**: the schema of every kind names the attributes for x in a list beside the properties
of the object, `attributes_for_version_x`. The list is always written out, also where it holds the
default.

```json
"items": {
  "type": "object",
  "attributes_for_version_x": ["object_text", "safety"],
  "properties": {
    "object_version": { "type": "string", "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$" },
    …
  }
}
```

An entry added to or removed from `source_ids` counts for y; an entry that names another
version of the same object counts for z. `status` counts for nothing unless the list names it. Every other field
counts for z.

**Why**:

- x can be read at one place, at a glance
- written out, x is visible in the schema itself; no one has to know a default
- JSON Schema 2020-12 ignores a keyword it does not know. schemacheck can check that every name in
  the list is a property of the kind.

**Rejected**: a mark on each attribute, `"safety": { …, "versionPart": "x" }`. Then x is found only
by searching every field.

## The version of a document

PROC_13 and PROC_14 hold for documents as well as for requirements. A document is named in
`documents.yaml` (formats.md, section Documents).

**Decision**: a document carries a version `x.y.z` in `object_version`, as a requirement does, with
the same meaning: x its content, y its links, z every other attribute.

**Why**: one form and one rule for everything that is approved. A check of the version needs no
special case, and where a document gets links one day, y is there for them.

**Rejected**: a single number for a document, `version: '3'`. It is simpler to read, but there
would be two forms of a version, and the tools would need two rules.

**Decision**: the content of a document is held in `object_hash`: `git hash-object` of its file,
7 characters, as for rules.yaml (formats.md, section Rules). It is the one attribute for x:
`"attributes_for_version_x": ["object_hash"]`.

```yaml
documents:
- name: devops.md
  object_version: '2.1.1'
  object_hash: 'a1b2c3d'
  status: approved
  verification_method: [review]
```

**Why**:

- the hash stands for the text of the document, as `object_text` holds the text of a requirement.
  So x counts a field, as for every other kind, and the list for x is not empty.
- it records which content was approved
- it makes a change visible that PROC_14 forbids: an approved document whose file no longer
  matches its hash was changed without going back to `draft`

**Rejected**:

- `"attributes_for_version_x": []` with a sentence in formats.md that x of a document is its
  file: a special case, which no field shows
- a field that names the file, such as `["file"]`: it is no field of the entry, and a check of
  the list against the fields would fail on it
- `content_hash`: it says more exactly what is hashed, but it falls out of the group of the
  object itself (section The version in the schema)

The hash is no version. The version stays `x.y.z`; the hash is what x counts. A hash on a link,
`SYS_9#a1b2`, stays rejected (section The version a link names).

**Decision**: `object_hash` is set at the approval only, with the version. While a document is a
draft, its hash stays the one approved last; before its first approval it is `''`.

**Table hash** - devops.md, `object_hash` and the hash of its file

| State | `object_hash` | Check |
|---|---|---|
| `approved`, unchanged | equals the file | fine |
| changed, `draft` | stays the old one, differs | fine: a draft may differ |
| changed, still `approved` | differs | finding: against PROC_14 |
| new, `draft` | `''` | fine |
| approved | the hash of the file, x rises | equals the file |

**Why**:

- it is set once, in the commit of the decision, not at every change of the file
- a draft shows which approved content it changes

**Rejected**: the hash follows every change of the file, as `object_text` does. Every commit on a
document would have to update it as well, and without a tool it is forgotten; the check against
PROC_14 would need the base commit again.

**Decision**: every document of today starts at `1.1.1`. An approved one carries the hash of its
file of today, a draft `''`.

**Why**: the same start as for every other object (section The parts of the version). The drafts
of today were never approved, so no approved content exists for them.

**Rejected**: none other was weighed; the start of the other objects holds here as well.

## The allocation

The allocation is the breakdown of a system requirement into requirements of the architecture, one
per subsystem that contributes (formats.md, section System architecture). Each names the system
requirement as uplink, and the subsystem in `component`. Which subsystems a system requirement
stands on follows from them.

**Decision**: the allocation is checked as any link: each requirement of the architecture names
the version of its system requirement, `source_ids: [SYS_9@3.1.2]`. A different x makes it
suspect. Both ends lie in the release, so a suspect one blocks the release.

**Table allocation** - what only the allocation finds

| | Allocation | Software requirements |
|---|---|---|
| Before | SYS_9 `3.1.2` ← ARC_a (viewer), ARC_b (reporter) | reporter: SR_1 → `SYS_9@3.1.2` |
| SYS_9 becomes `4.1.2`: "… and exports the selection" | ARC_a and ARC_b turn suspect: does the export still belong to viewer and reporter, or does converter need a requirement of its own? | SR_1 turns suspect; the reporter checks its own part |

**Why**: the software requirements of a subsystem can tell only whether their own part still fits.
Whether another subsystem has to join, only the allocation shows.

**Rejected**:

- the allocation without versions - the case of the table would go unnoticed
- `allocated` of each subsystem, naming the versions of its system requirements (up to version
  17.1.1) - replaced by the breakdown into requirements of the architecture (formats.md, section
  System architecture)

## Links between trees

A control of a hazard (h2) names the system requirements that realize it, in `controls`. That link
does not run within the tree of the requirements: it joins two trees, the one of safety (hazard →
control) and the one of the requirements (user need → system requirement → …). The system
requirements keep their uplinks within their own tree (attributes.md: `controls` from a measure to
the requirements it asks for).

**Decision**: `controls` is a down-link, from the control to its system requirements, and names
their versions: `controls: [SYS_2@1.1.1]`. It is suspect where x of a system requirement changed:
the control then checks whether it is still realized. A change of x of the control does not make its
system requirements suspect; its review covers its list `controls`.

**Why**:

- the system requirements keep their uplinks within their own tree; a link from each of them to
  a control would make them children of the tree of safety as well
- the control answers for being realized, so a change of its user needs is what it has to see
- the reason against down-links within a tree - a new child would change the parent - no longer
  holds: a new system requirement changes y of the control only, and no one sees y

**Rejected**: `controlledBy` on every system requirement, an uplink to the control.

**Decision**: PROC_13 asks approved uplinks only. A control may be approved while a system requirement
it names in `controls` is not. Whether a control is realized is checked on its own.

**Why**: the approval of a control is about what it asks for. That it is realized is another
question, and it has to be answered on its own.

**Rejected**: approved system requirements at the approval of a control, as for uplinks.

**Decision**: PROC_12 follows the links, not a list of levels: an object is merged before another
names it.

**Why**: a down-link runs the other way. The system requirements are merged before a control names
them in `controls`, though the control stands above them. A list of levels would have to say so for every
link between trees.

**Rejected**: a list of levels with the hazards added. It would hold for uplinks only.

## Links to rules

Requirements name rules of the harness as uplink, such as `source_ids: [PROC_12]`. Before this
decision, a rule had no version. Where a rule changed its meaning, a rule of its own, PROC_17, sent
every requirement that named it back to `review` - the strict cascade c).

**Decision**: a rule carries a version, `x.y.z`, as every requirement does. A link names it:
`source_ids: [PROC_12@1.1.1]`. The version is set at the merge, because the merge is the approval
of a rule. PROC_17 goes: a suspect link does its work.

**Why**: rules are requirements under another name. One rule holds for every uplink, and the
cascade ends for rules as well.

**Rejected**: rules without a version, and PROC_17 kept. Two ways would stand side by side, and
for rules the cascade would go on.

**Decision**: the rules become data, as the requirements are: a YAML file with a schema, each rule
with `object_key`, `object_text`, `object_version` and its uplinks in `source_ids`. harness.md
explains them and refers to it, as formats.md sets out for every level.

**Why**: rules are requirements under another name, so they are kept as requirements are. The tools
read them as any other requirement, with the same check of version and links.

**Rejected**: a column for the version in the table of harness.md. A tool would have to read a
Markdown table, and the rules would be kept apart from every other requirement.

## Open

1. `treporting = 2_tools` - **Maintenance**: not set how the state of specs-and-deploy-product of an older
   release is made and kept. A fix for an older release needs it, from its tag, not `main`.
2. `treporting = 2_tools` - **The realization of a control**: no tool requirement checks
   yet that the system requirements a control names are realized.

## Change history

| Version | Date | Change | Reason | By |
|---|---|---|---|---|
| 1.1.1 | 2026-10-28 | - | #272 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 2.1.1 | 2026-10-28 | Traceability; The version of a document | #272 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 3.1.1 | 2026-10-28 | The options; The parts of the version; The right side of the V | #274 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 4.1.1 | 2026-10-28 | The options; The parts of the version; The right side of the V; Open questions | #255 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 5.1.1 | 2026-10-28 | Traceability; The problem: the cascade of PROC_13; The options; The version a link names; The parts of the version; Where a suspect link blocks; When a link is suspect; The right side of the V; The version in the schema; The version of a document; The allocation; Links between trees; Links to rules | #291 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 6.1.1 | 2026-10-29 | The version of a document | #303 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 7.1.1 | 2026-10-30 | Open | #322 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 8.1.1 | 2026-10-30 | Change history | #323 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 9.1.1 | 2026-10-30 | Where a suspect link blocks; Links between trees | #338 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 10.1.1 | 2026-10-30 | Traceability; Open | #320 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 11.1.1 | 2026-11-02 | The parts of the version: y counts a link added or removed | #413 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 12.1.1 | 2026-11-03 | Tests | #155 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 13.1.1 | 2026-11-03 | Tests: test case, test procedure and test result, after ISO/IEC/IEEE 29119 | #437 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 14.1.1 | 2026-11-04 | Tests: the links of a test, the ways of testing, when a test is missing | #439 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 15.1.1 | 2026-11-13 | specs-and-deploy named by the repo it means now | #641 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 16.1.1 | 2026-11-13 | The allocation: r4 gone | #653 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 17.1.1 | 2026-11-17 | Keys without a leading zero | #679 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 18.1.1 | 2026-11-23 | The version in the schema: no `allocated`; The allocation: by requirements of the architecture | #714 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 19.1.1 | 2026-11-23 | Where a suspect link blocks: a missing link blocks nothing | #719 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
| 20.1.1 | 2026-12-20 | The version in the schema: `object_title` | treporting/trace#353 | Claude Opus 5.5, author; Mathias Fischer, reviewer |
