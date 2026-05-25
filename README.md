# Multi-Chain Wallet Manager

A hierarchical deterministic (HD) wallet manager for EVM chains with advanced features.

## Features
- BIP-39/BIP-44 wallet derivation
- Multi-chain address management (EVM compatible)
- Batch transaction execution with nonce management
- Gas price monitoring and optimization
- Wallet encryption and secure storage

## Usage
```javascript
const { WalletManager } = require('multichain-wallet');

const wm = new WalletManager({ encrypted: true });
const wallet = wm.createWallet('my-wallet');
console.log(wallet.addresses);
// { ethereum: '0x...', base: '0x...', arbitrum: '0x...' }

await wm.batchTransfer([
  { to: '0x...', amount: '0.001', chain: 'base' },
  { to: '0x...', amount: '0.002', chain: 'ethereum' }
]);
```

## Security
- Private keys encrypted with AES-256-GCM
- Keys never stored in plaintext
- Memory-safe key handling

## License
MIT
