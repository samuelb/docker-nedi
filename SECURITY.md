# Security policy

## Supported versions

Only the latest image is supported: `ghcr.io/samuelb/nedi:latest`, built from `master` (see
[Images](README.md#images)). Fixes ship as a new image. Older images don't get them.

## Reporting a vulnerability

Report suspected vulnerabilities privately: open this repository's **Security** tab and choose **Report a
vulnerability**. Please don't file a public issue. Include what's affected, how to reproduce it, the image tag,
and the impact you expect.

This is a personal project, maintained on a best-effort basis, so there is no fixed response time. Reports are
taken seriously, and a fix comes before other work.

This repository covers the image and its configuration. The README's [Security](README.md#security) section
lists the known trade-offs, such as the unauthenticated syslog, SNMP trap and NetFlow ports.

Report these elsewhere, because this project can't fix them:

- **NeDi itself**: its authors, see [nedi.ch](https://www.nedi.ch). This image is unofficial.
- **Debian packages**: Debian, see [Debian security](https://www.debian.org/security/). The image picks up
  their fixes when it is rebuilt.
