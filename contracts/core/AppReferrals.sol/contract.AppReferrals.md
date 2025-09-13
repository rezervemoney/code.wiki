# AppReferrals
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/55ed7511931a16f591cb9fe32eeb45dd9335139c/contracts/core/AppReferrals.sol)

**Inherits:**
[AppAccessControlled](/contracts/core/AppAccessControlled.sol/abstract.AppAccessControlled.md), ReentrancyGuardUpgradeable, [IAppReferrals](/contracts/interfaces/IAppReferrals.sol/interface.IAppReferrals.md)

This contract is used to track referrals and rewards

*Reward calculations are done off-chain in future yields*


## State Variables
### bondDepository

```solidity
IAppBondDepository public bondDepository;
```


### staking

```solidity
IAppStaking public staking;
```


### app

```solidity
IApp public app;
```


### treasury

```solidity
IAppTreasury public treasury;
```


### staking4626

```solidity
IStaking4626 public staking4626;
```


### merkleRoot

```solidity
bytes32 public merkleRoot;
```


### enableWhitelisting

```solidity
bool public enableWhitelisting;
```


### claimedRewards

```solidity
mapping(address user => uint256 claimed) public claimedRewards;
```


### whitelisted

```solidity
mapping(address user => bool whitelisted) public whitelisted;
```


### trackedReferrals

```solidity
mapping(address user => address referrer) public trackedReferrals;
```


### _referrals

```solidity
mapping(address referrer => EnumerableSet.AddressSet referrals) private _referrals;
```


### referrerCodes

```solidity
mapping(address user => bytes8 code) public referrerCodes;
```


### referralCodes

```solidity
mapping(bytes8 code => address user) public referralCodes;
```


### merkleServer

```solidity
address public merkleServer;
```


### totalClaimed

```solidity
uint256 public totalClaimed;
```


## Functions
### initialize

Initializes the contract


```solidity
function initialize(
    address _bondDepository,
    address _staking,
    address _app,
    address _treasury,
    address _staking4626,
    address _authority
) external reinitializer(4);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_bondDepository`|`address`|The address of the bond depository|
|`_staking`|`address`|The address of the staking contract|
|`_app`|`address`|The address of the app|
|`_treasury`|`address`|The address of the treasury|
|`_staking4626`|`address`|The address of the staking4626 contract|
|`_authority`|`address`|The address of the authority|


### setMerkleServer

Sets the merkle server


```solidity
function setMerkleServer(address _merkleServer) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_merkleServer`|`address`|The merkle server address|


### setEnableWhitelisting

Sets the enable whitelisting


```solidity
function setEnableWhitelisting(bool _enableWhitelisting) external onlyGovernor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_enableWhitelisting`|`bool`|The enable whitelisting|


### setMerkleRoot

Sets the merkle root for the current week


```solidity
function setMerkleRoot(bytes32 _merkleRoot) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_merkleRoot`|`bytes32`|The merkle root for the week|


### claimRewards

Claims rewards using a merkle proof

*The proofs are the two parts of the merkle proof*


```solidity
function claimRewards(ClaimRewardsInput[] calldata inputs) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`inputs`|`ClaimRewardsInput[]`|The inputs for the rewards to claim|


### registerReferralCode

Registers a referral code for the caller


```solidity
function registerReferralCode(bytes8 _code) external;
```

### registerReferralCodeFor

Registers a referral code for the given referrer


```solidity
function registerReferralCodeFor(bytes8 _code, address _referrer) external onlyExecutor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_code`|`bytes8`|The referral code to register|
|`_referrer`|`address`|The referrer to register the referral code for|


### whitelist

Whitelists an address


```solidity
function whitelist(address _user) external onlyExecutor;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The address to whitelist|


### totalReferralsMade

Gets the total number of referrals made by a referrer


```solidity
function totalReferralsMade(address _referrer) external view returns (uint256);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_referrer`|`address`|The referrer to get the total number of referrals for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`<none>`|`uint256`|The total number of referrals made by the referrer|


### getReferrals

Gets all referrals for a referrer


```solidity
function getReferrals(address _referrer) external view returns (address[] memory referrals);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_referrer`|`address`||

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`referrals`|`address[]`|Array of addresses that were referred|


### stakeWithReferral

Stakes RZR tokens with a referral code


```solidity
function stakeWithReferral(uint256 amount, uint256 declaredValue, bytes8 _referralCode, address _to)
    external
    nonReentrant
    returns (uint256 tokenId, uint256 taxPaid);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of RZR tokens to stake|
|`declaredValue`|`uint256`|The declared value of the stake|
|`_referralCode`|`bytes8`|The referral code to use|
|`_to`|`address`|The address to stake for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`tokenId`|`uint256`|tokenId_ The ID of the created stake position NFT|
|`taxPaid`|`uint256`|taxPaid_ The amount of tax paid|


### lendWithReferral


```solidity
function lendWithReferral(uint256 amount, bytes8 _referralCode, address _to)
    external
    nonReentrant
    returns (uint256 tokenId, uint256 taxPaid);
```

### stakeIntoLSTWithReferral

Stakes RZR tokens with a referral code into the LST


```solidity
function stakeIntoLSTWithReferral(uint256 amount, bytes8 _referralCode, address _to)
    external
    nonReentrant
    returns (uint256 minted);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`amount`|`uint256`|The amount of RZR tokens to stake|
|`_referralCode`|`bytes8`|The referral code to use|
|`_to`|`address`|The address to stake for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`minted`|`uint256`|The amount of tokens minted|


### bondWithReferral

Buys a bond with a referral code


```solidity
function bondWithReferral(
    uint256 _id,
    uint256 _amount,
    uint256 _maxPrice,
    uint256 _minPayout,
    bytes8 _referralCode,
    address _to
) external nonReentrant returns (uint256 payout_, uint256 tokenId_);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_id`|`uint256`|The ID of the bond to buy|
|`_amount`|`uint256`|The amount of quote tokens to pay|
|`_maxPrice`|`uint256`|The maximum price to pay|
|`_minPayout`|`uint256`|The minimum payout to receive|
|`_referralCode`|`bytes8`|The referral code to use|
|`_to`|`address`|The address to buy the bond for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`payout_`|`uint256`|The amount of RZR tokens received|
|`tokenId_`|`uint256`|The ID of the created bond position NFT|


### _registerReferral

*Registers a referral for the given user*


```solidity
function _registerReferral(bytes8 _referralCode, address _user) internal returns (bytes8 _registeredReferralCode);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_referralCode`|`bytes8`|The referral code to use|
|`_user`|`address`|The user to register the referral for|


### _registerReferralCode

*Registers a referral code for the given referrer*


```solidity
function _registerReferralCode(bytes8 _referralCode, address _referrer) internal;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_referralCode`|`bytes8`|The referral code to register|
|`_referrer`|`address`|The referrer to register the referral code for|


### _claimRewards

*Claims rewards for the given input*


```solidity
function _claimRewards(ClaimRewardsInput calldata input) internal nonReentrant;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`input`|`ClaimRewardsInput`|The input to claim rewards for|


