# Anchored Receipts — Envelope Wire Format

The shared envelope is the outer structure wrapping every Anchored Receipt. Member-specific content lives in the `body` field; the envelope handles signing, anchoring, timestamping, and status.

## Versions

### v=1 (legacy)

Single-protocol shape. All existing v1 receipts verify byte-equal. No v1 paths are modified by v2's introduction.

### v=2 (current)

Shared envelope discriminated by `claim_type`. Reference implementation: [`@dekimuhq/anchors-envelope`](https://github.com/dekimuhq/anchors/tree/main/envelope).

#### Top-level fields

These are all the top-level fields. A verifier MUST reject a receipt that carries any other (`unknown_field:<name>`). Member-specific content, including ACR's `field_root`, lives inside `body`.

- **Presence.** `required` is an issuer obligation: an issuer MUST emit the field, with `null` where the type allows it. `optional` fields may be left out. For a signed field, absent and `null` produce different signed bytes, so a verifier must not add or drop fields.
- **Signature.** How the field enters the bytes that are signed (see [Pre-signature object](#pre-signature-object)).
- **Since / Status.** The envelope revision that introduced the field. `draft` fields are described here for interoperability and are not yet normative. A verifier that does not implement them MUST NOT ignore a `sig_alg` or `sig_min_alg` other than `ed25519`: it MUST reject that receipt.

| Field | Type | Presence | Signature | Since | Status | Description |
|-------|------|----------|-----------|-------|--------|-------------|
| `v` | `2` | required | signed | 1.1 | normative | Envelope version discriminator |
| `id` | `string` | required | signed | 1.1 | normative | Receipt identifier (ULID, Crockford Base32) |
| `claim_type` | `string` | required | signed | 1.1 | normative | Registered discriminator (`ar.<noun>.v<N>`) |
| `iss` | `string` | required | signed | 1.1 | normative | Issuer identifier (DID or key identifier) |
| `iss_key` | `string` | required | signed | 1.1 | normative | Issuer public key, `<alg>:<base64url raw key>` |
| `subject` | `string \| null` | required | signed | 1.1 | normative | Subject identifier; per-member presence rules apply |
| `iat` | `string` | required | signed | 1.1 | normative | Issuance time, ISO 8601 UTC |
| `exp` | `string \| null` | required | signed | 1.1 | normative | Expiry time, ISO 8601 UTC, or `null` |
| `prev` | `string \| null` | required | signed | 1.1 | normative | Link to a predecessor receipt, or `null`; the member spec defines its form |
| `body` | `object` | required | signed | 1.1 | normative | Member-specific payload |
| `policy_uri` | `string \| null` | required | signed | 1.1 | normative | Applicable policy document (see [Policy fields](#policy-fields)) |
| `policy_hash` | `string \| null` | required | signed | 1.1 | normative | Hash of that policy document |
| `policy_version` | `string \| null` | required | signed | 1.1 | normative | Version of that policy document |
| `tsa` | `object \| null` | required | zeroed | 1.1 | normative | RFC 3161 timestamp evidence |
| `credentialStatus` | `object \| null` | required | signed | 1.1 | normative | Status List 2021 revocation pointer; some members require `null` |
| `anchor` | `object` | required | zeroed | 1.1 | normative | Anchor-log inclusion proof and tree head |
| `sig` | `string` | required | zeroed | 1.1 | normative | Issuer signature, base64url without padding |
| `countersig` | `string \| null` | required | zeroed | 1.1 | normative | Second-party signature, or `null` ([family-consistency.md](../family-consistency.md)) |
| `suspensionStatus` | `object \| null` | optional | signed | 1.2 | normative | Status List 2021 suspension pointer |
| `iat_ms` | `number` | optional | signed | 1.2 | normative | `iat` in Unix milliseconds; if present it MUST match `iat` |
| `kind` | `string \| null` | optional | signed | 1.2 | normative | `observation`, `decision` or `null` |
| `cause` | `string \| null` | optional | signed | 1.2 | normative | Issuance trigger (closed, additive-only enum) |
| `predicate` | `object \| null` | optional | signed | 1.2 | normative | JSON Logic condition from the allowed operator set, which MUST evaluate to `true`; forbidden on `ar.provenance.v1` and `ar.batch.v1`. Evaluated against the pre-signature object, never the received envelope |
| `countersig_key` | `string \| null` | optional | signed | 1.2 | normative | Key allowed to countersign, `<alg>:<base64url raw key>` |
| `sig_alg` | `string` | optional | signed | 1.3 | draft | Algorithm of `sig`; absent means `ed25519` ([RFC-001](../rfcs/RFC-001-sig-alg-discriminator.md)) |
| `sig2` | `string \| null` | optional | excluded | 1.3 | draft | Second (hybrid) signature over the same bytes as `sig` |
| `sig2_alg` | `string \| null` | optional | signed | 1.3 | draft | Algorithm of `sig2` |
| `sig2_key` | `string \| null` | optional | signed | 1.3 | draft | Public key for `sig2` |
| `sig_min_alg` | `string \| null` | optional | signed | 1.3 | draft | Weakest signature algorithm a verifier may accept for this receipt |
| `incl` | `object` | optional | excluded | 1.4 | draft | Transparency-log inclusion block, attached after signing |

`cause` values: `manual`, `scheduled`, `event`, `api`, `regulatory_request`, `rectification`, `erasure_request`, `portability_request`, `objection`, `automated_decision_review`, `breach`, `review_cycle`, `material_change`.

#### Policy fields

`policy_uri`, `policy_hash` and `policy_version` are checked together, by `claim_type`:

| Rule | Claim types |
|------|-------------|
| forbidden | `ar.provenance.v1` |
| all three required, `policy_hash` as `sha256:<hex>` | `ar.consent.v1`, `ar.modification.v1`, `ar.withdrawal.v1`, `ar.erasure.v1`, `ar.expiry.v1`, `ar.hold.v1`, `ar.anonymization.v1`, `ar.archive.v1`, `ar.delegation.v1`, `ar.transfer.v1`, `ar.purpose.v1`, `ar.attestation.v1`, `ar.lineage.v1`, `ar.notice.v1`, `ar.breach.v1`, `ar.subject_rights.v1`, `ar.impact.v1`, `ar.tokenization.v1`, `ar.action.v1` |
| optional | `ar.evaluation.v1`, `ar.quality.v1`, `ar.guard.v1`, `ar.grounding.v1`, `ar.trace.v1`, `ar.trace.v2`, `ar.redaction.v1`, `ar.compliance.v1`, `ar.screening.v1` |
| not checked at envelope level (per item, in `body`) | `ar.batch.v1` |

#### Pre-signature object

The signature covers the canonical form of the receipt after these changes:

- **zeroed** fields are set to `null` (added as `null` if absent);
- **excluded** fields are removed;
- every other field present on the receipt is kept as it is.

## Cryptographic Primitives

- **Canonicalization:** RFC 8785 (JSON Canonicalization Scheme), with the differences below, which signers and verifiers MUST reproduce:
  - every string value and object key is normalised to Unicode NFC. Keys are ordered before they are normalised, so issuers SHOULD send text that is already NFC;
  - keys that are array indices (`"0"` to `"4294967294"`, no leading zeros) come first, in numeric order. All other keys follow in UTF-16 code-unit order;
  - a `__proto__` key, two keys that are equal after NFC, `undefined` and non-finite numbers are rejected.
- **Signature:** Ed25519 over `UTF-8(canonicalize(preSignatureObject))`, base64url-encoded (no padding).
- **Anchoring:** Daily Merkle root (RFC 6962 leaf/node prefixing). Ed25519-signed root envelope.
- **Hashing:** SHA-256 only (`node:crypto`). No third-party crypto dependencies.

## Verifier Dispatch

Verifiers auto-dispatch on the `v` field. Callers do not specify a version. A v=1 receipt is handled by the legacy path; v=2 receipts route to the `claim_type`-specific verifier.

## Cross-Family Invariants

See [family-consistency.md](../family-consistency.md) for chip assignments, TSA upgrade paths, subject presence rules, and package version coordination.
