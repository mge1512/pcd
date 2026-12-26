# PCD vs Model-Driven Architecture and language workbenches

Version: 2026.12.26.01
Date:    2026-12-26
Author:  Matthias G. Eckermann <pcd@mailbox.org>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Status:  Draft, intended for public use
Scope:   doc/comparisons/

---

## 1. Purpose

This is the seventh entry in `doc/comparisons/`. It positions PCD against
Model-Driven Architecture (MDA), a framework of the Object Management Group
(OMG), and against language workbenches, which are tools for building
domain-specific languages.

MDA is a predecessor of PCD, like Intentional Programming (IP), the subject of
the sixth entry. The two precede different parts of PCD. IP had the domain
expert as the author of the source. MDA had the separation of a description
from its platform: a platform-independent model is mapped to a platform, and
the mapping can be exchanged. In PCD the deployment template has the role of
that mapping.

The difference is in what applies the mapping. In MDA the mapping is a set of
rules, and a program applies them to a formal model. In PCD the mapping is a
text, and a language model applies it to a specification that is partly prose.
That difference is the subject of this entry.

The entry exists because the question "is PCD MDA again?" will be asked. MDA
had mixed results in practice, and an independent study describes them (2.2).
An answer has to say what PCD does at the points where MDA met its limits.

Sources are listed in section 8. No MDA tool and no language workbench was
tried for this entry. Claims to check before any public use are listed in
section 7.

---

## 2. What MDA and language workbenches are

### 2.1 Model-Driven Architecture

MDA is a framework for developing software from models. OMG adopted it in
2001. The MDA Guide of 2003 gives its goals as "portability, interoperability
and reusability through architectural separation of concerns." A revised guide
was adopted in 2014.

Development starts with a platform-independent model (PIM). It describes the
functions and the behavior of an application in the Unified Modeling Language
(UML), or in another language that is defined with OMG's Meta-Object Facility
(MOF). A transformation converts the PIM to a platform-specific model (PSM),
and a further step converts the PSM to an implementation. The same PIM can be
mapped to several platforms. OMG names CORBA, Java and .NET among them.

| Item | Value |
|---|---|
| Origin | Object Management Group; first paper in November 2000, adopted in 2001 |
| Author | A consortium; the standards are published by OMG |
| Main documents | MDA Guide 1.0.1 (2003); MDA Guide revision 2.0 (2014) |
| Base standards | UML and MOF for models, XMI for their exchange |
| Executable models | fUML, an executable subset of UML (version 1.5, 2021); Alf, a textual language for it (version 1.1, 2017) |
| Source format | Models in UML or another MOF-based language |
| Translator | Transformations from PIM to PSM to code, or a model compiler that translates a model directly |
| Unit of the mapping | A platform |
| Tools | From several vendors, commercial and open source |

Two schools apply the framework in different ways. The *elaborationist* school
generates a part of the code. Developers complete the platform-specific model
or the code by hand, and tools keep the levels in agreement. The
*translationist* school generates the complete code from the model. The model
then has to be executable. Stephen Mellor describes a model compiler that
translates a set of executable UML models by one consistent set of rules. Such
a model can be run and tested before it is translated.

The difference between the schools decides whether code is a product or an
output. In the first school developers maintain it. In the second nobody edits
it. PCD belongs to the second school in this respect.

### 2.2 Results in practice

Jon Whittle, John Hutchinson and Mark Rouncefield published a study of
model-driven engineering in industry in 2014. It is based on a survey of 450
practitioners and on 22 interviews in 17 companies. Model-driven engineering
is the general term, and MDA is one form of it. The findings that concern PCD
are these.

- Developers "rarely use it to generate whole systems". They use models for
  key parts of a system.
- The companies that succeeded mostly created or used languages for their own
  domain, instead of a general-purpose language such as UML. They often
  combined such a language with UML.
- Reported productivity ranges from a loss of 27% to a gain of 800%, and most
  companies report a gain of 20% to 30%. The authors do not regard that gain
  as the reason for adoption, because training and organizational change have
  a cost as well. The companies named documentation of the architecture among
  the main benefits.
- Adoption that started with the developers worked better than a decision from
  above. Narrow domains worked better than broad ones.
- In one case that the study cites, the cost of certifying code for government
  information systems rose by a factor of eight. The generated code was hard
  to read and inefficient.

Martin Fowler was an early critic. In 2003 he objected that the
standards on which a platform-independent model is built are a platform
themselves. In 2004 he wrote that for him MDA was "Night of the Living Case
Tools". In 2005 he judged UML too complex and not coherent enough in its
meaning to be the base for such work. He saw little use for MDA in the
language workbenches that appeared at that time.

### 2.3 Language workbenches

A language workbench is a tool in which developers define a domain-specific
language together with its editor and its generator. Fowler introduced the
term in 2005. The Intentional Domain Workbench of the sixth entry was such a
tool. JetBrains MPS is one that is maintained today. Version 2026.2 was
released in November 2026, and the license is Apache 2.0.

In MPS a program is a tree. Every node has a unique identifier, and a
reference uses that identifier. The editor displays the tree as text, as
tables or as diagrams. The files in version control have a generic format, and
MPS compares and merges them in the notation of the language.

Version 2026.1 added an MCP server that gives AI coding agents access to the
tree. An agent can read and change a model within the constraints of its
language, run the generator and test the result. JetBrains calls the feature
experimental.

---

## 3. What applies the platform mapping

### 3.1 The agreement

Both methods keep the platform out of the description. A platform-independent
model describes functions and behavior. A PCD specification contains no
language name, compiler flag or packaging detail.

Both keep the knowledge about the platform in an artifact of its own that is
used many times. In MDA that is the mapping. In PCD it is the deployment
template with its hints files. The similarity extends to details. A PCD
template can contain a TYPE-BINDINGS table that maps logical types, such as
`Duration`, to the types of the target language. A mapping of types is a usual
part of an MDA transformation too.

Both want the description to survive a change of technology.

In the translationist school a third point is shared: the code is output, and
nobody edits it.

MDA had the separate mapping first. PCD introduced its template system in
March 2026 with framework version 0.3.0, and its documents did not cite MDA
before version 0.5.5. The agreement is a case of convergence, and it gives PCD
no claim to the idea.

### 3.2 Both sources are structured

In MDA a metamodel defines which elements a model can contain and how they are
related. The depth varies. UML permits a model that is a sketch, and only the
executable subset has a defined meaning down to the single action.

In PCD the structure is a property of a text. A specification has seven
required sections, and a linter checks its form. Types can be written as
tables with a closed vocabulary. Inside a step the text is prose.

### 3.3 Rules for a program, or a template for a language model

An MDA transformation is a program. It reads a formal model and applies the
same rules to every element. What the model does not contain cannot be
generated, so a complete program needs a complete formal model.

A PCD template is a Markdown file. It states the target language, the types,
the packaging, the forbidden constructs, the deliverables and the order of the
work. A language model reads the template together with the specification. It
can translate prose, and it decides details that neither text contains. It can
also miss a rule, and two runs can give different code.

| | MDA | PCD |
|---|---|---|
| Source | Platform-independent model in UML or another modeling language | Specification: constrained Markdown |
| Required for complete code | A formal model of the complete behavior | A complete description; behavior is prose in numbered steps |
| Mapping | Transformation rules for a platform | Deployment template and hints for a type of deployment |
| The mapping is written as | A program in a transformation or template language | A text with tables |
| Applied by | A program | A language model |
| Same input, same output | Yes | Not guaranteed |
| Scope of the mapping | Model to code | Code, packages, documentation, tests and the record of the inputs |
| Edits to generated code | Usual in the elaborationist school, none in the translationist school | Forbidden |
| Basis for accepting the output | The transformation was tested; an executable model was tested before | The output compiles, passes the tests written from the specification, and has a record of its inputs |
| State | Standard with several implementations | Draft with one implementation |

Stated as one sentence: **In MDA a program applies the platform mapping; in
PCD a language model applies it.**

Section 4 follows from this difference. A language model accepts a source that
can be read without training in a modeling language (4.1). A mapping for a
language model is a text, and it can cover more than code (4.2). Prose can
describe the behavior that a formal model leaves open, so that a complete
component can be generated (4.3).

The reverse follows as well. A program applies every rule every time. Where a
formal model exists, as in control engineering, a generator is the stronger
design, and for some tools it is even qualified (4.6).

### 3.4 What the designs share

| Shared move | In MDA | In language workbenches | In PCD |
|---|---|---|---|
| The description contains no platform | Platform-independent model | Program in a domain-specific language | Specification |
| Platform knowledge is a separate artifact | Transformation or model compiler for each platform | Generator for each language | Deployment template and hints for each type of deployment |
| One description, several targets | One model is mapped to several platforms | One language can have several generators | One specification of `sitar` was translated to Go and to Rust |
| Generated code is output | In the translationist school | Yes | Yes |
| The description can be tested | Executable models run before the translation | Depends on the language | EXAMPLES, tested after the translation |
| Deterministic generation | Yes | Yes | TYPE tables only, through `pcd-emit-types` |
| An AI agent can work on the description | Not part of the standard | In MPS since version 2026.1, through MCP | Interview, change and reverse mode |

The table needs one qualification. The words "platform" and "type of
deployment" are not the same. A platform in MDA is a technology such as Java
or CORBA. A type of deployment in PCD is a kind of component, for example a
command-line tool or a Kubernetes operator. The language follows from it, and
so do the package formats and the documentation.

---

## 4. Where PCD differs

The differences follow from 3.3. They are listed in the order a skeptical
reader will raise them.

### 4.1 The source can be read without training

A complete platform-independent model is written in UML or in a language that a
team has defined for its domain. Both have to be learned, and the study of
2014 names training among the costs of the approach.

A PCD specification is text. A domain expert can write it or answer the
questions of an interview, and a reviewer needs no modeling tool to read it.

The price is the meaning. The executable subset of UML has defined semantics,
and a model in it can be run. The prose in a step has the meaning that its
reader gives it. Formal types, invariants and EXAMPLES reduce the room for
interpretation. They do not remove it.

### 4.2 The mapping is a text

A new platform in MDA needs a person who knows the modeling language, the
transformation language and the platform. A new PCD template needs a person
who knows the platform and can write Markdown. The contribution rules ask for
one more thing: a template has to be demonstrated with a real translation.

A PCD template also covers more than the code. Depending on the type of
deployment, it requires packages, man pages, a service unit, tests and a
translation report.

The price is reliability. A transformation applies its rule in every case. A
rule in a template is an instruction, and a language model can miss it. PCD
therefore needs the compile gate, the tests and the review of each output.

### 4.3 Complete components

By the study of 2014, it was rare that a whole system was generated. The parts
that a model does not cover are written by hand. In the elaborationist school
the generated code then needs protected regions, or a tool that transfers
changes back to the model.

PCD generates the complete component and forbids edits. That is possible
because prose can describe the behavior that is difficult to model formally.
The limit is elsewhere. The behavior has to be written down in full, and the
published PCD runs are single components.

### 4.4 Linking output and source

How an MDA tool links generated code to a version of the model depends on the
tool and was not examined for this entry.

PCD defines the link as part of the method. The translation report lists a
hash of every input file, the template and the hints included. The hash of the
specification is embedded in each generated artifact.

### 4.5 Supply chain and sovereignty

MDA is a vendor-neutral standard, and a generator runs without a provider of
AI models. JetBrains MPS is open source and runs on the user's own machine. In
this respect both are ahead of PCD.

PCD's format, templates, procedures and tools are open as well, but one
maintainer defines them. A translation needs a capable language model. It can
be a model in a chosen jurisdiction or on local hardware.

### 4.6 Certification: two cases from practice

Two cases from model-based development show what a certifier can accept and
what generated code can cost.

The first case is a qualified generator. SCADE Suite KCG translates models of
embedded control software to C and Ada. Its vendor provides the evidence to
qualify it at the highest tool qualification level of DO-330 (TQL-1) and for
ISO 26262. With a qualified generator, the verification moves from the code to
the model. SCADE is not an MDA tool, but it has the same structure: a model, a
mapping and generated code.

The second case is the one in 2.2. The code itself had to be certified, and
the cost rose by a factor of eight because generated code was hard to read.

PCD cannot follow the first case, for the reasons given in the sixth entry
(4.6 there). It asks a certifier to accept the review of the specification,
together with evidence for each output. Whether a certifier accepts that has
not yet been demonstrated at certification scale, as the whitepaper records.
If a certifier insists on the code, the second case applies to PCD too. The
readability of generated code then affects the cost, even though the method
itself asks nobody to read that code.

---

## 5. Where MDA and language workbenches lead

They are ahead of PCD in the following respects.

- A standard with several implementations. MDA rests on documents that a
  consortium maintains, and tools of several vendors use them. PCD has one
  maintainer and one set of tools.
- A deterministic mapping. A transformation or a generator can be tested once
  and gives the same output for the same input. PCD has this property for TYPE
  tables only.
- A model that runs. An executable model can be tested before any code exists.
  In PCD an EXAMPLE is compared with a running program only after a
  translation.
- Published evidence. The study of 2014 covers 450 practitioners and reports
  failures as well. PCD has published its own translation runs, and no
  independent study is known.
- Qualified generators in neighboring fields, as described in 4.6.
- Notations and references. A language workbench offers the notation of a
  domain and references that survive a rename. The sixth entry describes both
  points.
- Structured access for agents. In MPS an agent changes the tree within the
  constraints of the language. In PCD an agent writes Markdown, and the linter
  checks the form afterwards.

---

## 6. Net positioning

The three approaches answer different questions.

- MDA answers: how can one description of a system be used on several
  platforms? It fits systems for which a formal model exists or justifies its
  cost.
- A language workbench answers: how does a team get a language and a generator
  for its own domain? It fits domains that are narrow and stable.
- PCD answers: what artifact can be certified today and regenerated in ten
  years? It fits components whose behavior can be written down in full.

MDA limits what PCD can claim as new. A description without a platform and a
separate mapping that can be exchanged date from 2001. Three points of the
deployment template are new compared with MDA. It is a text. It belongs to a
type of deployment and covers packages, documentation and evidence besides the
code. A language model applies it.

The study of 2014 also contains three lessons for PCD.

- Small languages for narrow domains succeeded more often than one general
  language. The specification format of PCD is general, as UML is. The
  variants for safety functions and for cryptographic primitives in appendix
  A.1 of the whitepaper go in the other direction, and the study is an
  argument for more of them.
- A productivity gain of 20% to 30% did not explain the adoption. PCD is
  better presented through the durable specification and the evidence chain
  than through speed.
- Adoption worked when it started with the developers. A skill that one
  person can install fits that finding.

### 6.1 A named integration point

A language workbench could be the target of a PCD translation. The deployment
template determines the target language, and that language can be a
domain-specific one that has a generator. The language model would then
translate the specification to domain code. Domain code is short and in the
notation of the domain, so the expert can review it. The generator does the
rest, and its result no longer depends on the language model.

This changes the order of the steps. In PCD the human review comes first, and
the uncertain step comes after it. Here a second review follows the uncertain
step, and everything after that review is deterministic. TYPE tables already
follow this order: a person reviews the table, and an emitter translates it.

JetBrains MPS has the interface for such a trial, because its MCP server lets
an agent write a model and run the generator. No trial has been run.

### 6.2 Framing for talks

In MDA a program applies the platform mapping; in PCD a language model applies
it. The answer to "is PCD MDA again?" is: in one part. MDA separated the
description from the platform in 2001, and PCD's templates follow the same
idea. MDA needed a formal model of the behavior before it could generate a
complete program, and developers rarely went that far. A language model can
read a description in constrained prose, so the source stays a text that a
domain expert can read. The price is evidence for every run.

---

## 7. Open questions and claims to verify

Confirm the following before this entry is quoted.

- The MDA Guide in its revision of 2014 was not read, because OMG's document
  server excludes automated access. Section 2.1 rests on OMG's overview pages
  and on one sentence of the guide of 2003. Read the revision before citing
  MDA's definitions.
- The study of 2014 describes the practice of the years before. No newer study
  was read. The role of MDA in industry today is open.
- The case with the factor of eight comes from a book by Steven Kelly and
  Juha-Pekka Tolvanen, which the study cites. Read the book for the system,
  the country and the year before using the number in front of a certifier.
- The qualification data of SCADE Suite KCG is the vendor's.
- The MCP server of MPS is experimental, and 6.1 has not been tried. Can the
  MPS generator run in an offline build service without a desktop session?
  Does it give the same output for the same model in every version?
- How readable is the code that PCD generates? No measurement exists. The
  answer decides how much the second case in 4.6 concerns PCD.
- Section 3.1 says that a mapping of types is a usual part of an MDA
  transformation. No source was read for this sentence.

---

## 8. Sources

The publications were read on 2026-12-26, most of them in extracts.

- Object Management Group, overview pages on MDA (omg.org/mda). Used for the
  adoption in 2001, the definitions in 2.1, the platforms and the guide of
  2014.
- Object Management Group, "MDA Guide Version 1.0.1", document
  omg/2003-06-01, 2003-06-12. Used for the quotation in 2.1.
- Object Management Group, specification pages of fUML 1.5 (June 2021) and
  Alf 1.1 (2017). Used for the table in 2.1.
- Stephen J. Mellor, "Agile MDA", published by OMG, without a date. Used for
  executable models and the model compiler.
- Stuart Kent, "On code generation from models", Microsoft Learn blog archive,
  and a discussion on the mailing list of the Eclipse project GMT. Used for
  the two schools.
- Jon Whittle, John Hutchinson and Mark Rouncefield, "The State of Practice in
  Model-Driven Engineering", IEEE Software 31(3), 2014, pages 79 to 85, read
  in the InfoQ edition. Used for 2.2 and for the lessons in section 6.
- Martin Fowler, "Platform Independent Malapropism" (2003-09-12), "Model
  Driven Architecture" (2004-02-02) and "Language Workbenches and Model Driven
  Architecture" (2005-06-12), martinfowler.com. Used for the criticism in 2.2
  and for the term in 2.3.
- JetBrains, "MPS 2026.1 Has Been Released!" (2026-07-14), "MPS 2026.2 Has
  Been Released!" (November 2026) and the MPS FAQ. Used for 2.3 and 6.1.
- Ansys, "Efficient Design and Implementation of Safe Space Software in
  compliance with ECSS-E-ST-40 Rev.1 and ECSS-Q-ST-80C Rev.2 using SCADE
  Suite" and "Efficient Development of Safe Avionics Software with DO-178C
  Objectives Using SCADE Suite", Ansys Innovation Space. S. Tucker Taft, Elie
  Richa and Andres Toom, "Building Trust in a Model-Based Automatic Code
  Generator", HILT 2016. Used for the first case in 4.6.
- github.com/mge1512/pcd at commit 14b3d90, read on 2026-12-26. Used for the
  statements about PCD.

---

## 9. Follow-up actions (non-normative)

- State in the templates or in the style hints what readable generated code
  means, and add the point to the review of generated artifacts.
- Decide whether PCD wants more variants of the specification format for
  single domains, with vocabularies that the linter can check.
- Try 6.1 with one small domain-specific language.
- Read the MDA Guide of 2014 and the book by Kelly and Tolvanen, and close the
  first and the third item of section 7.
- Use the sentence from 3.3 and the paragraph in 6.2 in talks.

---

## Changelog

- 2026.12.26.01 - Initial draft. Sources: the publications listed in section
  8, read on 2026-12-26, most of them in extracts; no MDA tool and no language
  workbench was tried. Statements about PCD were compared with the `pcd`
  repository at commit 14b3d90. Written for public use: no internal project
  names appear. Certification wording follows the earlier entries. Mirror
  updates applied to the whitepaper (A.12, Comparative Summary, What Is
  Genuinely Novel, References, row 0.5.5) and to the technical reference
  (section 18, References).
