# IAppReferrals
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/46b3093b2ab410d83135d3d965c8ce464d21d98a/contracts/interfaces/IAppReferrals.sol)


## Functions
### initialize

Initializes the contract


```solidity
function initialize(
    address _rzr,
    address _usdr,
    address _bond4626,
    address _usdtreasury,
    address _appTreasury,
    address _staking,
    address _staking4626,
    address _authority,
    bool _allowReferralCodeRegistration
) external;
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_rzr`|`address`|The address of the rzr contract|
|`_usdr`|`address`|The address of the usdr contract|
|`_bond4626`|`address`|The address of the bond4626 contract|
|`_usdtreasury`|`address`|The address of the usdtreasury contract|
|`_appTreasury`|`address`|The address of the app treasury contract|
|`_staking`|`address`|The address of the staking contract|
|`_staking4626`|`address`|The address of the staking4626 contract|
|`_authority`|`address`|The address of the authority|
|`_allowReferralCodeRegistration`|`bool`|The flag to allow referral code registration|


### userToReferralCode

Gets the referral code for a user


```solidity
function userToReferralCode(address _user) external view returns (bytes8 referrerCode);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_user`|`address`|The user to get the referral code for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`referrerCode`|`bytes8`|The referral code for the user|


### referralCodeToUser

Gets the user for a referral code


```solidity
function referralCodeToUser(bytes8 _code) external view returns (address user);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_code`|`bytes8`|The referral code to get the user for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`user`|`address`|The user for the referral code|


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
function bondWithReferral(uint256 _amount, bytes8 _referralCode, address _to) external returns (uint256 payout);
```
**Parameters**

|Name|Type|Description|
|----|----|-----------|
|`_amount`|`uint256`|The amount of USDR tokens to buy|
|`_referralCode`|`bytes8`|The referral code to use|
|`_to`|`address`|The address to buy the bond for|

**Returns**

|Name|Type|Description|
|----|----|-----------|
|`payout`|`uint256`|The amount of RZR tokens received|


## Events
### ReferralCodeRegistered

```solidity
event ReferralCodeRegistered(address indexed referrer, bytes8 code);
```

### ReferralRegistered

```solidity
event ReferralRegistered(address indexed referred, bytes8 indexed referrerCode);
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

### MerkleRootSet

```solidity
event MerkleRootSet(bytes32 indexed merkleRoot);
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

