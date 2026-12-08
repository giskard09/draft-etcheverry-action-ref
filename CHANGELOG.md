# Changelog

## draft-etcheverry-action-ref-06 (pending)

Moved here from the unsubmitted -05 of 2026-10-23 (commits 902a2a0, 122a9e8, 74d8a0d, kept on branch
`rev-06-pending`), which this -05 supersedes:

- 2026-10-23 — Section 11 (Implementation Status): renamed AgentOracle to Tanilo in the three prose
  references (the conformance-set path `examples/conformance/agentoracle-v1/` is left unchanged, per
  TKCollective). Split the combined SafeAgent/TKCollective bullet in two: SafeAgent's "production
  trails since June 2026" claim is unchanged; the Tanilo/AgentTrust entry drops that phrase and
  instead points to TKCollective's own disclosure (tanilo.io/trust) for the verification limits on
  some historical receipts, so the entry doesn't imply more than TKCollective's own cited evidence
  supports.
- Requested by TKCollective (giskard09/draft-etcheverry-action-ref#11); for the authors to accept,
  change or drop.

## draft-etcheverry-action-ref-05

- 2026-12-08 — Based on -04 as submitted; supersedes the unsubmitted -05 of 2026-10-23, whose changes move to -06.
- New Security Considerations subsection, Algorithm Fields Are Not Committed: `hash_algo` and `preimage_format`
  are not committed by action_ref; a verifier selects the derivation from the action_ref string, must not report
  a receipt as verified when those fields name another hash function or serialization, and must not recompute
  with the declared values. Carried from argentum-core docs/spec/action-ref.md at 6066005 (merge of #217).
- Canonical Receipt Envelope, Required Fields: the `hash_algo` description no longer says that a switch of hash
  function is handled by that field. The `preimage_format` description says the field names the serialization for a reader
  and does not select it.
- Replay Attack Surface: corrected the description of signing-trust-ref-v1, which commits to action_ref and the
  signer, not to the full receipt envelope. The closing paragraph no longer claims complete replay
  resistance: the two fields narrow a replay to the same authorization decision and signer; the other envelope fields
  need a signature or hash over the envelope, which this document does not define.
- New Security Considerations subsection, Post-Quantum Considerations (from the same source). It adds no
  requirement. The bullet on anchored values applies to the on-chain anchor of Section 10.1; a SCITT receipt
  substituted under Section 10 is a signed inclusion proof and falls under "What this document does not cover".
- New Appendix C, Changes since -04. No change to the derivation, the preimage fields, the test vectors or
  Implementation Status. No test vector exercises Section 9.5 in this revision.

## draft-etcheverry-action-ref-04 (proposed)

- 2026-10-23 - Section 10 cites SCITT as RFC 9943 and COSE Receipts as RFC 9942 (both published June 2026); the
  architecture draft reference is replaced. The pointer "the on-chain anchor described in Section 6" (Section 6 is
  Scope Conventions) now points to a new informative subsection, On-chain Anchoring, which states the AnchorRegistry
  interface and how an anchor is checked offline. Hardware-backed endorsement is attributed to Transparency Service
  profiles (CCF), not to the SCITT architecture. One sentence states that neither an on-chain anchor nor a SCITT
  receipt shows completeness.
- New Section 11, Implementation Status (RFC 7942), listing implementations from public records: the argentum-core
  reference, the action-ref-conformance Action, flareclaw-verifier, the APS SDK helper, AgentGraph, AgentAvow,
  SafeAgent, AgentOracle with AgentTrust, and AXES reference tooling.
- Proposed by magentixai; for the authors to accept, change or drop.

## draft-etcheverry-action-ref-01

- 2026-07-10 — Added signer-independence invariant to "authorization_ref Derivation"
  (4th invariant): the signer of the Decision record MUST be independent of the
  actor/executor, before the outcome is final. Distinguishes signer-of-record from
  recompute-and-certify/referee (after the fact), which does not satisfy the
  invariant. Text-only clarification of existing normative intent, no behavior
  change. Origin: distinction surfaced in A2A#1734 (babyblueviper1). Commit b60469e.
