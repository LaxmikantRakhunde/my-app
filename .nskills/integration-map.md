# Integration Map

How components connect and what data flows between them.

### Erc721-stylus --> Frontend-scaffold

- **Source**: Erc721-stylus (`3059fc7c`)
  - Output ports: NFT Contract (contract)
- **Target**: Frontend-scaffold (`c334e424`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`c334e424`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`2f325c89`)
  
