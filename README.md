# REALITY — Mistgate fork

This is [XTLS/REALITY](https://github.com/XTLS/REALITY) at commit `4bb46b2afd8b` (the version Xray-core v26.11.9 requires)
plus **a small patch**, on the branch `mistgate`. Everything else is upstream, unchanged; for what REALITY is and how to use
it, read the upstream repository. License: Mozilla Public License 2.0, as upstream (`LICENSE`, `LICENSE-Go`).

## What is changed

Since 2026-11 the upstream server sends every ClientHello that does not carry an X25519MLKEM768 key share before its
optional X25519 share to the target site, as if it came from a stranger. That turns away the clients that never send
the post-quantum share: every sing-box, Mihomo without its post-quantum flag, older Xray cores, and Xray with the
`ios`, `edge` and `random` fingerprints. Xray v26.3.27 accepted all of them.

The patch gives those clients the rule of Xray 26.3.27 back:

- the key share is the first 32-byte X25519 share anywhere in the list; if there is none, the X25519 half of the first
  X25519MLKEM768 share of the right size. Other shares are skipped; nothing is turned away for its shape.
- a hello the upstream rule accepts is not touched.

The listener that `NewListener` returns has two fixes:

- closing it while handshakes finish no longer sends on a closed channel, and no finished connection is left open;
- a transient error of the inner `Accept` (the process is out of file descriptors for a moment) no longer ends the listener:
  it is tried again after 5 ms, doubled up to 1 s, as `net/http` does. A closed listener and a permanent error still end it.

Files: small hunks in `tls.go`, one new file `mistgate_compat.go`. The full reasoning, the exact hunks and how to move the
patch to a newer upstream version are in [MISTGATE.md](MISTGATE.md).

## See the patch

```
git diff 4bb46b2afd8b mistgate -- tls.go mistgate_compat.go
```

## Who uses it

[Mistgate](https://github.com/Mistgate/mistgate), a VPN panel, builds its nodes with this tree (it keeps the same files
in `third_party/reality`). You can use it without Mistgate through a `replace` in your `go.mod`.
