# PCD vs Marsha

Version: 2026.12.26.01
Date:    2026-12-26
Author:  Matthias G. Eckermann <pcd@mailbox.org>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Status:  Draft, intended for public use
Scope:   doc/comparisons/

---

## 1. Purpose

This is the ninth entry in `doc/comparisons/`. It positions PCD against
Marsha, an open-source compiler for natural language by Alan Technologies.
Marsha started in May 2023, paused in November 2023 and resumed in September
2026. It generated Python only until 16 December 2026 (2.3).

In the form of the source Marsha is the nearest neighbor of PCD in this
directory. A Marsha definition has a typed declaration, a description in
English and a list of examples. A language model writes tests from it, and
then code that has to pass them. PCD has TYPES, BEHAVIOR and EXAMPLES, and it
follows the same order.

The two methods differ in what a definition describes. A Marsha definition
describes functions. A PCD specification describes a component with its
interfaces, invariants and deployment. That difference is the subject of this
entry.

Marsha was not run for this entry. All statements about it come from its
source code, its README and its history, read at commit 4ec0fba of
2026-12-24. Sources are listed in section 8, and claims to check before any
public use are listed in section 7.

---

## 2. What Marsha is

### 2.1 The project

Marsha is published at github.com/alantech/marsha. The first prototype of the
compiler is dated 2023-05-31. The main branch has 120 commits from 2023 and 28
from September to December 2026. Four people contributed in 2023, and one
person made all commits of 2026. The license was AGPL-3.0 at first and is MIT
since November 2023. The README calls the state of Marsha alpha, and the
repository has no version tags.

The prototype of 2023 used GPT-3.5. The current version works with models of
OpenAI and Anthropic. It also accepts any server with an OpenAI-compatible
interface, which includes models on local hardware.

### 2.2 The definition

A definition is a text file with a syntax that resembles Markdown. It contains
types and functions. A type has a name, a list of fields and sample rows. A
function has a heading with typed inputs and a typed output, a description,
and a list of calls with the expected results. This example was written for
this entry:

```
# func shipping_fee(weight of a parcel in kg): fee in euros

This function calculates the fee for one parcel. A parcel of up to 2 kg costs
4.50. A heavier parcel costs 1.00 more for each started kilogram above 2 kg.

* shipping_fee(1.5) = 4.50
* shipping_fee(3.2) = 6.50
* shipping_fee(0) = throws an error
```

A parser checks the form, without a model. A function that returns a value
needs a return type, a description of more than 80 characters and at least two
examples.

### 2.3 Target languages: Python only until December 2026

Marsha was a compiler for Python for its first three and a half years. The
README of May 2023 says that "its initial target language is Python", and it
lists other languages as a plan. The version that was left in November 2023
still had that plan.

In September 2026 the parts of the compiler that depend on the target language
were moved to a layer of their own. On 2026-12-16 a commit added Rust and
TypeScript. Since then the option `--target` selects one of the three
languages, and Python is the default.

The documentation has not followed. At the commit read, the README and the
help text still say that only Python is available. The script that measures the
success rate has no option for the target, so it covers Python only. Marsha
was thus Python only until ten days before this entry was written, and its
documentation still describes it that way.

### 2.4 The compiler

`marsha compile` runs these steps:

1. The parser checks the form of the definition.
2. A model checks the content. A definition that contradicts itself stops the
   compilation. An ambiguity is printed as a warning.
3. A model writes the test suite. Each test has to correspond to an example or
   to a statement in the description.
4. A model writes three implementations in parallel. It reads the definition
   and the tests.
5. Marsha installs the declared dependencies, runs the tests and repairs
   failures. A diagnosis decides whether the code or a test is wrong. A test
   may be changed only with a reason from the definition, and the step that
   repairs the code cannot change the tests.
6. The first implementation that passes is written to disk, together with the
   tests and a dependency manifest. A fixed wrapper makes the functions
   callable from the command line and over HTTP.

The rules in steps 3 to 5 date from September 2026. The version of 2023 wrote
code and tests at the same time, and one repair step could change both. It
also rejected an ambiguous definition, where the current version prints a
warning.

Marsha does not promise the same code in every run. The README compares
different runs with the work of different developers.

The repository contains 25 example definitions and a script that compiles
definitions repeatedly. The script counts the successful runs and records time
and cost. It fails when fewer than 90% of the runs succeed. The README names a
goal of at least 80%.

### 2.5 Three more commands

Marsha got three more commands between September and December 2026.

- `refine` is a conversation that resolves the ambiguities of a definition and
  then rewrites it. It also accepts a GitHub issue or a Linear ticket. With
  `--check` it runs without questions, and it returns an error status while an
  ambiguity is open.
- `diff` implements a specification without open ambiguities in an existing
  repository. When a question comes up during the work, a model in a separate
  role decides it. The decision is recorded with its rationale, its constraints
  and its scope. The commit that added Rust and TypeScript contains seven such
  decisions.
- `review` checks a change in a repository with several reviewer roles.

In `compile` the definition is the source of the code. In `diff` the code of
the repository is the product, and the specification describes one change.

---

## 3. What is specified

### 3.1 The agreement

The two formats have the same parts, and the two methods have similar rules
for tests.

| Element | Marsha | PCD |
|---|---|---|
| Types | Heading with typed inputs and output; types with fields and sample rows | TYPES with constraints; inputs and outputs of each BEHAVIOR |
| Behavior | Description in prose | Ordered STEPS with error exits, PRECONDITIONS, POSTCONDITIONS, INVARIANTS |
| Examples | At least two calls with their results | EXAMPLES with GIVEN, WHEN and THEN |
| Error case | Can be given as an example | Required for a BEHAVIOR with an error exit |
| Check of the form | Parser | `pcd-lint` |
| Check of the content | A model, with warnings; the conversation of `refine` | Interview and spec review |
| Tests before the code | Since September 2026 | Since May 2026 |
| Change of a wrong test | Only with a reason from the definition | Only with a reference to a section of the specification |
| The same code in every run | Not promised | Not promised |

Marsha had the form first. Typed declaration, description and examples, with
tests generated from the examples, date from 2023. The first draft of PCD
dates from January 2026. No reference from one project to the other was found.

### 3.2 A function, or a component

The unit of Marsha is a file with types and functions. The result is a module
that another program can import, with the wrapper for direct use. The 25
example definitions have between 6 and 43 lines, and most of them contain one
function. How the module is packaged, configured, started and updated is left
to the developer.

The unit of PCD is a component that is installed and run. The specification
describes its interfaces and the conditions that must always be true. It also
gives the order of the steps with their error exits, and the type of
deployment. The template adds packages, man pages, a service unit where one is
needed, and the reports. The specifications of the five PCD tools have between
393 and 1,314 lines.

| | Marsha | PCD |
|---|---|---|
| Unit | A file with types and functions | A component |
| Relations between parts | A function can refer to another function of the file | INTERFACES, INVARIANTS, dependencies, milestones |
| Result | Module, tests, dependency manifest | Component, tests, packages, documentation, reports |
| Target language | Selected by the user; Python only until December 2026 | Selected by the deployment template |
| An open ambiguity | Printed as a warning; `refine` closes it on request | Asked for before the translation; listed in the report if found later |
| Record of the inputs | None | Hash of every input; hash of the specification in every artifact |
| Reliability | Success rate over repeated runs | Confidence for each EXAMPLE in one run |

Stated as one sentence: **Marsha specifies functions; PCD specifies
components.**

Several points in section 4 follow from this difference. The developer who
calls a function can read it. A component is delivered to someone else, who
needs to know what it was made from.

---

## 4. Where PCD differs

### 4.1 An open question: a warning, or a finding

`marsha compile` prints an ambiguity and continues. The model then decides,
and the next run can decide differently. `refine` closes the gap, but the
compiler does not ask for it.

In PCD the linter has to pass before the translation. It is a program, so the
same text gives the same findings. It checks the structure of the text and not
its meaning. For the meaning PCD relies on the interview and on the spec
review, which a model performs, as in Marsha. An ambiguity that is found
during the translation is listed in the translation report.

### 4.2 Independence of the tests

Both methods write the tests from the specification before the code exists. In
Marsha the same configured model writes both by default, in separate requests.
In PCD the translator also writes its own tests first, and a second model can
write another suite without access to the code.

The results differ in detail. Marsha reports success or failure. A PCD report
gives a confidence level for each EXAMPLE, names the test behind it, and lists
the claims that no test covers.

### 4.3 The target language

In Marsha the user selects the language when the compiler starts. The
definition is not always neutral. Four of the 25 example definitions name a
Python library, for example pandas. Such a definition belongs to Python,
whatever the compiler supports.

In PCD the language follows from the deployment template. The name of a
language or a library in TYPES, STEPS or EXAMPLES is a finding of the spec
review. In June 2026 one specification text was translated to C++, Go and
Rust, and the three translation reports record the same specification hash.

### 4.4 Record of the derivation

`marsha compile` writes the source, the tests and the manifest. The files have
the name of the definition. They contain no hash of it and no name of the
model. An optional statistics file lists the models with their cost.

A PCD translation report lists a hash of the specification, the template, the
prompt and every hints file. The hash of the specification is embedded in each
artifact.

### 4.5 Dependencies and supply chain

Marsha works online during the compilation. The model can search the web and
the package registry. It declares the dependencies without fixed versions, and
Marsha installs them from the public registry to run the tests. The
installation goes to a virtual environment, which does not isolate the code
from the computer of the developer. A wrong or malicious package would
therefore run there.

PCD forbids invented versions. Verified versions come from the hints files,
and a missing one is left to the maintainer. The finished component is built
and signed by a build service from packaged sources.

In the choice of the model the two are equal. Both can use a model on local
hardware, and both are open source.

### 4.6 Certification

Marsha does not address certification. Its rule that a test is changed only
with a reason from the definition would help an auditor. The compiler does not
write that reason to a file.

---

## 5. Where Marsha leads

- Marsha is a compiler that runs as one command. It needs a model and no
  agent, and it returns an exit status, so it fits into a script. A PCD
  translation runs in an agent that follows a skill.
- A definition is short. A developer needs a heading, a paragraph and two
  examples to start.
- Marsha measures its reliability over repeated runs of a fixed set of
  definitions. PCD's record consists of single runs.
- `refine --check` gives the check of the content an exit status. The spec
  review of PCD has none.
- A decision on an open question has a fixed form in `diff`. In PCD the
  translation report lists ambiguities without a fixed form.
- Marsha shows the cost of a run and can stop at a limit.
- `diff` works on existing code.

---

## 6. Net positioning

The two methods answer different questions.

- Marsha answers: how does a developer get tested functions from a short
  description and a few examples?
- PCD answers: what artifact can be certified today and regenerated in ten
  years?

The comparison limits what PCD can claim as new. Marsha published typed
declarations, descriptions and examples in a Markdown-like text in 2023, and
it generated tests from the examples. Compared with Marsha, PCD adds the
component as the unit, a linter that has to pass, the deployment template, and
the record of the derivation.

### 6.1 What PCD can take over

- A measured success rate. A fixed set of specifications could be translated
  several times with each model. The share of runs that pass the compile gate
  and the tests would show how reliable a model is as a translator. Section 19
  of the technical reference records single runs today.
- A fixed form for decisions. Marsha records the decision, the rationale, the
  constraints and the scope. The translation report could use the same form for
  each ambiguity, so that the author can turn it into an edit of the
  specification.
- A status for open ambiguities. The spec review could end with a machine-
  readable result. A pipeline could then stop before the translation.

### 6.2 A named integration point

A Marsha definition can be the input of a PCD specification. The interview has
an option that starts from existing material. The heading gives the types, the
description gives the steps, and the calls become EXAMPLES. The interview then
asks for the interfaces, the invariants, the error exits and the deployment.

In the other direction Marsha can check a PCD specification. A BEHAVIOR
without side effects can be written as a Marsha definition, and Marsha
generates a second implementation. A difference between the two on the same
EXAMPLES shows a place that can be read in two ways. Neither direction has
been tried.

### 6.3 Framing for talks

Marsha specifies functions; PCD specifies components. Marsha shows how little
is needed for the core of the method: a typed heading, a paragraph and a few
examples. The version of 2026 uses the same form of definition as the version
of 2023. It writes the tests first, protects them from the code, and since
December 2026 it has more targets than Python. PCD has the same rules for
tests. It applies them to components that are packaged, delivered and audited,
and it records what each of them was made from.

---

## 7. Open questions and claims to verify

- Marsha was not run. Its behavior is described as in the source code and the
  README at commit 4ec0fba.
- The support for Rust and TypeScript was ten days old when it was read, and
  the documentation did not mention it. Check the README again before quoting
  2.3. Runtime tests for both languages exist, and they are skipped where the
  toolchain is missing.
- No measured success rate was found in the repository. The 90% is the
  threshold of the script, and the 80% is a goal. A run counts as successful
  when the code passes the tests that the same run generated.
- The reason for the pause between November 2023 and September 2026 was not
  examined. One person made all commits of 2026, so check the activity before
  relying on the project.
- The statement on installed packages (4.5) rests on the test runner and the
  prompts of the Python target. The other two targets were not examined for
  it.

---

## 8. Sources

- github.com/alantech/marsha at commit 4ec0fba (2026-12-24), read on
  2026-12-26. Read: README; the modules for parsing, checking, generation,
  `refine`, `diff` and the command line in part; the Python target in part and
  the other two targets by their entry points; the timing script; the example
  definitions; the tests by name; the license.
- The history of the same repository. Used: 29784e3 and e652948 (2023-05-31)
  for the prototype and the quotation in 2.3; ef96700 (2023-11-08) for the
  version of 2023 and the license; a8ecb74 (2026-09-08) for the order of tests
  and code; bd4a04d (2026-09-12) for the layer of the target languages;
  e7d571e (2026-12-16) for Rust and TypeScript.
- github.com/mge1512/pcd at commit 7543b33. Used for the statements about PCD.
  The statement in 4.3 on one specification in three languages is taken from
  the fifth entry.

---

## 9. Follow-up actions (non-normative)

- Compile one definition with Marsha for each of the three targets, and record
  the results.
- Decide whether PCD measures a success rate for each model (6.1).
- Decide on a fixed form for ambiguities in the translation report.
- Decide whether the spec review ends with a machine-readable status.
- Write one BEHAVIOR of a PCD tool as a Marsha definition and compare the two
  implementations (6.2).
- Use the sentence from 3.2 and the paragraph in 6.3 in talks.

---

## Changelog

- 2026.12.26.01 - Initial draft. Sources: the `marsha` repository at commit
  4ec0fba and its history, read on 2026-12-26; the compiler was not run.
  Statements about PCD were compared with the `pcd` repository at commit
  7543b33. Written for public use: no internal project names appear. Mirror
  updates applied to the whitepaper (A.12, Comparative Summary, What Is
  Genuinely Novel, References, row 0.5.7), to the technical reference (section
  18, References) and to the SpecLang entry.
