- [Release](#release)
- [Post Staking Transactions with RPC Client](#post-staking-transactions-with-rpc-client)
  * [Create SideChain Validator](#create-sidechain-validator)
  * [Edit SideChain Validator](#edit-sidechain-validator)
  * [Delegate BNB](#delegate-bnb)
  * [Rdelegate BNB](#rdelegate-bnb)
  * [Unbond BNB](#unbond-bnb)
- [Query Staking Info from RPC](#query-staking-info-from-rpc)
  * [Query SideChain Validator](#query-sidechain-validator)
  * [Query SideChain Top Validators](#query-sidechain-top-validators)
  * [Query SideChain Delegation](#query-sidechain-delegation)
  * [Query SideChain Delegations](#query-sidechain-delegations)
  * [Query SideChain Redelegation](#query-sidechain-redelegation)
  * [Query SideChain Redelegations](#query-sidechain-redelegations)
  * [Query SideChain Unbonding Delegation](#query-sidechain-unbonding-delegation)
  * [Query SideChain Unbonding Delegations](#query-sidechain-unbonding-delegations)
  * [Get SideChain UnBonding Delegations By Validator](#get-sidechain-unbonding-delegations-by-validator)
  * [Get SideChain Redelegations By Validator](#get-sidechain-redelegations-by-validator)
  * [Get SideChain Pool](#get-sidechain-pool)
  * [Get SideChain Validators Count](#get-sidechain-validators-count)
   

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Release

Tag: <https://github.com/binance-chain/go-sdk/releases/tag/bsc_pre_alpha_1.0>

## Post Staking Transactions with RPC Client

### Create SideChain Validator

```golang
res, err := c.CreateSideChainValidator(amount, des, commissionMsg, sideChainId, sideConsAddr, sideFeeAddr, rpc.Sync, tx.WithChainID(chainId))

```

#### Parameters
- delegation **types.Coin**
- description **msg.Description** 
- commission **types.CommissionMsg**
- sideChainId **string**,  "rialto" for current testnet
- sideConsAddr **[]byte**
- sideFeeAddr **[]byte**
- syncType **int**, Async= 0, Sync=1, Commit = 2

#### Return
- **ResultBroadcastTx**

### Edit SideChain Validator

```golang
res, err := c.EditSideChainValidator(types.RialtoNet, des, &rate, sideFeeAddr, rpc.Sync, tx.WithChainID(chainId))
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- description **msg.Description**
- commissionRate ** *types.Dec**
- sideFeeAddr **[]byte**
- syncType **int**, Async= 0, Sync=1, Commit = 2

#### Return
- **ResultBroadcastTx**

### Delegate BNB

```golang
res, err := c.SideChainDelegate(types.RialtoNet, valAddr, amount, rpc.Sync, tx.WithChainID(chainId))
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- delegation **types.Coin**
- syncType **int**, Async= 0, Sync=1, Commit = 2

#### Return
- **ResultBroadcastTx**

### Rdelegate BNB

```golang
res, err := c.SideChainRedelegate(types.RialtoNet, srcValAddr, dstValAddr, amount, rpc.Sync, tx.WithChainID(chainId))
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- valSrcAddr **types.ValAddress**
- valDstAddr **types.ValAddress**
- amount **types.Coin**
- syncType **int**, Async= 0, Sync=1, Commit = 2


#### Return
- **ResultBroadcastTx**

### Unbond BNB
```golang
res, err := c.SideChainUnbond(types.RialtoNet, valAddr, amount, rpc.Sync, tx.WithChainID(chainId))
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- valAddr **types.ValAddress**
- amount **types.Coin**
- syncType **int**, Async= 0, Sync=1, Commit = 2

#### Return
- **ResultBroadcastTx**

## Query Staking Info from RPC

### Query SideChain Validator
```golang
res, err := c.QuerySideChainValidator(types.RialtoNet, valAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- valAddr **types.ValAddress**

#### Return
- **types.Validator**

### Query SideChain Top Validators
```golang
validators, err := c.QuerySideChainTopValidators(types.RialtoNet, 5)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- top **int**

#### Return
- **[]types.Validator**

### Query SideChain Delegation
```golang
res, err := c.QuerySideChainDelegation(types.RialtoNet, delAddr, valAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- delAddr **types.AccAddress**
- valAddr **types.ValAddress**

#### Return
- ***types.DelegationResponse**

### Query SideChain Delegations
```golang
_, err := c.QuerySideChainDelegations(types.RialtoNet, delAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- delAddr **types.AccAddress**
#### Return
- **[]types.DelegationResponse**

### Query SideChain Redelegation
```golang
res, err := c.QuerySideChainRedelegation(types.RialtoNet, delAddr, valSrcAddr, valDstAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- delAddr **types.AccAddress**
- valSrcAddr **types.ValAddress**
- valDstAddr **types.ValAddress**

#### Return
- ***types.Redelegation**

### Query SideChain Redelegations
```golang
_, err = c.QuerySideChainRedelegations(types.RialtoNet, delAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- delAddr **types.AccAddress**
#### Return
- **[]types.Redelegation**

### Query SideChain Unbonding Delegation
```golang
res, err := c.QuerySideChainUnbondingDelegation(types.RialtoNet, valAddr, delAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- delAddr **types.AccAddress**
- valAddr **types.ValAddress**

#### Return
- ***types.UnbondingDelegation**

### Query SideChain Unbonding Delegations
```golang
_, err := c.QuerySideChainUnbondingDelegations(types.RialtoNet, delAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- delAddr **types.AccAddress**
#### Return
- **[]types.UnbondingDelegation**

### Get SideChain UnBonding Delegations By Validator
```golang
_, err := c.GetSideChainUnBondingDelegationsByValidator(types.RialtoNet, valAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- valAddr **types.ValAddress**
#### Return
- **[]types.UnbondingDelegation**

### Get SideChain Redelegations By Validator 
```golang
_, err := c.GetSideChainRedelegationsByValidator(types.RialtoNet, valAddr)
```
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- valAddr **types.ValAddress**
#### Return
- **[]types.Redelegation**

### Get SideChain Pool

This function will return the sum of bonded and liquid BNB. 
```golang
_, err := c.GetSideChainPool(types.RialtoNet)
```

#### Parameters
- sideChainId **string** , "rialto" for current testnet

#### Return
- ***types.Pool**

### Get SideChain Validators Count
```golang
_, err := c.GetSideChainAllValidatorsCount(types.RialtoNet, false)
``` 
#### Parameters
- sideChainId **string** , "rialto" for current testnet
- jailInvolved **bool**, if true, it will return the total validator count(unjailed and jailed); if false, it will return the unjailed validator count. 
#### Return
- **int**