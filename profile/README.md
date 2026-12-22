# Tallypot

**All-or-nothing group collections.** Members pay into a contract on Stellar. If
the group reaches its target, two officers can spend the money. If it does not,
everyone gets it back.

> Status: being built for Stellar Hacks: Full Orbit. Not deployed yet. Testnet
> only, with test money.

## The problem

When a group collects money for something, one person usually holds it. Members
cannot see who has paid or where the money went, and if the plan falls through,
getting it back depends on that person.

## How it will work

1. An officer creates a group with three to five officers and adds members.
2. An officer opens a collection: an amount per member, a target and a deadline.
3. Members pay into the contract, signing with a passkey, with no network fees.
4. Target reached: one officer requests a payout and another approves it.
5. Target missed: every payer is refunded.

## Repositories

| Repo | Contents |
|---|---|
| [tallypot-contracts](https://github.com/tallypot/tallypot-contracts) | Soroban contract (Rust) |
| [tallypot-web](https://github.com/tallypot/tallypot-web) | Web app (Next.js) |
| [tallypot-backend](https://github.com/tallypot/tallypot-backend) | Fee relay, indexer and API (TypeScript) |
| [tallypot-docs](https://github.com/tallypot/tallypot-docs) | Specification and plan |

## Start here

- [Algorithms and pseudocode](https://github.com/tallypot/tallypot-docs/blob/main/ALGORITHM.md)
- [Architecture, plan and checklist](https://github.com/tallypot/tallypot-docs/blob/main/ARCHITECTURE.md)

## What is public

Wallet addresses, amounts, titles and payout notes are on a public ledger. Do not
put personal details in them.
