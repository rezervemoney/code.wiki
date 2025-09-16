# BeaconOracleV2CL
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/6fdd612cd60f320cc4a715fe35b945ecf89f7578/contracts/oracles/pricefeeds/others/BeaconOracleV2CL.sol)

**Inherits:**
[IAggregatorV3](/contracts/interfaces/IAggregatorV3.sol/interface.IAggregatorV3.md), [AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md)

This contract is a wrapper around an IOracleV2 that allows for the beacon to be updated.


## State Variables
### beacon
The beacon to use


```solidity
IOracleV2 public beacon;
```


## Functions
### constructor

Constructor


```solidity
constructor(IOracleV2 _beacon, address _authority);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_beacon`|`IOracleV2`|The initial beacon|
|`_authority`|`address`||


### setBeacon

Sets the beacon


```solidity
function setBeacon(IOracleV2 _beacon) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_beacon`|`IOracleV2`|The new beacon|


### _setBeacon

Sets the beacon


```solidity
function _setBeacon(IOracleV2 _beacon) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_beacon`|`IOracleV2`|The new beacon|


### getPrice


```solidity
function getPrice() public view returns (int256 usd, uint256 lastUpdatedAt);
```

### decimals

Returns the number of decimals used to get its user representation


```solidity
function decimals() external pure override returns (uint8);
```

### description

Returns the description of the oracle


```solidity
function description() external pure override returns (string memory);
```

### version

Returns the version of the oracle


```solidity
function version() external pure override returns (uint256);
```

### latestAnswer

Returns the latest answer (TWAP price)


```solidity
function latestAnswer() external view override returns (int256);
```

### latestRoundData

Returns the latest round data

*Returns the TWAP as the answer with current timestamp*


```solidity
function latestRoundData()
    public
    view
    override
    returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
```

### getRoundData

Returns round data for a specific round

*For this implementation, returns the same as latestRoundData*


```solidity
function getRoundData(uint80)
    external
    view
    override
    returns (uint80 roundId, int256 answer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound);
```

## Events
### BeaconUpdated
Event emitted when the beacon is updated


```solidity
event BeaconUpdated(IOracleV2 indexed newBeacon);
```

