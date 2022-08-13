Rahat DAO phone registry is a oracle service that maps beneficiary mobile phone number with the their wallet address that the token is allocated to. This is primary used for sending OTP to beneficiary phone.

## Setup
DAO address is used as admin for this contract.
- Phone number is mapped to wallet address
- Wallet address is mapped to phone number

## Functions
```sol
//map phone to wallet
function mapPhoneToWallet(string memory _phone, address _wallet)

//map wallet to phone
function mapWalletToPhone(address _wallet, string memory _phone)
```
 