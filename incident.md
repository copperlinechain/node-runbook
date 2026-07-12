# Incident: missed blocks

## Triage order

1. Is the process alive? `systemctl status node`
2. Is disk full? `df -h /var/lib/node`
3. Is the clock drifting? `timedatectl`
4. Peers at zero? `ss -tn state established | grep 26656`
5. Any panic in the last 200 log lines?

## Decision

| Condition | Action |
|---|---|
| Disk full | prune, then restart |
| Clock drift > 2s | restart chrony, then node |
| Zero peers | check sentry connectivity, restart sentries first |
| Panic on start | roll back binary |

## After recovery

Post the timeline in the channel within an hour. No blame, just facts.
