# IAppReferrals
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/7385cc5593f71816f413d7c3c153536ce8c8a383/contracts/interfaces/IAppReferrals.sol)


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
) external;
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


### referrerCodes

Gets the referrer code for a user


```solidity
function referrerCodes(address _user) external view returns (bytes8 referrerCode);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The user to get the referrer code for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`referrerCode`|`bytes8`|The referrer code for the user|


### setMerkleServer

Sets the merkle server


```solidity
function setMerkleServer(address _merkleServer) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_merkleServer`|`address`|The merkle server address|


### setMerkleRoot

Sets the merkle root for the current week


```solidity
function setMerkleRoot(bytes32 _merkleRoot) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_merkleRoot`|`bytes32`|The merkle root for the week|


### whitelist

Whitelists an address


```solidity
function whitelist(address _user) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The address to whitelist|


### setEnableWhitelisting

Sets the enable whitelisting


```solidity
function setEnableWhitelisting(bool _enableWhitelisting) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_enableWhitelisting`|`bool`|The enable whitelisting|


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
function registerReferralCode(bytes8 code) external;
```

### registerReferralCodeFor

Registers a referral code for the given referrer


```solidity
function registerReferralCodeFor(bytes8 _code, address _referrer) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_code`|`bytes8`|The referral code to register|
|`_referrer`|`address`|The referrer to register the referral code for|


### getReferrals

Gets all referrals for a referrer


```solidity
function getReferrals(address referrer) external view returns (address[] memory referrals);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`referrer`|`address`|The referrer to get referrals for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`referrals`|`address[]`|Array of addresses that were referred|


### stakeWithReferral

Stakes RZR tokens with a referral code


```solidity
function stakeWithReferral(uint256 amount, uint256 declaredValue, bytes8 _referralCode, address _to)
    external
    returns (uint256 tokenId_, uint256 taxPaid_);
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
|`tokenId_`|`uint256`|The ID of the created stake position NFT|
|`taxPaid_`|`uint256`|The amount of tax paid|


### stakeIntoLSTWithReferral

Stakes RZR tokens with a referral code into the LST


```solidity
function stakeIntoLSTWithReferral(uint256 amount, bytes8 _referralCode, address _to)
    external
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
) external returns (uint256 payout_, uint256 tokenId_);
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


## Events
### ReferralCodeRegistered

```solidity
event ReferralCodeRegistered(address indexed referrer, bytes8 code);
```

### ReferralRegistered

```solidity
event ReferralRegistered(address indexed referred, address indexed referrer, bytes8 code);
```

### RewardsClaimed

```solidity
event RewardsClaimed(address indexed user, uint256 amount, bytes32 root);
```

### ReferralStaked

```solidity
event ReferralStaked(address indexed user, uint256 amount, uint256 declaredValue, bytes8 referralCode);
```

### ReferralBondBought

```solidity
event ReferralBondBought(address indexed user, uint256 payout, bytes8 referralCode);
```

### ReferralStakedIntoLST

```solidity
event ReferralStakedIntoLST(address indexed user, uint256 amount, bytes8 referralCode);
```

### MerkleServerSet

```solidity
event MerkleServerSet(address indexed merkleServer);
```

### EnableWhitelistingSet

```solidity
event EnableWhitelistingSet(bool indexed enableWhitelisting);
```

### MerkleRootSet

```solidity
event MerkleRootSet(bytes32 indexed merkleRoot);
```

### Whitelisted

```solidity
event Whitelisted(address indexed user);
```

## Structs
### ClaimRewardsInput

```solidity
struct ClaimRewardsInput {
    address user;
    uint256 amount;
    bytes32[] proofs;
}
```

