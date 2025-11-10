# Issuing a Reticula Token

## Triggering the Mint Process

Issuance is an automated, decentralized process triggered by the successful X402 payment.

1. **Listener Activation:** The Reticula Listener confirms the X402 transaction hash.
2. **Metadata Construction:** The Listener prepares the SBT metadata (Recipient Wallet, Tx Hash, Expiry Date).
3. **Contract Call:** The Listener securely calls the `mintSBT()` function on the Reticula contract.
4. **Token Delivered:** The SBT is instantly delivered to the Agent's wallet, and the Agent can immediately retry the API call to gain access.

