# SpectraCurveOracleLib
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/300feb635a286df5bcfcfefabf7228c6f83cf9bc/contracts/libraries/SpectraCurveOracleLib.sol)

*Utilities for computing prices of Spectra PTs, YTs and LP tokens in Curve CryptoSwap pools.*


## State Variables
### CURVE_UNIT

```solidity
uint256 public constant CURVE_UNIT = 1e18;
```


## Functions
### getPTToAssetRate

This function returns the TWAP rate PT/Asset on a Curve Cryptoswap pool, but takes into account the current rate of IBT
This accounts for special cases where underlying asset becomes insolvent and has decreasing exchangeRate


```solidity
function getPTToAssetRate(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Address of the Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|PT/Underlying exchange rate|


### getPTToAssetRateSNG

This function returns the TWAP rate PT/Asset on a Curve StableSwap NG pool, but takes into account the current rate of IBT
This accounts for special cases where underlying asset becomes insolvent and has decreasing exchangeRate


```solidity
function getPTToAssetRateSNG(address pool) public view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Address of the Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|PT/Underlying exchange rate|


### getPTToIBTRate

*This function returns the TWAP rate PT/IBT on a Curve Cryptoswap pool
This accounts for special cases where underlying asset becomes insolvent and has decreasing exchangeRate*


```solidity
function getPTToIBTRate(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Address of the Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|PT/IBT exchange rate|


### getPTToIBTRateSNG

*This function returns the TWAP rate PT/IBT on a Curve StableSwap NG pool
This accounts for special cases where underlying asset becomes insolvent and has decreasing exchangeRate*


```solidity
function getPTToIBTRateSNG(address pool) public view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Address of the Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|PT/IBT exchange rate|


### getYTToAssetRate

This function returns the TWAP rate YT/Asset on a Curve Cryptoswap pool


```solidity
function getYTToAssetRate(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|YT/Underlying exchange rate|


### getYTToAssetRateSNG

This function returns the TWAP rate YT/Asset on a Curve StableSwap NG pool


```solidity
function getYTToAssetRateSNG(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|YT/Underlying exchange rate|


### getYTToIBTRate

*This function returns the TWAP rate YT/IBT on a Curve Cryptoswap pool*


```solidity
function getYTToIBTRate(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|YT/IBT exchange rate|


### getYTToIBTRateSNG

*This function returns the TWAP rate YT/IBT on a Curve StableSwap NG pool*


```solidity
function getYTToIBTRateSNG(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|YT/IBT exchange rate|


### getLPTToAssetRate

This function returns the TWAP rate LP/Asset on a Curve Cryptoswap , and takes into account the current rate of IBT


```solidity
function getLPTToAssetRate(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Address of the Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|LP/Underlying exchange rate|


### getLPTToIBTRate

*This function returns the TWAP rate LP/IBT on a Curve CryptoSwap pool*


```solidity
function getLPTToIBTRate(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Address of the Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|LP/IBT exchange rate|


### getLPTToAssetRateSNG

This function returns the TWAP rate LP/Asset on a Curve StableSwap NG pool, and takes into account the current rate of IBT


```solidity
function getLPTToAssetRateSNG(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Address of the Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|LP/Underlying exchange rate|


### getLPTToIBTRateSNG

*This function returns the TWAP rate LP/IBT on a Curve StableSwap NG pool*


```solidity
function getLPTToIBTRateSNG(address pool) internal view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`pool`|`address`|Address of the Curve Pool to get rate from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|LP/IBT exchange rate|


## Errors
### PoolLiquidityError

```solidity
error PoolLiquidityError();
```

