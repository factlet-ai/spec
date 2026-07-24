# RFC: Directive Factlets — optional `x_directive` and `x_shape` fields

Status: DRAFT — proposed as a vendor-extension addition, submitted for
discussion. Fields are namespaced (`x_`-prefixed) and not proposed as a
core schema change in this revision.

## 1. Summary

This RFC proposes two new optional, `x_`-namespaced vendor-extension
fields on the factlet record: `x_shape` (an enum classifying the
factlet's function) and `x_directive` (an actionable clause the factlet
carries). Both fields are optional and additive, and both are proposed
at extension status rather than core-schema status — see §4. A factlet
with neither field is unchanged and remains valid under the current
spec.

## 2. Problem

Working with LLM coding agents against a persistent factbook, several
sessions logged the same pattern: a factlet stated as a fact
("the row-count query undercounts multi-project sessions") was present
in context at the start of a session, and the agent still produced code
that repeated the error later in the same session, once the topic had
moved on and the factlet was no longer near the top of context.

The same underlying knowledge, restated as an actionable check
("before shipping any fix to a stateful resolution path — project
detection, config lookup, cache read — enumerate every call site that
performs that resolution and verify each was updated; report zero
unhandled call sites before merge"), was observed to change the agent's
behavior at the point of making the relevant edit, not only at session
start.

One recorded instance: a fix to one context-injection path in a
multi-path system corrected the path that was fixed, but a sibling path
performing the same kind of resolution was left on the old behavior and
continued to leak data across projects for several days before the gap
was caught. The fact that "this class of fix requires enumerating all
call sites" had been logged previously as a plain statement, and had not
prevented the incomplete fix.

This is a single implementer's field observation across a set of
sessions on one codebase, not a controlled study. The sample is small,
uncontrolled, and drawn from one team's tooling. We report it as
motivation for a schema proposal, not as a general claim about factbook
efficacy.

## 3. Proposal

### 3.1 New fields

Add two optional, `x_`-namespaced vendor-extension fields to the
factlet record:

- `x_directive` (string, optional): an actionable clause — an
  imperative sentence stating what to do, what not to do, or what to
  check. If present, `x_directive` should be redundant with information
  already in `statement`/`summary` but phrased as an instruction rather
  than a description.
- `x_shape` (enum, optional): classifies the factlet's function.
  Proposed values, **provisional pending resolution of the open
  boundary question in §6** (specifically, whether `invariant` and
  `completeness_check` should remain separate values or collapse into
  one value plus a boolean flag):
  - `invariant`
  - `completeness_check`
  - `decision`
  - `code_truth`
  - `reference`

Neither field is required. A factlet with `statement` only, and no
`x_directive` or `x_shape`, is unchanged in meaning and remains valid.
Existing readers that do not recognize `x_`-prefixed fields ignore them
under the spec's existing vendor-extension convention, which is why
these fields are proposed at extension status rather than as a core
schema change in this revision — see §4.

### 3.2 Shape definitions and examples

**`invariant`** — a MUST/MUST-NOT rule that holds regardless of context.

> x_directive: "Every database write to a shared counter table MUST go
> through the single write-through function; no call site may issue a
> raw UPDATE against that table directly."

**`completeness_check`** — an adversarial, enumerate-and-verify
instruction scoped to a bug *class* rather than a single instance. The
directive names the set to enumerate and the post-condition to verify.

> x_directive: "When fixing any call site that resolves the active
> tenant ID, enumerate every code path that performs tenant resolution
> (request middleware, background jobs, cache warmers, admin tools) and
> verify each was updated to the new resolution method. A re-check MUST
> report zero call sites still using the old method before the fix is
> considered complete."

This shape is the shape most distinguishing this proposal from prior
fact/note formats — see §3.3.

**`decision`** — records a choice that was made and forecloses re-opening
it casually.

> x_directive: "Use library X for date parsing project-wide. Do not
> introduce a second date-parsing dependency; route any new date-parsing
> need through the existing wrapper module."

**`code_truth`** — a fact about how a specific piece of code currently
behaves, with a consequence for future changes.

> x_directive: "The retry wrapper swallows exceptions of type Y and logs
> them at debug level rather than re-raising. Any code that expects Y to
> propagate to its caller must explicitly opt out of the wrapper."

**`reference`** — a citation-bearing pointer with a scope note for when
it applies. Distinguished from `code_truth` by source of truth:
`code_truth` describes an observation about this codebase's own code;
`reference` points to an external document or spec the reader must
consult. It is the weakest directive of the five, essentially "apply
when condition Z holds."

> x_directive: "When implementing pagination against this API, apply the
> cursor format documented in the vendor's v3 pagination guide (link);
> the v2 offset-based format is deprecated for this endpoint."

### 3.3 The `completeness_check` shape as a notable, not-yet-settled contribution

Of the five shapes, `completeness_check` is the one without a clear
precedent in typical fact/note formats: most systems distinguish rules
from decisions from references, but a directive scoped to "enumerate
every member of a set and verify none were missed" is a narrower and
more mechanical instruction than a general invariant. It is aimed
specifically at bug classes where a fix is applied to one instance of a
repeated pattern (one call site, one code path, one config key) while
sibling instances are missed — the incident in §2 is one example of that
failure mode. The shape's payload names (a) the set to enumerate and
(b) the zero-count postcondition to check, which is what distinguishes
it from a plain `invariant`.

This shape's payload is a description of a *procedure* (enumerate,
verify), which is a different kind of content than the other four
shapes hold (state, decision, code behavior, citation). That is a
deliberate design choice, made because this shape is aimed at a future
enforcement surface — tooling that could read the enumerate/verify
payload and check it mechanically. This RFC does not specify that
surface (see §3.4): if it is ever built, it should be designed and
reviewed as its own proposal, since it is a materially different kind of
change (an enforcement mechanism) from the data-shape addition proposed
here.

### 3.4 Enforcement is out of scope for this RFC

An enforcement or automated-check layer for `x_shape: completeness_check`
is out of scope here and proposed separately, if at all. In particular,
note that `x_directive` is free-text prose (§3.1 — "an imperative
sentence"), not a structured, machine-parseable enumeration. Any
automated check built directly against that prose (for example, a
pre-commit or CI step that greps for an enumerated pattern) would need
its own parsing/extraction layer not specified here, and would carry
real false-negative risk on prose it cannot parse — silently passing an
incomplete fix, which is exactly the failure mode this RFC's motivation
in §2 is about. This RFC's scope is limited to the two data fields; it
takes no position on whether or how an enforcement layer should be
built.

## 4. Backward compatibility

Both `x_directive` and `x_shape` are optional, `x_`-namespaced
vendor-extension fields on the existing factlet record. This is
additive, not a breaking change:

- A factlet with only `statement` (the current common case) is
  unaffected and remains fully valid.
- A reader implementation that does not know about
  `x_directive`/`x_shape` ignores them, per the spec's existing handling
  of unrecognized/vendor-prefixed fields, including strict validators
  that reject unknown *core* fields but pass through `x_`-prefixed ones.
- No existing required field changes name, type, or semantics.
- `x_shape`'s value set is provisional in this revision (§3.1, §6) — a
  future revision may add, merge, or otherwise adjust values before any
  promotion to core-field status; because the fields ship as vendor
  extensions rather than core fields, that adjustment does not itself
  require a breaking-change process.

**Verdict: does not fork the existing shape.** The record stays a
statement-first artifact; `x_directive`/`x_shape` are optional,
namespaced annotations on top of it. No downstream reader breaks by
ignoring the new fields.

This RFC proposes `x_directive`/`x_shape` as vendor-extension fields,
not core-schema fields, so that the value set (§3.1) can accumulate
real usage data and the open boundary question (§6) can be resolved
before any later RFC proposes promoting them to core. That later
promotion, if proposed, would be a separate RFC.

## 5. Adoption path

1. Land the two fields as `x_`-namespaced vendor extensions per §3/§4.
2. Update reference-SDK readers (Python + TS) to parse and pass through
   the fields, defaulting to absent/None for old records — no behavior
   change for existing factbooks.
3. Do not require existing factlets to be rewritten. A bulk rewrite of
   an existing corpus to add `x_directive`/`x_shape` to every record is
   explicitly out of scope for this RFC and is not recommended as a
   single unreviewed pass — if a corpus is retrofitted, it should be
   done in small, reviewed batches, one shape category at a time, with
   spot-checks that the added `x_directive` clause is a true restatement
   of the existing `statement` and not a distortion of it.
4. New factlets going forward can optionally set `x_shape` and
   `x_directive` at authoring time.
5. Promotion of `x_directive`/`x_shape` to core fields, if ever
   proposed, would be a separate follow-on RFC once usage data exists
   and the §6 boundary question is resolved.

## 6. Open questions

- Is a five-member enum the right granularity for `x_shape`, or should
  `completeness_check` and `invariant` be merged with a boolean
  "adversarial" flag instead of separate values? This is the specific
  boundary the §3.1 value list is provisional pending resolution of.
- Should the spec define a canonical phrasing grammar for `x_directive`
  (e.g., require it to start with an imperative verb), or leave phrasing
  fully to implementers?
- How should validators handle an `x_directive` field with no
  `x_shape`, or an `x_shape` field with no `x_directive`? This RFC
  treats both as legal but underspecified combinations; the merged spec
  text should say so explicitly.
- Should `completeness_check` factlets eventually carry a structured
  (not just prose) enumeration of the target set, to make a future
  enforcement layer (out of scope here — see §3.4) easier to build
  consistently across implementations, should one ever be proposed?
- When, if ever, should `x_directive`/`x_shape` be proposed for
  promotion from vendor extension to core field?

## 7. Limitations

This proposal is grounded in one implementer's observation across a
bounded set of sessions on one codebase (§2). It is not a controlled
comparison of statement-only versus directive-shaped factlets, and no
quantitative before/after measurement is presented — the claim is
qualitative and anecdotal, offered as motivation for the schema change,
not as evidence the change solves the underlying problem in general. The
schema addition is deliberately minimal (two optional, namespaced
fields, no required behavior change, no enforcement mechanism proposed)
so it can be adopted without committing implementers to any particular
downstream mechanism.
