# RFC: Enforceable Factlets — an optional `x_check` field for machine-executable checks

Status: DRAFT — not submitted. This file is a local draft only; it has not
been pushed to any factlet-ai/* repository. Follow-up to the `x_directive`/
`x_shape` RFC (factlet-ai/spec#12), which explicitly deferred this topic
(see its §3.4).


## 1. Summary

RFC 0014 added two optional, `x_`-namespaced fields to the factlet
record — `x_shape` (a classification enum) and `x_directive` (a
free-text, human-readable actionable clause) — and explicitly scoped
out any automated-check layer, noting that `x_directive`'s prose is not
structured for machine parsing.

This RFC proposes a third, separate, optional field: `x_check`. Where
`x_directive` stays free-text prose for a human or an LLM reading
context, `x_check` carries a small, structured, machine-executable
check specification — a type, a pattern or rule set, a scope, a
trigger point, an action, and a severity. The two fields are
independent: a factlet may carry `x_directive` alone, `x_check` alone,
both, or neither. `x_check` does not make `x_directive` machine-checked;
it is a new field for a new purpose.

## 2. Problem

RFC 0014 §2 described a directive-shaped factlet changing an agent's
behavior at the point of an edit more reliably than the same knowledge
stated as a plain fact seen once at session start. But a directive
seen in context, however well-phrased, is still advisory: an agent
that read the directive, understood it, and proceeded to violate it
anyway produces exactly the same outcome as an agent that never saw it.
Two properties of prose-based directives limit how much they can be
relied on for the highest-confidence, highest-cost-of-miss rules:

- **Decay.** Context injected at session start competes for attention
  with everything that follows; a directive read early in a long
  session is not guaranteed to be re-surfaced at the moment it becomes
  relevant.
- **Unparseability.** RFC 0014 §3.4 already established that
  `x_directive` is free-text prose — "an imperative sentence" — not a
  structured, machine-parseable enumeration. Building an automated
  check directly against that prose (grepping for a pattern inside a
  sentence, say) carries real false-negative risk on prose it cannot
  parse, silently passing exactly the kind of incomplete fix RFC 0014's
  own motivating incident described.

For a narrow class of rules — ones with a high-confidence, low-ambiguity
pattern and a high cost if missed (a secret about to be committed, a
forbidden dependency, a required enumeration) — checking whether the
rule holds does not need to depend on an agent reading and correctly
applying prose at the right moment. It can instead be checked
mechanically, at the point of the action the rule constrains. That is
the gap this RFC proposes to close, without touching `x_directive`
itself.

## 3. Proposal

### 3.1 New field: `x_check`

Add one new optional, `x_`-namespaced vendor-extension field to the
factlet record: `x_check` — a structured object carrying a
machine-executable check specification. It is independent of, and does
not require, `x_directive` or `x_shape`. A factlet with `x_shape:
completeness_check` (or any other shape) MAY carry `x_check`; most
factlets, including most `completeness_check`-shaped ones, will not.

`x_check` is deliberately narrow in scope: it exists for the subset of
directives whose condition can be expressed as a pattern match or a
forbidden/required pattern — not for directives requiring judgment,
context, or a full understanding of intent. A directive like "use
library X for date parsing project-wide" (RFC 0014's `decision`
example) is not a good `x_check` candidate; a directive like "no
hardcoded secrets in source files" is.

### 3.2 Structured shape

```
x_check:
  type: content_pattern | forbidden_pattern
  pattern: <string | list<string>>   # regex or literal pattern(s); meaning depends on `type`
  rules: <object>                     # optional, type-specific structured detail
  scope: project | <path-glob>
  trigger: pre_write | pre_commit | ci | post_output
  action: block | warn
  severity: <string>                  # implementer-defined ordering, e.g. high | medium | low
```

`trigger: post_output` is valid only with `action: warn`. `action: block`
is undefined/invalid for `trigger: post_output` — by the time a
post-output check runs, the output has already been emitted, so there is
nothing left to block (see §5, §6). Implementers should treat
`trigger: post_output` combined with `action: block` as a contradiction
to reject at validation time, not something to attempt.

- `type` — what kind of check this is. `forbidden_pattern` (the pattern
  must NOT match), `content_pattern` (a more general match/no-match
  check, sign left to the pattern). A third type, `required_enumeration`
  (every member of a named set must satisfy a condition — the structured
  analogue of the `completeness_check` shape's "enumerate every X,
  verify zero unhandled"), was considered but is not part of this
  proposal — see §8 (Future directions).
- `pattern` / `rules` — the check payload. Both defined `type` values use
  `pattern` (one or more regex/literal patterns); `rules` is reserved
  for future, more structured check types (see §8) and is not used by
  `forbidden_pattern` or `content_pattern`.
- `scope` — where the check applies: the whole project, or a
  path-glob restricting it to a subset of files.
- `trigger` — when the check runs: `pre_write` (before a file edit
  lands), `pre_commit`, `ci`, or `post_output` (after an agent's output
  has already been produced — see §5 on why this trigger can only warn,
  never block).
- `action` — `block` (refuse the action) or `warn` (allow the action,
  surface a warning). See §5: `block` is only appropriate at `pre_write`
  or earlier triggers, and only for high-confidence checks.
- `severity` — an implementer-defined ordering used for triage and for
  deciding which checks are enabled by default versus opt-in.

### 3.3 Worked example

A `completeness_check`-shaped factlet (per RFC 0014 §3.2) stating "no
hardcoded secrets" can carry an `x_check` that makes the forbidden
pattern machine-executable, alongside its human-readable `x_directive`:

```
x_shape: completeness_check
x_directive: "No API keys, tokens, or credentials may be hardcoded in
  source files; use environment variables or a secrets manager."
x_check:
  type: forbidden_pattern
  pattern:
    - '(?i)(api[_-]?key|secret|token)\s*=\s*[\"''][A-Za-z0-9_\-]{16,}[\"'']'
  scope: project
  trigger: pre_write
  action: block
  severity: high
```

A reader implementation that understands `x_check` can run this pattern
against a pending file write and block it before the secret ever
reaches disk. A reader that does not understand `x_check` sees only the
`x_directive` prose, exactly as before — no behavior change, no error.

### 3.4 Relationship to `x_directive`

`x_check` does not change `x_directive`'s status. `x_directive` remains
free-text prose, read by a human or by an LLM as context, per RFC 0014
§3.1–§3.4. `x_check` is a separate, additional field for the narrower
case where a machine-executable version of the same rule (or a subset
of it) can be expressed structurally. A factlet is not required to keep
the two in lockstep — an `x_check` covering a forbidden-pattern subset
of a broader `x_directive` is a legitimate, expected shape, not a
contradiction.

## 4. Backward compatibility and protocol-fork check

`x_check` is a new, optional, `x_`-namespaced vendor-extension field,
independent of the `x_directive`/`x_shape` fields RFC 0014 proposed:

- A factlet with `x_directive`/`x_shape` and no `x_check` is unaffected
  — this RFC adds a field, it does not modify the meaning of the two
  RFC 0014 fields.
- A reader implementation that does not recognize `x_check` ignores it.
  This follows from the base spec's document-level open-world rule: a
  validator MUST NOT reject a factlet for an unrecognized top-level key
  and MUST preserve it on round-trip (SPEC.md §15.6, RFC 0013,
  "Document level (top-level keys) — open-world"). `x_check`, like
  `x_directive`/`x_shape`, is a top-level, `x_`-prefixed key and falls
  under this rule.
- No existing required field changes name, type, or semantics.

**Protocol-fork check (per the project's own protocol-fork-check
practice, applied here for completeness — see §7 on standardization):**
does this addition risk two incompatible readers disagreeing about what
a factlet means? Because `x_check` is read only by an implementation
that has explicitly chosen to run enforcement — a reader that ignores it
still sees the same `x_directive`/`x_shape`/`statement` content as
before — the field cannot cause a *meaning* fork: skipping `x_check`
never changes what the factlet asserts, only whether that assertion is
also mechanically checked. The fork risk that does exist is narrower:
if two different enforcement implementations both claim to support
`x_check` but interpret `type`/`pattern`/`rules` differently, their
verdicts on the same factlet could diverge. That risk is addressed in
§7 (open question: check-language standardization) rather than resolved
in this revision — this RFC proposes the field and its shape, not a
certified reference implementation of the check-execution semantics.

**Verdict: additive, does not fork the existing shape.** All of
`x_directive`, `x_shape`, and `x_check` remain optional annotations on
top of the statement-first factlet record RFC 0014 established. No
downstream reader breaks by ignoring `x_check`.

## 5. Implementation experience

The following is a single implementer's report from building a
point-of-action enforcement layer against high-confidence forbidden-
pattern rules (a class of secret/PII-shaped patterns). It is offered as
motivation and as an honest account of what worked and what did not —
not as a specification of the check-execution runtime, which is out of
this RFC's scope (see §7).

**What worked.** A pre-action hook that inspects a pending file write
against a small set of high-confidence forbidden patterns, and blocks
the write when one matches, caught cases that a session-start prose
warning had missed for hours. Two design choices mattered:

- **First-match-wins, fail-open.** The check runs before the write
  completes; on any internal error in the check itself, the write is
  allowed to proceed rather than blocked. An enforcement bug must never
  become a denial-of-service on ordinary editing — a check that fails
  by blocking everything is worse than no check at all, because it
  stops being distinguishable from the tool being broken.
- **An always-logged escape hatch.** A break-glass override exists for
  the (expected) case of a false positive blocking legitimate work, but
  every use of the override is logged, so an override that becomes
  permanent — silently disabling the check going forward — is
  detectable rather than invisible.

**Honest limits.**

- **False-positive tuning is a real, ongoing cost.** A pattern broad
  enough to catch every true positive of its class also catches enough
  false positives that a check gets disabled by its users if it isn't
  narrowed. In this implementation, a broad "looks like a personal
  name" class was excluded from blocking entirely for exactly this
  reason; only narrower, more structurally distinctive classes (a
  credit-card-shaped digit sequence, a formatted national ID number)
  were enabled at `block` severity.
- **Pre-action hooks see input, not output.** A hook that inspects a
  pending tool call sees what is about to be *written* — a file edit,
  a command. It does not see what an agent is about to *emit* into its
  own conversational output. A secret an agent prints into its response
  text, rather than writes to a file, is invisible to a pre-write check.
- **Output-stage checks can warn, not block.** Closing the output gap
  needs a second, separate check that runs after output generation
  (§3.2's `post_output` trigger). By the time that check runs, the
  output has already reached whatever consumed it — there is nothing
  left to block. A `post_output`-triggered `x_check` can only ever be
  `action: warn`, never `action: block`; §3.2's schema allows `block` as
  a value for other triggers, but implementers should treat
  `trigger: post_output` with `action: block` as a contradiction to
  reject at validation time, not something to attempt.
- **Scope to high-confidence checks only.** Every enforcement rule that
  reached `block` severity in this implementation was narrow and
  structurally distinctive. Broader, judgment-requiring rules (the kind
  RFC 0014's `decision` or `code_truth` shapes typically carry) were not
  attempted as `x_check` candidates — they are a poor fit for mechanical
  pattern matching and belong to the advisory, prose-directive side of
  the two-field split in §3.4, not the enforcement side.

This is one implementer's experience on one codebase, over a bounded
period. It is not a controlled comparison of enforcement-present versus
enforcement-absent outcomes, and no quantitative before/after rate is
presented.

## 6. Security note

Any `x_check` execution engine is, by construction, code that can block
a user's action. The fail-open requirement in §5 is not an optional
implementation detail — it is a correctness requirement for the field
itself. A specification or reference implementation of `x_check` should
state fail-open behavior explicitly: an error in check execution
(malformed pattern, execution timeout, missing scope resolution) must
result in the checked action being permitted, with the error logged,
never in the action being silently or permanently blocked. A `x_check`
engine that fails closed converts a correctness feature (block a
dangerous action) into an availability bug (block all actions), which
is a strictly worse outcome for the user than having no `x_check`
engine at all.

Fail-open addresses the engine-failure axis of `x_check` security; a
separate, distinct axis is authorization — who may author an `x_check`
with `action: block` in the first place. This RFC does not resolve
that question: nothing in §3 gates who can attach a blocking check to a
factlet, and an implementation that accepts `x_check` from any factlet
writer risks a check that works exactly as designed being used to
deny a specific user or file rather than to catch a real error.
Implementations should consider restricting `block`-severity check
authorship to a trusted or reviewed path (an allowlist, a maintainer
role) rather than accepting it from arbitrary factlet writes; this RFC
leaves that recommendation as guidance, open for discussion, not a
requirement.

## 7. Open questions

- **Check-language standardization.** This RFC proposes `type` /
  `pattern` / `rules` as the shape of the check payload but does not
  specify a canonical pattern language (e.g., is `pattern` always
  POSIX/PCRE regex, or could it be a different DSL per `type`?) or a
  certified reference implementation of check execution. Different
  implementations executing the same `x_check` could diverge in
  verdict if this is left unresolved — see §4.
- **False-positive governance.** Who decides when a check is too broad
  and should be downgraded from `block` to `warn`, or disabled? This
  RFC does not propose a governance process for that decision, only
  notes (§5) that it is a real, recurring cost.
- **Who executes checks?** This RFC assumes some external tool (an
  editor plugin, a CI job, an agent tool's pre-action hook) reads `x_check` and
  executes it. It does not specify a reference execution engine, a
  required trigger set an implementation must support, or a
  conformance test suite. An implementer supporting only `pre_commit`
  and not `pre_write`, for example, has not violated this RFC as
  written, but the resulting product-level guarantee ("this rule is
  always enforced before write") differs materially by trigger
  supported.
- **Authorization/trust model for `block`-severity authorship.** §6
  names this gap but does not resolve it: should a future revision
  require `block`-severity `x_check` to come from a trusted or reviewed
  path, or leave that entirely to implementations?

## 8. Future directions

- **`required_enumeration` as a possible third `type`.** An earlier
  draft of this RFC included a `required_enumeration` type — every
  member of a named set must satisfy a condition, the structured
  analogue of the `completeness_check` shape's "enumerate every X,
  verify zero unhandled." It is cut from this proposal: no
  implementation of it exists, and its `rules` payload shape (how to
  name the target set and the postcondition in a way more than one
  implementation could agree on) is unresolved. It remains a plausible
  future direction — a follow-on RFC should propose a concrete `rules`
  shape once at least one implementation has attempted it, rather than
  standardizing a check-language and an enumeration payload shape in
  the same revision that introduces the field at all.

## 9. Limitations

This proposal is grounded in one implementer's experience building a
point-of-action enforcement layer against a narrow, high-confidence
class of forbidden-pattern checks (§5), on one codebase, over a bounded
period. It is not a controlled study, and no quantitative comparison of
enforcement-present versus enforcement-absent outcomes is presented.
The schema proposed here (§3) ships two `type` values,
`forbidden_pattern` and `content_pattern`; only `forbidden_pattern` has
real implementation experience behind it (§5) — `content_pattern` is
proposed by extrapolation and should be treated as less validated.
