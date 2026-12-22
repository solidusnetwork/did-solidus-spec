# The `did:solidus` DID Method Specification

**Version:** 0.2.0
**Date:** 2026-08-06
**Editor's draft / latest published version:** this document
**Repository:** <https://github.com/solidusnetwork/did-solidus-spec>
**Reference resolver:** [`uni-resolver-driver-did-solidus`](https://github.com/solidusnetwork/uni-resolver-driver-did-solidus) (Universal Resolver driver)
**Conformance vectors:** [`solidus-test-vectors`](https://github.com/solidusnetwork/solidus-test-vectors)
**Reference SDK:** [`@solidus-network/sdk`](https://www.npmjs.com/package/@solidus-network/sdk)
**Public testnet resolver:** <https://rpc.solidus.network>
**Status:** Editor's draft, version 0.2.0. **Registered** in the W3C DID Method
Registry (PR [w3c/did-extensions#713](https://github.com/w3c/did-extensions/pull/713),
merged 2026-07-04). This document is **not** a W3C Recommendation, and registration is
not a W3C endorsement or a security review; it is a method specification published by
the Solidus Network contributors.

---

## Abstract

This specification defines `did:solidus`, a decentralized identifier (DID)
method anchored on the Solidus Network — a permissionless, HotStuff-style
Byzantine Fault Tolerant blockchain implemented in Rust. A `did:solidus`
identifier resolves, through a network-attached node, to a W3C DID-Core-compatible
DID Document whose authoritative state is maintained by chain-state transitions
applied by validators. The method supports Create, Read (Resolve), Update, and
Deactivate operations, using Ed25519 signatures for transaction authentication.
The network parameter (`testnet`, `mainnet`) is part of the identifier syntax to
make the resolution context explicit.

---

## Status of This Document

This is **version 0.2.0**. Version 0.1.0 was the initial editor's draft published by
the Solidus Network contributors for review and W3C DID Method Registry submission; the
method is now registered. The method corresponds to the Solidus Network node implementation at the time of
publication. The node source is not public; the public resolver, SDK and conformance
vectors in Section 8 exercise the same behaviour.

This specification is provided for community feedback and to accompany the
W3C DID Method Registry pull request. Reviewers are encouraged to file issues
in this repository for clarifications or normative concerns.

---

## Changes in version 0.2.0

Corrections only. **No change to the identifier construction, the DID Document shape, or
operation semantics** — every identifier valid under 0.1.0 remains valid, which is why this
is a minor rather than a major revision.

- **Section 4.1 — the ABNF admitted characters this method cannot mint.** `base58char` was
  `ALPHA / DIGIT`, which includes `0`, `O`, `I` and `l`; the exclusions appeared only in a
  comment, and comments are not normative. The alphabet is now enumerated as six explicit
  ranges. The length bound is also in the grammar (`20*28base58char`).
- **Section 4.3 — the examples contradicted Section 4.2.** All three identifiers were
  unproducible by the derivation this document defines: one decoded to 23 bytes rather than
  20, and two were not Base58 at all. Replaced; the first is now a live `testnet` DID an
  implementer can resolve.
- **Section 4.3 — the stated length range was wrong.** "Typically 27–33 characters" is
  impossible for a 20-byte payload and was wide enough to admit the invalid examples above.
  Corrected to 20–28, with over-28 now a **MUST** reject.
- **Section 5 — the DID Document example was internally inconsistent.** Its
  `publicKeyMultibase` did not derive to its own `id`, so the one worked example of Section
  4.2 disproved it. Replaced with a pair verified end to end.
- Registration status corrected throughout: the method is **registered**, not "submitted".

Implementations that already reject non-Base58 characters and 20-byte-derived identifiers
need no change. Implementations generated from the 0.1.0 ABNF **do** need the alphabet fix.

---

## 1. Introduction

The Solidus Network is a permissionless layer-1 blockchain whose purpose is to
act as the trust anchor for decentralized identity, verifiable credentials,
and identity-bound staking. Its design emphasizes finality and identity
primitives over generic smart-contract flexibility:

| Layer | Choice |
|-------|--------|
| Consensus | HotStuff-style BFT (pacemaker, quorum certificates) |
| Leader election | VRF over the previous round's QC seed |
| Validator signatures | Ed25519 (per-validator) and BLS12-381 (aggregate) |
| Hash function | BLAKE3-256 throughout (state, tx, block) |
| State commitment | Sparse Merkle Tree per column family, combined into a global root |
| Storage | RocksDB with named column families (`accounts`, `dids`, `credentials`, `validators`, `receipts`, `blocks`) |
| Block time | ~1 second, single-block deterministic finality |

A native DID method is required because:

1. The chain state machine treats DID Documents as a first-class data type
   (column family `CF_DIDS`); they are not encoded as opaque contract storage.
2. Three dedicated transaction payloads (`DidCreate`, `DidUpdate`,
   `DidDeactivate`) update the DID column family and emit dedicated events.
3. Resolution is exposed as a first-class JSON-RPC method
   (`solidus_didResolve`).

The `did:solidus` method is therefore a thin, faithful surface over the
on-chain DID Document type. It does not introduce off-chain registries,
pointers, or hosted resolvers beyond the chain's own JSON-RPC interface.

---

## 2. Conformance

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**,
**SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in
this document are to be interpreted as described in [RFC2119] and
[RFC8174] when, and only when, they appear in all capitals.

This specification defines normative requirements on:

- The syntax of `did:solidus` identifiers (Section 4).
- The structure of DID Documents emitted by conforming resolvers (Section 5).
- The semantics of CRUD operations (Section 6).

A conforming implementation **MUST** produce DID Documents whose properties
are derivable from the on-chain `DidDocument` record described in Section 5 and
returned by `solidus_didResolve` (Section 6.2).

---

## 3. Terminology

- **Solidus Network.** The HotStuff-BFT blockchain operated by the validator
  set; the canonical source of truth for `did:solidus` records.
- **Network parameter.** A literal `testnet` or `mainnet` segment that is
  part of the identifier syntax (Section 4). The network is parsed from the
  genesis `chain_id` (format `solidus-{network}-{seq}`) and threaded through
  to all DID handlers. There is currently one running production network:
  `testnet` (mainnet is reserved for the post-audit launch).
- **Validator.** A node that has staked at least `MIN_STAKE` SOLID and
  participates in consensus; validators apply DID transactions and persist
  DID Documents.
- **Controller.** The DID subject's on-chain account whose Ed25519 key
  signed the `DidCreate` transaction. The controller is the only account
  authorized to submit `DidUpdate` or `DidDeactivate` transactions for its
  DID. A controller may be reassigned via the `SetController` patch
  (Section 6.3).
- **On-chain DID Document.** The serialized `DidDocument` record stored
  under `CF_DIDS` keyed by the full DID string.
- **Resolver.** Any client that calls `solidus_didResolve` against a Solidus
  JSON-RPC endpoint and applies the transformations of Section 6.2.

---

## 4. The `did:solidus` Format

### 4.1 Syntax (ABNF)

```
solidus-did     = "did:solidus:" network ":" identifier
network         = "testnet" / "mainnet"
identifier      = 20*28base58char
base58char      = %x31-39   ; 1-9          — excludes "0"
                / %x41-48   ; A-H
                / %x4A-4E   ; J-N          — excludes "I"
                / %x50-5A   ; P-Z          — excludes "O"
                / %x61-6B   ; a-k
                / %x6D-7A   ; m-z          — excludes "l"
```

The alphabet is enumerated in the grammar rather than described in a comment. An earlier
revision wrote `base58char = ALPHA / DIGIT` with the exclusions noted only in a comment —
that production **admits** `0`, `O`, `I` and `l`, and comments are not normative, so a
generated parser accepted identifiers this method can never mint. The six ranges above
expand to exactly the 58 characters of the Bitcoin Base58 alphabet.

The `20*28` repetition is likewise normative: see Section 4.3 for why a 20-byte payload
cannot encode to fewer than 20 or more than 28 characters.

The `network` segment is required and case-sensitive; it **MUST** be either
`testnet` or `mainnet`. Future networks (e.g., development sandboxes) will
be added by amendment to this spec.

### 4.2 Identifier derivation

The `identifier` is the **Base58 encoding of a 20-byte address** that is
itself the **first 20 bytes of the BLAKE3-256 hash of the controller's raw
32-byte Ed25519 public key**:

```
address    = BLAKE3-256(public_key_bytes)[0..20]
identifier = base58_encode(address)
did        = "did:solidus:" + network + ":" + identifier
```

The same Ed25519 key whose hash produced the identifier **MUST** also be
embedded inside the on-chain document as the document's initial verification
method. Additional verification methods may be added later via `DidUpdate`
(see Section 6.3).

### 4.3 Examples

```
did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK
did:solidus:testnet:2LMbj1WuQTevnURF3XjfiUKFpZwp
did:solidus:mainnet:UE7UQ89XcBPpn6FadzLN3FuXbJC
```

The first example above is a live `testnet` DID: resolving it against
`https://rpc.solidus.network` returns a DID Document, so an implementer can check agreement
against a real one rather than against this prose.

The Base58 segment has variable length and contains no checksum. A 20-byte payload encodes to
**20–28 characters** — 28 is the ceiling (all-`0xFF`), 20 the floor (all-zero, encoded as twenty
`1`s); real BLAKE3-derived identifiers land at 26–28. An identifier longer than 28 characters
cannot have come from a 20-byte payload and **MUST** be rejected. Implementations resolving DIDs
**MUST** otherwise treat the identifier as opaque after syntactic validation.

---

## 5. DID Document Properties

A resolved `did:solidus` document conforms to W3C DID Core 1.0. Conforming
resolvers **SHOULD** return the document with the JSON-LD shape shown below.

The on-chain record carries the following fields, mapped to W3C DID Document
properties as follows:

| On-chain field | DID Document property | Notes |
|----------------|------------------------|-------|
| `context` (string) | `@context` (array) | Resolver expands to `["https://www.w3.org/ns/did/v1", "https://w3id.org/security/suites/ed25519-2020/v1"]` |
| `id` (string) | `id` | Same `did:solidus:...` string |
| `controller` (string) | `controller` | Equal to `id` at creation; mutable via `SetController` patch |
| `verification_method[]` | `verificationMethod[]` | One or more entries; current default type is `Ed25519VerificationKey2020` |
| `authentication[]` | `authentication[]` | References of the form `{did}#key-N` |
| `assertion_method[]` | `assertionMethod[]` | Independently editable from `authentication` |
| `key_agreement[]` | `keyAgreement[]` | On-chain `Vec<String>`, `#[serde(default)]` |
| `capability_invocation[]` | `capabilityInvocation[]` | On-chain `Vec<String>`, `#[serde(default)]` |
| `capability_delegation[]` | `capabilityDelegation[]` | On-chain `Vec<String>`, `#[serde(default)]` |
| `service[]` | `service[]` | Mutable via Update patches |
| `active` (bool) | (resolver behavior) | When `false`, resolver returns metadata `deactivated: true`. See Section 6.4 |
| `created_ms` (u64) | `created` | Resolver formats as RFC 3339 UTC |
| `updated_ms` (u64) | `updated` | Resolver formats as RFC 3339 UTC |
| `version_id` (string) | (resolution metadata) | Hex-encoded BLAKE3 hash of the document with `version_id` zeroed. See Section 6.2 |

The verification method record on chain carries the public key in hex;
resolvers re-encode it as a multibase `z`-prefixed Base58btc string when
producing the W3C document.

### 5.1 Example DID Document

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK",
  "controller": "did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK",
  "verificationMethod": [
    {
      "id": "did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK#key-0",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK",
      "publicKeyMultibase": "z6MksJkSYww1S8ToMqhHc8NAo7gaksTC5KY2ssTx8FBRs9fs"
    }
  ],
  "authentication": [
    "did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK#key-0"
  ],
  "assertionMethod": [
    "did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK#key-0"
  ],
  "service": [
    {
      "id": "did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK#linked-domain",
      "type": "LinkedDomains",
      "serviceEndpoint": "https://example.com"
    }
  ],
  "created": "2026-05-07T10:00:00.000Z",
  "updated": "2026-05-07T10:00:00.000Z"
}
```

---

## 6. CRUD Operations

All write operations are submitted as signed transactions over JSON-RPC
(`solidus_sendTransaction`). A transaction is a signed envelope
`{ sender_pubkey, nonce, payload, signature }` whose `signing_bytes()` are
`BLAKE3-256(sender_pubkey || nonce_le8 || serde_json(payload))`. The
signature is Ed25519 over those 32 bytes. Validators verify the signature
and the per-account `nonce` before applying the payload.

Finality is **single-block**: once a block is committed by a HotStuff QC
(typically within ~1–2 seconds of submission on testnet), the resulting
state is final and cannot be rolled back without violating BFT safety.

Fees are denominated in the smallest SOLID unit (`1 SOLID = 10^8` units).
They are deducted from the sender account on inclusion regardless of the
handler's success; fees are then split 70 % / 20 % / 10 %
(validators / treasury / burned).

### 6.1 Create

**Inputs:** the sender's raw 32-byte Ed25519 public key plus an optional list
of `Service` records.

**Payload:** `TxPayload::DidCreate { public_key, service_endpoints }`.

The handler:

1. Rejects an all-zero `public_key` with `InvalidPublicKey`.
2. Computes `did = build_did(network, sender_address)`.
3. Rejects if the DID is already registered (`AlreadyExists`).
4. Builds a fresh `DidDocument` whose sole verification method has
   `id = "{did}#key-0"`, `type = "Ed25519VerificationKey2020"`,
   `controller = did`, `public_key_hex = hex(public_key)`.
5. Persists the document under `CF_DIDS` and emits a `DidCreated` event.

**Identifier rule:** the DID is derived from the **sender's** address, which
is itself `BLAKE3-256(sender_pubkey)[0..20]`. The `public_key` field of the
payload is recommended to equal the sender's public key; the on-chain
handler does not currently enforce equality but the W3C `verificationMethod`
will only be cryptographically meaningful if they match.

**Fee:** `FEE_DID_CREATE = 100_000` smallest units = 0.001 SOLID.

**Finality:** 1 block (≈ 1–2 s).

### 6.2 Read (Resolve)

**RPC method:** `solidus_didResolve(did: string) -> RpcDidDocument | null`.

The resolver loads the DID Document from `CF_DIDS` and returns:

- `null` if no document exists for the supplied `did`.
- The document otherwise (active or deactivated). The `active` flag is part
  of the response in the raw RPC shape.

The reference SDK exposes `resolveWithMetadata()` which returns a W3C
`DIDResolutionResult`:

```json
{
  "didDocument": { ... },
  "didDocumentMetadata": {
    "created": "2026-05-07T10:00:00.000Z",
    "updated": "2026-05-07T10:00:00.000Z",
    "deactivated": false,
    "versionId": "a3b1f4c2..."
  },
  "didResolutionMetadata": {
    "contentType": "application/did+ld+json"
  }
}
```

A legacy `resolve()` that returns the W3C DID Document directly (or `null`
for deactivated DIDs) is also exposed for backward compatibility, but
**SHOULD NOT** be used by new consumers — `resolveWithMetadata()` exposes
the deactivation state required by W3C DID Resolution §3.1.

`versionId` is the hex-encoded BLAKE3 hash of the DID Document record with
the `version_id` field zeroed (so the hash does not depend on its own
value). `nextVersionId` and `previousVersionId` are intentionally unset:
Solidus has no historical resolution (consistent with `did:web` and
`did:key`).

#### Example request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "solidus_didResolve",
  "params": ["did:solidus:testnet:26Dq4iaJUhcbCvxWSQyNP1WubWQK"]
}
```

Resolution is a free read (no transaction, no fee).

### 6.3 Update

**Payload:** `TxPayload::DidUpdate { did, patches }`. `patches` is an ordered
list of `DidPatch` variants:

- `AddService(Service)` — add a service endpoint.
- `RemoveService(String)` — remove a service by `id`.
- `ReplaceServices(Vec<Service>)` — atomic replacement of the entire array.
- `AddVerificationMethod(VerificationMethod)` — register a new key
  (e.g. for rotation).
- `RemoveVerificationMethod(String)` — remove a verification method by `id`.
  The handler **MUST** refuse to remove the last `authentication` key
  (would brick the DID).
- `AddRelationship { relation, key_id }` / `RemoveRelationship { relation, key_id }`
  — toggle a verification-method id in any of `authentication`,
  `assertionMethod`, `keyAgreement`, `capabilityInvocation`,
  `capabilityDelegation`.
- `SetController(String)` — reassign the controller to another `did:solidus`.
  The handler rejects self-controller (`ControllerUnchanged`), reassignment
  to a non-existent DID (`ControllerNotFound`), and reassignment to a
  deactivated DID (`ControllerDeactivated`). The handler does not enforce
  cycle-freedom in the controller graph (W3C DID Core permits cycles), so
  resolvers that transitively dereference controllers **MUST** protect
  themselves with a depth limit.

**Preconditions:**

1. The DID **MUST** exist (otherwise `NotFound`).
2. The DID **MUST NOT** be deactivated (otherwise `Deactivated`).
3. The `controller` field of the stored document **MUST** equal
   `build_did(network, sender_address)` (otherwise `NotController`).

Patches are applied in order; each application sets `updated_ms` and
recomputes `version_id`.

**Key rotation flow:** add the new key with `AddVerificationMethod`, add a
`#key-N` reference to `authentication` (and any other relationships) via
`AddRelationship`, then remove the old key's references and the old key
itself in the same `DidUpdate` transaction.

**Fee:** `FEE_DID_UPDATE = 10_000` smallest units = 0.0001 SOLID.

### 6.4 Deactivate

**Payload:** `TxPayload::DidDeactivate { did }`.

Preconditions match Update: existence, not-already-deactivated,
sender-is-controller. The handler sets `active = false`, updates
`updated_ms`, and recomputes `version_id`. The document is **not** deleted
from `CF_DIDS`; it remains resolvable and continues to occupy a slot in
the state tree.

**Resolver behavior.** Per W3C DID Core, a resolver returns the deactivated
DID Document along with DID resolution metadata indicating `deactivated:
true`. The reference SDK's `resolveWithMetadata()` exposes this directly.

**Fee:** `FEE_DID_DEACTIVATE = 10_000` smallest units = 0.0001 SOLID.

Deactivation is **terminal** in v0.2.0: there is no `DidReactivate` payload.

---

## 7. Security and Privacy Considerations

### 7.1 Key compromise and recovery

The controller key is the **only** key that may sign transactions for a
`did:solidus` DID. Recovery from key compromise is supported in v0.2.0 by:

1. **Key rotation** — the holder adds a new verification method, swaps
   authentication references, and removes the compromised key, all in a
   single atomic `DidUpdate` (Section 6.3).
2. **Controller reassignment** — the holder moves the controller relationship
   to a different `did:solidus` that they still control via the
   `SetController` patch.

There is **no separate recovery key or threshold mechanism** in v0.2.0.
Holders concerned about catastrophic key loss are encouraged to bind the
controller key to a hardware authenticator and to mirror the verification
key set across two independent controllers.

A compromised key holder can update services, rotate keys, reassign
control, or deactivate the DID. Relying parties **SHOULD** monitor
`updated_ms` and `version_id` deltas on DIDs they trust.

### 7.2 Replay protection

Every transaction carries a per-account, monotonically increasing `nonce`.
The executor rejects any transaction whose `nonce` does not equal the
sender account's current nonce. Cross-network replay is prevented because
the network parameter is part of the DID string, and DIDs from other
networks would resolve `NotFound` on the receiving chain.

### 7.3 On-chain visibility (Privacy Considerations)

All on-chain DID Document data is **public**. This includes:

- The controller's Ed25519 public key (hex).
- Every entry in `verificationMethod`, including all rotated keys.
- All `service` entries: `id`, `type`, and `serviceEndpoint`.
- All `created_ms` / `updated_ms` timestamps.
- The full `version_id` history (via `RawDidUpdate` events).

Implementers and DID controllers **MUST NOT** place personally identifying
information, secret URLs, or unblinded credential data into `service`
endpoints. The on-chain record is intended to act as an anchor for
off-chain, privacy-preserving infrastructure (e.g., domain pointers,
Verifiable Credential issuer endpoints) — never as a data store for PII.

For credentials, use selective-disclosure formats (e.g., BBS+ signatures,
SD-JWT VC) that do not commit unredacted attribute values to the chain.

### 7.4 Quantum resistance

Ed25519 is **not** post-quantum secure. A sufficiently capable quantum
adversary could derive the controller's private key from the published
public key and forge transactions. There is no PQ-safe verification method
type defined in v0.2.0. A future revision may add support for NIST PQ
signatures (e.g., ML-DSA / Dilithium) as an additional verification method
type.

### 7.5 Validator trust model

Resolution requires querying a Solidus node. A malicious node could:

- Lie about a DID Document's contents.
- Delay or refuse to surface a recent update.

Both attacks are detectable: the global state root in each block header
commits to all DID records, and the block header is signed by ≥ 2/3 of the
BFT committee. Clients **SHOULD** use a trusted RPC endpoint, query
multiple nodes, or verify the state root against light-client headers
when available.

### 7.6 Censorship at proposal time

A leader for a given round can omit a transaction from its proposal,
delaying inclusion. Liveness is restored within `TIMEOUT_MS` (default
2 seconds) when view-change rotates leadership; persistent censorship
requires colluding ≥ 1/3 of the committee.

---

## 8. Reference Implementations

### 8.1 Rust core (validator + state machine + RPC)

The node (validator, state machine and the JSON-RPC server that serves
`solidus_didResolve`) is not public. Its behaviour is exercised in public by:

- [`uni-resolver-driver-did-solidus`](https://github.com/solidusnetwork/uni-resolver-driver-did-solidus): a Universal Resolver driver that resolves against the public testnet.
- [`solidus-test-vectors`](https://github.com/solidusnetwork/solidus-test-vectors): conformance vectors for DIDs and credentials.

### 8.2 TypeScript SDK

- Package name: [`@solidus-network/sdk`](https://www.npmjs.com/package/@solidus-network/sdk) (npm)
- DID API: `sdk.did.create(publicKey)`, `sdk.did.resolve(did)`,
  `sdk.did.resolveWithMetadata(did)`, `sdk.did.update(did, patches)`,
  `sdk.did.deactivate(did)`.

### 8.3 Public resolver endpoint

- JSON-RPC: <https://rpc.solidus.network> (testnet)
- Method: `solidus_didResolve`

A planned Universal Resolver driver (`did:solidus` → DIF Universal Resolver)
will wrap this RPC endpoint per
<https://github.com/decentralized-identity/universal-resolver>.

---

## 9. Notes on Method-Specific Behavior

Implementers integrating `did:solidus` should be aware that all
DID-Core-aligned features are surfaced via the patch model in Section 6.3
and the `resolveWithMetadata` resolver behavior in Section 6.2. The
v0.1.0 implementation closes the seven gaps that motivated the spec's
initial draft cycle:

- **Key rotation** — implemented via the `AddVerificationMethod` /
  `RemoveVerificationMethod` / `AddRelationship` / `RemoveRelationship`
  patch family (Section 6.3).
- **Deactivated DID resolution** — `resolveWithMetadata()` returns a W3C
  `DIDResolutionResult` with `didDocumentMetadata.deactivated: true`
  (Section 6.2).
- **All verification-method relationships on chain** — `authentication`,
  `assertionMethod`, `keyAgreement`, `capabilityInvocation`,
  `capabilityDelegation` are all stored as on-chain `Vec<String>` fields
  with `#[serde(default)]` for backward compatibility with pre-launch
  records (Section 5).
- **Parameterised network** — the network segment is parsed from the
  genesis `chain_id` and threaded through to all DID handlers; mainnet
  deployments produce `did:solidus:mainnet:...` strings as expected
  (Section 4.1).
- **Controller reassignment** — `SetController(String)` patch with
  validation against self-controller, missing controllers, and deactivated
  controllers (Section 6.3).
- **`versionId` in resolution metadata** — hex-encoded BLAKE3 hash of the
  DID Document with `version_id` zeroed; recomputed on every state
  transition; surfaced via `didDocumentMetadata.versionId` per W3C DID
  Resolution §3.1.1 (Section 6.2).

---

## 10. References

### Normative

- **[W3C DID Core]** *Decentralized Identifiers (DIDs) v1.0*, W3C
  Recommendation, 19 July 2022. <https://www.w3.org/TR/did-core/>
- **[W3C DID Resolution]** *Decentralized Identifier Resolution v1.0*,
  Editor's Draft. <https://w3c.github.io/did-resolution/>
- **[W3C VC Data Model 2.0]** *Verifiable Credentials Data Model v2.0*.
  <https://www.w3.org/TR/vc-data-model-2.0/>
- **[Ed25519-2020]** *Ed25519 Signature 2020*, W3C CCG.
  <https://w3c-ccg.github.io/lds-ed25519-2020/>
- **[RFC2119]** Bradner, S., *Key words for use in RFCs to Indicate
  Requirement Levels*.
- **[RFC8174]** Leiba, B., *Ambiguity of Uppercase vs Lowercase in RFC 2119
  Key Words*.

### Informative

- Solidus Universal Resolver driver: <https://github.com/solidusnetwork/uni-resolver-driver-did-solidus>
- Solidus testnet RPC: <https://rpc.solidus.network>
- HotStuff: Yin et al., *HotStuff: BFT Consensus in the Lens of Blockchain*,
  2019.
- BLAKE3: O'Connor et al., *BLAKE3 — one function, fast everywhere*.
- `did:web` reference: <https://w3c-ccg.github.io/did-method-web/>
- `did:key` reference: <https://w3c-ccg.github.io/did-method-key/>
- `did:ethr` reference: <https://github.com/decentralized-identity/ethr-did-resolver/blob/master/doc/did-method-spec.md>

---

*End of `did:solidus` Method Specification v0.2.0.*
