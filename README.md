# RainGod Studio v4 (historical scaffold)

**For the active artist workspace, start with [Rain God’s Sad Boy Pipeline][studio].** Use that repository’s setup and verification instructions.

This repository preserves an earlier RainGod Studio design. It contains documentation, CI and container configuration, and Python test files, but it is **not a runnable checkout**. The tracked source does not contain the `backend/`, `switchboard/`, or `scripts/` directories, or the root `requirements.txt` referenced by the original setup. The test files import the absent backend. Neither those files nor the previous README’s numbers establish a passing test suite or working generation.

## Where to go

| If you want to | Start here |
| --- | --- |
| Try or develop the active studio | [Rain God’s Sad Boy Pipeline][studio] |
| Review the planned v4 architecture | [Original design and setup notes (historical snapshot)][design] |
| Inspect the original project history | [Change log](CHANGELOG.md) |

The historical snapshot describes intended integrations, not verified provider access, pricing, or generation quality. It is not a setup guide for this repository, and no cloud accounts or API keys are needed to read the scaffold.

[studio]: https://github.com/POWDER-RANGER/RainGod-Comfy-Studio
[design]: https://github.com/POWDER-RANGER/raingod-studio-v4/blob/2b862e5d28eff25aa9aec51d28431bb4255265fb/README.md
