***Manjik, for now NO DAO Token hai. We will just flow the agency token.***

Rahat DAO represents a community. Community could be a village, group of individuals or an organization. The goal of community (DAO) is to manage beneficiary individuals and allocate funds accordingly. Each community has following stakeholders:
- Beneficiaries
- Managers
- Vendors
- FSP (Financial Service Providers)

# Setup
While deploying the contract, managers wallets are set. In future, manager action will be controlled by multiple signatures creating a governance structure.

## Managers
- Managers can add beneficiaries.
- Managers can remove beneficiaries.
- Managers can allocate tokens to beneficiaries.
- Managers can add another manager.
- Manager can approve vendor.
- Manager can approve FSP.
- Manager can deactivate DAO.

## Vendors
- Vendor can apply to be part of DAO. Manager approves them.
- Once approved, vendor can request token from beneficiary using vendor app.

## Financial Service Providers (FSPs)
- Vendor can apply to be part of DAO. Manager approves them.
- Once approved, vendor can request token from beneficiary.
- For banked beneficiary FSP can transfer fund from DAO's bank account to beneficiary account. Since this is an off-chain transaction, FSP must request token from beneficiary balance. This request is approved in bulk by DAO manager or beneficiary themselves

## Beneficiaries
- Beneficiaries can use allocated balance to spend at vendor.
- Beneficiaries can use allocated balance to get local currency from FSP. 
- Beneficiaries provide OTP/PIN to approve token requested by Vendor or FSP.

## System User
- Set PIN hash to token request transaction.