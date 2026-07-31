---
id: contracts-home-claim
title: Home-landscape claim
---

# Home-landscape claim

`home_landscape` is checked on every sign-in and sign-up.

| Claim state | Required flow                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------- |
| Present     | Route directly to that landscape; do not fetch the landscape selector                             |
| Absent      | Fetch discovery document B, ping healthy regions, choose a home, authenticate, and run onboarding |

For an absent claim, the chosen landscape's OnboardSync completes the race-safe
`GET /User/Me` or create flow and writes `home_landscape` through that landscape's
sole lithium Management API. The consuming platform supplies its own application
and resource authorization; it does not own a second lithium issuer or Management
API.

The claim comes from `custom_data.home_landscape` in Logto and is emitted in ID and
access tokens by a declaratively owned jwt-customizer script. The Logto operator
owns one customizer per concrete landscape issuer. Discovery documents and other
runtime lookups MUST NOT supply or override the claim.

The claim chooses the home backend for routing. It does not replace the
[per-backend onboarding](onboarding.md) state machine; every selected region is
still a normal registered backend with its own claims and phase.

The client MUST validate the claim as a known lowercase landscape identity. An
unknown or malformed present value is an authentication/configuration error, not
permission to run the first-login picker.
