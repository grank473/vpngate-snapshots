# vpngate-snapshots

Multi-vantage snapshots of the **public** [VPNGate](https://www.vpngate.net/) server list.

VPNGate returns a different subset of its list depending on the source IP,
so a single fetch only sees part of the pool. A GitHub Actions workflow
(`.github/workflows/snapshot.yml`) fetches the list every 15 minutes from
three runner pools and force-pushes each result as a single-commit orphan
branch:

| Branch | Vantage point | Raw file |
| --- | --- | --- |
| `snap-linux` | ubuntu-latest | `servers.csv` |
| `snap-windows` | windows-latest | `servers.csv` |
| `snap-macos` | macos-latest | `servers.csv` |

Each `servers.csv` starts with a comment header
`# snapshot epoch=<unix seconds> source=github-<os> rows=<n>` followed by
the unmodified VPNGate CSV.

The gate Worker (gate.mfvpn46.de5.net) merges these snapshots with its own
direct fetch, deduplicates by IP, and discards snapshots older than
60 minutes. No credentials are stored in this repository; the workflow
uses the built-in `GITHUB_TOKEN`, and the server list itself is public data.
