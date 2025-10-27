# AppOptions
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/05654aa56fc7215e7a856df3b4891a1b91706350/contracts/core/AppOptions.sol)

**Inherits:**
[IAppOptions](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAppOptions.sol/interface.IAppOptions.md), [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ERC721Enumerable, ReentrancyGuard

Implementation of the options system that allows users to buy and redeem options

This contract handles options positions as NFTs


## State Variables
### rzr
Returns the RZR token contract


```solidity
IApp public rzr
```


### rzrTrackingToken
Returns the RZR tracking token contract used for option accounting


```solidity
IPermissionedERC20 public rzrTrackingToken
```


### lastPositionId
Returns the ID of the last created position


```solidity
uint256 public lastPositionId
```


### lastOfferingId
Returns the ID of the last created offering


```solidity
uint256 public lastOfferingId
```


### _positions

```solidity
mapping(uint256 tokenId => Position position) private _positions
```


### _offerings

```solidity
mapping(uint256 tokenId => Offering offering) private _offerings
```


### blacklisted

```solidity
mapping(uint256 tokenId => bool blacklisted) public blacklisted
```


## Functions
### constructor


```solidity
constructor(address _authority, address _rzr, address _factory) ERC721("RZR Options", "oRZR") ReentrancyGuard();
```

### onlyOwnerOrAuthorized


```solidity
modifier onlyOwnerOrAuthorized(uint256 tokenId) ;
```

### createOffering

Creates a new option offering


```solidity
function createOffering(
    IERC20 quoteToken,
    uint256 dateEnd,
    uint256 dateStart,
    uint256 maxQuoteToken,
    uint256 redemptionPrice,
    uint256 withdrawalDelay
) external onlyGovernor returns (uint256 offeringId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`quoteToken`|`IERC20`|The ERC20 token to accept as payment|
|`dateEnd`|`uint256`|Timestamp when the offering ends|
|`dateStart`|`uint256`|Timestamp when the offering starts|
|`maxQuoteToken`|`uint256`|Maximum amount of quote tokens that can be collected|
|`redemptionPrice`|`uint256`|Price in quote tokens to redeem the option|
|`withdrawalDelay`|`uint256`|Delay in seconds before redemption can be executed|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The unique identifier for the newly created offering|


### cancelOffering

Cancels an existing offering


```solidity
function cancelOffering(uint256 offeringId) external onlyGuardianOrGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The ID of the offering to cancel|


### buy

Purchases an option position from an active offering


```solidity
function buy(uint256 offeringId, uint256 quoteAmount, address receiver) external nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The ID of the offering to purchase from|
|`quoteAmount`|`uint256`|Amount of quote tokens to spend on the option|
|`receiver`|`address`|Address that will receive the option position NFT|


### requestRedemption

Requests redemption of an option position


```solidity
function requestRedemption(uint256 positionId, uint256 percentageE18) external onlyOwnerOrAuthorized(positionId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to request redemption|
|`percentageE18`|`uint256`|Percentage of the position to redeem (in 18 decimal fixed point, where 1e18 = 100%)|


### cancelRedemption

Cancels redemption of an option position


```solidity
function cancelRedemption(uint256 positionId) external onlyOwnerOrAuthorized(positionId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to cancel redemption|


### redeem

Redeems an option position to recover quote tokens without exercising

Redemption must be requested first via requestRedemption and the withdrawal delay must have passed


```solidity
function redeem(uint256 positionId) external nonReentrant onlyOwnerOrAuthorized(positionId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to redeem|


### excercise

Exercises an option position to receive RZR tokens


```solidity
function excercise(uint256 positionId, uint256 percentageE18)
    external
    nonReentrant
    onlyOwnerOrAuthorized(positionId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to exercise|
|`percentageE18`|`uint256`|Percentage of the position to exercise (in 18 decimal fixed point, where 1e18 = 100%)|


### manage

Manages an asset


```solidity
function manage(address asset, uint256 amount, address recipient) external onlyReserveManager;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`address`|The address of the asset to manage|
|`amount`|`uint256`|The amount of the asset to manage|
|`recipient`|`address`|The address receiving the asset|


### getPosition

Retrieves the details of a specific position


```solidity
function getPosition(uint256 positionId) external view returns (Position memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to query|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Position`|The Position struct containing all position details|


### getOffering

Retrieves the details of a specific offering


```solidity
function getOffering(uint256 offeringId) external view returns (Offering memory);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The ID of the offering to query|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`Offering`|The Offering struct containing all offering details|


### blacklist


```solidity
function blacklist(uint256 tokenId) external onlyGuardianOrGovernor;
```

### _checkPositionInvariants

Check that the position invariants are satisfied


```solidity
function _checkPositionInvariants(Position memory p, Offering memory o) internal pure;
```

### _checkPercentage


```solidity
function _checkPercentage(uint256 percentageE18) internal pure;
```

### _treasury


```solidity
function _treasury() internal view returns (address);
```

### _onlyOwnerOrAuthorized


```solidity
function _onlyOwnerOrAuthorized(uint256 tokenId) internal view;
```

### _onlyNotBlacklisted


```solidity
function _onlyNotBlacklisted(uint256 tokenId) internal view;
```

### _notUnderWithdrawalDelay


```solidity
function _notUnderWithdrawalDelay(uint256 positionId) internal view;
```

### _update


```solidity
function _update(address to, uint256 tokenId, address auth) internal override returns (address from);
```

### _updateTrackingTokens


```solidity
function _updateTrackingTokens(address receiver, uint256 added, uint256 removed) internal;
```

### _rzrAmount


```solidity
function _rzrAmount(Position memory p) internal pure returns (uint256);
```

