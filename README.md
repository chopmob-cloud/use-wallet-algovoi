# @algovoi/use-wallet-algovoi

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE) [![npm](https://img.shields.io/npm/v/@algovoi/use-wallet-algovoi)](https://www.npmjs.com/package/@algovoi/use-wallet-algovoi)

AlgoVoi wallet adapter for [`@txnlab/use-wallet`](https://github.com/TxnLab/use-wallet) v5.

Connects the [AlgoVoi browser extension](https://algovoi.co.uk) to any use-wallet
application. The AlgoVoi extension injects an ARC-0027 compliant provider at
`window.algorand`; this adapter wraps it in the use-wallet v5 adapter model.

## Installation

```bash
npm install @algovoi/use-wallet-algovoi
```

This package has peer dependencies on `@txnlab/use-wallet` (v5) and `algosdk` (v3):

```bash
npm install @txnlab/use-wallet algosdk
```

## Usage

Register the adapter with the `WalletManager` like any other v5 wallet:

```ts
import { WalletManager, NetworkId } from '@txnlab/use-wallet'
import { algovoi } from '@algovoi/use-wallet-algovoi'

const manager = new WalletManager({
  wallets: [
    algovoi()
  ],
  defaultNetwork: NetworkId.MAINNET
})
```

The same `algovoi()` factory works with every use-wallet framework binding
(`@txnlab/use-wallet-react`, `-vue`, `-solid`, `-svelte`).

## Exports

| Export           | Description                                                         |
| ---------------- | ------------------------------------------------------------------- |
| `algovoi()`      | Factory returning a `WalletAdapterConfig` for the `WalletManager`.  |
| `AlgoVoiAdapter` | The adapter class (extends `BaseWallet`), exported for advanced use.|
| `WALLET_ID`      | The `'algovoi'` wallet id constant.                                 |

## How it works

- On `connect`, the adapter waits for the AlgoVoi provider to be injected
  (`window.algorand`, signalled by the `algorand#initialized` event), then calls
  the ARC-0027 `enable()` method to obtain accounts.
- On `signTransactions`, transaction groups are normalised and forwarded to the
  provider's `signTransactions()` method; base64 results are decoded back to
  `Uint8Array`.
- `resumeSession` restores a previously connected session from the use-wallet
  store without prompting the user again.

## Development

```bash
npm install
npm run build      # tsdown
npm test           # vitest
npm run typecheck  # tsc --noEmit
npm run lint       # eslint
```

## License

[MIT](./LICENSE) © AlgoVoi

## Related

<!-- related:begin -->
Part of the AlgoVoi **algorand** category — [browse the algorand category](https://github.com/chopmob-cloud?tab=repositories&q=topic%3Aalgorand).

- `AlgoVoi`: the Manifest V3 Web3 wallet extension, with x402, MPP, AP2 and A2A support built in
- [`algovoi-multi-chain-wallet-auth`](https://github.com/chopmob-cloud/algovoi-multi-chain-wallet-auth): multi-chain wallet authentication primitives
- [`algovoi-platform`](https://github.com/chopmob-cloud/algovoi-platform): the payment rails and verifiable compliance estate
- [`avm-ac2`](https://github.com/chopmob-cloud/avm-ac2): AC2 consent bound to an avm-mesh settlement: proof of who authorised a transaction, on Algorand and Voi
- [`avm-algo-voi-bridge`](https://github.com/chopmob-cloud/avm-algo-voi-bridge): Algorand to VOI Mainnet Bridge
- [`avm-algovoi-falcon`](https://github.com/chopmob-cloud/avm-algovoi-falcon): Falcon-1024 (FIPS 206) keys and Algorand post-quantum accounts
- [`avm-effectproof`](https://github.com/chopmob-cloud/avm-effectproof): Application-effect proofs for Algorand and Voi
- [`avm-hbar-bridge-relayer`](https://github.com/chopmob-cloud/avm-hbar-bridge-relayer): Algorand ↔ Hedera treasury-model bridge relayer

_Private repos, not publicly linkable: `AlgoVoi`._
<!-- related:end -->
