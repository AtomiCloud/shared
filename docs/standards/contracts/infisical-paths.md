---
id: contracts-infisical-paths
title: Infisical path contract
---

# Infisical path contract

The logical secret address is:

```text
/{platform}/{landscape}/{class}/{module}
```

In Infisical, `platform` is the project and `landscape` is the environment. Only
`/{class}/{module}` are folders; the first two logical segments MUST NOT be
encoded again into the folder path.

Keys inside a folder are written bare. Consumers use ordinary ExternalSecrets and
MUST NOT parse path components back out of key names.

## Tenant-class resources

Logto connector client secrets use the platform's tenant-global folder:

```text
/{platform}/{landscape}/tenant/logto-connector-{name}
```

They do not use a per-application folder. Non-secret sign-in methods, CSS, and
branding remain declarative in `LogtoInstance.signInExp`.

## Virtual-landscape fan-out

For a non-identity dependency targeted through a virtual landscape, the same
payload is copied into each host landscape's environment at the same logical path.
The consumer reads a plain ExternalSecret and does not know whether the dependency
is shared or owned.

Logto applications, credentials, issuer configuration, and trust anchors are
excluded. Each concrete target landscape has its own issuer, application, and
credential.

## Storage boundary

Upstash KV is preferred for hot paths. Neon or custom-resource state remains the
system of record for long-lived tenant, route, account, and configuration truth.
KV MAY be the primary store for retention-bounded operational flow whose lifetime
is defined by TTL or retention, including webhook events, dedup guards, and
delivery queues. It MUST NOT become the sole home of durable truth.

A cron job MAY write without routing through Neon. When it needs reads, the
required data MUST be reliably mirrored or translated into Upstash rather than
waking Neon for request-shaped reads.
