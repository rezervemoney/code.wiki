# AppUIHelperRead
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/08887ae15caaa808d19c0099a63e3cb8eba089d6/contracts/periphery/ui-helpers/AppUIHelperRead.sol)

**Inherits:**
[AppUIHelperBase](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/periphery/ui-helpers/AppUIHelperBase.sol/abstract.AppUIHelperBase.md)

**Author:**
RZR Protocol


## Functions
### constructor


```solidity
constructor(InitParams memory params) AppUIHelperBase(params);
```

### getTotalProtocolInfo

Get all protocol information


```solidity
function getTotalProtocolInfo()
    external
    view
    returns (
        ProtocolInfo memory protocolInfo,
        ConvertibleProtocolInfo memory convertibleProtocolInfo,
        ProjectedEpochRate memory projectedEpochRate
    );
```

### getUserInfo

Get all protocol information for a user


```solidity
function getUserInfo(address user, address[] memory tokens, address allowanceTarget)
    external
    view
    returns (
        bytes8 referralCode,
        TokenInfo[] memory tokenInfos,
        StakingPositionInfo[] memory stakingPositions,
        ConvertiblePositionInfo[] memory convertiblePositions
    );
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user|
|`tokens`|`address[]`||
|`allowanceTarget`|`address`||


### getProtocolInfo


```solidity
function getProtocolInfo() internal view returns (ProtocolInfo memory protocolInfo);
```

### getSpotPrice


```solidity
function getSpotPrice() public view returns (uint256);
```

### getEthPrice


```solidity
function getEthPrice() public view returns (uint256);
```

### getTokenInfos


```solidity
function getTokenInfos(address user, address[] memory bondTokens, address allowanceTarget)
    public
    view
    returns (TokenInfo[] memory tokenInfos);
```

### getTokenPrice


```solidity
function getTokenPrice(IERC20Metadata token) public view returns (uint256);
```

### getLstPrice


```solidity
function getLstPrice() public view returns (uint256);
```

### getStakingPositions


```solidity
function getStakingPositions(address user) public view returns (StakingPositionInfo[] memory stakingPositions);
```

### getConvertiblePositions


```solidity
function getConvertiblePositions(address user)
    public
    view
    returns (ConvertiblePositionInfo[] memory convertiblePositions);
```

### getConvertiblePositions


```solidity
function getConvertiblePositions(uint256 tokenId)
    public
    view
    returns (ConvertiblePositionInfo memory convertiblePosition);
```

### getConvertiblePositionsByIndex


```solidity
function getConvertiblePositionsByIndex(uint256 startIndex, uint256 endIndex)
    external
    view
    returns (ConvertiblePositionInfo[] memory convertiblePositions);
```

### getTwapPrice


```solidity
function getTwapPrice() public view returns (uint256 price);
```

### getProjectedEpochRate


```solidity
function getProjectedEpochRate() public view returns (ProjectedEpochRate memory projectedEpochRate);
```

### calculateAPR

Calculate the current APR


```solidity
function calculateAPR() public view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The current APR as a percentage (e.g., 1000 = 10%)|


### calculateAPRRaw


```solidity
function calculateAPRRaw(uint256 totalStaked) public view returns (uint256);
```

### getAllStakingPositions


```solidity
function getAllStakingPositions(uint256 startingIndex, uint256 endingIndex)
    external
    view
    returns (StakingPositionInfo[] memory);
```

### getConvertibleProtocolInfo


```solidity
function getConvertibleProtocolInfo() public view returns (ConvertibleProtocolInfo memory convertibleProtocolInfo);
```

