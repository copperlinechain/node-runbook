# Bootstrap

## Prerequisites

- Fresh Ubuntu 24.04 LTS, hardened per `ansible-validator`
- DNS records pointed at sentries, not the signer
- Snapshot location and checksum from the release page

## Steps

1. Create the service user, no shell:
   ```bash
   useradd -r -s /usr/sbin/nologin node
   install -d -o node -g node /var/lib/node /etc/node
   ```
2. Install the binary, verify the checksum against the published value.
3. Restore state from the snapshot, checking the archive hash first.
4. Configure `config.toml`: private peers only, `pex=false`, sentry-only.
5. Configure `app.toml`: prune strategy, disabled API on the signer.
6. Enable the unit, watch sync to within 5 blocks of head, then start the
   signer and confirm the first signature.
