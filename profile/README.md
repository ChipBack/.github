# ChipBack

**Group money that no treasurer can run off with.** Members pay into a contract on
Stellar. Two officers must agree to spend it, every payout waits first, and during
the wait any member who disagrees can take their share back.

> Status: being built for Stellar Hacks: Full Orbit. The contract runs on testnet
> with test money. Passkey sign-up, payments, payouts and
> chip back work at [chipback.vercel.app](https://chipback.vercel.app); the group screens are
> not live yet.
> Not audited.

## The problem

When a group collects money, one person usually holds it. Members cannot see who has
paid or where the money went, and if something goes wrong, getting it back depends on
that person.

## How it works

1. Someone creates a group and names its three to five officers.
2. An officer opens a collection: an amount per member, a target, a deadline and how
   long payouts must wait.
3. Members pay into the contract. They sign with a fingerprint or face, and we
   cover the network fee.
4. **Target missed:** every payer can be refunded in full.
5. **Target reached:** one officer requests a payout and another approves it. The money
   does not move yet.
6. **Chip back:** until it moves, any member who paid can take back an equal share of
   what is left. If too many leave, the payout fails.

## See it work

On testnet, two officers tried to take a whole pot. One member chipped back, and the
payout [failed](https://stellar.expert/explorer/testnet/tx/e22197338b49fc03fe239dc9d1c892d02107cd27dad57fd8ec0514b6d2cbc2fa).
Every step is linked in the
[contract README](https://github.com/ChipBack/tallypot-contracts#testnet-deployment).

## Repositories

The product was first called Tallypot, so the repository names still use it.

| Repo | Contents |
|---|---|
| [tallypot-contracts](https://github.com/ChipBack/tallypot-contracts) | Soroban contract (Rust) |
| [tallypot-web](https://github.com/ChipBack/tallypot-web) | Web app (Next.js) |
| [tallypot-backend](https://github.com/ChipBack/tallypot-backend) | Fee relay, indexer and alerts (TypeScript) |
| [tallypot-docs](https://github.com/ChipBack/tallypot-docs) | Specification and plan |

## Start here

- [Rules and pseudocode](https://github.com/ChipBack/tallypot-docs/blob/main/ALGORITHM.md)
- [Architecture, plan and checklist](https://github.com/ChipBack/tallypot-docs/blob/main/ARCHITECTURE.md)

## What is public

Wallet addresses, amounts, titles and payout notes are on a public ledger. Do not
put personal details in them.
