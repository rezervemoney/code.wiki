# IMerklApi
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/b28248cf9af31758f6a10424ecef636b2c70e851/contracts/interfaces/IMerklApi.sol)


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

