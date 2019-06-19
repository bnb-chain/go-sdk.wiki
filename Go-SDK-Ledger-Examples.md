# How to use Ledger with Go-SDK

## Notice

Please choose the network type before you create a key manager.
```
// For testnet
types.Network = types.TestNetwork
// For mainnet
types.Network = types.ProdNetwork
```
## Open Device

```go

```

## Create Key Manager
```go
bip44Params := keys.NewBinanceBIP44Params(0, 0)
keyManager, err := keys.NewLedgerKeyManager(bip44Params.DerivationPath())
```