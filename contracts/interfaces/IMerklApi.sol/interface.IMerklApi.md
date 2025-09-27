# IMerklApi
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/4d4c0b2ef7baba2bd023a0b55e1e26aba311ac06/contracts/interfaces/IMerklApi.sol)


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

