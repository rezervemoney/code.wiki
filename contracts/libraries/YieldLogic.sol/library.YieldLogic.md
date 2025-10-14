# YieldLogic
[Git Source](https://github.com/vezuresdotxyz/contracts-rezerve/blob/72f8df83f3fc495a133929bb25d9fe6684725eba/contracts/libraries/YieldLogic.sol)

Pure‐math helper for RZR's "capped-inflation" policy.
• Calculates the current APR band from collateral backing.
• Converts the APR into the exact number of tokens to mint
for a single epoch (defaults to 8-hour epochs → 1 095/yr).
INPUTS
──────────────────────────────────────────────────────────────
pcv   – USD-value (18-dec) of risk-free assets in PCV
totalSupply        – Circulating RZR before this epoch (18-dec)
floorPrice         – Oracle floor price (USD, 18-dec) *not* needed
for APR, but kept here in case callers want
to price stake-mint from inflow in one call.
APR Curve
──────────────────────────────────────────────────────────────
β < 1.0                        → 0     %
1.0 ≤ β < 1.5                 → 0 → 500  %  (linear)
1.5 ≤ β < 2.0                 → 500     %
2.0 ≤ β < 2.5                 → 500 → 2 000 % (linear)
β ≥ 2.5                       → 2 000 %


## Functions
### calcEpoch


```solidity
function calcEpoch(
    uint256 floorApr,
    uint256 ceilApr,
    uint256 k1,
    uint256 k2,
    uint256 pcvUsd,
    uint256 supply,
    uint256 epochsPerYear
) public pure returns (uint256 apr, uint256 epochMint);
```

