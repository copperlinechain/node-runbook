# Recovery

## Corrupted state

```bash
systemctl stop node
mv /var/lib/node/data/application.db /var/lib/node/data/application.db.bad
node tendermint unsafe-reset-all --keep-addr-book
# restore snapshot, then start
```

## Lost signer

1. Never start the old host again.
2. Generate a new key on the standby signer.
3. Submit the edit-validator transaction with the new pubkey.
4. Watch for double-sign alarms for one epoch.
