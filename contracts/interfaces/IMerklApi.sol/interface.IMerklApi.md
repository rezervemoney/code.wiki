# IMerklApi
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/f70c1d99a9695baed66010d093f92a43d1d63471/contracts/interfaces/IMerklApi.sol)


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

