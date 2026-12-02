# RFC-003: Input provenance for agent actions (`ar.flow.v1`, sibling receipt)

**Authors:** Dekimu
**Status:** Draft, revision 2 (PROPOSAL; no wire edit. Nothing in `action/v1.md`, `guard/v1.md`, `registry.md`, `family-consistency.md`, `CROSS-REFERENCES.md`, the reference implementation or the conformance vectors changes until Stewards accept). Revision 1 (2026-11-27) proposed an optional field on `ar.action.v1`. **Steward decision 2026-12-02: Option 2 (sibling receipt).** Revision 2 (2026-12-02) moves the wire format into a new family chained to the action receipt with `prev`, and drops every amendment to `ar.action.v1`.
**Created:** 2026-11-27
**Target version:** new family `ar.flow.v1` (working name; acronym AFR), one profile `flow.input`

---

## Motivation

An AActR records that an agent *acted* (verb, rule, outcome) and, optionally, under which mandate (`credential_id`, `caveats_consumed`, `delegation_chain`, `agent_id`). It says nothing about **what third-party content the action was derived from**. When a harness enforces an information-flow policy at its own outbound-call boundary (values from email bodies, web pages, uploads or third-party tool results carry an `untrusted` label, and a guard refuses labelled values at privileged arguments named in the policy), no receipt can say so. A reader cannot tell whether labelled untrusted content fed the action, or whether a human or policy **declassified** a labelled value to let it through, and where that approval is recorded.

Mandate fields (`action/v1.md` §4.4–4.6) answer *"who may act and how far"*. This RFC adds the data-flow side in a receipt of its own: *"which labelled untrusted content fed this action, and who let it through"*.

### Non-goals and the honesty boundary

- It does **not** claim the action was safe, correct, or free of prompt injection.
- **No label ≠ no untrusted influence.** Labels are assigned by harness code at the tool-result boundary. In an ordinary agent loop the model reads the email and then writes the tool arguments itself; those arguments carry no label, because data the harness never wrapped is treated as plain, and text the model copies out of its own reply loses the label. An injected action can therefore have no AFR at all. For that reason **this RFC defines no "clean" state** (rule F1), and a missing AFR is never evidence of anything.
- It does **not** prove a guard ran. The receipt is **issuer-asserted descriptive metadata**, like `credential_id` and `agent_id`; a stateless verifier checks internal consistency only.
- It does **not** standardise a guard, a policy language or a label lattice.

## Proposed Changes

### Family or AGR profile

AFR is a **new family**, not a `guard.flow` profile of AGR (`ar.guard.v1`). AGR's §5 does say "Profile extensibility follows the family factory", so the mechanism exists; but an AGR profile would still change frozen AGR text:

1. `guard/v1.md` §3 says "The v1 body has one profile: `guard.input`" and §5 says it "is the only v1 profile". Both sentences would change.
2. AGR's body fields are mandatory for every receipt: `ruleset_id`/`ruleset_hash`/`ruleset_version`, `content_commit`, `decision ∈ {pass, flagged, blocked}`, `detector.engine = "deterministic"`, and the reproducibility contract (§3.3) that re-running the detector over the content yields the same verdict. A flow record has no ruleset corpus, no single screened content blob, no verdict and no re-runnable detector; it would have to fill these with placeholders or make them profile-conditional.
3. AGR's honest claim (§1) is "provenance of screening". A flow record is not a screening verdict; its claim is "which labelled inputs fed an action". It needs its own honesty boundary (no clean state), stated in its own text.
4. AGR's `content_commit` is an **unsalted** hash; `screening/v1.md` §1.1 rejected AGR for AScR partly for that reason. AFR commits to source identifiers that can be personal data (inbox message ids, URLs) and needs salted commits.

AScR (`screening/v1.md` §1.1) set the precedent: a new family "so that its honesty boundary is stated in its own text and no frozen public spec is amended". AFR follows it. AGR is unchanged; its §2.1 already allows `prev` from a guard verdict to an action receipt, which is the same pattern AFR uses (with `prev` REQUIRED instead of OPTIONAL).

### Demarcation

| Family | Answers |
|---|---|
| AActR (`ar.action.v1`) | "An agent **acted**: executed verb V against target D." |
| AGR (`ar.guard.v1`) | "A deterministic ruleset **screened** inbound content and returned verdict V." |
| AgTR (`ar.trace.v1`/`v2`) | "This is the **execution trace** of an agent run." Per-run, per-span. |
| **AFR (`ar.flow.v1`)** | **"Labelled untrusted input of classes C fed action A, and these labelled values were declassified to reach privileged arguments, with these approvals."** |

### Envelope constraints

| Field | Constraint |
|---|---|
| `claim_type` | MUST be `"ar.flow.v1"`. |
| `subject` | MUST be `null`. Sources are bound by a salted commit in the body. |
| `kind` | MUST be `decision`. |
| `prev` | **REQUIRED, non-null.** MUST be the RFC 6962 **leaf hash** of the action receipt's claimId: `"sha256:" + lowercase-hex(SHA-256(0x00 ‖ UTF-8("ar.action.v1:" + action.id)))`. This is the leaf hash only, **not** the action's `anchor.tree_head_root`, which is the root of the daily tree and equals the leaf hash only when the tree holds one leaf. (`action/v1.md` §2.2 writes `tree_head_root = "sha256:" + RFC6962-leafHash(claimId)`; that sentence conflates the two and belongs in the editorial drift fix below.) A leaf hash is used, rather than a hash of the action's bytes, so the link does not depend on reproducing the action's canonical form, and so anyone holding the action's id can compute it. See §Pointer conventions. |
| `iss` | MUST equal the action receipt's `iss`. A stateless verifier cannot check this; a composing verifier MUST (§Verification). |
| `tsa` | OPTIONAL (FAMILY-CONSISTENCY §2). |
| `credentialStatus` | Absent. Status-List non-consumer: a record of what fed a past action is a non-revocable historical event. |
| `policy_uri` / `policy_hash` / `policy_version` | Identify the flow policy that was evaluated (§Policy identification). Either all three are null, or all three are set. AFR has no recipe catalog, so the envelope block carries the flow policy directly; revision 1 needed a body member `flow_policy` only because AActR's envelope block already meant something else. |

`claimId = "ar.flow.v1:" + envelope.id`, the single leaf preimage, as in every family.

### Pointer conventions

The family uses three pointer conventions today: an envelope id (`envelope/README.md` "Previous receipt ID"; the AIR composer's id resolver), a hash of the canonical receipt (ACR `hashReceipt`; AActR `aiact_art12.oversight_ref`), and none for the leaf hash. AFR's `prev` adds the leaf-hash convention, as the Steward decision specified, because an anchor log is keyed by leaf: a composing verifier resolves `prev` by leaf lookup in the action's anchor log, or by computing the leaf hash of each candidate action it already holds. The shared resolve-by-id hook cannot resolve it directly. `approval_ref` keeps the `oversight_ref` convention (receipt hash) so that one ACR reference means the same thing in AActR and AFR. Open question 1 asks the Stewards whether to keep this split.

**Exemption from generic chain semantics.** An AFR `prev` is an **annotation link, not a successor link**. The generic `prev` rules in `CROSS-REFERENCES.md` (§1 "linear chain" successor semantics, `chain.prev_unresolved` as an error, §3 Status List flips on a detected successor, §4 step 4 chain walk with subject continuity) MUST NOT be applied to `ar.flow.v1`. An AFR never supersedes, withdraws or flips anything about the action; its `prev` is checked only by the pair checks in §Verification. On acceptance, `CROSS-REFERENCES.md` gets an AFR row stating this exemption.

### Body — `AFRBody` (profile `flow.input`)

```typescript
type AFRBody = {
  profile: "flow.input";

  /** Sorted, de-duplicated source classes of the labelled untrusted data that fed the action,
   *  taken from (a) labels on the dispatched arguments and (b) the `classes` of the
   *  declassification records consumed by the call (a declassified value no longer carries a
   *  label, so reading the arguments alone would miss it). Non-empty. Each class matches
   *  ^[a-z][a-z0-9_]{0,31}$. Renderer vocabulary: email, web, upload, tool_result. Other
   *  values are valid on the wire but renderers display them only as "other", never verbatim.
   *  The issuer maps its own label sources to classes; that mapping is issuer policy. Issuers
   *  MUST NOT put identifiers or personal data in a class; the pattern cannot enforce this. */
  untrusted_classes: string[];

  /** sha256:<64hex>, salted commit (envelope commit()/randomSalt()) over
   *  canonicalize(sorted list of source identifiers), e.g. inbox message ids or URLs.
   *  Identifiers can be personal data, so they are committed, never plaintext. */
  sources_commit: string;

  /** Labelled values that were explicitly declassified to reach a privileged argument.
   *  Empty array when none. Each entry binds the approval, not the value. */
  declassifications: Array<{
    /** Privileged-argument path copied VERBATIM from the policy spec string (never the walked
     *  data path, which can contain keys that are personal data). Grammar:
     *  ^[A-Za-z_][A-Za-z0-9_]*(\[[0-9]+\]|\.[A-Za-z_][A-Za-z0-9_]*)*$, max 128 chars. */
    path: string;
    /** sha256:<64hex>, salted commit over canonicalize(DeclassificationRecord), below. */
    record_commit: string;
    /** OPTIONAL sha256:<64hex> pointing at the approving receipt: an ACR `aiact.art14` receipt
     *  (same shape and target as AActR `aiact_art12.oversight_ref`). */
    approval_ref?: string;
  }>;

  /** Added by the issuer kit at mint: flat RFC 6962 leaf hash over the canonical body,
   *  as in AActR. */
  field_root: string;
};

/** Committed, never carried. Held by the issuer in the reveal map. */
type DeclassificationRecord = {
  /** Sorted, de-duplicated classes the declassified value was labelled with. */
  classes: string[];
  /** "human" or "policy". */
  approver_kind: "human" | "policy";
  /** Issuer-scoped opaque approver id (a user id or a policy rule id). May be personal data. */
  approver: string;
  /** Free-text reason as entered or configured. May be personal data. */
  reason: string;
  /** sha256:<64hex> over the declassified value's bytes. Guessable for short values,
   *  which is why the whole record is committed with a salt. */
  value_hash: string;
  /** RFC 3339 UTC time of the declassification. */
  declassified_at: string;
};
```

Keys are absent, never `null`, when they do not apply.

**Salts.** `sources_commit` and every `record_commit` MUST use a fresh ≥128-bit salt per commit per receipt. A reused salt would let `sources_commit` link receipts by sender. The issuer keeps the salts and plaintext in an owner-revealable reveal map; the reveal is personal data and is covered by the issuer's erasure path (as in `screening/v1.md` §4). Erasing it leaves the signed receipt valid and non-attributable.

**Issuer obligations (asserted, not enforceable by a verifier).** An issuer MUST mint at most one AFR per action receipt, MUST mint it only after the action receipt exists, and only when F1 holds; it MUST NOT mint an AFR with empty classes to signal "clean". A verifier sees a breach of the first two only partially and only within its own corpus (`flow.action.multiple`, `flow.action.before_action`); the reference issuer kit enforces them for its own callers by deriving `prev` and `iss` from the action receipt it is given.

### Rules

Body rules live in the base verifier (`verifyFlowBody`) and are repeated by the single profile validator. Error codes are prefixed `flow.`.

| # | Rule | Error code |
|---|---|---|
| F1 | **No clean state.** `untrusted_classes` MUST be non-empty. An AFR exists only when labelled untrusted data was recorded. | `flow.classes.empty` |
| F2 | every class matches the class pattern; array sorted and unique | `flow.classes.invalid` |
| F3 | `sources_commit`, every `record_commit` and any `approval_ref` match `sha256:<64hex>` | `flow.commit.malformed`, `flow.approval_ref.invalid` |
| F4 | each `path` matches the path grammar and is ≤128 chars | `flow.path.invalid` |
| F5 | body is a plain object; `profile === "flow.input"`; no keys other than those in `AFRBody` (including `field_root`) at the top level or in `declassifications` entries, so plaintext data cannot ride along; `declassifications` is an array | `body.not_object`, `flow.profile.unknown`, `flow.body.unknown_field`, `flow.declassifications.not_array` |
| F6 | envelope: `prev` is a non-null `sha256:<64hex>`; `subject` null; `kind = decision`; `credentialStatus` absent; policy block all-null or all-set, with `policy_uri` an `https:` URI, `policy_hash` `sha256:<64hex>` and `policy_version = "1"` | `flow.prev.missing`, `flow.prev.malformed`, `subject_must_be_null` (envelope), `flow.kind.not_decision`, `flow.status.present`, `flow.policy.invalid` |

### Policy identification

Reproducibility requires a normal form. The normalized policy is a JSON object `{ "verbs": { "<verb>": { "privileged": [<path>...], "allow_untrusted": <bool> } } }` with verbs sorted, paths sorted, each path in grammar form with `.1`-style segments rewritten to `[1]`, and `"*"` written as the single path `"*"`. `policy_hash` is `sha256:` over its RFC 8785 canonical JSON; `policy_version` is the normal-form version, `"1"`. The issuer MUST publish the normalized policy at `policy_uri`; a hash with no published policy is not allowed (an unsalted hash of a small policy is guessable and only links receipts). Producing it is issuer-side work and not part of this RFC.

### Verification

**Single receipt.** Signature, canonicalisation, inclusion, F1–F6. `valid: true` is "well-formed and internally consistent", never "authorised", "safe" or "injection-free". A stateless verifier cannot confirm that the policy at `policy_uri` was the one enforced, that labelling covered every input channel, that `approval_ref` exists, or that `prev` names a real action.

**Pair composition** (a verifier holding or resolving both receipts):

| Check | Result on failure |
|---|---|
| `prev` resolves (by leaf, §Pointer conventions) to an `ar.action.v1` receipt in the verifier's corpus | warning `flow.action.unresolved`; the AFR stays valid on its own |
| AFR `iss` equals the action's `iss` | error `flow.action.issuer_mismatch` |
| AFR issuance time ≥ action issuance time, comparing parsed `iat` instants, or `iat_ms` when both receipts carry it. Both values are issuer-asserted, so this checks self-consistency only; when both are anchored, a verifier MAY also compare `anchor.log_time` as advisory evidence of order | error `flow.action.before_action` |
| at most one valid same-issuer AFR points at one action | warning `flow.action.multiple` |

**Rendering rule.** Verifier UIs (including `verify.dekimu.com`) show an action receipt's input provenance as exactly one of these:

| Outcome | Shown with the action |
|---|---|
| no AFR found, or the verifier could not search | "Input provenance not recorded." |
| exactly one AFR, same issuer, no pair error | "The issuer recorded labelled untrusted input: <classes>. <n> declassification(s)." with a link to each `approval_ref`. Classes outside the renderer vocabulary display as "other". |
| `flow.action.multiple` (all same-issuer, no other error) | the recorded text for each AFR, plus the notice "The issuer recorded more than one input-provenance receipt for this action." |
| any pair error (`issuer_mismatch`, `before_action`) or the AFR fails single-receipt verification | "Input provenance not recorded." plus a separate notice naming the error. The AFR's content is never shown as the action's provenance. |

"Not recorded" MUST NOT be rendered as a clean, passed or green indicator, and MUST NOT say "no untrusted input". An AFR viewed on its own whose `prev` is unresolved is rendered as "Input provenance for an action receipt not available to this verifier."

Every surface MUST present: *"This records which labelled untrusted inputs the issuer's harness tracked into this action, and which were declassified. Unlabelled influence is not recorded. It is not a statement that the action was safe."*

### Test vectors

Single-receipt vectors use the existing format in `conformance/README.md` (one `receipt`, one `issuer_public_key`, `expected_result` or `expected_error`), filed as `conformance/valid/flow-*.json` and `conformance/invalid/flow-*.json`. No existing vector changes.

Pair vectors need a new format, proposed here and added to `conformance/README.md` on acceptance: `conformance/pairs/flow-*.json` with `{ "description", "receipts": [<action>, <afr>, ...], "issuer_public_keys": {<iss>: <key>}, "expected": { "errors": [...], "warnings": [...], "rendering": "<outcome row from §Verification>" } }`.

- **valid:** one class, no declassifications; several classes; declassification with and without `approval_ref`; with and without the policy block.
- **invalid (single receipt):** one per error code in F1–F6, plus an empty `untrusted_classes`, unsorted and duplicated classes, a `null` member value, an unknown top-level key, an unknown key inside a declassification entry, a path containing `@`, `prev: null`, `prev` with uppercase hex, a policy block with only `policy_hash` set, an `http:` `policy_uri`.
- **pair vectors** (action + AFR): matching pair; issuer mismatch; AFR `iat` before action `iat`; equal `iat` seconds with `iat_ms` ordering decisive; two AFRs for one action; unresolved `prev`; `prev` computed over the bare `envelope.id` instead of the `claimId` (MUST NOT resolve); `prev` set to the action's `anchor.tree_head_root` from a tree of more than one leaf (MUST NOT resolve).
- **`field_root`:** dropping a body member changes `field_root`.

## Options considered for where this lives

1. **Additive optional field on `ar.action.v1`** (revision 1). Precedent: `delegation_chain` and `agent_id` were added after the freeze under `action/v1.md` §7; the field sits next to the effect it describes. Cost: amends a frozen public spec; the honesty boundary lives in a new section of that spec; verifiers not yet checked against unknown body members (the `aiact.art12` profile validator, third-party verifiers) are exposed.
2. **Sibling receipt chained to the action with `prev`.** Chosen. Sub-choice AGR `guard.flow` profile vs new family settled above in favour of a new family.
3. **`ar.trace.v2` span attributes.** Rejected for the summary: trace is per-run provenance and DISTINCT from AActR by design; good home for per-span detail only.
4. **Extend `caveats_consumed`.** Rejected: caveats bound authority and are rejected without `credential_id`; data provenance is not authority and applies to mandate-less automation.

**Steward decision (2026-12-02): Option 2.** Reasons: (a) the main risk of this data is false assurance, and a receipt of its own states its honesty boundary in its own text, as AScR did, instead of a new section inside a frozen spec; (b) no frozen public spec is amended, so verifiers not yet checked against unknown body members are not exposed; (c) the cost, two receipts per action, is carried by verifier UIs, which render a chained pair together.

## Backward Compatibility

No existing claim type changes. `ar.action.v1` receipts and verifiers are untouched: AFR points at the action, the action never points at AFR. Verifiers that do not know `ar.flow.v1` reject it as an unknown claim type, which is the existing behaviour for any new family. No change to the envelope wire format; the envelope package needs registration entries (below).

**Prerequisite, separate editorial PR (not part of this RFC).** `action/v1.md` has drifted from the code: two undocumented body members (`aiact_art12`, `non_revocation_proof`), a second profile (`aiact.art12`) while §5 says "One profile", §3 calls `field_root` a "selective-disclosure root" where the code computes a whole-body leaf hash, and §2.2 equates `tree_head_root` with the claimId leaf hash (the same sentence appears in other family specs). Under Option 2 AFR no longer depends on these sections technically, but it cites `action/v1.md` §2.2 and AActR's profile list, and pair renderers read AActR receipts, so the drift fix should land first as its own editorial PR.

**Changes required on acceptance (none made by this RFC):**
- `registry.md`: new row `ar.flow.v1`.
- Reference envelope: `ar.flow.v1` added to the known claim types (the verify pipeline rejects unknown types as `schema_invalid:claim_type`) and to the policy-field table (unknown types fail as `unknown_claim_type`), with the all-or-none policy rule from F6.
- `family-consistency.md` §1 chip 23 (proposed; assigned by Stewards). Existing drift noted while checking: the §1 table and `registry.md` stop at chip 21 / have no `ar.screening.v1` row, while `screening/v1.md` §7 and the reference implementation place AScR at chip 22. That drift is fixed separately, before AFR's rows are added; §2 TSA OPTIONAL (upgrade path `free`), §3 subject must-be-null, §4 Status-List non-consumer, §5 packages `@dekimuhq/flow` (verifier + `./issue`) + `@dekimuhq/flow-profiles`, depending on `@dekimuhq/anchors-envelope` only, §6 test floor ≥99; §8.1 `continuity: false`, like the other later members; §10 and §11 do not apply.
- `CROSS-REFERENCES.md`: an AFR row stating the annotation-link exemption (§Pointer conventions). §1 is headed "same claim_type", but already lists cross-type links within one family (`ar.withdrawal.v1` → `ar.consent.v1`), and AGR, AgTR and AActR use `prev` across families as optional bookkeeping with no row. AFR's REQUIRED cross-family `prev` makes that gap load-bearing, so the header needs a sentence on cross-family annotation links.

## Security Considerations

- **False assurance** is the main risk and is addressed structurally by F1 (no clean state), the issuer obligation not to mint empty AFRs, and the rendering rule (absence = "not recorded"). Spec and marketing text must say "records which labelled untrusted inputs fed an action and which were declassified"; never "proves no injection", "secure" or "compliant".
- **Withholding.** An issuer can mint an action receipt and not mint the AFR; under revision 1 it could equally omit the field. **Option 2 adds presenter withholding:** in revision 1 the field sat inside the signed action, so anyone holding the action saw it; now any party presenting the action (not only the issuer) can hand it over without its AFR, and a verifier without access to the anchor log cannot tell. This is an accepted cost of Option 2, and the reason absence renders as "not recorded" and never as a negative.
- **Issuer-asserted.** An issuer can lie, mislabel, or fail to label. Same trust model as the mandate fields.
- **Third-party attachment.** Anyone can mint an AFR whose `prev` names someone else's action. The `iss` equality check in pair composition prevents a renderer from presenting it as the action issuer's statement.
- **Privacy.** Source identifiers and declassification records are committed with fresh salts. `untrusted_classes` is a low-cardinality token; `path` is a policy string constrained by grammar (never a walked data path, no `@`, no whitespace). `record_commit` covers a record containing a hash of the declassified value, guessable for short values, hence salted. `prev` reveals which action the AFR belongs to, which is its purpose; it carries no more than the action's public leaf.
- **Linkability.** The existence of an AFR tells a log reader that the action consumed labelled untrusted input. `policy_hash` is stable across receipts for one issuer and links receipts to a policy version; accepted because the policy is published.
- **Declassification is the weak point by design.** The receipt shows that a human or policy let a labelled value through; it does not say that was wise.

## Implementation Notes

Rollout if accepted: (1) `action/v1.md` editorial drift fix and the AScR chip/registry drift fix (separate PRs); (2) `flow/v1.md` + vectors (single-receipt and the new pair format) + registry, family-consistency and CROSS-REFERENCES rows; (3) `@dekimuhq/flow` + `flow-profiles` with `verifyFlowBody`, a pair composer, and `mintFlowV1` (which takes the action receipt and derives `prev` and `iss` from it, so the reference kit cannot produce a mismatched pair); envelope registration entries. Issuer-side work (a harness that exports the labels a call consumed, including those in declassification records, and a policy normalizer) and verifier UI rendering follow and are not specified here.

## Open questions for Stewards

1. **`prev` vs a body reference.** This revision keeps the Steward-specified `prev` (leaf hash) and exempts it from generic chain semantics. The alternative is `prev: null` plus a body field `action_id` (the action's envelope id), following the `CROSS-REFERENCES.md` §2 cross-family-ref pattern. That fits the existing resolve-by-id hook and the "§1 = successor chain" model with no exemption, but the link is then outside the envelope field the decision named. Recommendation: the body reference, if Stewards are willing to revisit that detail; the rest of this RFC is unchanged either way.
2. **Chip 23**, after the AScR chip 22 drift is fixed.

## Review log

- **Revision 1, adversarial review 2026-11-27** (fresh context): 1 blocker, 6 serious, 1 minor, verdict revise-then-draft. All eight addressed in revision 1: clean state dropped; issuer label-collection gap named; AGR/AScR precedent added; rules moved to the base verifier; closed enum and `tracked` removed; `policy_hash` renamed, normalized, published; `path` grammar and per-commit salt freshness added; `approval_ref` aligned with `oversight_ref`.
- **Revision 2, 2026-12-02.** Steward chose Option 2. Wire format moved to `ar.flow.v1`; `ar.action.v1` amendments (§4.9 text, `verifyActionBody` rules, `mintActionV2`) deleted; `flow_policy` replaced by the envelope policy block; error codes, vectors and rendering redone for a receipt pair; withholding and third-party attachment added to Security Considerations. **Family consistency checked by hand** against `family-consistency.md` (§1 chip, §2 TSA, §3 subject, §4 Status List, §5 packages, §6 test floor, §8.1 continuity, §10/§11), `registry.md` (`ar.flow` unused) and `CROSS-REFERENCES.md` (same-claim-type `prev` gap, above). No family table is changed by this revision, so the `anchors-invariant-check` workflow was not run; it runs with step (2) of the rollout.
- **Revision 2, adversarial review 2026-12-02** (fresh context, against the spec files and the reference implementation): 1 blocker, 7 serious, 4 minor, verdict revise. All twelve addressed: `prev` defined as the claimId leaf hash and distinguished from `anchor.tree_head_root`; pointer conventions stated and the generic chain-walk exemption written; envelope registration entries added to acceptance changes; private-implementation references removed and the declassification record defined here; rendering table covers every pair outcome; pair-vector format proposed; obligations restated as asserted and presenter withholding added; `iat` comparison specified; AGR quotes corrected; AScR chip drift noted and chip 23 proposed; class rendering, non-PII wording and `field_root` aligned.

## References

- `action/v1.md` §2.2, §4.4–4.6, §5, §6, §7; `guard/v1.md` §1, §2.1, §3, §5; `screening/v1.md` §1.1, §4, §6; `trace/v1.md` §2.1; `family-consistency.md` §1–§8; `CROSS-REFERENCES.md` §1; `action/aiact-art12-mapping.md` (`oversight_ref`)
- Debenedetti et al., *Defeating Prompt Injections by Design* (CaMeL), 2025: inspiration for the guard, not implemented by it
