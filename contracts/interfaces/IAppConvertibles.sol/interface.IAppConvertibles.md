# IAppConvertibles
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4eaf41c1d58147ae967907d99621cd8bad0bd43c/contracts/interfaces/IAppConvertibles.sol)

**Inherits:**
IERC721Enumerable

**Author:**
RZR Protocol

Interface for the RZR Convertibles system


## Functions
### claimableInterest

Get the claimable interest for a convertible position


```solidity
function claimableInterest(uint256 tokenId)
    external
    view
    returns (uint256 interestClaimable, uint256 totalInterestClaimed);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID that the interest was claimed from|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`interestClaimable`|`uint256`|interestClaimable Amount of interest claimable|
|`totalInterestClaimed`|`uint256`|Total amount of interest claimed|


### claimInterest

Claim interest from a convertible position


```solidity
function claimInterest(uint256 tokenId, bool unwrap4626)
    external
    returns (uint256 interestClaimed, uint256 totalInterestClaimed);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID to claim interest from|
|`unwrap4626`|`bool`|Whether to unwrap the interest from the 4626 vault|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`interestClaimed`|`uint256`|interestClaimed Amount of interest claimed|
|`totalInterestClaimed`|`uint256`|Total amount of interest claimed|


### MAX_LOCK_DURATION

Maximum lock duration for convertible positions (4 years)


```solidity
function MAX_LOCK_DURATION() external view returns (uint256 value);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`value`|`uint256`|The maximum lock duration in seconds|


### MIN_LOCK_DURATION

Minimum lock duration for convertible positions (30 days)


```solidity
function MIN_LOCK_DURATION() external view returns (uint256 value);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`value`|`uint256`|The minimum lock duration in seconds|


### MAX_ORACLE_STALENESS

Maximum age of oracle price data before considered stale (1 day)


```solidity
function MAX_ORACLE_STALENESS() external view returns (uint256 value);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`value`|`uint256`|The maximum oracle staleness period in seconds|


### MIN_BOND_DURATION

Minimum bond duration for convertible positions (7 days)


```solidity
function MIN_BOND_DURATION() external view returns (uint256 value);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`value`|`uint256`|The minimum bond duration in seconds|


### rzr

The RZR token contract


```solidity
function rzr() external view returns (IApp rzr);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzr`|`IApp`|rzr The RZR token contract address|


### stakingPowerToken

The tracking token for loan positions


```solidity
function stakingPowerToken() external view returns (IPermissionedERC20 stakingPowerToken);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`stakingPowerToken`|`IPermissionedERC20`|stakingPowerToken The loan tracking token contract address|


### rzrTrackingToken

The tracking token for RZR convertible positions


```solidity
function rzrTrackingToken() external view returns (IPermissionedERC20 rzrTrackingToken);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`rzrTrackingToken`|`IPermissionedERC20`|rzrTrackingToken The RZR tracking token contract address|


### oracle

The oracle contract for price feeds


```solidity
function oracle() external view returns (IAppOracle oracle);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`oracle`|`IAppOracle`|  The oracle contract address|


### twapOracle

The TWAP oracle contract for conversion price validation


```solidity
function twapOracle() external view returns (IOracleV2 twapOracle);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`twapOracle`|`IOracleV2`|The TWAP oracle contract address|


### spotOracle

The spot oracle contract for conversion price validation


```solidity
function spotOracle() external view returns (IOracleV2 spotOracle);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`spotOracle`|`IOracleV2`|The spot oracle contract address|


### lastId

The last issued token ID


```solidity
function lastId() external view returns (uint256 lastId);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`lastId`|`uint256`|The most recent token ID|


### factory

The factory contract for creating permissioned ERC20 tokens


```solidity
function factory() external view returns (IPermissionedERC20Factory factory);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`factory`|`IPermissionedERC20Factory`|factory The factory contract address|


### totalStaked

Total amount of loan tokens staked across all positions


```solidity
function totalStaked(address loanToken) external view returns (uint256 totalStaked);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`totalStaked`|`uint256`|The total staked amount|


### totalConvertible

Total amount of RZR tokens convertible across all positions


```solidity
function totalConvertible() external view returns (uint256 totalConvertible);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`totalConvertible`|`uint256`|The total convertible amount|


### variables

Contract variables for conversion premiums and interest rates


```solidity
function variables(IERC20 _loanToken) external view returns (Variables memory vars);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_loanToken`|`IERC20`|The loan token that was enabled|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`vars`|`Variables`|The contract variables|


### positions

Get position details for a specific token ID


```solidity
function positions(uint256 tokenId) external view returns (Position memory position);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`position`|`Position`|The position details|


### initialize

Initialize the convertibles contract


```solidity
function initialize(
    address _rzr,
    address _oracle,
    address _spotOracle,
    address _twapOracle,
    address _authority,
    address _factory
) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzr`|`address`|The RZR token contract address|
|`_oracle`|`address`|The oracle contract address for price feeds|
|`_spotOracle`|`address`|The spot oracle contract address|
|`_twapOracle`|`address`|The TWAP oracle contract address|
|`_authority`|`address`|The authority contract address|
|`_factory`|`address`||


### enableToken

Enable a new loan token for convertible positions


```solidity
function enableToken(
    IERC20Metadata loanToken,
    uint256 _minConversionPremium,
    uint256 _maxConversionPremium,
    uint256 _minFixedInterestRate,
    uint256 _maxFixedInterestRate,
    uint256 _debtCap
) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`loanToken`|`IERC20Metadata`|The loan token to enable|
|`_minConversionPremium`|`uint256`|Minimum conversion premium (in basis points)|
|`_maxConversionPremium`|`uint256`|Maximum conversion premium (in basis points)|
|`_minFixedInterestRate`|`uint256`|Minimum fixed interest rate per second|
|`_maxFixedInterestRate`|`uint256`|Maximum fixed interest rate per second|
|`_debtCap`|`uint256`|Maximum debt of convertible positions|


### setVariables

Set contract variables (governance only)


```solidity
function setVariables(
    IERC20 _loanToken,
    uint256 _minConversionPremium,
    uint256 _maxConversionPremium,
    uint256 _minFixedInterestRate,
    uint256 _maxFixedInterestRate,
    uint256 _debtCap
) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_loanToken`|`IERC20`|The loan token that was enabled|
|`_minConversionPremium`|`uint256`|Minimum conversion premium (in basis points)|
|`_maxConversionPremium`|`uint256`|Maximum conversion premium (in basis points)|
|`_minFixedInterestRate`|`uint256`|Minimum fixed interest rate per second|
|`_maxFixedInterestRate`|`uint256`|Maximum fixed interest rate per second|
|`_debtCap`|`uint256`|Maximum debt of convertible positions|


### stake

Create a new convertible position by staking loan tokens


```solidity
function stake(IERC20 loanToken, uint256 amount, uint256 lockDuration, address receiver)
    external
    returns (
        uint256 tokenId,
        uint256 conversionPrice,
        uint256 conversionAmount,
        uint256 fixedInterestRate,
        uint256 fixedInterestRateAmount,
        uint256 stakingPower
    );
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`loanToken`|`IERC20`||
|`amount`|`uint256`|Amount of loan tokens to stake|
|`lockDuration`|`uint256`|Duration to lock the position (must be between MIN and MAX)|
|`receiver`|`address`|The address to receive the convertible position|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID for the new position|
|`conversionPrice`|`uint256`|Price at which conversion can occur|
|`conversionAmount`|`uint256`|Amount of RZR tokens convertible|
|`fixedInterestRate`|`uint256`|Fixed interest rate per second|
|`fixedInterestRateAmount`|`uint256`|Fixed interest rate amount|
|`stakingPower`|`uint256`|Amount of staking power tokens received|


### convert

Convert a convertible position to RZR tokens


```solidity
function convert(uint256 tokenId) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID to convert|


### redeem

Redeem a convertible position for loan tokens + accumulated interest


```solidity
function redeem(uint256 tokenId, bool unwrap4626) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID to redeem|
|`unwrap4626`|`bool`|Whether to unwrap the loan tokens from the 4626 vault|


### split

Split a convertible position into two positions


```solidity
function split(uint256 tokenId, uint256 percentageE18) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID to split|
|`percentageE18`|`uint256`|The percentage to split (0-1e18 representing 0-100%)|


### getOfferings

Calculate conversion terms for a given amount and lock duration


```solidity
function getOfferings(IERC20 loanToken, uint256 amountLoan, uint256 lockDuration)
    external
    view
    returns (uint256 conversionPrice, uint256 conversionAmount, uint256 fixedInterestRate);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`loanToken`|`IERC20`|The loan token that was enabled|
|`amountLoan`|`uint256`|Amount of loan tokens to stake|
|`lockDuration`|`uint256`|Duration to lock the position|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`conversionPrice`|`uint256`|Price at which conversion can occur|
|`conversionAmount`|`uint256`|Amount of RZR tokens convertible|
|`fixedInterestRate`|`uint256`|Fixed interest rate per second|


### execute

Executes a function on the contract


```solidity
function execute(address target, bytes memory data) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`target`|`address`|The target contract|
|`data`|`bytes`|The data to execute|


## Events
### Staked
Emitted when a user creates a new convertible position


```solidity
event Staked(
    address indexed user,
    uint256 indexed tokenId,
    uint256 amountStaked,
    uint256 amountConvertible,
    uint256 lockDuration,
    uint256 priceEntry,
    uint256 priceConversion,
    uint256 fixedInterestPerSecond
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user who staked|
|`tokenId`|`uint256`|The NFT token ID for the new position|
|`amountStaked`|`uint256`|Amount of loan tokens staked|
|`amountConvertible`|`uint256`|Amount of RZR tokens convertible|
|`lockDuration`|`uint256`|Lock duration for the position|
|`priceEntry`|`uint256`|Price when the position was created|
|`priceConversion`|`uint256`|Price at which conversion can occur|
|`fixedInterestPerSecond`|`uint256`|Fixed interest rate per second|

### Converted
Emitted when a user converts their convertible position to RZR tokens


```solidity
event Converted(
    address indexed user,
    uint256 indexed tokenId,
    uint256 amountStaked,
    uint256 amountConvertible,
    uint256 twapPrice
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user who converted|
|`tokenId`|`uint256`|The NFT token ID that was converted|
|`amountStaked`|`uint256`|Amount of loan tokens that were staked|
|`amountConvertible`|`uint256`|Amount of RZR tokens that were convertible|
|`twapPrice`|`uint256`|The TWAP price that triggered the conversion|

### Redeemed
Emitted when a user redeems their convertible position for loan tokens + interest


```solidity
event Redeemed(
    address indexed user,
    uint256 indexed tokenId,
    uint256 amountStaked,
    uint256 amountConvertible,
    uint256 interestAccumulated
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user who redeemed|
|`tokenId`|`uint256`|The NFT token ID that was redeemed|
|`amountStaked`|`uint256`|Amount of loan tokens that were staked|
|`amountConvertible`|`uint256`|Amount of RZR tokens that were convertible|
|`interestAccumulated`|`uint256`|Amount of interest accumulated and paid out|

### VariablesUpdated
Emitted when governance updates the contract variables


```solidity
event VariablesUpdated(
    IERC20 indexed loanToken,
    uint256 minConversionPremium,
    uint256 maxConversionPremium,
    uint256 minFixedInterestRate,
    uint256 maxFixedInterestRate,
    uint256 debtCap
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`loanToken`|`IERC20`|The loan token that was enabled|
|`minConversionPremium`|`uint256`|New minimum conversion premium|
|`maxConversionPremium`|`uint256`|New maximum conversion premium|
|`minFixedInterestRate`|`uint256`|New minimum fixed interest rate per second|
|`maxFixedInterestRate`|`uint256`|New maximum fixed interest rate per second|
|`debtCap`|`uint256`|New maximum debt of convertible positions|

### PositionTransferred
Emitted when a convertible NFT is transferred between addresses


```solidity
event PositionTransferred(
    address indexed from,
    address indexed to,
    uint256 indexed tokenId,
    uint256 amountStaked,
    uint256 amountConvertible
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`from`|`address`|The address transferring the position|
|`to`|`address`|The address receiving the position|
|`tokenId`|`uint256`|The NFT token ID being transferred|
|`amountStaked`|`uint256`|Amount of loan tokens staked in the position|
|`amountConvertible`|`uint256`|Amount of RZR tokens convertible in the position|

### PositionSplit
Emitted when a convertible position is split into two positions


```solidity
event PositionSplit(
    address indexed user,
    uint256 indexed originalTokenId,
    uint256 indexed newTokenId,
    uint256 originalAmountStaked,
    uint256 newAmountStaked,
    uint256 originalAmountConvertible,
    uint256 newAmountConvertible,
    uint256 percentageE18
);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user who split the position|
|`originalTokenId`|`uint256`|The original NFT token ID|
|`newTokenId`|`uint256`|The new NFT token ID created from the split|
|`originalAmountStaked`|`uint256`|Total amount staked in the original position|
|`newAmountStaked`|`uint256`|Amount staked in the new position|
|`originalAmountConvertible`|`uint256`|Total amount convertible in the original position|
|`newAmountConvertible`|`uint256`|newAmountConvertible Amount convertible in the new position|
|`percentageE18`|`uint256`|The percentage used for the split (in basis points)|

### InterestClaimed
Emitted when a user claims interest from a convertible position


```solidity
event InterestClaimed(address indexed user, uint256 indexed tokenId, uint256 interestClaimed);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The address of the user who claimed interest|
|`tokenId`|`uint256`|The NFT token ID that the interest was claimed from|
|`interestClaimed`|`uint256`|interestClaimed Amount of interest claimed|

### TokenEnabled
Emitted when a token is enabled


```solidity
event TokenEnabled(address indexed token);
```

**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`token`|`address`|The token that was enabled|

## Structs
### Position
Position data structure for convertible positions


```solidity
struct Position {
    IERC4626 asset;
    uint256 amountStaked;
    uint256 amountConvertible;
    uint256 stakingPower;
    uint256 fixedInterestRate;
    uint256 fixedInterestClaimed;
    uint256 lockDuration;
    uint256 lockStartTime;
    uint256 priceConversion;
    uint256 priceEntry;
}
```

**Properties**

|Name|Type|Description|
|----|----|-----------|
|`asset`|`IERC4626`||
|`amountStaked`|`uint256`|Amount of loan tokens staked in this position|
|`amountConvertible`|`uint256`|Amount of RZR tokens convertible in this position|
|`stakingPower`|`uint256`||
|`fixedInterestRate`|`uint256`|Fixed interest rate per second for this position|
|`fixedInterestClaimed`|`uint256`|Amount of interest claimed by user|
|`lockDuration`|`uint256`|Lock duration for this position|
|`lockStartTime`|`uint256`|Timestamp when the lock period started|
|`priceConversion`|`uint256`|Price at which conversion can occur|
|`priceEntry`|`uint256`|Price when the position was created|

### Variables
Contract configuration variables


```solidity
struct Variables {
    IPermissionedERC20 trackingToken;
    uint256 minConversionPremium;
    uint256 maxConversionPremium;
    uint256 minFixedInterestRate;
    uint256 maxFixedInterestRate;
    uint256 debtCap;
}
```

**Properties**

|Name|Type|Description|
|----|----|-----------|
|`trackingToken`|`IPermissionedERC20`||
|`minConversionPremium`|`uint256`|Minimum conversion premium (in basis points)|
|`maxConversionPremium`|`uint256`|Maximum conversion premium (in basis points)|
|`minFixedInterestRate`|`uint256`|Minimum fixed interest rate per second|
|`maxFixedInterestRate`|`uint256`|Maximum fixed interest rate per second|
|`debtCap`|`uint256`||

