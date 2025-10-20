# Euler4626Oracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/oracles/pricefeeds/v2/Euler4626Oracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)


## State Variables
### VAULT

```solidity
IERC4626 public immutable VAULT
```


### UNDERLYING_ORACLE

```solidity
IOracleV2 public immutable UNDERLYING_ORACLE
```


### asset

```solidity
IERC20Metadata public immutable asset
```


## Functions
### constructor


```solidity
constructor(IERC4626 _vault, address _underlyingOracle) ;
```

### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256 shares)
    public
    view
    override
    returns (uint256 rzrAssets, uint256 usdAssets, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`shares`|`uint256`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAssets`|`uint256`|The amount of RZR assets|
|`usdAssets`|`uint256`|The amount of USD assets|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


