# clarity-xbtc-send-many

A Clarity smart contract for sending xBTC to many recipients in a single transaction on the Stacks blockchain. Optionally converts xBTC to STX via [ALEX](https://alexgo.io/) swap before sending.

## Features

- 📦 **Batch transfers**: Send xBTC to up to 200 recipients in one transaction
- 🔄 **Optional swap**: Automatically convert xBTC to STX via ALEX DEX
- 💬 **Memo support**: Include a memo (up to 34 bytes) with each transfer
- ⚡ **Slippage protection**: Set minimum expected STX when swapping

## Deployed Contracts

| Network | Contract Address |
|---------|------------------|
| Mainnet | `main` branch |
| Testnet | `dev` branch |

## Contract Functions

### `send-xbtc-many`

Send xBTC to multiple recipients in a single transaction.

```clarity
(define-public (send-xbtc-many (recipients (list 200 {
  to: principal,
  xbtc-in-sats: uint,
  memo: (buff 34),
  swap-to-ustx: bool,
  min-dy: (optional uint)
})))
```

**Parameters:**
- `to` - Recipient's principal address
- `xbtc-in-sats` - Amount of xBTC to send (in satoshis)
- `memo` - Message to include with the transfer (max 34 bytes)
- `swap-to-ustx` - If `true`, converts xBTC to STX before sending
- `min-dy` - Minimum expected STX when swapping (slippage protection)

### `send-xbtc`

Send xBTC to a single recipient with optional STX conversion.

### `transfer-xbtc-with-memo`

Direct xBTC transfer to a single recipient with a memo.

### `transfer-stx-with-memo`

Direct STX transfer to a single recipient with a memo.

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v0.26.0 or later
- [Deno](https://deno.land/) (for running tests)

### Installation

```bash
git clone https://github.com/Light-Labs/clarity-xbtc-send-many.git
cd clarity-xbtc-send-many
```

### Running Tests

```bash
clarinet test
```

### Local Development

Start a local Clarinet console:

```bash
clarinet console
```

## Usage Example

Send xBTC to multiple recipients:

```clarity
(contract-call? .xbtc-send-many send-xbtc-many (list
  {
    to: 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7,
    xbtc-in-sats: u100000,
    memo: 0x48656c6c6f,
    swap-to-ustx: false,
    min-dy: none
  }
  {
    to: 'SP1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE,
    xbtc-in-sats: u50000,
    memo: 0x576f726c64,
    swap-to-ustx: true,
    min-dy: (some u1000000)
  }
))
```

## Dependencies

This contract interacts with:

- [Wrapped Bitcoin (xBTC)](https://www.stacks.co/explore/tokens/xbtc) - `SP3DX3H4FEYZJZ586MFBS25ZW3HZDMEW92260R2PR.Wrapped-Bitcoin`
- [ALEX Swap Helper](https://alexgo.io/) - `SP3K8BC0PPEVCV7NZ6QSRWPQ2JE9E5B6N3PA0KBR9.swap-helper-v1-01`

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the GPL-3.0 License - see the [LICENSE](LICENSE) file for details.

## Related Projects

- [ALEX DEX](https://alexgo.io/) - Decentralized exchange on Stacks
- [xBTC](https://www.stacks.co/explore/tokens/xbtc) - Wrapped Bitcoin on Stacks
