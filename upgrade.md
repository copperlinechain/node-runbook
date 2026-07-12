# Upgrade

## Before

- [ ] Release notes read, breaking changes identified
- [ ] Snapshot taken and hash recorded
- [ ] Rollback binary kept next to the new one
- [ ] Height agreed with the other operators

## During

```bash
systemctl stop node
cp node node.prev
install -m 0755 node-new /usr/local/bin/node
systemctl start node
```

## After

- Watch logs for 10 minutes
- Confirm signatures resume before the miss threshold
- Delete `node.prev` only after a full epoch of clean operation

## Rollback

Stop the unit, restore `node.prev`, restart, and post in the channel.
