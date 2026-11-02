# DelegBench

Protocol-agnostic benchmark and live simulation for authorization and delegation
security in multi-agent AI systems.

See `MASTER_PROMPT.md` for the full build specification and `AGENTS.md` for
project-wide agent instructions. For benchmark reproduction and paper exports see
`REPRODUCE.md` and `docs/threats_to_validity.md`.

## Quick start

```bash
make install
make test
make lint
```

Simulation only: keys live in memory. Not for production use.
