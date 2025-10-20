# IAppOptions
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/ff1853eaf91e5cfac4e81f88812c22cd21c06892/contracts/interfaces/IAppOptions.sol)

**Inherits:**
IERC721Enumerable

Interface for the AppOptions contract that manages RZR token option offerings

Extends ERC721Enumerable to represent each option position as an NFT


## Functions
### rzr

Returns the RZR token contract


```solidity
function rzr() external view returns (IApp);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IApp`|The IApp interface for the RZR token|


### rzrTrackingToken

Returns the RZR tracking token contract used for option accounting


```solidity
function rzrTrackingToken() external view returns (IPermissionedERC20);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`IPermissionedERC20`|The IPermissionedERC20 interface for the tracking token|


### lastPositionId

Returns the ID of the last created position


```solidity
function lastPositionId() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The most recent position ID|


### lastOfferingId

Returns the ID of the last created offering


```solidity
function lastOfferingId() external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The most recent offering ID|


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
) external returns (uint256 offeringId);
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


### manage

Manages an asset


```solidity
function manage(address asset, uint256 amount, address recipient) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`address`|The address of the asset to manage|
|`amount`|`uint256`|The amount of the asset to manage|
|`recipient`|`address`|The address receiving the asset|


### requestRedemption

Requests redemption of an option position


```solidity
function requestRedemption(uint256 positionId, uint256 percentageE18) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to request redemption|
|`percentageE18`|`uint256`|Percentage of the position to redeem (in 18 decimal fixed point, where 1e18 = 100%)|


### cancelRedemption

Cancels redemption of an option position


```solidity
function cancelRedemption(uint256 positionId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to cancel redemption|


### cancelOffering

Cancels an existing offering


```solidity
function cancelOffering(uint256 offeringId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The ID of the offering to cancel|


### buy

Purchases an option position from an active offering


```solidity
function buy(uint256 offeringId, uint256 quoteAmount, address receiver) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The ID of the offering to purchase from|
|`quoteAmount`|`uint256`|Amount of quote tokens to spend on the option|
|`receiver`|`address`|Address that will receive the option position NFT|


### redeem

Redeems an option position to recover quote tokens without exercising

Redemption must be requested first via requestRedemption and the withdrawal delay must have passed


```solidity
function redeem(uint256 positionId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to redeem|


### excercise

Exercises an option position to receive RZR tokens


```solidity
function excercise(uint256 positionId, uint256 percentageE18) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to exercise|
|`percentageE18`|`uint256`|Percentage of the position to exercise (in 18 decimal fixed point, where 1e18 = 100%)|


### blacklist

Blacklists a position


```solidity
function blacklist(uint256 positionId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position to blacklist|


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


## Events
### OfferingCreated
Emitted when a new option offering is created


```solidity
event OfferingCreated(
    uint256 indexed offeringId,
    IERC20 quoteToken,
    uint256 dateEnd,
    uint256 dateStart,
    uint256 maxQuoteToken,
    uint256 redemptionPrice
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The unique identifier for the newly created offering|
|`quoteToken`|`IERC20`|The ERC20 token accepted as payment for this offering|
|`dateEnd`|`uint256`|Timestamp when the offering ends|
|`dateStart`|`uint256`|Timestamp when the offering starts|
|`maxQuoteToken`|`uint256`|Maximum amount of quote tokens that can be collected|
|`redemptionPrice`|`uint256`|Price in quote tokens to redeem the option|

### OptionBought
Emitted when a user buys an option position


```solidity
event OptionBought(
    uint256 indexed offeringId,
    uint256 indexed positionId,
    address indexed receiver,
    uint256 quoteAmountFilled,
    uint256 rzrAmountAllocated,
    uint256 redemptionPrice
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The ID of the offering being purchased from|
|`positionId`|`uint256`|The unique identifier for the newly created position (ERC721 token ID)|
|`receiver`|`address`|The address receiving the option position NFT|
|`quoteAmountFilled`|`uint256`|Amount of quote tokens used to purchase the option|
|`rzrAmountAllocated`|`uint256`|Amount of RZR tokens allocated to this position|
|`redemptionPrice`|`uint256`|The redemption price for this option|

### OptionRedeemed
Emitted when a user redeems their option position


```solidity
event OptionRedeemed(
    uint256 indexed positionId, address indexed redeemer, uint256 quoteAmountRedeemed, uint256 rzrAmountRedeemed
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position being redeemed|
|`redeemer`|`address`|The address redeeming the option|
|`quoteAmountRedeemed`|`uint256`|Amount of quote tokens returned to the redeemer|
|`rzrAmountRedeemed`|`uint256`|Amount of RZR tokens returned from the position|

### OptionExercised
Emitted when a user exercises their option position


```solidity
event OptionExercised(
    uint256 indexed positionId, address indexed exerciser, uint256 quoteAmountExercised, uint256 rzrAmountExercised
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position being exercised|
|`exerciser`|`address`|The address exercising the option|
|`quoteAmountExercised`|`uint256`|Amount of quote tokens used to exercise the option|
|`rzrAmountExercised`|`uint256`|Amount of RZR tokens received from exercising|

### OfferingCanceled
Emitted when an offering is canceled


```solidity
event OfferingCanceled(uint256 indexed offeringId);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`offeringId`|`uint256`|The ID of the offering being canceled|

### RedemptionRequested
Emitted when a redemption is requested


```solidity
event RedemptionRequested(uint256 indexed positionId, uint256 delay, uint256 percentage);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position requesting redemption|
|`delay`|`uint256`|The withdrawal delay in seconds|
|`percentage`|`uint256`|The percentage of the position to redeem|

### RedemptionCancelled
Emitted when a redemption is cancelled


```solidity
event RedemptionCancelled(uint256 indexed positionId);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position cancelling redemption|

### AssetManaged
Emitted when an asset is managed


```solidity
event AssetManaged(address indexed asset, uint256 amount, address indexed recipient);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`address`|The address of the asset|
|`amount`|`uint256`|The amount of the asset|
|`recipient`|`address`|The address receiving the asset|

### PositionBlacklisted
Emitted when a position is blacklisted


```solidity
event PositionBlacklisted(uint256 indexed positionId);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`positionId`|`uint256`|The ID of the position blacklisted|

### PositionTransferred
Emitted when a position is transferred


```solidity
event PositionTransferred(address indexed from, address indexed to, uint256 tokenId, uint256 amount);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`from`|`address`|The address of the sender|
|`to`|`address`|The address of the receiver|
|`tokenId`|`uint256`|The ID of the position|
|`amount`|`uint256`|The amount of the position|

## Structs
### Position
Represents an individual option position held by a user

Each position is represented as an ERC721 token


```solidity
struct Position {
    /// @notice The ID of the offering this position belongs to
    uint256 offeringId;
    /// @notice Total amount of quote tokens used to fill this position
    uint256 quoteAmountFilled;
    /// @notice Amount of quote tokens that have been redeemed
    uint256 quoteAmountRedeemed;
    /// @notice Amount of quote tokens that have been exercised
    uint256 quoteAmountExercised;
    /// @notice Amount of RZR tokens allocated to this position
    uint256 rzrAmountAllocated;
    /// @notice Amount of RZR tokens that have been redeemed
    uint256 rzrAmountRedeemed;
    /// @notice Amount of RZR tokens that have been exercised
    uint256 rzrAmountExercised;
    /// @notice Timestamp when the position can be withdrawn
    uint256 withdrawalTimestamp;
    /// @notice Percentage of the position that has been redeemed
    uint256 withdrawalPercentage;
}
```

### Offering
Represents an option offering campaign

Defines the terms and conditions for an option offering period


```solidity
struct Offering {
    /// @notice The ERC20 token accepted as payment for this offering
    IERC20 quoteToken;
    /// @notice Whether this offering is currently active and accepting purchases
    bool enabled;
    /// @notice Timestamp when the offering ends
    uint256 dateEnd;
    /// @notice Timestamp when the offering starts
    uint256 dateStart;
    /// @notice Maximum amount of quote tokens that can be collected in this offering
    uint256 maxQuoteToken;
    /// @notice Current amount of quote tokens that have been filled
    uint256 filled;
    /// @notice Price in quote tokens to redeem the option (without exercising)
    uint256 redemptionPrice;
    /// @notice Delay before the offering can be withdrawn
    uint256 withdrawalDelay;
}
```

