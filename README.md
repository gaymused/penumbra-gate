# PenumbraGate

PenumbraGate is a GenLayer intelligent contract and off-chain agent for
consensus-backed review intake. The contract records submissions and review
outcomes; the agent performs deterministic intake checks and reports review
results. It is designed as a reusable review primitive, not as an automatic
merge bot.

## Deployment

The finalized Studionet deployment uses the pinned runner, the NN-1 through
NN-8 rubric, non-comparative consensus for both rubric parts, one free
submission per address, mandatory stake thereafter, and pull-payment refunds.
The deployment is available at
[0x121b3e63a721ABd30dd87bB5675ece1B7Ea6d1F7](https://explorer-studio.genlayer.com/address/0x121b3e63a721ABd30dd87bB5675ece1B7Ea6d1F7).
The deployment transaction is
[0x3acd153a303610642bcc7fd05b59515efdf147095abc0489adbbe5ec1081bb5f](https://explorer-studio.genlayer.com/tx/0x3acd153a303610642bcc7fd05b59515efdf147095abc0489adbbe5ec1081bb5f).
The deployment wallet is `0x7048781a2Fc941617995f8c4542A1908500C0703`.

Recorded lifecycle evidence:

- Free submission: [0xcc582c556c0441f2642635179fee96c93dadbda0de1d90c981016a1c6f380612](https://explorer-studio.genlayer.com/tx/0xcc582c556c0441f2642635179fee96c93dadbda0de1d90c981016a1c6f380612).
- Staked submission with 0.2 GEN: [0xaf58a41b4a707b0357cdead849b6a1e41d9003bb584e2e44bc7902ab755a9057](https://explorer-studio.genlayer.com/tx/0xaf58a41b4a707b0357cdead849b6a1e41d9003bb584e2e44bc7902ab755a9057).
- Full refund withdrawal: [0x571ce0683f12dccd6ae2af383c5980bfbc2b4897dcf86c338e924910ae4d1556](https://explorer-studio.genlayer.com/tx/0x571ce0683f12dccd6ae2af383c5980bfbc2b4897dcf86c338e924910ae4d1556).
- Recorded final state: two submissions; claimable balance zero after withdrawal.

## Repository layout

- `contracts/penumbra_gate.py` — standalone on-chain contract source.
- `agent/` — deterministic intake checks, submission monitoring, and GitHub
  pull-request reporting.
- `tests/` — contract integration tests and deterministic agent tests.

This repository was split from the Penumbra contract catalog at commit
[`6703822`](https://github.com/luch91/penumbra/commit/6703822). It retains the
source repository's Git history; new Gate development proceeds independently.
The deployed contract remains the same deployment after the source move.

## Development and tests

Use Python 3.12 or newer. In a clean environment:

```sh
python -m pip install -r requirements-dev.txt
```

Run the deterministic agent tests without an RPC connection:

```sh
python -m pytest -q tests/test_penumbra_gate_agent.py tests/test_github_pr.py tests/test_monitor.py
```

The contract integration tests use GenLayer's configured network and require a
working RPC endpoint and funded test account:

```sh
gltest --network studionet --junitxml=artifacts/studionet-gate.xml tests/test_penumbra_gate.py
```

The Studionet poll interval is set to 60 seconds with 25 retries in
`gltest.config.yaml` to limit RPC polling while retaining the transaction wait
window. Put account credentials in `.env`; never commit that file.

The off-chain agent workflow and operational details are in [`agent/README.md`](agent/README.md).
