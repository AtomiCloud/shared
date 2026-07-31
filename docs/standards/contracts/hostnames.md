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
different digest, mint appends `-` and exactly the first three base32hex digest
characters. The suffix is always those three content-derived characters: mint MUST
NOT lengthen, shorten, or otherwise vary it, and MUST NOT substitute a counter,
retry order, or operator-chosen value.

If that suffixed name is itself already held by a live allocation with a different
digest, mint MUST refuse loudly and MUST NOT create DNS records, certificates,
redirect URIs, or discovery entries for the allocation. Mint MUST NOT resolve such
an ambiguity by choosing between the two allocations. Once minted, the stored name
never changes, even after the collision partner closes. The full digest MUST NOT
appear in hostnames, tenant API DNS, certificate SANs, or fork-readable names;
full-digest comparison remains the identity check and the suffix is name
disambiguation only.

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
