# AppConvertibles
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/a5111dde26f1cf544b5d804b2d375cd7f034ab89/contracts/core/AppConvertibles.sol)

**Inherits:**
[IAppConvertibles](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/interfaces/IAppConvertibles.sol/interface.IAppConvertibles.md), [AppAccessControlled](/home/runner/work/contracts-rezerve/contracts-rezerve/docs/src/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ERC721EnumerableUpgradeable, ReentrancyGuardUpgradeable

**Author:**
RZR Protocol

Implementation of the convertibles system that allows users to purchase convertibles with quote tokens

This contract handles convertibles creation, management, and NFT-based convertibles positions


## State Variables
### MAX_LOCK_DURATION
Maximum lock duration for convertible positions (4 years)


```solidity
uint256 public immutable MAX_LOCK_DURATION = 4 * 365 days
```


### MIN_LOCK_DURATION
Minimum lock duration for convertible positions (30 days)


```solidity
uint256 public immutable MIN_LOCK_DURATION = 30 days
```


### MAX_ORACLE_STALENESS
Maximum age of oracle price data before considered stale (1 day)


```solidity
uint256 public immutable MAX_ORACLE_STALENESS = 1 days
```


### MIN_BOND_DURATION
Minimum bond duration for convertible positions (7 days)


```solidity
uint256 public immutable MIN_BOND_DURATION = 7 days
```


### rzr
The RZR token contract


```solidity
IApp public rzr
```


### stakingPowerToken
The tracking token for loan positions


```solidity
IPermissionedERC20 public stakingPowerToken
```


### rzrTrackingToken
The tracking token for RZR convertible positions


```solidity
IPermissionedERC20 public rzrTrackingToken
```


### oracle
The oracle contract for price feeds


```solidity
IAppOracle public oracle
```


### spotOracle
The spot oracle contract for conversion price validation


```solidity
IOracleV2 public spotOracle
```


### twapOracle
The TWAP oracle contract for conversion price validation


```solidity
IOracleV2 public twapOracle
```


### lastId
The last issued token ID


```solidity
uint256 public lastId
```


### totalConvertible
Total amount of RZR tokens convertible across all positions


```solidity
uint256 public totalConvertible
```


### _positions
Mapping of tokenId to position


```solidity
mapping(uint256 tokenId => Position) private _positions
```


### _variables
Mapping of loan token to variables


```solidity
mapping(IERC20 loanToken => Variables variables) private _variables
```


### factory
The factory contract for creating permissioned ERC20 tokens


```solidity
IPermissionedERC20Factory public factory
```


## Functions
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
) external initializer;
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


### onlyOwnerOrAuthorized


```solidity
modifier onlyOwnerOrAuthorized(uint256 tokenId) ;
```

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
) external onlyGovernor;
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


### positions

Get position details for a specific token ID


```solidity
function positions(uint256 tokenId) public view returns (Position memory position);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`position`|`Position`|The position details|


### variables

Contract variables for conversion premiums and interest rates


```solidity
function variables(IERC20 _loanToken) public view returns (Variables memory vars);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_loanToken`|`IERC20`|The loan token that was enabled|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`vars`|`Variables`|The contract variables|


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
) external onlyGovernor;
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
    nonReentrant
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
function convert(uint256 tokenId) external nonReentrant onlyOwnerOrAuthorized(tokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID to convert|


### redeem

Redeem a convertible position for loan tokens + accumulated interest


```solidity
function redeem(uint256 tokenId, bool unwrap4626) external nonReentrant onlyOwnerOrAuthorized(tokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID to redeem|
|`unwrap4626`|`bool`|Whether to unwrap the loan tokens from the 4626 vault|


### split

Split a convertible position into two positions


```solidity
function split(uint256 tokenId, uint256 percentageE18) external nonReentrant onlyOwnerOrAuthorized(tokenId);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|The NFT token ID to split|
|`percentageE18`|`uint256`|The percentage to split (0-1e18 representing 0-100%)|


### claimInterest

Claim interest from a convertible position


```solidity
function claimInterest(uint256 tokenId, bool unwrap4626)
    external
    nonReentrant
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


### totalStaked

Total amount of loan tokens staked across all positions


```solidity
function totalStaked(address loanToken) external view returns (uint256);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|totalStaked The total staked amount|


### claimableInterest

Get the claimable interest for a convertible position


```solidity
function claimableInterest(uint256 tokenId)
    public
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


### getOfferings

Calculate conversion terms for a given amount and lock duration


```solidity
function getOfferings(IERC20 loanToken, uint256 amountLoan, uint256 lockDuration)
    public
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
function execute(address target, bytes memory data) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`target`|`address`|The target contract|
|`data`|`bytes`|The data to execute|


### _claimableInterest


```solidity
function _claimableInterest(uint256 tokenId)
    internal
    view
    returns (uint256 interestClaimable, uint256 totalInterestClaimed);
```

### _interestAccumulated

Calculates the interest accumulated on a position


```solidity
function _interestAccumulated(
    uint256 amount,
    uint256 interestRatePerYear,
    uint256 currentTime,
    uint256 lockStartTime,
    uint256 lockDuration
) internal pure returns (uint256 interest);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of loan tokens staked|
|`interestRatePerYear`|`uint256`|The interest rate per year|
|`currentTime`|`uint256`||
|`lockStartTime`|`uint256`|The timestamp when the lock period started|
|`lockDuration`|`uint256`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`interest`|`uint256`|The interest accumulated in loan tokens|


### _baseURI

Returns the base URI for the NFT metadata


```solidity
function _baseURI() internal view virtual override returns (string memory baseURI);
```
**Returns**

|Name|Type|Description|
|----|----|-----------|
|`baseURI`|`string`|The base URI string|


### _update


```solidity
function _update(address to, uint256 tokenId, address auth) internal override returns (address from);
```

### _getPrice


```solidity
function _getPrice(IERC20 asset) internal view returns (uint256 price);
```

### _getSpotPrice


```solidity
function _getSpotPrice() internal view returns (uint256 price);
```

### _getTwapPrice


```solidity
function _getTwapPrice() internal view returns (uint256 price);
```

### _scale

Scales a value between a minimum and maximum value based on a lock duration


```solidity
function _scale(uint256 max, uint256 min, uint256 lockDuration) internal pure returns (uint256 value);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`max`|`uint256`|The maximum value|
|`min`|`uint256`|The minimum value|
|`lockDuration`|`uint256`|The lock duration|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`value`|`uint256`|The scaled value|


### _scaleAmount


```solidity
function _scaleAmount(IERC20 loanToken, uint256 amount) internal view returns (uint256 amountScaled);
```

### _getStakingPower


```solidity
function _getStakingPower(IERC20 loanToken, uint256 amount, uint256 duration)
    internal
    view
    returns (uint256 stakingPower);
```

### _onlyOwnerOrAuthorized


```solidity
function _onlyOwnerOrAuthorized(uint256 tokenId) internal view;
```

