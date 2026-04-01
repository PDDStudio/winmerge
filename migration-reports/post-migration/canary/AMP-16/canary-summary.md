# Canary Summary — AMP-16

- Start (UTC): 2026-04-01T18:36:18Z
- End (UTC): 2026-04-01T18:51:45Z
- Duration: 927s (15m 27s)
- Checkpoints: 4
- Failed checkpoints: 0

## Health Metrics

- Health probe status: 4/4 successful (`HexDocModelTest`, `HexLoadExecutorTest`, `HexControllerFxIntegrationTest`)
- Snapshot probe status: 4/4 successful (`HexGridCanvasSnapshotTest`)
- Health probe duration: avg 5.25s, max 6s
- Snapshot probe duration: avg 3.75s, max 4s

## Result

PASS — no regressions detected during the 15-minute post-land canary window.

## Evidence

- Log TSV: `migration-reports/post-migration/canary/AMP-16/canary-log.tsv`
- Health logs: `migration-reports/post-migration/canary/AMP-16/health-0.log` to `health-3.log`
- Snapshot logs: `migration-reports/post-migration/canary/AMP-16/snapshot-0.log` to `snapshot-3.log`
- Screenshots:
  - `migration-reports/post-migration/canary/AMP-16/canary-0-2026-04-01T18-36-18Z.ppm`
  - `migration-reports/post-migration/canary/AMP-16/canary-1-2026-04-01T18-41-28Z.ppm`
  - `migration-reports/post-migration/canary/AMP-16/canary-2-2026-04-01T18-46-37Z.ppm`
  - `migration-reports/post-migration/canary/AMP-16/canary-3-2026-04-01T18-51-45Z.ppm`
