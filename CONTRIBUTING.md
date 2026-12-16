# Contributing

1. Fork, then create a branch: `git checkout -b feat/short-name`.
2. Run `scripts/setup.sh`, then `scripts/test.sh` before opening a PR.
3. Backend: `ruff check .` and `pytest` must pass. Frontend: `npm run lint && npm run typecheck && npm test`.
4. Keep PRs focused and describe what changed and how you tested it.

## Rules specific to this project
- **No look-ahead.** Any new indicator, feature or strategy must include a test showing its output on a data prefix equals its output on the full series.
- **No fabricated numbers.** Never hard-code performance figures, sample data presented as real, or screenshots of results that were not produced by the code.
- New strategies implement `app/strategies/base.py::Strategy`, declare `ParamSpec`s and are registered in `registry.py`.
- New data providers implement `market_data/providers/base.py` and must report unsupported symbols as errors, not substitute data.
- Never commit `.env` files, keys, databases or uploads.

By contributing you agree your work is licensed under the MIT License and to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
