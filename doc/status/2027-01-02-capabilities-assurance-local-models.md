# Capabilities, Assurance Levels, Local Models - Decision Record

Version:     2027.01.02.02
Refers-to:   2026-11-03-skills-and-repo-split.md (D-1, P-8, P-9, P-11);
             2026-06-09-pcd-consistency-report.md (C18, F-D5, T-16);
             doc/whitepaper.md (tenets, A.1, A.2, A.8, A.12, A.14, A.18);
             doc/technical-reference.md (sections 9, 12, 13, 16, 21);
             doc/pcd-slice-architecture.md (sections 1, 3, 5, 6);
             doc/user-guide.md (sections 3.4, 16);
             doc/comparisons/ (Intentional Programming 4.6, Model-Driven
             Architecture 6, SpecLang 6.2, Marsha 6.1, PDD Kit 6.2)
Decided-by:  Matthias G. Eckermann, 2027-01-02
Recorded-by: Claude (Fable 5.2), same day
Baseline:    commit c454d0c (2026-12-27), framework 0.5.9;
             rulings at commit 7c4128b (2027-01-02), framework 0.5.10
Status:      Ruled; P-8 and P-11 are deferred, O-11 is open

<!-- variant: eu -->

## 1. Decisions (maintainer)

| ID | Date | Question | Decision |
|---|---|---|---|
| D-1 | 01-02 | A language designed for coding agents (Blood) as a translation target | No trial. PCD is a layer above the programming language, and a programming language made for AI contradicts that idea. |
| D-2 | 01-02 | Whitepaper | A.12 gets an entry on such languages that states this position (framework 0.5.10). |
| D-3 | 01-02 | Ideas from those languages | Three ideas become proposals for the specification format: declared capabilities first, then an assurance level per invariant and checks on the test suite. |
| D-4 | 01-02 | Models | Goal: in the future, small local models create specifications and translate them into an arbitrary programming language. D-14 to D-16 narrow the goal. |
| D-5 | 01-02 | O-8: the tests of spring 2026 in section 3 | Confirmed as written. |
| D-6 | 01-02 | O-9: the statements on 30B local models (F-1) | Corrected now. The documents say that running with 30B local models is a goal, and that the results of the tests are not yet satisfactory. |
| D-7 | 01-02 | P-1 and O-3 | Accepted. The section is named `CAPABILITIES`. |
| D-8 | 01-02 | P-3 and O-7 | Accepted. RULE-26, RULE-27 and RULE-28 run in `pcd-lint`. |
| D-9 | 01-02 | P-2 | Accepted for three outputs: the acceptance profile, the Kubernetes policy and the class set for a static analyser. The hardening lines of the systemd unit are not accepted. |
| D-10 | 01-02 | P-4 | Accepted in two parts: the table is the declared attack surface, and the three undefined META fields leave the procedure. The key `capabilities:` for a DEPENDENCIES entry is not accepted. |
| D-11 | 01-02 | O-10 | A template may call an extra tool only when the build service offers the tool as a signed package. |
| D-12 | 01-02 | P-5, O-5 and O-6 | Accepted with the second bracket tag. `[exhaustive]` is reserved now. |
| D-13 | 01-02 | P-6 | Accepted for two checks: the tests fail on stubs first, and every EXAMPLE has a test that passed. The mutation score is not accepted. |
| D-14 | 01-02 | O-2 | "Small" means up to 30B. |
| D-15 | 01-02 | O-1 | D-4 covers the interview and the change mode. The reverse mode is outside the goal. |
| D-16 | 01-02 | O-4 | D-4 covers the default language of each template and the alternatives that the templates list. In effect these are Go, Rust, C, C++ and Python, and possibly Lean. |
| D-17 | 01-02 | P-11 | Deferred. |
| D-18 | 01-02 | P-7 | Accepted for the size report. The budget check and the compact bundles are not accepted. |
| D-19 | 01-02 | P-8 | Deferred. |
| D-20 | 01-02 | P-9 | Accepted. |
| D-21 | 01-02 | P-13 | Accepted. |
| D-22 | 01-02 | P-12 | Accepted. |
| D-23 | 01-02 | P-10 | Accepted. The work starts after the two dialects have converged. |
| D-24 | 01-02 | Whitepaper A.1: the output of `lean` with the line "All proof obligations discharged" (open since PR #12) | The block stays and is marked as an illustration. |
| D-25 | 01-02 | Gaps of the account-transfer example (open since PR #12) | A note names them in whitepaper A.2 and in the example file. Nothing else changes. |
| D-26 | 01-02 | PDD Kit as the verified path (PDD Kit comparison, 6.2) | It stays a candidate. No trial now. |
| D-27 | 01-02 | Ambiguities (Marsha comparison, 6.1) | Accepted: a fixed form for each ambiguity in the translation report, and a machine-readable result of the spec review. |
| D-28 | 01-02 | Trial with the `gui-tool` template (SpecLang comparison, 6.2) | Later. |
| D-29 | 01-02 | Tool-qualification argument (Intentional Programming comparison, 4.6) | It stays with the open check of section 7 there. It is not used in front of a certifier before an expert has checked it. |
| D-30 | 01-02 | Variants of the format for single domains (MDA comparison, 6) | Not now. |
| D-31 | 01-02 | P-8 of 2026-11-03: the milestone state | The milestone state is separated from the specification, because a specification and a temporary value are two different things. Git references alone are not its carrier, because a project may not use git. The carrier is open (O-11). |
| D-32 | 01-02 | Delivery of the document changes | Three PRs into `master`: this record, the corrections of D-6 with the schema statements, and the notes of D-24 and D-25. |

## 2. Findings at the baseline

| ID | Finding | Handled by |
|---|---|---|
| F-1 | Two documents claim more about small local models than the records show. The tenet on digital sovereignty says that PCD has been validated with 30B local models. The user guide says the same under "Choosing a translator", and its section 3.4 says that translation has been run with 30B local coder models. Whitepaper A.14 records one such run (LLM-F): every result cell reads "TBD", and the text calls the run extremely slow. The consistency report of 2026-06-09 (C18) records that 20B to 30B local models failed on base capability. | D-6 |
| F-2 | The fixed input of a translation is large. For a `cli-tool` component the translator reads 119.7 kB before the specification: the translation procedure (55.1 kB), the template (54.9 kB) and `SKILL.md` (9.7 kB). `pcd-slice` shortens the reading of the specification and the hints only. For a large specification, `doc/pcd-slice-architecture.md` section 1 measures a full-context pass at about 70K tokens. | D-18 for the size report; P-8 is deferred |
| F-3 | Rows of four templates permit an action only when the specification declares it: network calls, listening interfaces, state files, environment variables, a service user other than the default. The templates are `backend-service`, `mcp-server`, `cli-tool` and `kubectl-style-cli`. Where a row names a place for the declaration, it is BEHAVIOR or DEPLOYMENT prose. No syntax is defined for it, so no tool can read a declaration or compare the code with it. | D-7, D-8 |
| F-4 | The security-review procedure reads the META fields `Privilege:`, `Network-Exposure:` and `Trust-Boundary:` "where present". No rule document, template or guide defines them. | D-10 |
| F-5 | The Tests First rule demands that the tests exist before the implementation. For a scaffold milestone the procedure expects that they "largely fail" on the stubs. No step checks this, so a test that passes on stubs is not detected. | D-13 |
| F-6 | User guide section 16 states "Current Spec-Schema: 0.3.21", and two skeletons in the guide use the same value. `pcd-lint version` reports schema 0.4.0. The consistency report of 2026-06-09 found this drift as F-D5, and its task T-16 asks for one pointer to an authoritative place. | D-32 |

## 3. What D-4 requires

User guide section 3.4 states where the creation of specifications stands.
The interview works with small models. The assembly of a long specification,
milestone design and the self-check are more reliable with larger ones.

For translation, the documents and the records disagree (F-1). Whitepaper
A.14 reports that a 120B open-weight model at an EU provider was comparable
to frontier models in deliverable completeness. The consistency report of
2026-06-09 (C18) records that 20B to 30B local models failed on base
capability. In the tests of the maintainer in spring 2026, local models of
14B to 30B did not complete the first milestone of a larger component. The
analysis of those runs named four causes. Context was lost across
specification, template, hints and procedure. Steps of the procedure were
left out. Sections of the output disagreed. Library versions were invented.
The maintainer confirmed this paragraph (D-5).

| ID | Requirement | State at the baseline | Answer and ruling |
|---|---|---|---|
| R-1 | One call of the model reads a bounded input. | `pcd-slice` bounds the specification and the hints: preamble plus one bundle. Procedure and template are read whole (F-2). | P-7: the size report is accepted (D-18). P-8 is deferred (D-19). |
| R-2 | The model supplies content, and tools supply form. | The model writes the complete specification and every report as free Markdown. `pcd-lint` checks afterwards. | P-9 is accepted (D-20). P-10 is accepted and starts after the dialects converge (D-23). |
| R-3 | A tool computes whatever is a function of the specification. | Lint, slicing, and the JSON Schema from TYPE tables. | P-3, P-5 and P-13 are accepted, P-2 and P-6 in part (D-8, D-9, D-12, D-13, D-21). |
| R-4 | The model can write the target language. | Hints tiers exist for scaffold, libraries, style and decisions. None teaches a language. | D-16 limits the goal to the languages of the templates. P-11 is deferred (D-17). |
| R-5 | A statement about a model rests on repeated, recorded runs. | A.14 records single runs (F-1). | P-11 is deferred (D-17). D-6 corrects the statements now. |
| R-6 | A local model is a recorded input. | The reports record `LLM-Name:` only. | P-12 is accepted (D-22). |

## 4. Proposals

All proposals are ruled, and the column Ruling names the decision. A part
that is not accepted stays in the text of its proposal and in the design
sections (5 to 8). The record then shows what was ruled on. An accepted
proposal still needs its own PR. Changes to the specification schema and to
the lint rules need review by the maintainer (`AGENTS.md`).

| ID | Proposal | Depends on | Ruling |
|---|---|---|---|
| P-1 | Declared capabilities. A new optional section `## CAPABILITIES` contains one table with the columns Capability, Object, Behaviors and Rationale. The format defines seven classes: `fs-read`, `fs-write`, `net-connect`, `net-listen`, `exec`, `env-read` and `privilege`. A class without a row is denied. Section 5 has the details. | - | Accepted (D-7) |
| P-2 | Deterministic lowering of the table, as for TYPE tables. The engine (libpcd) emits the acceptance profile (section 5), the hardening lines of the systemd unit, and the network policy and security context for `cloud-native`. The same table gives the same bytes, and the output embeds the specification hash alone. | P-1 | Accepted in part (D-9): without the hardening lines of the systemd unit |
| P-3 | Three lint rules: table structure, cell vocabulary, conformance to the resolved template. The template rows of F-3 then refer to rows of the table, which closes F-3. | P-1 | Accepted (D-8) |
| P-4 | The security-review procedure takes the table as the declared attack surface. Code that uses a capability without a row is a finding: `SECURITY-TRANSLATION-DEVIATION` when no BEHAVIOR needs the capability, `SECURITY-SPEC-GAP` when one does. The three undefined META fields leave the procedure, which closes F-4. A DEPENDENCIES entry gains the optional key `capabilities:` with the classes that the dependency may use. | P-1 | Accepted in part (D-10): without the key `capabilities:` |
| P-5 | Assurance level per invariant. A second tag on an INVARIANTS entry names the evidence that the author demands: `[example]`, `[property]`, `[exhaustive]`, `[proof]` or `[review]`. The reports gain one row per invariant with the demanded level, the achieved level and the evidence. `pcd-lint check-report=true` fails on a missing or an open row. Section 6 has the details. | - | Accepted (D-12) |
| P-6 | Checks on the test suite, computed without a model. Every test fails on stubs before the implementation exists, which closes F-5. Every EXAMPLE has a test that ran and passed. A mutation score is optional. Section 7 has the details. | - | Accepted in part (D-13): without the mutation score |
| P-7 | Size report, budget and compact bundles. `pcd-slice list` prints the size of the preamble and of each bundle. `check` takes a budget for one call and reports a bundle above it, and the author then splits the BEHAVIOR. In a compact form a bundle embeds the type definitions of its closure, and the preamble leaves the TYPES section out. `doc/pcd-slice-architecture.md` section 3 names this case: the full TYPES section stays in the preamble for prompt caching at an API, and without caching the trade reverses. A small local model is limited by its context length, whatever a cached prefix costs. | - | Accepted in part (D-18): the size report only |
| P-8 | Procedure by phase. The `## EXECUTION` section of a template lists its delivery phases in a table that the harness can read (section 8). The harness gives the model the instruction of one phase and one bundle, and it runs the compile gate. For the scaffold phase `pcd-slice` derives a signature index from the BEHAVIOR blocks. The procedure files stay the source, and `make skills` derives the text of each phase. This adds a second way to run a skill and leaves D-1 of 2026-11-03 in force. | P-7 | Deferred (D-19) |
| P-9 | A structured record for the interview. The interview stores the confirmed answers of each phase in a record with a published schema. A tool renders the specification from the record, and `pcd-lint` runs after every phase. The model writes sentences inside fields and never the section structure. A tool proposes the milestone plan from the bundle sizes. An author who writes Markdown directly is not affected. | P-7 for the milestone plan | Accepted (D-20) |
| P-10 | One machine-readable grammar of the format. The parsers of the engine and of `pcd-slice` and a grammar for constrained decoding are derived from it. A local runtime can then restrict a model to output that parses; llama.cpp accepts such grammars. | the two input dialects converge (`doc/pcd-slice-architecture.md`, section 5) | Accepted (D-23): starts after the dialects converge |
| P-11 | Qualification runs. A fixed reference set is translated several times for each combination of model, template and language. Each run records the compile gate, the example tests and the checks of P-6. A.14 reports the rate per combination, and the maintainer sets the rate at which a model qualifies for a role. | P-6 | Deferred (D-17) |
| P-12 | Report lines for a local model: `Model-File-SHA256:`, `Model-Runtime:` and `Model-Parameters:` (quantisation, context length, temperature, seed). The lines record the run. They promise no identical second run, because the output of a local runtime can differ between hardware and runtime versions. | - | Accepted (D-22) |
| P-13 | Fixtures from EXAMPLES. A tool writes the data of each EXAMPLE as a fixture: the GIVEN state, the WHEN call and the THEN values. A test written by the model passes the fixture to the code and compares the result. For a `cli-tool` component a tool can check a fixture at the process boundary, in any target language. `doc/pcd-slice-architecture.md` section 6 names this compilation as a later tool that shrinks the test-author role. | a stricter form of the lines under GIVEN, WHEN and THEN (RULE-06) | Accepted (D-21) |

Open points:

| ID | Question | Ruling |
|---|---|---|
| O-1 | Does D-4 cover the reverse mode of `pcd-spec`, or the interview and the change mode only? | Closed by D-15: the interview and the change mode. |
| O-2 | Which size class does "small" mean, and what is the budget of P-7? | Closed by D-14: up to 30B. The budget question falls away with D-18. |
| O-3 | Name of the section of P-1. A reader can take `CAPABILITIES` for a feature list, and `mcp-server` has the key `MCP-CAPABILITY`. | Closed by D-7: `CAPABILITIES`. |
| O-4 | "Arbitrary programming language" (R-4). In the ATS2 experiment several models struggled to write syntactically correct code, and whitepaper A.8 names the rare syntax in the training data as the cause. A 2026 study of two such languages found prompt techniques weaker than further pre-training (Giagnorio2026, whitepaper 0.5.10). | Closed by D-16: the languages of the templates. |
| O-5 | Tag syntax of P-5: a second bracket tag, or a suffix like `(binds: ...)`? | Closed by D-12: the second bracket tag. |
| O-6 | `[exhaustive]` has no backend. | Closed by D-12: the word is reserved. Its mechanics are defined together with the verified path. |
| O-7 | RULE-28 would be the first lint rule that reads the constraint rows of a template. | Closed by D-8: lint. |
| O-8 | Section 3 cites test runs of spring 2026. | Closed by D-5: confirmed. |
| O-9 | When are the statements of F-1 corrected? | Closed by D-6: now. |
| O-10 | May a template call a static capability analyser or a mutation tool? | Closed by D-11: only as a signed package from the build service. |
| O-11 | Where is the milestone state kept once it is outside the specification (D-31)? Git references alone are excluded. | Open. A proposal with the candidates follows. One candidate is a state file beside the specification. |

## 5. Declared capabilities (P-1 to P-4)

Ruling: accepted under the name `CAPABILITIES` (D-7), with the three lint
rules in `pcd-lint` (D-8). Two parts of this section are not accepted. They
are the hardening lines of the systemd unit in the lowering table (D-9) and
the key `capabilities:` for dependencies (D-10).

A component declares what it may do to its host. The declaration is part of
the specification, so the domain expert writes it and the reviewer checks it.
It names no programming language. The limit for a kind of component stays
in the template, as `AGENTS.md` assigns the two layers.

```markdown
## CAPABILITIES

| Capability  | Object              | Behaviors    | Rationale          |
|-------------|---------------------|--------------|--------------------|
| fs-read     | {config}            | all          | Settings           |
| fs-write    | {state}             | store, purge | Job records        |
| net-listen  | tcp:127.0.0.1:8080  | serve        | Local API          |
| net-connect | tcp:db.example:5432 | store, fetch | Database           |
| exec        | /usr/bin/rpm        | inventory    | Installed packages |
```

A table without data rows declares that the component needs none of the
seven classes. Standard input, standard output, standard error and the
arguments of the invocation need no row. A specification without the section
declares nothing, and the new rules do not fire for it.

| Class | Meaning | Object |
|---|---|---|
| `fs-read` | Read files or directories | An absolute path, a path prefix that ends in `/`, or a logical place: `{config}`, `{state}`, `{cache}`, `{logs}`, `{runtime}`, `{tmp}`, `{cwd}`, `{input}`, `{output}` |
| `fs-write` | Create, change or delete files | As for `fs-read` |
| `net-connect` | Open a connection | `tcp:host:port`, `udp:host:port` or `unix:/path`. The host is a name, an address, a network or `*`. An IPv6 address stands in brackets. The port is a number or `*`. |
| `net-listen` | Accept connections | `tcp:address:port`, `udp:address:port` or `unix:/path` |
| `exec` | Start another program | An absolute path |
| `env-read` | Read an environment variable as an input of the component | The name of the variable |
| `privilege` | Run with more rights than an unprivileged account | `root` or `cap:NAME` |

`{input}` and `{output}` are the paths that an invocation names as input and
as output. `{cwd}` is the working directory of the invocation. A template
resolves the other logical places. For a systemd service they are the
directories of `ConfigurationDirectory=`, `StateDirectory=`,
`CacheDirectory=`, `LogsDirectory=` and `RuntimeDirectory=`. An absolute
path and a `cap:` object tie a row to one platform. The logical places do
not.

The Behaviors cell is `all` or a list of BEHAVIOR names. The Rationale cell
is free text and must not be empty. As for TYPE tables, a new need is met by
a new vocabulary entry, and the columns stay fixed.

The slicing grammar puts a section that it does not name into the preamble.
A specification with the table therefore slices without a change of the
tool, and every call sees all rows. Slicing by the Behaviors cell can
follow later.

Lint (P-3), numbered after the current rules:

| Rule | Checks | Severity |
|---|---|---|
| RULE-26 | One table, the four columns in this order, no empty Capability or Rationale cell | Error |
| RULE-27 | The class is one of the seven, the object has the form of its class, and each name in Behaviors is a BEHAVIOR of the specification | Error |
| RULE-28 | No row uses a class or an object that the resolved template forbids | Error |

RULE-28 compares the rows with these template keys:

| Template key | Class |
|---|---|
| `NETWORK-CALLS` | `net-connect` |
| `HTTP-ENDPOINTS`, `LISTEN-DEFAULT` | `net-listen` |
| `FILE-MODIFICATION`, `PERSISTENCE` | `fs-write` |
| `CONFIG-ENV-VARS`, `TEST-INJECTION` | `env-read` |
| `SERVICE-USER`, `SECURITY-CONTEXT` | `privilege` |

Two cases show the comparison. `cli-tool` forbids network calls, so a
`net-connect` row is an Error there. It also forbids the modification of
input files, so `fs-write` on `{input}` is an Error. No key of a template
limits `fs-read` or `exec` today. The rule document states the comparison
for each value of the keys.

Lowering (P-2):

| Output | Use | Built from |
|---|---|---|
| Acceptance profile: sandbox settings for the commands under `Acceptance criteria:` of a MILESTONE | The built binary runs these commands inside the declared capabilities. A sandbox tool of the distribution applies the profile as an unprivileged account. | All rows |
| Hardening lines of the systemd unit (`backend-service`, `mcp-server`); not accepted (D-9) | Deployment | `fs-*` rows give `ReadWritePaths=`, `ReadOnlyPaths=` and the directory settings. A table without `net-*` rows gives `PrivateNetwork=yes`. Rows with addresses and ports give `IPAddressDeny=any` with `IPAddressAllow=`, and `SocketBindDeny=any` with `SocketBindAllow=`. `privilege` rows give `CapabilityBoundingSet=`. |
| `NetworkPolicy` and `securityContext` (`cloud-native`) | Deployment | `net-*` and `privilege` rows |
| Expected class set for a static analyser of the target language | Compile gate, where such a tool is a signed package (D-11); Capslock for Go is an example | The classes that have a row |

The unit files of both templates already contain `NoNewPrivileges=true`,
and the one of `mcp-server` also contains `ProtectSystem=strict`. With D-9
the unit files stay as the templates define them.

The unit tests run without network and with a temporary directory as the
only writable place, whatever the table says. Whitepaper A.18 already
demands that the independent tests pass without network access. A sandbox
turns that demand into a check.

The translation report gains a block "Capability conformance" with one line
per row. The line names the mechanism that enforced or checked the row, or
`review` when there was none.

Limits:

- A sandboxed run shows only the paths that the run took.
- An address filter cannot enforce a host name.
- The acceptance profile removes the network or leaves it. It does not
  filter single destinations.
- A static analyser reports the class of a use, without its object.
- An `exec` row for an interpreter allows whatever the interpreter can do.

For D-4 this design keeps the model out of the checking. The author fills a
table from closed lists, and the interview asks one question per class in
its phase 3. The engine and the sandbox do the rest.

## 6. Assurance level per invariant (P-5)

Ruling: accepted with the second bracket tag, and `[exhaustive]` is reserved
(D-12).

Today an invariant states whether it can be observed from outside
(`[observable]`) or only in the code (`[implementation]`). It does not state
which evidence the author demands. The second tag adds that.

```markdown
## INVARIANTS
- [observable] [property] The balance sum is constant. (binds: transfer)
- [observable] [example] Same-account transfer is refused. (binds: transfer)
- [implementation] [review] Locks are taken in ascending order of account id.
```

| Tag | Evidence demanded | Recorded in the report |
|---|---|---|
| `[example]` | At least one EXAMPLE states the invariant in its THEN, and the test of that EXAMPLE passes. | Test name |
| `[property]` | A test with generated inputs that satisfy the TYPES constraints. The seed is fixed, and a template key sets the number of cases. | Test name, seed, cases, cases that met the precondition |
| `[exhaustive]` | A check of every case within stated bounds; reserved (D-12) | Bounds, number of cases |
| `[proof]` | An obligation discharged in the meta-language of `Verification:` | Theorem name |
| `[review]` | A reading of the code, or static analysis | Finding, or "no finding" |

For `[example]` the report names the EXAMPLE test that covers the invariant.
This link is a statement of the test author. A tool checks that the named
test passed, and the reviewer checks the link.

An entry without the second tag keeps its present meaning: `[observable]`
implies `[example]`, and `[implementation]` implies `[review]`. Lint reports
an Error in three cases: an unknown tag, `[proof]` under
`Verification: none`, and `[example]` or `[property]` on an
`[implementation]` entry.

The reports list every invariant with its demanded level, its achieved level
and the evidence. A row refers to an invariant by its position in the
INVARIANTS section of the merged specification. The position is stable for
one specification hash, and a report belongs to one hash.

A level that was not achieved is `open`. A property test in which no
generated case met the precondition is `open` as well. Until 0.5.9 the
account-transfer example in whitepaper A.2 counted a Lean theorem without a
finished proof as discharged. An `open` row lets a tool detect that state.

For D-4 the tag replaces a judgement with an instruction. The test-author
role no longer decides which kind of test an invariant deserves. It reads
the tag and writes that kind.

## 7. Checks on the test suite (P-6)

Ruling: checks 1 and 2 are accepted. Check 3, the mutation score, is not
accepted (D-13).

A tool computes the results, so no model judges its own tests.

1. The tests have to fail first. They run against stubs before a BEHAVIOR
   body exists. A scaffold milestone already has the stubs, and the
   single-pass flow gains a stub step between its steps 3 and 4. The report
   gets the line `Red-First: <failed> of <total>` and a list of the tests
   that passed, each with a reason. A passing test without a reason fails
   the report check. One reason is valid by construction: the expected
   result of the EXAMPLE equals the zero value that the stub returns.
2. Every EXAMPLE needs a test that ran and passed. The template names the
   command that writes the test results as a list of names and states. A
   tool compares the names with the EXAMPLE names by the naming rule of
   whitepaper A.18. An EXAMPLE without a passed test is a finding, and a
   skipped test does not count as passed.
3. A mutation score is optional. A mutation tool changes the
   implementation, and the suites run again. A change that no test detects
   is reported with its place in the code as a candidate for a new EXAMPLE.
   The finding goes to the change mode of `pcd-spec`. A template key enables
   the check per Safety-Level. Such tools exist for some languages only,
   for example cargo-mutants for Rust and PIT for Java.

The first two checks need no tool beyond the test runner of the language, so
they apply to every template with a compile gate.

## 8. A run with a small local model (P-7 to P-13)

Ruling: five parts are accepted.

- The record for the interview, with its renderer and its milestone plan
  (P-9, D-20).
- The fixtures (P-13, D-21).
- The size report (P-7, D-18).
- The report lines for a local model (P-12, D-22).
- The grammar, after the dialects converge (P-10, D-23).

The procedure by phase with the signature index (P-8, D-19) and the
qualification runs (P-11, D-17) are deferred. The budget check and the
compact bundles are not accepted (D-18). The translation table below
therefore describes deferred work.

The harness is the program that calls the model and runs the tools. In this
design the harness has the control flow, and the model gets one bounded task
per call. The two tables describe a design that no run has tested yet. The
deferred P-11 would measure whether a model of up to 30B passes the gates.

Creation of a specification:

| Step | Done by | Input of the call | Check |
|---|---|---|---|
| Ask the questions of one interview phase | Harness; the model words follow-up questions | The text of the phase and its answers so far | - |
| Turn the answers into fields of the record (P-9) | Model, with output restricted to the schema of the record | The answers of the phase | Schema validation |
| Render the sections | Tool | The record | `pcd-lint` |
| Confirm | Author | The rendered sections | - |
| Plan the milestones | Tool: the scaffold first, then the BEHAVIORs in source order, in groups by bundle size | Bundle sizes | RULE-15, RULE-17; the author edits the plan |

Translation (P-8, deferred):

| Step | Done by | Input of the call | Gate |
|---|---|---|---|
| Lint, slice, size report | Tools | Specification, hints | No finding; every bundle within the budget |
| Schema of the types, acceptance profile | Tools | Specification | Byte-stable output |
| Scaffold | Model | Preamble, signature index, scaffold phase of the template | Compile |
| Tests of one BEHAVIOR | Tool for the fixtures (P-13); model for the test code | Preamble, bundle, test phase | Compile; the tests fail on the stubs (P-6) |
| Body of one BEHAVIOR | Model | Preamble, bundle, implementation phase, the failing tests | Compile; the tests of the bundle pass without network |
| Acceptance criteria of the MILESTONE | Harness | The built binary | The commands pass inside the acceptance profile |
| Report | Harness for the recorded facts; model for the free-text fields | Results of the gates | `pcd-lint check-report=true` |

The signature index lists for each BEHAVIOR its name and its Constraint.
Where the block has INPUTS, OUTPUTS and ERRORS, the index lists them too.
The scaffold call then reads no BEHAVIOR body. The runs of section 3 did not
complete this first milestone.

In dual-LLM mode a second model writes its test suite first (technical
reference section 16). The two roles run one after the other, so one machine
can load the two models in turn.

## 9. The path, as pull requests

Each row is one PR with its own Version moves and changelog rows. Every PR
targets `master` directly. Phases A and B touch no generated code. Phase C
is the one re-translation of the existing tools, and every change of their
specifications is batched into it. Phase L adds new tool specifications, and
each has its own first translation.

### Phase A - documents

| PR | Scope | Gate | Version effect |
|---|---|---|---|
| A-1 | The whitepaper entry of D-2: A.12, A.3, technical reference section 18, README status line. Merged as PR #13, and PR #14 brings PRs #9 to #13 to `master`. | review by the maintainer (public positioning); `check-versions` | framework 0.5.10 |
| A-2 | This record under `doc/status/`, and the ruling D-31 in the record of 2026-11-03. | none | none |
| A-3 | D-6 and F-6: the statements on 30B local models in the whitepaper, the user guide and the technical reference, and the three schema statements of the user guide. | review by the maintainer (claim about model accuracy); `check-versions` | framework 0.5.11; user guide Version move |
| A-4 | D-24 and D-25: the notes in whitepaper A.1 and A.2 and in the example file. | `check-versions` | framework 0.5.12; example Version move |

### Phase B - format and procedures

| PR | Scope | Gate | Version effect |
|---|---|---|---|
| B-1 | P-1 and P-3: a rule document `capabilities-rules.md` beside the TYPE table rules, user guide section 5, the format reference in `AGENTS.md`, one question per class in phase 3 of the interview, one example specification with the section. | review by the maintainer; `check-skills` | rule document Version; framework row |
| B-2 | P-5: the tag in the rule documents, the assurance rows in the report format of the translation procedure, the examples. | as B-1 | as B-1 |
| B-3 | P-6, checks 1 and 2: the translation procedure and the `## EXECUTION` sections of the templates. | as B-1 | procedure and template Versions |
| B-4 | P-4: the security-review procedure. | as B-1 | procedure Version |
| B-5 | D-27: the fixed form for an ambiguity in the report format, and the machine-readable result of the spec review. | as B-1 | procedure Versions |

### Phase C - engine, batched into the next re-translation

| PR | Scope | Gate | Version effect |
|---|---|---|---|
| C-1 | RULE-26 to RULE-28, the three accepted outputs of P-2 and the report checks of P-5 and P-6 in libpcd. The size report of P-7 in `pcd-slice`. Front ends in `pcd-lint` and `mcp-server-pcd`. | `pcd-lint` clean; `assess_change_impact` result in the PR body | spec Version moves |
| C-2 | Re-translation of the tools with the new rules. | compile gate, independent tests, `verify_spec_hash` current | `TRANSLATION_REPORT.md` per tool |

### Phase L - small local models

| PR | Scope | Gate | Version effect |
|---|---|---|---|
| L-1 | P-12: the report lines for a local model. | `check-skills` | procedure Version |
| L-2 | P-9: the schema of the interview record, and the specifications of the renderer and of the milestone plan. | `pcd-lint` clean on a rendered specification | new spec |
| L-3 | P-13: the specification of the fixture tool and the stricter EXAMPLE form. | review by the maintainer; `pcd-lint` clean on the example specifications | new spec; rule document Version |
| L-4 | P-10: the grammar, after the dialects have converged. | both parsers pass their tests from the derived grammar | spec Version moves |

P-8 and P-11 are deferred and have no row. A proposal for O-11 comes before
any change of RULE-15 to RULE-17 and of `set_milestone_status`.

B-1 comes first, as the order in D-3 asks. L-1 can start at any time,
because it changes no tool.

## 10. What does not change

- A specification names no programming language. The capability classes and
  the assurance tags are vocabulary of the format. Their mapping to a
  language or a platform is content of templates and hints.
- BEHAVIOR bodies stay prose STEPS. Tables are added for declarations only,
  as technical reference section 21 states for the TYPE tables.
- A specification without the new section and without the new tags stays
  valid and keeps its meaning.
- A report written before these changes stays valid. The new report checks
  apply from the procedure version that introduces them.
- A finding names text of the specification, the hints or the template. It
  is never a patch of generated code.
- Every tool that a template calls comes as a signed package from the build
  service.
- The reproducibility tuple keeps its members. The lines of P-12 stand
  beside it in the report.
- Translator and test author stay separate roles.

## Changelog

- 2027.01.02.01 - Initial record: D-1 to D-4, F-1 to F-6, R-1 to R-6, P-1 to P-13, O-1 to O-10 and the PR path.
- 2027.01.02.02 - Rulings D-5 to D-32 recorded. The proposals table has a Ruling column, O-1 to O-10 are closed, O-11 is new, and the path follows the rulings. Correction to 2027.01.02.01: F-1 and section 3 called the tests of spring 2026 unpublished. The consistency report of 2026-06-09 (C18) already records that 20B to 30B local models failed. F-1 now names the third statement in the user guide. F-6 now names F-D5 and T-16 of that report and the two skeletons.
