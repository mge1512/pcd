# PCD vs PDD Kit (Proof-Driven Development)

Version: 2026.12.27.01
Date:    2026-12-27
Author:  Matthias G. Eckermann <pcd@mailbox.org>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Status:  Draft, intended for public use
Scope:   doc/comparisons/

---

## 1. Purpose

This is the tenth entry in `doc/comparisons/`. It positions PCD against PDD
Kit, the Proof-Driven Development Kit of GitHub Next and Microsoft Research.
PDD Kit gives a coding agent the procedures and the tools to prove that code
meets a formal specification.

The two methods share a principle. A person approves a specification and does
not have to read all the code. They differ in what follows from the approval.
PDD Kit keeps the code and proves it. PCD generates the code from the
specification and tests it. That difference is the subject of this entry.

The entry has a second purpose. PCD has an optional path for formal
verification, and Lean 4 is its reference language. PDD Kit uses Lean as well,
in three roles (2.3). The comparison shows a gap in the path of PCD (4.2) and
a way to close it (6.2).

PDD Kit was not run for this entry. The statements about it come from its
documentation and its skills, read at commit 74543c6 of 2026-12-26, release
0.0.20. Sources are listed in section 8, and claims to check before any public
use are listed in section 7.

---

## 2. What PDD Kit is

### 2.1 The project

PDD Kit is a research prototype. GitHub Next published the project page in
November 2026, and the source code followed in December under the MIT license.
The public history starts on 2026-12-09. Release 0.0.20 is dated 2026-12-26.
The last three releases each contain an incompatible change.

PDD Kit is an extension for coding agents. It supports ten of them, among them
Claude Code, Codex and Copilot CLI. It is applied to itself: parts of its own
code are proven with its own tools, and the proofs run with every commit.

### 2.2 The procedure

1. Settle the intent. The agent reads the code, the tests, the documents and
   the history. It asks the person only about behavior that these sources leave
   open. Each question compares the options on one example, and the plan
   records the options and the answer.
2. Write the plan and the contracts. The plan is a Markdown file. It states
   each promise of an operation as one plain sentence, shows the formal
   contract for it, and lists scenarios with Given, When and Then. The
   contracts are written on the functions in the source code.
3. Test the specification. Small examples are proven from the contracts
   alone, before any code is proven. A scenario with a wrong result has to be
   refuted. A tool also changes single clauses of the contracts. The
   specification passes only when a check notices each change, or when a
   reviewer confirms that the change has no effect. Two reviewers from other
   model families have to approve the specification in the same round.
4. Approve the plan. The person reviews the plan and asks for the proof. Without
   that request no proof starts.
5. Prove the code. The agent completes the code and the proof. Two more agents
   from other model families look for behavior that the proof lets through. A
   wrong specification goes back to the person. It may not be weakened to make
   a proof pass.
6. Keep the proof. It is added to the build and to the CI. The report sorts
   the claims into four classes: proven, tested, trusted and not applicable.

For one small function without side effects the agent can skip the plan.

### 2.3 Proof tools, and the role of Lean

PDD Kit does not contain a prover of its own. It selects an existing tool for
the language of the code, at a fixed version.

| Code | Proof tool | Built on |
|---|---|---|
| Lean | Lean | Lean 4 |
| TypeScript | LemmaScript | Translation of code and contracts to Lean |
| Rust | Verus | The Z3 solver |
| C, C# | Pulse | F* |
| Go | Gobra | Viper |
| A protocol, or a state machine that no other tool accepts | TLA+ | A model, connected to the code by tests |
| Other languages, for example Python | None | Tests; the report calls the code trusted |

Lean has three roles in this list.

- It is the proof tool for code that is written in Lean. The code and its
  proofs are in the same module.
- It is the default for new work. When a person starts a project or a
  migration and names no language, the agent writes the code and the proofs in
  Lean. No reason for this default was found in the documents that were read.
- It checks TypeScript. LemmaScript translates the code and its contracts to
  Lean, and Lean checks the result.

Code in Lean has one disadvantage today. The tool that tests the contracts by
changing them is not available for it, and the agent has to make such changes
by hand. The rules for a finished proof are strict. A proof with an open part,
which Lean marks with `sorry`, counts as unfinished, and the axioms behind
each public theorem are inspected.

### 2.4 Assumptions

A proof rests on assumptions, for example on the contract of a library
function that the tool cannot check. PDD Kit requires a comment with a reason
for each of them. A program compares the comments with the list that the proof
tool reports. It also rejects hidden shortcuts, and it checks that the release
build compiles the code that was proven. The check runs in the CI. For code in
Lean the agent does this work without that program.

The README names the limit in one sentence: "A proof covers only the rules you
approve."

---

## 3. What follows from the approval

### 3.1 The agreement

- A person approves a specification in plain language, and the approval comes
  before the result.
- Concrete scenarios with Given, When and Then belong to the specification.
- A wrong specification goes back to its author. Neither method weakens it to
  make a result pass.
- A second model checks the work of the first. PDD Kit requires that, and PCD
  offers it as an option.
- A report separates what was verified from what was not.
- Both are delivered as skills for coding agents, and both are applied to
  their own tools.

### 3.2 Kept and proven, or generated and tested

PDD Kit starts from code or from a task. The code is kept in the repository
and is changed later like other code. The contracts belong to the functions,
and the proof runs again with each change. A change that breaks a contract
fails in the CI.

PCD starts from the specification. The code is an output. After a change of
the specification it is generated again, and nobody edits it. Tests that are
written from the EXAMPLES check it.

| | PDD Kit | PCD |
|---|---|---|
| What is kept | Code with contracts and proofs; plan and research beside it | Specification, hints, template |
| What the person approves | A plan with one sentence for each promise, and the contract below it | The specification |
| Language of the specification | Plain sentences in the plan; contracts in the language of the proof tool | Constrained Markdown |
| Evidence | A proof for all inputs that a contract covers | Tests for the EXAMPLES; an optional second suite |
| Scope | Selected functions, usually a small part of the code | The complete component |
| A later change | The code is changed, and the proof has to pass again | The specification is changed, and the code is generated again |
| Target language | The language of the project; Lean for new work without a stated language | Selected by the deployment template |
| What is not verified | Listed as trusted, with a reason | Listed as unverified claims |
| Result | Source, contracts, proofs, CI check, report | Component, tests, packages, documentation, reports |

Stated as one sentence: **PDD Kit proves code against a specification; PCD
generates code from a specification.**

The two do not exclude each other. Generated code can be proven, and section
6.2 describes how.

---

## 4. Where PCD differs

### 4.1 The scope

PDD Kit looks for the functions that need a proof, and it expects them to be a
small part of the code. The rest is tested or trusted. A PCD specification
describes the complete component: its interfaces, its error exits, its files,
its options and its packages. PCD says something about every part, and what it
says about a single function is weaker than a proof.

### 4.2 The verified path of PCD

The field `Verification:` of a PCD specification can select Lean 4, F* or
Dafny. A model then translates the specification to that language, the proof is
made there, and the target code follows from it.

The last step is the gap. For F* a program can extract C code. The example in
appendix A.2 of the whitepaper goes from Lean 4 to Go, and it names no tool
for that step. A proof of the Lean model then says nothing certain about the
Go code. PDD Kit avoids the step, because it proves the code that is shipped.
It uses a separate model only for protocols and state machines, and tests
connect that model to the code.

The path is also a design so far. The `pcd` repository contains no finished
proof, and the template `verified-library` is a stub. In the example of
appendix A.2 the theorem on the total balance ends with `sorry`, so its proof
is open. The same example shows the gap between model and code. A balance is a
`Nat` in Lean and an `int64` in Go, so a transfer can overflow in Go and leave
a negative balance. The Lean model cannot represent that case.

### 4.3 A proof, or tests

A proof covers every input that the contract allows. A test covers one input.
PCD reduces the distance with required error EXAMPLES and with a second test
suite. It cannot close the distance without proofs.

A proof has limits too. It covers the approved rules, its assumptions have to
be true, and the contract has to say what the person meant. PDD Kit deals with
the last point through the tests of the specification in 2.2. PCD has no
corresponding test for its EXAMPLES.

### 4.4 Supply chain

The installer of PDD Kit verifies the checksum of a release. Where the
command-line tool of GitHub is present, it also verifies the signed build
record. The proof tools have fixed versions and are checked against their
SHA-256 before use. The plan links each operation to its source at a fixed
commit.

PDD Kit delivers proven source code and no packages. In PCD the template
requires packages, and the finished component is built and signed by a build
service. The hash of the specification is embedded in each artifact.

### 4.5 Certification

No use of PDD Kit in a certification was found in the documents read. The two
methods produce different evidence for one. PDD Kit produces proofs with a
list of assumptions. PCD produces a record that links the approved
specification to the delivered component. For a critical component the two
kinds of evidence complement each other.

---

## 5. Where PDD Kit leads

- Its evidence is a proof for all inputs, on the code that is shipped.
- It tests the specification. PCD checks the form of a specification and
  reviews it, but does not measure how much it pins down.
- It lists the assumptions, and a program enforces the list.
- It works on existing code in six languages.
- The proof in the CI protects the code against later changes.
- It records the question, the options and the answer behind a rule. PCD's
  interview writes only the result to the specification.
- It requires reviewers from other model families. In PCD the second model is
  optional.

---

## 6. Net positioning

The two methods answer different questions.

- PDD Kit answers: how can a team rely on the critical functions of a program
  that an agent wrote, without reading them line by line?
- PCD answers: what artifact can be certified today and regenerated in ten
  years?

The comparison limits what PCD can claim. PDD Kit also lets a person approve
the specification, and it comes with interchangeable proof tools for six
languages. PCD described formal verification as optional and pluggable earlier
in 2026, and it has not finished an example yet. PDD Kit has no counterpart to
three parts of PCD. The specification is the source of a complete component,
the deployment template selects the target, and a record links the delivered
component to its specification.

### 6.1 What PCD can take over

- A test of the EXAMPLES. A tool changes the generated code in one place and
  runs the tests again. A change that no test notices shows a missing EXAMPLE.
  This needs no proof tool. It measures the weak point that the eighth entry
  names: behavior without an EXAMPLE can change between two runs without a
  finding.
- The class "trusted" in the report. The translation report lists claims that
  no test covers. It could also list what the component assumes about its
  libraries, with a reason for each assumption.
- A record of the decisions. The interview could keep each question with its
  options and its answer beside the specification.

### 6.2 A named integration point

PDD Kit could become the verified path of PCD. The translator would generate
the code in Rust, C or Go from the template, as it does today. For a BEHAVIOR
that needs a proof it would also write the contracts into that code. PDD Kit
would then prove the generated code in place. No second translation is needed.

| PCD | PDD Kit |
|---|---|
| PRECONDITIONS | What a contract requires |
| POSTCONDITIONS | What a contract guarantees |
| INVARIANTS | Promises of the plan, or conditions on a type |
| EXAMPLES | Scenarios that are proven from the contract alone |
| `Verification:` field | Choice of the proof tool |
| Translation report | Report with the four classes |

Three points are open.

- The contracts are part of generated code. The translator has to write them,
  and nobody may add them by hand.
- The person approves the PCD specification, and a model derives the contracts
  from it. That step needs a check. The tests of the specification in PDD Kit
  are made for it.
- The proof tools accept a part of each language only. The template would have
  to restrict the generated code to that part.

This combination has not been tried.

### 6.3 Framing for talks

PDD Kit proves code against a specification; PCD generates code from a
specification. In both a person approves the specification. PDD Kit then gives
a stronger statement about a few functions, and PCD gives a weaker statement
about the complete component and its origin. The two fit together, because the
code that PCD generates can be proven where a proof is worth its cost.

---

## 7. Open questions and claims to verify

- PDD Kit was not run. Its behavior is described as in its documentation and
  its skills at commit 74543c6. The releases change quickly, so check the
  current one before quoting section 2.
- No figures on the effort for a proof or on the share of failed proofs were
  found in the documents read. The project page says that proofs take effort
  and that the scaling is still being tested.
- Why is Lean the default for new work? No reason was found. A new project in
  Lean is a decision with consequences for staff, libraries and packaging.
- Do Verus, Pulse and Gobra accept code as a PCD translation generates it
  today? The answer decides whether 6.2 is practical.
- The statement on PCD's verified path (4.2) rests on the `pcd` repository.
  Other repositories were not searched for proofs.

---

## 8. Sources

- github.com/githubnext/pdd-kit at commit 74543c6 (2026-12-26), read on
  2026-12-26. Read: README; the documents on how it works, on demos, on proof
  backends, on the quality of specifications and on reading a plan; the
  installation page in part; the skills `pdd-plan`, `pdd-prove` and `lean4` in
  part; the changelog of the last three releases. Used for the quotation in
  2.4.
- GitHub Next, "PDD Kit", githubnext.com/projects/pdd-kit, published in
  November 2026. Used for the origin of the project and for the statement on
  effort in section 7.
- github.com/mge1512/pcd at commit 7543b33: whitepaper with appendices A.2 and
  A.8, technical reference section 15, and the templates. Used for the
  statements about PCD.

---

## 9. Follow-up actions (non-normative)

- Finish the proof on the total balance in appendix A.2 of the whitepaper.
- Add the overflow of a balance to the specification of the same example.
- Try the combination of 6.2 with one BEHAVIOR. The transfer of appendix A.2
  in Rust with Verus is a small candidate.
- Decide whether PCD tests its EXAMPLES by changing the generated code (6.1).
- Decide whether the field `Verification:` gets values for tools that prove
  the target code in place.
- Use the sentence from 3.2 and the paragraph in 6.3 in talks.

---

## Changelog

- 2026.12.27.01 - Adjusted to the correction of appendix A.2 in the whitepaper
  (row 0.5.9). Section 4.2 no longer reports the wrong statements about the
  proof. It names the overflow in the Go code as an example of the gap between
  model and code. The first two follow-up actions now ask for the finished
  proof and for the missing case in the specification.
- 2026.12.26.01 - Initial draft. Sources: the `pdd-kit` repository at commit
  74543c6 and the project page, read on 2026-12-26; the kit was not run.
  Statements about PCD were compared with the `pcd` repository at commit
  7543b33. Written for public use: no internal project names appear. Mirror
  updates applied to the whitepaper (A.12, Comparative Summary, References,
  row 0.5.8), to the technical reference (section 18, References) and to the
  SpecLang entry.
