# TwapOracleV3
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/oracles/pricefeeds/v2/TwapOracleV3.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md), [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

This contract implements a Time-Weighted Average Price (TWAP) oracle

Uses a circular buffer to store price _observations and calculate TWAP


## State Variables
### MAX_STALENESS

```solidity
uint256 public immutable MAX_STALENESS = 25 hours
```


### EPOCH_DURATION

```solidity
uint256 public immutable EPOCH_DURATION = 23 hours
```


### oracle

```solidity
IOracleV2 public oracle
```


### _observations

```solidity
Observation[] private _observations
```


### _lastEpochId

```solidity
uint256 private _lastEpochId
```


### _maxObservations

```solidity
uint256 private _maxObservations
```


### twapPriceUsd

```solidity
uint256 public twapPriceUsd
```


### twapPriceRzr

```solidity
uint256 public twapPriceRzr
```


### lastUpdateTime

```solidity
uint256 public lastUpdateTime
```


## Functions
### constructor

Constructor


```solidity
constructor(IOracleV2 oracle_, uint256 maxObservations_, address authority_) ;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`oracle_`|`IOracleV2`|The oracle to use|
|`maxObservations_`|`uint256`|The maximum number of observations|
|`authority_`|`address`|The authority|


### update

Updates the price observation

Can be called by anyone to update the price


```solidity
function update() public onlyExecutor;
```

### observations

Returns an observation


```solidity
function observations(uint256 _index) public view returns (Observation memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_index`|`uint256`|The index of the observation|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Observation`|obs The observation|


### getTwap

Calculates the TWAP over the window size


```solidity
function getTwap() public view returns (uint256 twapRzr, uint256 twapUsd);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`twapRzr`|`uint256`|The time-weighted average price of RZR|
|`twapUsd`|`uint256`|The time-weighted average price of USD|


### getPriceForAmount


```solidity
function getPriceForAmount(uint256 amount)
    external
    view
    override
    returns (uint256 priceRzr, uint256 priceUsd, uint256 lastUpdated);
```

### asset


```solidity
function asset() external view returns (IERC20Metadata);
```

## Events
### ObservationAdded

```solidity
event ObservationAdded(uint256 timestamp, uint256 priceUsd, uint256 priceRzr);
```

### TwapUpdated

```solidity
event TwapUpdated(uint256 twapPriceUsd, uint256 twapPriceRzr);
```

## Structs
### Observation

```solidity
struct Observation {
    uint256 timestamp;
    uint256 priceUsd;
    uint256 priceRzr;
}
```

