# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

People who are new to blockchain and want to understand a token swap by trying one in a guided Solana Devnet app.

## Product Purpose

Orbit Swap lets visitors connect Phantom, create a practice liquidity pool, inspect a swap quote, and submit a test transaction on Solana Devnet. Success means they can follow what the app is calculating and distinguish wallet approval, swap fees, and network fees.

## Positioning

Orbit Swap pairs a working Devnet swap with short term explanations that describe both a concept and where it is used in real products.

## Operating Context

Visitors use a browser and Phantom wallet. They may need test SOL from the Solana faucet before creating a pool or swapping. They can inspect confirmed transactions in Solana Explorer.

## Capabilities and Constraints

- The app runs on Solana Devnet; its practice tokens and SOL have no real-world value.
- Visitors can connect Phantom, create a demo pool, view token balances and swap estimates, review fees and minimum received amount, approve a transaction in Phantom, and inspect transaction status and signature.
- The interface explains blockchain terms in context and links to relevant documentation.
- The current swap fee, slippage limit, pool reserves, and token amounts come from the application and its on-chain state. Do not invent market data or imply the displayed estimate is a guaranteed execution price.
- Keep the existing light/dark mode and theme-color controls available in the top navigation.
- Preserve the wallet approval step, Devnet scope, transaction status handling, and existing learning interactions during visual work.

## Brand Commitments

- Keep the name Orbit Swap.
- The interface is in Korean.
- Keep the page title plain; do not style title words as glossary links.
- The user chose a precise trading-tool direction for the redesign.

## Evidence on Hand

- The working interface and product copy are in `index.html`, `src/`, and `guide/`.
- `guide/terms.mjs` contains the in-context explanations and their real-use examples.
- The repository README documents the Devnet-only scope and current demo-pool behavior.
- There is no supplied customer, performance, or market evidence to use as a claim.

## Product Principles

- Keep test-network activity clearly separate from real asset value.
- Show the inputs and calculations behind a swap before the wallet approval step.
- Explain unfamiliar blockchain terms where they appear.
- Make the actual transaction status and source of each value clear.
