This custom ERC20 tokens is used by agency to track the distribution of its fund to different DAOs. This token can only be transferred by agency contract. This means when this token is transferred to the wallet not controlled by agency contract, it is considered as burnt.
# Setup
This contract extends three standard contracts
- ERC20
- ERC20Snapshot
- ERC20Burnable

# Features
These are the important features added to default ERC20 contract

**Mint Token**
```sol
function mintERC20(address _address, uint256 _amount)
```

**Add Owner**

Adds owner who can mint new tokens. Usually wallet address from agency organization
```sol
function addOwner(address _account)
```

**Burn Token**


*for more documentation on ERC20, please visit [ERC20 - OpenZeppelin Docs](https://docs.openzeppelin.com/contracts/4.x/erc20)*