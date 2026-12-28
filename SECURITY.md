# Security Policy

## Supported Versions

Security fixes go into the latest release of Doichain Core, see
[Releases](https://github.com/Doichain/doichain-core/releases). The 0.20
series and everything older are no longer supported.

## Reporting a Vulnerability

Please do not report a security problem in a public issue, pull request or
discussion.

Report it privately through GitHub instead:
**[Report a vulnerability](https://github.com/Doichain/doichain-core/security/advisories/new)**
(the *Security* tab, then *Report a vulnerability*). Only the maintainers of
this repository can read the report.

It helps to include:

- the affected version or commit, and the network (mainnet, testnet or regtest);
- how to reproduce it, ideally on regtest;
- what an attacker could gain or disrupt;
- whether you know of it being exploited.

We will confirm that the report has arrived, work on the fix with you in a
private advisory, and credit you when the advisory is published, unless you
would rather not be named.

## Code Shared with Namecoin Core and Bitcoin Core

Doichain Core is based on Namecoin Core, which is based on Bitcoin Core. If the
problem also affects one of them, please say so in your report: we coordinate
with that project before anything is published. Please do not send reports
about Doichain to their security contacts; they do not maintain Doichain.

The bundled libsecp256k1 in `src/secp256k1` keeps its own policy.
