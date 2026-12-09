# Minerva Wallet PoC — W-1 / W-2

Proof-of-concept harness for two private GitHub Security Advisory reports filed by Febrian Putra Pratama against `MinervaQuantum/minerva-wallet` (pinned commit `d9eb12a14d7ae8f2b9bb4c4a8747944bba294683`):

- **W-1** — Provider origin spoofing: the extension relay forwards a page-supplied `origin` string verbatim; the background trusts it for the connection gate, `eth_accounts`, and the approval window's site identity.
- **W-2** — Unauthenticated `wallet_switchEthereumChain`: any page can flip the active chain under an open approval; the wallet signs on the flipped chain, not the reviewed one.

`harness.mts` loads the extension's real, unmodified `contents/relay.ts`, `background.ts` and wallet vault over mocked `chrome.*` APIs and a local `fetch` stub (fresh test wallet, zero external traffic, no mainnet interaction). `run.log` is the final run output (exit 0, all summary checks true); the same result was independently reproduced by the report coordinator.

Run instructions are in the header of `harness.mts` and in the advisory reports.
