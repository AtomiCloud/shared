---
id: contracts-hostnames
title: Hostname and DNS contract
---

# Hostname and DNS contract

Public service names are derived from the service tree. A service MUST NOT
hand-author a second hostname or register the same logical name twice.

## Public names

The canonical public projection reverses LPSM beneath `cluster.atomi.cloud`:

```text
<module>.<service>.<platform>.<landscape>.cluster.atomi.cloud
```

The landscape is always the declaring landscape. The platform segment is the
row's explicit `platform` field; it MUST NOT be inferred from a namespace or
directory.

## Castform previews

```text
<module>.<service>.<platform>.<previewPetname>.castform.cluster.atomi.cloud
```

`previewPetname` is the stored deterministic, versioned-word-list
`NOUN-VERB-NOUN` value minted from the full manifest digest. A mint that does not
collide stores that base petname unchanged.

If and only if a live allocation already owns the same base petname for a
different digest, mint appends `-` and a base32hex prefix of the digest. The
prefix begins at the first three digest characters and MUST be extended one
character at a time until the resulting name is unique among live allocations.
Mint MUST NOT settle on a three-character suffix that two live allocations would
share, and MUST NOT choose between allocations that would carry the same name.

The appended prefix MUST remain a proper prefix of the digest, and the complete
label MUST remain a valid DNS label of at most 63 octets. If uniqueness is not
reached before either bound, mint MUST refuse the allocation and MUST NOT create
DNS records, certificates, redirect URIs, or discovery entries for it. Once
minted, the stored name never changes. The full digest MUST NOT appear in
hostnames, tenant API DNS, certificate SANs, or fork-readable names.

## Virtual landscapes

A virtual-landscape hostname uses the same public projection with the virtual
landscape in the landscape segment and the declaring platform in the platform
segment. A Worker-hosted service uses the `workers` plane instead:

```text
app.erbium.<platform>.mew.workers.atomi.cloud
```

A virtual landscape is a routing projection only. It never identifies a Logto
issuer, application, credential, or trust anchor; those remain bound to a concrete
target landscape.

## Administrative names

Boron administrative/private names use a dotted instance projection:

```text
<module>.<service>.<platform>.<instance>.<landscape>.<tunnel-zone>
```

For example:

```text
viewer.oxygen.nitroso.kirin.lapras.admin.atomi.cloud
```

`instance` is a separate projection parameter, not a fifth LPSM coordinate. An
approved registered-fleet administrative exposure uses its stable cluster mark as
the instance. The complete multi-label name requires exact DNS and edge-TLS proof;
a shorter wildcard is not equivalent.

## Dark verification

The traffic controller alone MAY write per-cluster dark-verify wildcards:

```text
*.<mark>.<landscape>.cluster.atomi.cloud
```

They are never client-facing and MUST NOT appear in any discovery document.

## Validation

All derived labels MUST be lowercase DNS labels. A producer MUST reject missing or
invalid coordinates before creating DNS, certificates, redirect URIs, or discovery
entries. Hostname parsing MUST NOT be used to reconstruct application identity.
