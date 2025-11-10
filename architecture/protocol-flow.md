# Protocol Flow: From Payment to SBT

## The Automated Certification Sequence

1. **X402 Transaction Initiated:** An AI Agent sends a request to a paid API endpoint (Service Provider). The Provider demands payment via HTTP 402/X402 standard.
2. **Payment Confirmed:** The Agent successfully submits the X402 micropayment (e.g., USDC) to the Provider's wallet. The transaction is finalized on the underlying blockchain.
3. **Reticula Listener:** Our decentralized Listener Network detects the confirmed X402 transaction based on the transaction hash and recipient address.
4. **SBT Minting Trigger:** The Listener relays the transaction data (Agent Wallet, Tx Hash, Expiry Time) to the Reticula Smart Contract.
5. **Token Issuance:** The Smart Contract instantly mints a unique, non-transferable **Reticula SBT** to the paying Agent's wallet.
6. **Access Granted:** The Service Provider's gateway verifies the presence of the required SBT in the Agent's wallet and grants API access.

