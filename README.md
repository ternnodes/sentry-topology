# sentry-topology

```
internet -> [sentry-a] [sentry-b] -> [signer]
```

- Signer private, `pex=false`, three peers
- Sentries public, no key material, high peer caps
- Two providers so one outage cannot blind the node
