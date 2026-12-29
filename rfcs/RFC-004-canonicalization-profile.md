# RFC-004: Canonicalization profile (JCS-NFC) and refusal of non-NFC input

**Authors:** Dekimu
**Status:** Under Review
**Created:** 2026-12-29
**Target version:** v1.x (envelope)

---

## Motivation

The envelope canonicalization is often described as RFC 8785 (JSON Canonicalization Scheme). It is not exactly that. The [envelope specification](../envelope/README.md) lists the differences, but they have no name and no vectors of their own, so an implementer who plugs in an RFC 8785 library gets different bytes for some inputs.

One difference also has a security cost. Strings are normalised to Unicode NFC before signing. A signed string can therefore be replaced by its decomposed (NFD) form, byte-different and still carrying a valid signature. A consumer that compares, hashes or indexes the received bytes sees a different value from the one the issuer signed.

This RFC names the existing algorithm, keeps its output unchanged, and refuses the inputs on which "what was received" and "what was signed" can differ.

## Proposed Changes

### Wire format

No field is added, removed or changed. No accepted input changes its canonical bytes.

The algorithm in the envelope specification is named **JCS-NFC**: RFC 8785, with these differences, all of them permanent.

1. Every object key and string value is normalised to Unicode NFC.
2. Object keys that are array indices (`"0"` to `"4294967294"`, no leading zeros) come first, in numeric order. All other keys follow in UTF-16 code-unit order. For the keys `"a"`, `"10"`, `"2"`, JCS-NFC orders `2, 10, a`; RFC 8785 orders `10, 2, a`.
3. Keys are ordered **before** they are normalised.
4. A `__proto__` key, and two keys that are equal after NFC, are rejected.

A change to any of these is a new algorithm and needs a new name and a discriminator on the receipt.

### Verification

A new check runs over the signed view of the receipt (after the zeroed and excluded fields are applied), before the signature is checked. Fields outside the signature are not covered by it.

It applies to envelope receipts whose signed `iat` is at or after the **cutover instant**, and to status list credentials issued at or after it. The cutover instant is a fixed UTC time written into the envelope specification when this RFC is accepted; it is not earlier than the first release of the reference implementation that enforces it.

| Input in the signed view | Reason code |
|---|---|
| An object key or string value that is not in NFC | `canonical_non_nfc` |
| Two keys of one object that are equal after NFC | `canonical_key_collision` |
| A key or string value holding a lone UTF-16 surrogate | `canonical_invalid_unicode` |

A refusal MUST be reported with its own reason code, not as a signature failure. Receipts with an earlier `iat` keep their current verdict.

A verifier that receives a receipt as JSON text MUST reject an object with a duplicate key, with reason `duplicate_key`. This applies whatever the `iat`, because a parser that keeps one of the two values decides the content silently.

### Issuer

An issuer MUST NOT sign input that the table above would refuse, whatever the `iat`. An issuer that accepts text from users normalises it to NFC **before** building the receipt, so that the stored receipt and the signed bytes agree.

## Backward Compatibility

- Canonical bytes are unchanged for every input that is accepted, so existing signatures stay valid.
- Receipts issued before the cutover verify unchanged, including any that hold non-NFC text. Third parties may have issued receipts that cannot be inventoried, which is why the refusal is gated on `iat` rather than applied to everything. The stored records of the reference issuer were scanned on 2026-12-29 and hold none of the refused inputs.
- The one exception is duplicate keys in JSON text, refused for every receipt. Those records were not measured, because the stores keep parsed values. A canonical serializer does not emit duplicate keys.
- An issuer that signs non-NFC text today will get an error at sign time after upgrading.

## Security Considerations

- **Closed for receipts after the cutover:** substituting a canonically equivalent string under an unchanged signature.
- **Still open for earlier receipts:** consumers that compare or index string values from them SHOULD normalise to NFC first.
- **The gate cannot be moved by a holder**, because `iat` is signed. An issuer can backdate its own receipt, which affects only the strictness applied to that issuer's text.
- **Lone surrogates** have no interoperable encoding; implementations in other languages may reject or replace them.

## Test Vectors

To ship with the implementation, under `conformance/`:

- key order with array-index keys (the `2, 10, a` case), marked as differing from RFC 8785;
- keys whose order changes under NFC, showing that ordering precedes normalisation;
- one refusal per reason code, signed with a key in the vector set, after the cutover;
- the same non-NFC input with an `iat` before the cutover, which verifies;
- duplicate keys in JSON text;
- a comparison with an RFC 8785 implementation in which the only differences are NFC and array-index order.

Any existing vector that is labelled plain RFC 8785 but depends on these differences is relabelled JCS-NFC.

## Implementation Notes

- The check is a separate step in the sign and verify pipelines, not part of the canonicalization function, which is also used on data that is not a signed receipt.
- Every copy of the canonicalizer in the reference implementation and its verifiers changes in one release.
- Formats that specify plain RFC 8785 are not affected by this RFC.

## Open questions

1. Should non-NFC string **values** be refused, or only keys? This draft refuses both, because a value is where the substitution matters.
2. Is `iat` the right gate, or should the envelope carry an explicit canonicalization discriminator?

## References

- [RFC 8785: JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785)
- [Unicode Standard Annex #15: Unicode Normalization Forms](https://www.unicode.org/reports/tr15/)
- [Envelope specification](../envelope/README.md)
- [GHSA-7fmr-ffc2-3x9c](https://github.com/dekimuhq/anchors/security/advisories/GHSA-7fmr-ffc2-3x9c), which added the two rejections in rule 4
