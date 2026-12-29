# Anchored Retention Receipts (ARR)

Wire types: `ar.erasure.v1`, `ar.expiry.v1`, `ar.hold.v1`, `ar.anonymization.v1`, `ar.archive.v1`, `ar.batch.v1`

Records the full data-retention lifecycle: scheduled deletion, legal holds, anonymization, archival, and batch processing. Designed for GDPR Art. 5(1)(e), Art. 17, and Art. 12(3) compliance.

## Reference Implementation

- Verifier: [`@dekimuhq/arr-verifier`](https://github.com/dekimuhq/arr-verifier)
- Issuer kit: [`@dekimuhq/arr-issuer-kit`](https://github.com/dekimuhq/arr-issuer-kit)
- Profiles: [`@dekimuhq/arr-profiles`](https://github.com/dekimuhq/arr-profiles)

## Status

Spec: [v1.md](v1.md) — body and wire format.
Reference implementation: shipped (v0.5.x on GitHub Packages).
