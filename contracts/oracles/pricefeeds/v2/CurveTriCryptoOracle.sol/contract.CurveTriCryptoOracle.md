# CurveTriCryptoOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/oracles/pricefeeds/v2/CurveTriCryptoOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md)

An oracle for a Balancer LP token.


## State Variables
### appOracle
The app oracle


```solidity
IAppOracle public immutable appOracle
```


### asset
Get the asset of the oracle


```solidity
IERC20Metadata public immutable asset
```


### pool
The Curve TriCrypto pool


```solidity
ICurveTriCrypto public immutable pool
```


## Functions
### constructor

Constructor


```solidity
constructor(address _curveTriCrypto, IAppOracle _appOracle) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_curveTriCrypto`|`address`|The Curve TriCrypto pool|
|`_appOracle`|`IAppOracle`|The app oracle|


### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256 amount)
    public
    view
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


### _checkOracle


```solidity
function _checkOracle(address token) internal view;
```

