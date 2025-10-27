---
id: community-proposals
title: Community proposals
sidebar_label: Community proposals
slug: /community-proposals
---

## tokenCreator

We propose a small, standard accessor that exposes the original creator of an NFT. This makes it easier for marketplaces and other platforms to reliably determine where creator fees should go.

Suggested signature:

```solidity
function tokenCreator(uint256 tokenId) external view returns (address payable);
```

Why this helps
- Provides a single, unambiguous on-chain source for the creator address.
- Simplifies fee routing for secondary marketplaces and platforms (e.g., terminals, aggregators).
- Reduces need for off-chain heuristics or metadata parsing that can be unreliable.

We are considering proposing this as an EIP. Feedback and discussion are welcome — join us on Discord: http://discord.foundation.app

## Fees

Foundation contracts follow the widely-used OpenSea fee spec, exposing creators and fee basis points via the `HasSecondarySaleFees` interface. In implementations that honor on-chain fees, this guarantees those fees go to creators.

OpenSea-style interface:

```solidity
function getFeeRecipients(uint256 id) external view returns (address payable[] memory);

function getFeeBps(uint256 id) external view returns (uint256[] memory);
```

This interface should be registered with ERC165 so marketplaces can detect support programmatically.

Ideas for a new EIP
- A compact, minimal interface that combines recipient and fee info into a single call for gas efficiency.
- A standardized way to express multiple recipients and priority (creator vs platform) that is simple to detect via ERC165.
- Backwards-compatible mapping from existing OpenSea-style interfaces to a more efficient spec.

If you have thoughts or concrete proposals, please join the conversation in the Discord: http://discord.foundation.app