# axiom-rustls-ci

Consumer workflow for running the pinned official Axiom release through
[`Archright/Axiom_for_Github_Actions`](https://github.com/Archright/Axiom_for_Github_Actions)
at full commit SHA `2c8992cd730d0346be9889606a447ebd6c2c16c5f467a635b40ad3391da32951`.

Two jobs, both `axiom-release-tag: v0.10.0`:

| Job | Subject | Purpose | Measured honest outcome |
|---|---|---|---|
| `rustls` | `rustls/rustls@8f38b3d3af9c68af3edef58678f1d9086b597594` (0.24.0-dev.3, Rust lane) | v0.10.0 retry of the rustls verification attempt | Action reports the run as accounting-broken: the v0.10.0 Rust lane persists no `logs/ax_proof_state.json`, the shipped bundle lock declares `rust_targets: []`, and the claim-form proposition is capability-only. Verdict `UNKNOWN`; no certificate. |
| `nim-real-subject` | `iftech/nim-libp2p@583f2c2e0bb005a82af40eed73d1dbb6ea798227` (Nim lane, committed catalog spec `SPEC-LIBP2P-TICKET-WAIT`) | in-contract control: `ax prove --proposals ... --subject-binding execution-bound --fresh` then `ax report --ci-result` | exit code `1`, canonical verdict `FAIL` (`gateVerdict: FAIL`), proposition `CAPABLE` / `attempted: true` / verdict `UNKNOWN`. No pass is claimed. |

The workflow asserts only the structure of the Action's diagnostic / CI result
and the measured control outcome for the real-subject job. Neither job turns
Axiom's non-pass verdict into a pass.
