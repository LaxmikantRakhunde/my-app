# Architecture

## Dependency Graph

```mermaid
graph TD
  3059fc7c["Erc721-stylus (erc721-stylus)"]
  c334e424["Frontend-scaffold (frontend-scaffold)"]
  2f325c89["Wallet-auth (wallet-auth)"]
  3059fc7c --> c334e424
  c334e424 --> 2f325c89
```

## Execution / Implementation Order

1. **Erc721-stylus** (`3059fc7c`)
2. **Frontend-scaffold** (`c334e424`)
3. **Wallet-auth** (`2f325c89`)
