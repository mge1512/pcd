# PCD vs Intentional Programming

Version: 2026.12.26.02
Date:    2026-12-26
Author:  Matthias G. Eckermann <pcd@mailbox.org>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Status:  Draft, intended for public use
Scope:   doc/comparisons/

---

## 1. Purpose

This is the sixth entry in `doc/comparisons/`. It positions PCD against
Intentional Programming (IP). Charles Simonyi developed IP at Microsoft
Research in the 1990s and continued it from 2002 in his own company,
Intentional Software. Microsoft acquired that company in 2017.

The first five entries compare PCD with methods of 2025 and 2026. IP is a
predecessor. The report that announced it is about thirty years older than
PCD, and IP uses no AI model. The two agree on three ideas: the domain expert
writes the source, the program is generated from it and can be discarded, and
the source names no programming language.

They differ in the translator. In IP, programmers write a generator for each
domain, and the generator gives the same output for the same input. In PCD, a
language model reads a specification in constrained prose. No generator has to
be written, and two runs can give different code. That difference is the
subject of this entry.

The entry exists because "this was tried in the 1990s" is a fair objection to
PCD. An answer has to say which ideas are the same and what has changed since
then.

Sources are listed in section 8. No copy of the software was available, so
every statement about IP comes from publications. Claims to check before any
public use are listed in section 7.

---

## 2. What Intentional Programming is

IP is an approach in which the source of a program records what the program is
meant to do, in terms that programmers can extend. How it is done is kept
apart. The report of 1995 states the requirement: "Implementation detail
should be separable from computational intent."

The history has two phases.

Simonyi moved to Microsoft Research in 1991 and worked on IP there. By his
report, IP was developed with IP from 1 March 1995 on. The report followed in
September 1995 and planned a product before the year 2000. Microsoft did not
release one. Simonyi told Technology Review that it was impractical to argue
for a more disruptive approach inside the organization that was promoting
.NET.

In 2002 he left Microsoft and founded Intentional Software. An agreement gave
him the use of the patents, but not of the code. The company wrote a new
implementation and discarded much of that one around 2006. Its product was
the Intentional Domain Workbench, with which programmers build a workbench for
one domain. Capgemini built a workbench for pension plans with it. Microsoft
announced the acquisition of the company in April 2017 and completed it in
May, and the team joined the Office product group. By Microsoft's
announcement, the company had worked on productivity software in the years
before.

| Item | Value |
|---|---|
| Origin | Microsoft Research, from 1991; Intentional Software, 2002 to 2017 |
| Author | Charles Simonyi, who had managed the teams that developed Word and Excel |
| License | Proprietary in both phases, with patents on parts of the system |
| Source format | A tree of typed nodes, displayed and edited through projections; there is no source text |
| Translator | Reductions in the system of 1995, generator code in the later product; programmers write both |
| Target languages named in the sources | C#, C++, Java and Ruby |
| Main publications | Technical report MSR-TR-95-52 (1995); paper at OOPSLA 2006 |
| Customers named in the sources | Capgemini, ThoughtWorks |
| State | The sources name no product after the acquisition in 2017 |

Four constructs account for most of the design.

The **source tree** takes the place of the source text. Every node refers to
the declaration that defines its kind. The reference is an identity, and names
appear only where a person reads or types them. Nothing parses a source file.
An editing command changes the tree directly.

An **intention** defines one abstraction. It has a notation, which determines
how the abstraction is displayed, and implementations, which reduce it to
simpler abstractions. Programmers add intentions when a domain needs them. In
the later product, a *domain schema* defines the terms of a domain, and the
*domain code* is written in those terms.

**Projections** display the tree. The same content can appear as text, as a
table, as a formula or as a diagram. Some projections can be edited, others
can only be read. In the pension workbench, actuaries enter formulas in
mathematical notation and see their test cases in tables beside them.

The **generator** produces the program. In the system of 1995, reductions
transform a copy of the tree until a conventional code generator can process
it, and the copy is discarded afterwards. In the later product, the generator
reads the domain code and writes target code. After a change of the domain
code it runs again. Technology Review described the consequence in 2007:
target code cannot be turned back into domain code, but "it's easy to scrap
old target code and generate improved code from scratch."

The roles changed between the two phases. The system of 1995 was a tool for
professional programmers. In the later product, domain experts define the
schema with support from programmers, and they maintain the domain code.
Programmers write the generator. A conference report of 2007 summarizes:
"Business users write the domain code, developers write the program
generators." This entry compares PCD with the later division of roles.

---

## 3. What translates the source

### 3.1 The agreement

Both methods make the intent the source. IP keeps implementation detail out of
the domain code. PCD keeps programming languages, compiler flags and package
formats out of the specification.

Both make the domain expert the author. The experts maintain the domain code
of IP. A PCD specification is written by a domain expert, who can answer the
questions of an interview instead of learning the format.

Both treat the program as output. IP runs the generator again after a change.
PCD generates the code again and forbids edits to it.

Both want software that outlives its programming languages. The report of 1995
expects that software does not become obsolete once it is encoded in
intentions. PCD expects a specification to stay valid when the language, the
platform and the tools change.

IP had these ideas first. PCD's documents did not cite it before framework
version 0.5.4. The agreement is a case of convergence, and it gives PCD no
claim to the ideas that the two methods share.

### 3.2 Both sources are structured

In IP the structure is a property of the storage. Each node of the tree has a
declared kind, and the domain schema lists the kinds that a domain has. In PCD
the structure is a property of the text. A specification has seven required
sections, and a linter checks its form against a published rule set.

The structure ends at different depths. Domain code consists of declared terms
down to the last node. It does not have to be executable, because the
generator defines what the terms do. A PCD specification has a defined form
down to the section, the numbered step and the type. Inside a step it is
prose, and the translator has to interpret it.

### 3.3 A generator for each domain, or one translator for all

An IP generator is written by programmers for one domain. It has to exist
before the first program of that domain can be generated. It is an ordinary
program: its authors can read it, test it and correct it. The same domain code
gives the same target code.

The PCD translator is a language model. It was not written for the domain, and
it reads the prose of the specification. A deployment template and hints files
state how to build for one kind of target. A user of PCD cannot correct the
model, and two runs with the same input can give different code. The
whitepaper has a tenet for this: "AI translation is probabilistic;
verification is structural."

| | Intentional Programming | PCD |
|---|---|---|
| Source | Domain code: a tree, displayed in the notation of the domain | Specification: constrained Markdown |
| Author | Domain experts, in a workbench that programmers built for the domain | Domain experts, in a text editor or through an interview |
| Translator | Generator code for one domain | A language model with a deployment template and hints |
| Work before the first result | Schema, projections and generator of the domain | The specification, if a template for the deployment type exists |
| Same input, same output | Yes | Not guaranteed |
| Basis for accepting the output | Confidence in the generator; test cases of the domain | The output compiles, passes the tests written from the specification, and has a record of its inputs |
| A correction edits | Domain code, schema or generator | Specification, hints or template |
| Target language | Decided in the generator | Derived from the deployment template |
| Needed to read the source | The workbench | A text viewer |

Stated as one sentence: **IP relies on the generator; PCD checks each
output.**

Section 4 follows from this difference. A generator costs work for each
domain, and a general translator does not (4.1). A generator can be verified
once, and a general translator has to be checked in every run (4.2). Prose for
a language model can be a text file, and a tree needs its editor (4.3).

The reverse follows as well. In a domain with a stable structure and frequent
changes, the generator is written once, and each later change is cheap and
repeatable. Pension plans are such a domain. For it, IP has the stronger
design.

### 3.4 What the two designs share

| Shared move | In Intentional Programming | In PCD |
|---|---|---|
| The domain expert writes the source | The experts maintain the domain code | A domain expert writes the specification, directly or through an interview |
| Intent is separate from implementation | Implementations are attached to an intention and can be exchanged | A specification contains no language name, compiler flag or packaging detail |
| Generated code is output | The generator runs again after a change; target code cannot be turned back into domain code | Generated code is never edited; a change edits the inputs and the code is generated again |
| The target language can change | The generator determines it; the sources name C#, C++, Java and Ruby | One specification of `sitar` was translated to Go and to Rust |
| Programmers prepare the technical part | Projections and generator, for each domain | Deployment templates and hints, for each type of deployment |
| Concrete cases are part of the source | Test cases in tables beside the formulas of the pension workbench | EXAMPLES in Given / When / Then |
| Deterministic generation from structured input | The generator, for the complete domain code | `pcd-emit-types`, for TYPE tables |
| The framework is built with itself | IP was developed with IP from March 1995 on | The PCD tools were generated from their own specifications |

The table needs two qualifications.

The test cases of the pension workbench check the domain code, so IP did not
rely on the generator alone. The sentence in 3.3 describes where the evidence
for the translation comes from.

Deterministic generation covers different parts. In IP it is the only kind of
generation. In PCD it is limited to data contracts, and the language model
translates the behavior.

---

## 4. Where PCD differs

The differences follow from 3.3. They are listed in the order a skeptical
reader will raise them.

### 4.1 No generator to write

In IP the effort comes first. Martin Fowler describes the intended way of
working: developers use the product to build a workbench for the domain. That
means a schema, projections and a generator. The domain experts can start
after that.

PCD has no such step for a domain. It prepares deployment templates, and a
template belongs to a type of deployment. The `cli-tool` template serves a
command-line tool from any domain. The whitepaper puts the cost of a complete
translation run for a well-specified component at one LLM session.

The saving has a price. PCD has no component whose correctness could be
established once for all programs of a domain (4.2).

### 4.2 Verification: once for the generator, or in every run

A generator that has passed its tests can be used many times. An error in it
is corrected in one place, and the next run corrects every program of the
domain.

A PCD translation is checked each time. The code has to compile, and it has to
pass tests that were written from the EXAMPLES before the implementation
existed. In dual-LLM mode a second model writes an independent test suite. The
translation report rates how each EXAMPLE was verified and lists unverified
claims.

PCD uses a generator where the input permits one. Type definitions can be
written as tables with a closed vocabulary, and `pcd-emit-types` turns them
into a JSON Schema. The same tables give the same bytes. This is the design of
IP, applied to data contracts. The technical reference sets the limit there
(section 21). What a BEHAVIOR does stays in prose, so that PCD remains a
specification format and does not become a programming language.

### 4.3 The source is plain text

IP gave up source text on purpose and gained by it. References survive a
rename, the same content can have several notations, and a merge can follow the
structure (section 5). For the report of 1995, a comment in a program shows
what the language was unable to express.

The cost is the dependence on one tool. The source is read, compared, merged
and archived in the workbench, which has its own version control. Simonyi told
Business 2.0 in 2007 that owning the platform might slow its adoption and that
he accepted this risk.

PCD's source is Markdown in git. Any editor opens it, any diff tool compares
it, and a reader who does not know PCD can follow most of it. The cost is
lower precision. A reference is a name in a text, and a rename is an edit in
every place that uses the name.

Both projects want a source that outlives its tools. The source of IP could be
read with one proprietary product, and the maker of that product was acquired
in 2017.

### 4.4 Linking output and source

The publications read for this entry describe versioned storage of the tree.
They describe no link from a generated program back to the domain code and the
generator that produced it. The design permits one: with a deterministic
generator, the version of the domain code and the version of the generator
identify the output.

PCD has to record more, because two runs with the same inputs can give
different code. The translation report lists a hash of every input file, and
the hash of the specification is embedded in each generated artifact. The
question "was this artifact produced from this specification?" is answered by
comparing hashes.

### 4.5 Supply chain and sovereignty

IP was closed in both phases. It was a research system inside one company, and
after that the commercial platform of another.

PCD publishes the format, the templates, the procedures and the tools under
open licenses. The translator can be exchanged. It can be a model in a chosen
jurisdiction or on local hardware.

In one respect IP was the more independent design. Its generator is a program
that runs without a model, a provider or a special processor. PCD needs a
capable model for every translation.

### 4.6 Certification: the tool or the output

Safety standards allow two ways to use a code generator. Its output is
verified like other code, or the generator is qualified as a tool and part of
that verification is omitted. DO-178C refers to DO-330 for tool qualification,
and ISO 26262 treats confidence in software tools in part 8. SCADE Suite KCG, a
code generator for embedded control software, shows the second way in
practice. Its vendor provides the evidence to qualify it for both standards.

A deterministic generator is a candidate for the second way. The sources do
not report that an IP generator was qualified. A language model does not fit
that procedure: the same input can give different output, and a new version of
the model is a new tool. PCD therefore uses the first way and produces
evidence for each output. It moves the human review from the code to the
specification, and a machine can check which specification an artifact was
derived from. PCD depends on a certifier accepting that trade. The acceptance
has not yet been demonstrated at certification scale, as the whitepaper
records.

A part of the specification that is translated by a deterministic emitter
could use the second way. That is a reason to enlarge this part (6.1).

---

## 5. Where Intentional Programming leads

The design of IP is ahead of PCD in the following respects.

- Deterministic generation of behavior. The generator covers everything that
  the schema can express, calculations included. PCD generates TYPE tables
  deterministically and leaves every BEHAVIOR to the model.
- The notation of the domain. An actuary works with formulas in mathematical
  notation, with tables and with diagrams. PCD has Markdown and its tables,
  and a formula is a line of text.
- Several views of one source. An expert and a programmer can work on the same
  content in different notations. In PCD everyone reads the same text.
- References by identity. A rename cannot break a reference. In PCD, types and
  BEHAVIORs are found by their names.
- Feedback while writing. The test cases in the pension workbench turn red or
  green in the workbench. In PCD, an EXAMPLE is compared with a running
  program only after a translation.
- Merging by structure. The version control of the workbench merges trees, and
  a conflict can be committed and resolved later. PCD relies on the line-based
  merge of git.
- Import of existing programs. The report of 1995 describes how a program in
  an existing language is imported into the tree through an adapted parser. It
  can be run from then on and is improved step by step. PCD's reverse mode
  derives a specification from existing code, and the program is then
  generated anew.

---

## 6. Net positioning

Both methods answer the same question: how can the description that a domain
expert writes be the source of a program?

- IP answers: build a generator for the domain, and give the expert a notation
  that is made for it. This fits a domain that has a stable structure, changes
  often in content and justifies the cost of the generator.
- PCD answers: let a general translator read a complete description in
  constrained prose, and check what it produces. This fits components whose
  behavior can be written down in full.

The comparison limits what PCD can claim as new. The domain expert as author,
generated code as disposable output, and a source without a programming
language are ideas of IP. Compared with IP, PCD is new in three points. Its
source is constrained natural language in a text file, and no generator has to
be written for a domain. In addition, a record links each artifact to the
inputs it was derived from.

### 6.1 What PCD can take over

The sources name no product of Intentional Software after 2017. JetBrains MPS
is a maintained tool with a similar design, and the seventh entry describes a
possible integration. The design can also be used inside PCD. TYPE tables are
the first step. They have a closed vocabulary, lint rules, and an emitter that
always gives the same bytes.

The next candidate is a section that is already a table. Appendix A.2 of the
whitepaper shows an optional State Machine section with states, valid
transitions and guards. States and transitions can be written in a closed
vocabulary. The guards need a small expression language, as the constraints of
TYPE tables already have. An emitter could generate the transition code and
its tests from such a table. The model would then only fill in what happens
during a transition.

Every part that is translated this way no longer depends on the model. The
limit that the technical reference sets stays in place: STEPS remain prose.

### 6.2 Framing for talks

IP relies on the generator; PCD checks each output. The answer to "this was
tried in the 1990s" is yes. In 1995 Simonyi described a source that records
the intent, and programs that are generated from it. IP needed programmers who
write a generator for each domain, and everyone had to give up source text.
PCD needs neither, because a language model can read constrained prose. The
price is evidence for every run.

---

## 7. Open questions and claims to verify

Confirm the following before this entry is quoted.

- The OOPSLA paper of 2006 was read as abstract and excerpts. Read the full
  text before citing it for the division of roles or for related work.
- Did a system built with the workbench go into production? InfoQ reported
  production use at consultancies in September 2007. Martin Fowler wrote in
  April 2009 that no system designed with the workbench had gone live. No
  later statement was read for this entry.
- "Same input, same output" follows from the generator being a program. The
  sources read do not state it as a guarantee.
- The sources describe no link from target code to a version of the domain
  code (4.4). The product may have had one.
- What happened to the workbench and to the trees of its users after 2017? The
  announcements describe where the team went, and nothing else.
- Why did Microsoft not release IP? Section 2 gives Simonyi's account only.
- Section 4.6 rests on a vendor's statement about one qualified generator, on
  one paper about the qualification of another, and on general knowledge of
  DO-330 and ISO 26262 part 8. Have it checked by someone who has qualified a
  code generator before using it in front of a certifier.

---

## 8. Sources

The publications were read in extracts on 2026-12-26.

- Charles Simonyi, "The Death of Computer Languages, The Birth of Intentional
  Programming", technical report MSR-TR-95-52, Microsoft Research, September
  1995. Used for the source tree, intentions, reductions, the import of
  existing programs, the dates of 1995 and the quotation in section 2.
- Charles Simonyi, Magnus Christerson and Shane Clifford, "Intentional
  Software", Proceedings of OOPSLA 2006, pages 451 to 464,
  DOI 10.1145/1167473.1167511. Abstract and excerpts. Used for domain schema,
  domain code, generator and the roles.
- Magnus Christerson, "Intentional Software", slides, QCon San Francisco 2009.
  Used for references by identity, versioned storage, the Ruby target and the
  statement that domain code does not have to be executable.
- Scott Rosenberg, "Anything You Can Do, I Can Do Meta", with a shorter piece
  by Wade Roush, Technology Review, January 2007. Used for the history, the
  customers and the quotation about target code.
- "What's Next: Simonyi's new software writes its own code", Business 2.0,
  August 2007. Used for the statement on platform ownership in 4.3.
- "Charles Simonyi reveals production use of Intentional Software @ JAOO",
  InfoQ, 2007-09-24. Used for the quotation on roles and for the pension
  project.
- Martin Fowler, "Intentional Software", martinfowler.com, 2009-04-20. Used
  for the workbench, projections, version control, test cases and the state of
  the product in 2009.
- "Microsoft to acquire Intentional Software to expand future productivity
  capabilities", Official Microsoft Blog, 2017-04-18, and "Microsoft Buys
  Intentional Software", Redmond Channel Partner, 2017-04-18. Used for the
  acquisition.
- John Brockman, "Intentional Programming: Charles Simonyi", edge.org,
  1997-06-22. Used for the year of the move to Microsoft Research, for
  Simonyi's role in the development of Word and Excel, and for the audience of
  the first system.
- Ansys, "Efficient Design and Implementation of Safe Space Software in
  compliance with ECSS-E-ST-40 Rev.1 and ECSS-Q-ST-80C Rev.2 using SCADE
  Suite", Ansys Innovation Space. S. Tucker Taft, Elie Richa and Andres Toom,
  "Building Trust in a Model-Based Automatic Code Generator", HILT 2016. Used
  for the qualified generator in 4.6.
- github.com/mge1512/pcd at commit 7543b33, read on 2026-12-26. Used for the
  statements about PCD.

---

## 9. Follow-up actions (non-normative)

- Read the OOPSLA paper in full and close the first items of section 7.
- Decide whether a State Machine table can follow the TYPE tables: closed
  vocabulary, lint rules and a deterministic emitter (6.1).
- Consider stable identifiers for types and BEHAVIORs, so that a rename does
  not break a reference. Weigh them against the readability of the text.
- Consider a check of EXAMPLES against STEPS before the translation, so that
  an expert sees a contradiction while writing.
- Use the sentence from 3.3 and the paragraph in 6.2 in talks.

---

## Changelog

- 2026.12.26.02 - Adjusted to the seventh entry, which covers Model-Driven
  Architecture and language workbenches. Section 1 counts the entries
  accordingly. Section 4.6 names a qualified code generator with its sources,
  and section 7 states what the argument rests on. Section 6.1 refers to
  JetBrains MPS. The open question and the follow-up action that asked for the
  seventh entry are removed.
- 2026.12.26.01 - Initial draft. Sources: the publications listed in section
  8, read in extracts on 2026-12-26; no copy of the software was available.
  Statements about PCD were compared with the `pcd` repository at commit
  7543b33. Written for public use: no internal project names appear.
  Certification wording follows the earlier entries. Mirror updates applied to
  the whitepaper (A.12, Comparative Summary, What Is Genuinely Novel,
  References, row 0.5.4) and to the technical reference (section 18,
  References).
