# Anchored Receipts — Specification

Specification documents for the **Anchored Receipts** protocol family — **22 families, 30 `claim_type` discriminators**: **14 locked core** signed, Merkle-anchored receipt formats for provenance, consent, retention, lineage, and compliance events, plus six **agent-era** receipt types (action, quality, guard, grounding, trace, redaction) the **compliance-bundle** family (`ar.compliance.v1`), and the **list-screening** family (`ar.screening.v1`). The authoritative count is the [registry](registry.md).

**Spec licence:** CC0 1.0 Universal (public domain). Use it, fork it, embed it.
**Reference implementations:** Apache 2.0, under [`dekimuhq`](https://github.com/dekimuhq) on GitHub.

## Family Members

### Locked core families (14)

| Acronym | Wire type | Name | Spec status |
|---------|-----------|------|-------------|
| APR | `ar.provenance.v1` | Agent Provenance Receipts | [Full spec](apr/v1.md) |
| ACR | `ar.consent.v1` / `ar.withdrawal.v1` / `ar.modification.v1` | Anchored Consent Receipts | [Full spec](acr/v1.md) |
| ARR | `ar.erasure.v1` / `ar.expiry.v1` / `ar.hold.v1` / `ar.anonymization.v1` / `ar.archive.v1` / `ar.batch.v1` | Anchored Retention Receipts | [Full spec](arr/v1.md) |
| ALR | `ar.lineage.v1` | Anchored Lineage Receipts | [Full spec](alr/v1.md) |
| ANR | `ar.notice.v1` | Anchored Notice Receipts | [Full spec](anr/v1.md) |
| ASR | `ar.subject_rights.v1` | Anchored Subject-Rights Receipts | [Full spec](asr/v1.md) |
| ABR | `ar.breach.v1` | Anchored Breach Receipts | [Full spec](abr/v1.md) |
| AIR | `ar.impact.v1` | Anchored Impact Receipts | [Full spec](air/v1.md) |
| ATR | `ar.transfer.v1` | Anchored Transfer Receipts | [Full spec](atr/v1.md) |
| APuR | `ar.purpose.v1` | Anchored Purpose Receipts | [Full spec](apur/v1.md) |
| AER | `ar.evaluation.v1` | Anchored Evaluation Receipts | [Full spec](aer/v1.md) |
| AAR | `ar.attestation.v1` | Anchored Attestation Receipts | [Full spec](aar/v1.md) |
| ADR | `ar.delegation.v1` | Anchored Delegation Receipts | [Placeholder](adr/) |
| ATokR | `ar.tokenization.v1` | Anchored Tokenization Receipts | [Full spec](atokr/v1.md) |

### Agent-era receipt types

Receipt formats for autonomous-agent and AI-pipeline events. They share the same `ar.<noun>.v<N>` wire form and envelope as the locked core.

| Acronym | Wire type | Name | Spec status |
|---------|-----------|------|-------------|
| AActR | `ar.action.v1` | Anchored Action Receipts | [Full spec](action/v1.md) |
| AQR | `ar.quality.v1` | Anchored Quality Receipts | [Full spec](quality/v1.md) |
| AGR | `ar.guard.v1` | Anchored Guard Verdicts | [Full spec](guard/v1.md) |
| AGrR | `ar.grounding.v1` | Anchored Grounding Receipts | [Full spec](grounding/v1.md) |
| AgTR | `ar.trace.v1` / `ar.trace.v2` | Anchored Agent-Trace Receipts | [v1 flat](trace/v1.md) · [v2 span tree](trace/v2.md) |
| APIIR | `ar.redaction.v1` | Anchored PII-Redaction Receipts | [Full spec](redaction/v1.md) |

### Compliance-bundle family (1)

Workspace-level evidence assembly. Same `ar.<noun>.v<N>` wire form and envelope; the only family whose body is about other receipts.

| Acronym | Wire type | Name | Spec status |
|---------|-----------|------|-------------|
| ACBR | `ar.compliance.v1` | Anchored Compliance Bundle Receipts | [Full spec](compliance/v1.md) |
| AScR | `ar.screening.v1` | Anchored Screening Receipts | [Spec](screening/v1.md) |

### Companion receipt specs (not `ar.*` families)

Standalone, by-value signed receipts that compose with the family but carry no `claim_type`, no envelope, and no chip.

| Wire kinds | Name | Spec status |
|------------|------|-------------|
| `forget.roster.v1` / `forget.destruction.v1` / `forget.model-disposition.v1` | Proof of Forgetting — checkable GDPR Art. 17 erasure (signed destruction receipt + Merkle non-inclusion against a signed roster, optional model-dimension disposition) | [Full spec](forget/SPEC.md) |

## Cross-Family Documents

- [Registry](registry.md) — canonical `claim_type` discriminator registry
- [Family Consistency](family-consistency.md) — cross-family invariants (chip assignments, TSA upgrade paths, subject presence, package versions)
- [Envelope](envelope/) — shared wire format (v1 + v2)
- [AActR ↔ EU AI Act Art. 12/19/26 field mapping](action/aiact-art12-mapping.md) — field-level correspondence, not a conformity assessment

## Wire Format

All members use canonical `ar.<noun>.v<N>` form (e.g., `ar.provenance.v1`, `ar.consent.v1`). The `ar.` namespace identifies the family at the wire level; member acronyms (APR, ACR, ARR, etc.) are documentation shorthand only.

New fields are additive and optional. Breaking changes require a new `v<N+1>` discriminator.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose spec changes, the DCO requirement, and the v1 stability rule.

## Governance

See [GOVERNANCE.md](GOVERNANCE.md) for decision-making, the Steward role, and the amendment process.

## Security

To report a vulnerability in the spec or any reference implementation, see [SECURITY.md](SECURITY.md).

## License

All specification documents in this repository are released under [CC0 1.0 Universal](LICENSE).
Reference implementations are licensed separately under Apache 2.0.

## Learn more

- **Verify a receipt live:** [verify.dekimu.com](https://verify.dekimu.com)
- **MCP server (mint & verify receipts):** [dekimu-mcp](https://github.com/dekimuhq/dekimu-mcp)
- **Policy for agent actions:** [agents-txt](https://github.com/dekimuhq/agents-txt)

## Part of the Dekimu ecosystem

Built and maintained by [Dekimu](https://dekimu.com). The Dekimu ecosystem — [Dekimu Hub](https://app.dekimu.com) and the public verifier at [verify.dekimu.com](https://verify.dekimu.com) — is the reference implementation for this project. Sibling projects: [dekimu-mcp](https://github.com/dekimuhq/dekimu-mcp) · [agents.txt](https://github.com/dekimuhq/agents-txt) · [regulation-as-code](https://github.com/dekimuhq/regulation-as-code) · [claude-memory](https://github.com/dekimuhq/claude-memory). All of them: https://dekimu.com/open-source.
