# IMorphoOracle
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/123d9edc74e54b129d4674d3a8a7221887c618e6/contracts/interfaces/IMorphoOracle.sol)

**Author:**
Morpho Labs

Interface that oracles used by Morpho must implement.

*It is the user's responsibility to select markets with safe oracles.*

**Note:**
contact: security@morpho.org


## Functions
### price

Returns the price of 1 asset of collateral token quoted in 1 asset of loan token, scaled by 1e36.

*It corresponds to the price of 10**(collateral token decimals) assets of collateral token quoted in
10**(loan token decimals) assets of loan token with `36 + loan token decimals - collateral token decimals`
decimals of precision.*


```solidity
function price() external view returns (uint256);
```

