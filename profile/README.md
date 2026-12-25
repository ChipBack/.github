# ChipBack

**Group money that no treasurer can run off with.** Members pay into a contract on
Stellar. Two officers must agree to spend it, every payout waits first, and during
the wait any member who disagrees can take their share back.

**Start here: [ChipBack/chipback](https://github.com/ChipBack/chipback)**, all the code in one place

- Live app: [chipback.vercel.app](https://chipback.vercel.app)
- [Demo video](https://youtu.be/wZlsbRC1CcE), 99 seconds

> Built for Stellar Hacks: Full Orbit. Testnet only, with test money. Not audited.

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
4. **Target missed:** every payer is refunded in full.
5. **Target reached:** one officer requests a payout and another approves it. The money
   does not move yet.
6. **Chip back:** until it moves, any member who paid can take back an equal share of
   what is left. If that takes the collection below its target, it closes, the payout can
   never be sent, and everyone else is refunded automatically.

## See it work

In [collection 27](https://chipback.vercel.app/collections/27), on real phones, two officers
approved taking all the money. One member
[chipped back](https://stellar.expert/explorer/testnet/tx/63cfc56d72a830b097f3dcaf16ac749b64248e483d0b991ce21f898dacd90a1d),
and the other three were refunded 65 seconds later without doing anything.

## Repositories

[chipback](https://github.com/ChipBack/chipback) has everything. We built it in four
repositories, which hold the pull requests and issues. The product was first called
Tallypot, so their names still use it.

| Repo | Contents |
|---|---|
| [tallypot-contracts](https://github.com/ChipBack/tallypot-contracts) | Soroban contract (Rust) |
| [tallypot-web](https://github.com/ChipBack/tallypot-web) | Web app (Next.js) |
| [tallypot-backend](https://github.com/ChipBack/tallypot-backend) | Fee relay, indexer and alerts (TypeScript) |
| [tallypot-docs](https://github.com/ChipBack/tallypot-docs) | Specification and plan |

## What is public

Wallet addresses, amounts, titles and payout notes are on a public ledger. Do not
put personal details in them.
