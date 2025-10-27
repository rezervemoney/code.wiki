# UniV2LPOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/oracles/pricefeeds/v2/UniV2LPOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)

An oracle for a Uniswap V2 LP token.

This oracle is used to get the price of a Uniswap V2 LP token in RZR and USD.


## State Variables
### amm

```solidity
IUniswapV2Pair public amm
```


### appOracle

```solidity
IAppOracle public appOracle
```


### asset
The asset


```solidity
IERC20Metadata public immutable asset
```


## Functions
### constructor


```solidity
constructor(address _uniV2LP, IAppOracle _appOracle) ;
```

### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256 amount)
    public
    view
    override
    returns (uint256 rzrAssets, uint256 usdAssets, uint256 lastUpdatedAt);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of the asset to get the price of|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrAssets`|`uint256`|The amount of RZR assets|
|`usdAssets`|`uint256`|The amount of USD assets|
|`lastUpdatedAt`|`uint256`|The timestamp of the last update|


