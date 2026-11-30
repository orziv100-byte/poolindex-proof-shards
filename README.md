# PoolIndex proof shards

Public Merkle proofs of three airdrop and reward distributors on Ethereum, split by the first byte of the wallet address, so the PoolIndex app can read one small file instead of a project file of 23 MB to 760 MB.

| Folder | Contract(s) | Project's own file |
|---|---|---|
| `airdrop-paraswap-psp-2021/` | ParaSwap PSP MerkleDistributor `0x090e53c44e8a9b6b1bca800e881455b921aec420` | github.com/VeloraDEX/paraswap-rewards-snapshot `data/final-merkle-data.json` |
| `airdrop-rss3/` | RSS3 MerkleAirdrop `0xf724bcd307a4a76d92d3b37ec7d01708ceb6cb45` | github.com/RSSNext/rssnext.github.io `public/assets/final_airdrop_merkle.json` |
| `protocol-morpho-legacy-urd/` | 7 Morpho Universal Rewards Distributors (see `manifest.json`) | rewards-legacy.morpho.org `public/chunk-0xNN-0xMM.json` |

- **What is in a shard:** `<folder>/<xx>.json` holds the rows of the addresses whose first byte is `xx`. Each row has the contract (`d`), the reward token (`t`, Morpho only), the index (`i`, ParaSwap only), the amount (`a`) and the proof (`p`).
- **Which rows are kept:** only the rows whose proof folds to the root on chain and that were not yet claimed on chain at the block in `manifest.json`.
- **Where the data comes from:** everything here is copied from the projects' own public files. Nothing is added.
- **How the app checks it:** at every scan, the app checks each row again on chain: the proof against the root on chain now, what was already claimed, and what the contract holds. A row claimed since the build reads as claimed, never as money.

Built with `scripts/build-proof-shards.mts` in the PoolIndex repository (read-only reads of Ethereum, block in `manifest.json`).

## protocol-votium-bribes (added 2026-11-30)

Votium MultiMerkleStash bribes, current round of each of the 73 tokens in github.com/oo-00/Votium
merkle/activeTokens.json. Built by scripts/build-votium-shards.mts in claim-scout: only tokens whose file root equals
merkleRoot(token) on chain; every proof folds; only rows with isClaimed(token, index) = false. Rebuilt every round.
Each shard carries the roots it was built from, so a device skips a token whose root changed since.
