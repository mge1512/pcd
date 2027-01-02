# PCD vs SpecLang (GitHub Next)

Version: 2026.12.26.03
Date:    2026-12-26
Author:  Matthias G. Eckermann <pcd@mailbox.org>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Status:  Draft, intended for public use
Scope:   doc/comparisons/

---

## 1. Purpose

This is the eighth entry in `doc/comparisons/`. It positions PCD against
SpecLang, a research prototype of GitHub Next from 2023. SpecLang and Marsha,
the subject of the ninth entry, are the two earliest entries in this directory
in which a language model translates the specification. In SpecLang a
structured text in natural language is the source of the program, the
developer maintains that text, and a model compiles it to code.

The two methods agree on the source. They differ in what happens when the
source is incomplete. SpecLang lets the model fill the gaps and shows the
running app, and the developer then corrects the text. PCD asks the author to
close the gaps before the translation, and it tests the output against the
text. That difference is the subject of this entry.

The entry also answers the questions that the history of the project raises:

- Is the source code public? (2.1)
- Is SpecLang independent of the target language? (2.4)
- Why was it archived? (2.5)
- Does it have a successor? (2.6)
- Is a revival an option, now that language models are far more capable? (6.1)

SpecLang was never released, so nothing could be tried for this entry. The
description comes from the project page and from later texts of the same
group. Sources are listed in section 8, and claims to check before any public
use are listed in section 7.

---

## 2. What SpecLang is

### 2.1 The project

SpecLang was a prototype of GitHub Next, the research group at GitHub in which
GitHub Copilot started. The project page appeared in November 2023. It names
Johan Rosenkilde, Russell Horton, Krzysztof Cieślak and Jonathan Carter as the
team, and it now labels the project as an archived prototype.

The source code is not public. GitHub Next wrote in a technical report of
March 2025 that SpecLang had not been released. The project page links no
repository and no download, and it speaks of beta tests for a more mature
version. The project list of GitHub Next marks open-source projects, and
SpecLang has no such mark.

### 2.2 The specification

A SpecLang specification is a structured document that resembles Markdown. The
page calls it "the main source of truth for your program". The generated code
is secondary, and a developer rarely has to read it.

The example on the page describes a client for Hacker News. The text has a
part for screens and a part for components, with short lists under the labels
behavior, layout and styling. The level of detail may vary. A casual remark
can stand for many lines of routine code, and another passage can describe a
protocol step by step.

SpecLang was made for people who program. The authors distinguish it from
tools without code, and they expect an author who can reason about a program.

### 2.3 The toolchain

A command-line tool turned a one-line description into a first specification
and compiled it to a working app. A background process watched the file. After
a change it compiled the affected parts again, and a preview of the app showed
the result. The toolchain also set up the project and installed dependencies.
Around the language model it used conventional algorithms, static analysis and
techniques for fault tolerance.

The model commented on the specification as well. It added ideas to the intent
of the author and named places that needed more precision.

The page lists three open problems. It was unclear how to debug a
specification and how to structure a large one, and software without a user
interface had no counterpart to the preview. A planned feature was to show the
decisions of the model and to transfer them to the specification on request.

### 2.4 The target language

The specification in the example is independent of the target. It contains no
programming language, no library and no file name. The names in it are names
of the app's own components.

The toolchain had one documented target: mobile apps with React Native. The
team chose one domain first, to get a complete path quickly. The long-term aim
was any type of application at any scale. The page describes no way to select
a language and no mapping to a second one.

SpecLang was therefore neutral in its source, and its toolchain had one
target.

### 2.5 Why it was archived

No published reason was found, neither on the project page nor in the later
texts of the group. The label says little, because the archived part of the
project list also contains GitHub Copilot and GitHub Spark, which became
products.

Three facts are documented:

- The group questioned the stability of the approach. Its account of the origins
  of Copilot Workspace describes SpecLang as a compiler for natural language.
  The specification is kept, and the code is temporary. The account then asks
  what happens when a specification changes: "is the compilation function
  stable enough?" The question led to the opposite design, in which the code
  is kept and the specification is temporary.
- The work continued on that design. Between June 2023 and April 2024 it
  became Copilot Workspace.
- Johan Rosenkilde, the first name on the page, left GitHub Next in April
  2024.

The technical report of 2025 states the doubt in general terms. Language is
ambiguous, the output of a language model varies, and a small change of the
input can lead to "wildly different outputs". The report calls such problems
fundamental for programming in natural language.

The stability question and a change of priorities are the most likely reasons.
That is a conclusion of this entry, and the team has not confirmed it.

### 2.6 Successors

No project was found that calls itself the successor of SpecLang. Its ideas
continue in two lines.

Inside GitHub Next the code became the artifact that is kept. Extract, Edit,
Apply (EEA) generates a temporary specification from existing code, the
developer edits it, and a model applies the edit to the code. The idea went
into Copilot Workspace, which had a technical preview from April 2024 and is
completed. In 2026 the group took up specifications in a formal notation. PDD
Kit, the subject of the tenth entry, was published in November 2026 together
with Microsoft Research and is open source. A person approves the
specification, an agent writes code and proof, and a proof tool checks them.
Lean is one of these tools and the default for new projects. Krzysztof Cieślak
belongs to the teams of SpecLang and PDD Kit.

Outside GitHub the specification stays the source. Codeplain, the subject of
the first entry, is the nearest successor by design and by people. Johan
Rosenkilde has invested in the company and advises it on its language. PCD
belongs to this line by design.

---

## 3. What happens to a gap in the specification

### 3.1 The agreement

Both methods use a structured text in natural language as the source of the
program. The developer maintains the text, and a correction is made there. A
language model produces the code, and the code is rarely read. The text names
no programming language. Both expect an author who can describe behavior.

The SpecLang page described these ideas in November 2023. The first draft of
PCD dates from January 2026.

### 3.2 Filled by the model, or closed by the author

A text in natural language is never complete. The two methods treat that fact
differently.

In SpecLang a gap is normal. The model fills it, and the running app shows
what the model chose. The author adds detail where the choice was wrong. The
method is fast, and it works where a person can see the mistake. A wrong
layout is visible in a preview. A wrong rounding rule or a missing error case
usually is not.

In PCD a gap is a finding. The linter reports a missing section and an error
exit without an EXAMPLE. The interview asks one question for each gap. The
spec review reports a type without the constraints that its use needs. When a
gap is found during the translation, the translator implements the most
conservative reading and records the ambiguity in its report. Tests that were
written from the EXAMPLES check the result.

| | SpecLang | PCD |
|---|---|---|
| Form of the source | Markdown-like document with headings and labels | Markdown with required sections, typed declarations, ordered steps and EXAMPLES |
| Level of detail | Varies by intention | Set by required sections, lint rules and the spec review |
| A missing detail | The model fills it in and may ask for more precision | A lint finding, a question of the interview, or an entry in the translation report |
| A wrong choice is found by | The author, in the preview of the app | A test written from the EXAMPLES, or a reviewer who reads the report |
| Target | React Native in the prototype | Selected by the deployment template |
| After a change | The affected parts are compiled again | Full regeneration by default; an update in parts when the change is isolated |
| Record of the translation | None described | Hash of every input; hash of the specification in every artifact |
| State | Prototype of 2023, archived, never released | Public, in development |

Stated as one sentence: **In SpecLang the model fills the gaps of the
specification; in PCD the author closes them before the translation.**

PCD does not reach completeness either. STEPS are prose, and a translator
still decides details that nobody specified. PCD searches for gaps before the
translation, and it records those that are found during it.

---

## 4. Where PCD differs

### 4.1 Stability: the same code, or the same checks

The question that GitHub Next asked about SpecLang applies to PCD. Does the
program stay the same when the specification changes a little, or when the
model changes?

Don Syme of GitHub Next describes four answers in an article of September
2025:

1. Keep specification, code and tool together as one unit.
2. Add stages between the specification and the code.
3. Make the specification unambiguous. Syme calls that "obviously unworkable".
4. Separate the specification from the code after the first generation.

He leaves open in which areas programming with specifications will work.

PCD uses the first answer and a limited form of the third.

- The unit is recorded. The translation report lists the hash of the
  specification, of the template and of every hints file. A decisions file
  keeps choices of an earlier run for the next one.
- The text is constrained where a notation exists: types with ranges,
  invariants in mathematical notation, EXAMPLES with given, when and then.
  STEPS stay prose, so the specification does not become unambiguous.
- TYPE tables are translated to a schema without a model. The same table gives
  the same bytes.

PCD also changes what has to be stable. Two translations of one specification
may differ in names and structure. Both are acceptable when they compile and
pass tests that are written from the same EXAMPLES. The checks stay the same,
and the code may change. For this reason PCD regenerates the component in full
by default.

This answer depends on the tests. Behavior that no EXAMPLE covers can change
between two runs without a finding. Syme adds that a large set of tests
becomes a burden when the system changes.

### 4.2 Language and platform neutrality

SpecLang had a neutral source and one target. PCD has a neutral source and a
mechanism for the choice. The deployment template names the default language,
the permitted alternatives and the type bindings, and a preset can change the
default. In June 2026 one specification text was translated to C++, Go and
Rust, and the three translation reports record the same specification hash.

In the domain of SpecLang the evidence for PCD is missing. PCD has a template
for graphical applications, which selects Flutter for Android and iOS. The
`pcd` repository contains no translation with it.

### 4.3 Evidence for an audit

The page of SpecLang mentions no tests, no version control and no record of
what the code was compiled from. An audit was not the aim of the prototype.

PCD records the derivation. The hash of the specification is embedded in each
generated artifact, so a binary can be linked to the certified text (technical
reference, section 12).

### 4.4 Supply chain and sovereignty

SpecLang cannot be installed, examined or continued outside GitHub, because
neither the tool nor its code was released. The page does not name the
language model.

PCD's specification format, templates, procedures and tools are public under
open licenses. A translation needs a capable language model, which can be a
model in a chosen jurisdiction or on local hardware.

---

## 5. Where SpecLang leads

- SpecLang is two years older. It described the source in natural language
  and the language model as its compiler in public in 2023.
- The feedback is immediate. The preview follows each saved change. A PCD
  translation is a run that takes minutes and ends with a report.
- The start is easy. A one-line description gives a first specification and a
  running app. PCD asks questions first.
- The specification covers user interfaces. It has labels for layout and
  styling. PCD's format has no section for them.
- The model helps while the author writes. In PCD the interview and the spec
  review are separate steps.

---

## 6. Net positioning

The two methods answer different questions.

- SpecLang answers: can a programmer build an app in natural language and see
  the effect of each change at once?
- PCD answers: what artifact can be certified today and regenerated in ten
  years?

The comparison limits what PCD can claim as new. SpecLang described a
structured specification in natural language that a language model compiles,
and it treated the code as secondary. PCD adds four things to the published
description of SpecLang. A linter checks the format, and a template selects
the target. Tests are written from the specification, and a record links each
artifact to its inputs.

### 6.1 Is a revival an option?

The word can mean three things.

Continuing the project is an option for GitHub alone. The code was never
published, and the group now works on the other line (2.6).

Another project of 2023 has been continued in this way. Marsha, the subject of
the ninth entry, is a compiler for natural language, and its code is open
source. The main branch had no commit between November 2023 and September
2026. Work then resumed with current models. In the first weeks the compiler
began to write the tests before the code, and the target language became a
separate layer.

Building SpecLang again is possible as well. The page describes the idea well
enough for a new implementation, and the models have changed. When the
SWE-bench benchmark was published in October 2023, the best model solved 1.96%
of its 2,294 issues. In December 2026 the best result in the runs of Epoch AI
is 83.5% on SWE-bench Verified, a checked set of 500 issues. The two sets
differ, so the figures show a direction only.

Better models do not settle the question that GitHub Next asked. An ambiguous
sentence stays ambiguous, and a better model makes a better guess. A new model
is also a change that can alter the output. Syme's articles of 2025 and 2026
treat the problem as a question of design, and they do not present better
models as the solution.

Reviving the idea does not need the tool. Codeplain and PCD already follow the
idea. The recommendation of this entry is to add to PCD what SpecLang had and
PCD lacks (6.2), and not to rebuild SpecLang.

### 6.2 What PCD can take over

Two ideas of SpecLang have no counterpart in PCD, and a third exists in parts.

- A preview loop. A watch mode could run the linter after each save, translate
  the changed milestone, build the component and start it. It would help the
  author while writing. The full run with its report would stay the basis of a
  release.
- Comments while writing. The spec review could check the section that was
  edited last. A type without constraints or a step without an error exit
  would then be reported at once.
- The decisions of the model. PCD records them in the translation report and
  in the decisions file, and the review of a translation proposes edits for
  the ambiguities it finds. A step that offers every recorded decision to the
  author is missing.

A small trial can show how far PCD gets in SpecLang's domain. The example of
the project page is small: one screen, three components and one public API. It
can be written as a PCD specification and translated with the `gui-tool`
template. The trial would test that template, and it would show which notation
for screens and layout the format needs. It has not been run.

### 6.3 Framing for talks

In SpecLang the model fills the gaps; in PCD the author closes them. The
answer to "did GitHub not try this in 2023?" is yes. GitHub Next kept the
specification, treated the code as temporary, and then asked whether the
result is stable when the specification changes. It continued with the
opposite design. PCD answers the question with evidence. The inputs are
recorded, and every output has to compile and to pass tests from the same
EXAMPLES. Better models improve the translation. They do not replace that
evidence.

---

## 7. Open questions and claims to verify

- Why and when was SpecLang archived? Section 2.5 is a conclusion from texts
  that are mainly about other projects. Ask a member of the team before
  quoting it.
- The prototype was never released. Its behavior is described here as on the
  project page, and no independent report was found.
- Did SpecLang reuse earlier code when it compiled the affected parts again?
  The page does not say so. The answer decides how far the prototype already
  dealt with the stability question.
- The date on which Johan Rosenkilde left GitHub Next comes from his own
  profile. No source connects it with the end of SpecLang.
- Other projects have the same name. Among them are a language for API
  contracts, a teaching language and a verification tool for AI agents. Check
  which one a source means.
- The figures in 6.1 come from two different sets of issues, and the figure
  for 2026 was read on a page that quotes Epoch AI. SWE-bench measures the
  repair of existing Python code. It does not measure the generation of an app
  from a specification.

---

## 8. Sources

All sources were read on 2026-12-26.

- GitHub Next, "SpecLang", githubnext.com/projects/speclang, published in
  November 2023. Used for 2.1 to 2.4 and for the quotation in 2.2.
- GitHub Next, project list, githubnext.com/projects. Used for the labels in
  2.1 and 2.5.
- GitHub Next, "Origins of Copilot Workspace", April 2024,
  github.com/githubnext/copilot-workspace-user-manual at commit bf697e3. Used
  for the change of direction and for the first quotation in 2.5.
- Don Syme, Edward Aftandilian, Jonathan Carter and others, "Extract, Edit,
  Apply", GitHub Next Technical Report GHN-TR-1002, March 2025,
  github.com/githubnext/eea at commit 0ffe0f9. Used for the statement that
  SpecLang was not released, for EEA and for the second quotation in 2.5.
- Don Syme, "Intent, meet Toolchain", dsyme.net, 2025-09-24, and "Generative
  AI and Changing Inputs", dsyme.net, 2026-01-27. Used for 4.1 and 6.1.
- GitHub Next, "PDD Kit", githubnext.com/projects/pdd-kit, published in
  November 2026. Used for 2.6. The tenth entry has the details.
- Johan Rosenkilde, profile on github.com, and "*codeplain raises $3M around a
  bet on Phoenix Architecture", blog.codeplain.ai, 2026-06-26. Used for his
  roles in 2.5 and 2.6.
- Carlos E. Jimenez and others, "SWE-bench: Can Language Models Resolve
  Real-World GitHub Issues?", arXiv 2310.06770, October 2023, and "SWE-bench
  Verified (Epoch)", benchleader.com, December 2026, which quotes the Epoch AI
  Benchmarking Hub. Used for the figures in 6.1.
- github.com/alantech/marsha at commit 4ec0fba. Used for 6.1. The ninth entry
  has the details.
- github.com/mge1512/pcd at commit 7543b33. Used for the statements about PCD.
  The statement in 4.2 on one specification in three languages is taken from
  the fifth entry.

---

## 9. Follow-up actions (non-normative)

- Ask a member of the SpecLang team why the project ended and how strongly the
  output changed after small edits.
- Specify the example of the SpecLang page in PCD and translate it with the
  `gui-tool` template (6.2).
- Decide whether a watch mode fits the PCD tools.
- Use the sentence from 3.2 and the paragraph in 6.3 in talks.

---

## Changelog

- 2026.12.26.03 - Adjusted to the tenth entry, which covers PDD Kit. Section
  2.6 refers to it and names the role of Lean. The open point and the follow-up
  action on PDD Kit are removed.
- 2026.12.26.02 - Adjusted to the ninth entry, which covers Marsha. Section 1
  names Marsha beside SpecLang as the earliest entries that use a language
  model. The passage on Marsha in 6.1 is corrected: a check of the definition
  existed in 2023 already. The open point and the follow-up action on Marsha
  are removed.
- 2026.12.26.01 - Initial draft. Sources: the texts listed in section 8, read
  on 2026-12-26; the prototype was never released and could not be tried.
  Statements about PCD were compared with the `pcd` repository at commit
  7543b33. Written for public use: no internal project names appear. Mirror
  updates applied to the whitepaper (A.12, Comparative Summary, What Is
  Genuinely Novel, References, row 0.5.6) and to the technical reference
  (section 18, References).
