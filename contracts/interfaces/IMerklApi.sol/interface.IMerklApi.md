# IMerklApi
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/801c0081d61a80c14604e3bfa7d0ef4b2b9b272b/contracts/interfaces/IMerklApi.sol)


## Functions
### createCampaign


```solidity
function createCampaign(CampaignParameters memory newCampaign) external returns (bytes32);
```

## Structs
### CampaignParameters

```solidity
struct CampaignParameters {
    bytes32 campaignId;
    address creator;
    address rewardToken;
    uint256 amount;
    uint32 campaignType;
    uint32 startTimestamp;
    uint32 duration;
    bytes campaignData;
}
```

