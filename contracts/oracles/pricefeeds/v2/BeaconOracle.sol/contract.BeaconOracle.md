# BeaconOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/oracles/pricefeeds/v2/BeaconOracle.sol)

**Inherits:**
[IOracleV2](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IOracleV2.sol/interface.IOracleV2.md), Ownable

This contract is a wrapper around an IOracleV2 that allows for the beacon to be updated.


## State Variables
### beacon
The beacon to use


```solidity
IOracleV2 public beacon
```


### asset
The asset


```solidity
IERC20Metadata public immutable asset
```


## Functions
### constructor

Constructor


```solidity
constructor(IOracleV2 _beacon, address _asset) Ownable(msg.sender);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_beacon`|`IOracleV2`|The initial beacon|
|`_asset`|`address`||


### setBeacon

Sets the beacon


```solidity
function setBeacon(IOracleV2 _beacon) external onlyOwner;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_beacon`|`IOracleV2`|The new beacon|


### getPriceForAmount

Get the price of an asset for a given amount

If the asset is an LP token, the RZR and USD amounts are the amounts of RZR and USD in the LP


```solidity
function getPriceForAmount(uint256 amount)
    external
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


### _setBeacon

Sets the beacon


```solidity
function _setBeacon(IOracleV2 _beacon) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_beacon`|`IOracleV2`|The new beacon|


## Events
### BeaconUpdated
Event emitted when the beacon is updated


```solidity
event BeaconUpdated(IOracleV2 indexed newBeacon);
```

