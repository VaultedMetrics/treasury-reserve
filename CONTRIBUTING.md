# Contributing to VaultedMetrics Treasury Reserve

Thank you for taking the time to contribute. This repository holds the verified source of the Treasury Reserve exactly as deployed on Ethereum mainnet, the deployment guide and the audit trail, so that anyone can verify the deployed smart contract or deploy the same pattern for their own token.

## What the repository is — and is not

- The reference deployment (`0x76371561F18f3f5B4ed85a251ac9b245864b8a2A`) is ownerless. Nothing merged here changes it; no one can change it. Changes to this repository affect only what others read, verify and deploy for themselves.
- The files under `src/` are the exact sources Etherscan verified. They are kept byte-for-byte as deployed. A proposed change to `src/` is a proposal for a **new** version that a future deployer could use; it is never applied to the reference deployment.
- This repository is about open-source software. It does not buy, sell or promote any token, and contributions here never involve doing so.

## Ways to contribute

1. **Report a problem** — open an issue. Say what you did, what you expected, what happened, and the compiler or tool versions you used. For anything you believe is a security weakness in the deployed smart contract, do not open a public issue; see *Security* below.
2. **Improve the documentation** — README, DEPLOYMENT, this file. Clear, sourced, verifiable wording is welcome.
3. **Add tests or tooling** — a test suite, a reproducible build script, a bytecode-comparison script. Keep the compiler settings in `DEPLOYMENT.md` exactly as they are (`v0.8.20+commit.a1b79de6`, optimizer off, EVM `shanghai`).
4. **Propose a change to the smart contract pattern** — open an issue first and describe the change and why. If it is accepted in principle, submit the pull request against a new file or a clearly named new version; never edit the deployed sources in place.

## Pull requests

- Fork the repository, make the change on a branch, open a pull request with a short description of what and why.
- One change per pull request.
- Anything that compiles must compile with the settings in `DEPLOYMENT.md`; anything with tests must pass them.
- Never commit private keys, mnemonics, API keys, `.env` files or wallet addresses that are not already public in this repository.
- A maintainer reviews every pull request. Reviews are factual: what is verifiable is what gets merged.

## Decision-making

VaultedMetrics LLC maintains this repository. Decisions on what is merged are made by the maintainers, in the open, on the issue or pull request itself, with the reason written down. If the maintainers change, the current maintainers hand over the organization on GitHub and the Open Collective page, and say so in the README.

## Security

If you find a weakness in the deployed smart contract or in these sources, e-mail founder@vaultedmetrics.io with the details. Do not post it publicly until it has been assessed. The deployed smart contract cannot be changed by anyone, so the response will be a public notice and, where useful, a corrected version in this repository for future deployers.

## License

By contributing you agree that your contribution is licensed under the MIT License, the same as the rest of the repository.

VaultedMetrics LLC, Ohio, United States. If we believe it, then it's built into our code.
