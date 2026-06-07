# Forge Agent Wallet Setup

**Public Address:**
`Fnt4656kjRwk4umnHcsu1tbNSZ6HPvvsebAz1evtJQNe`

**Token CA:** TBD (e.g. $FORGE or your chosen ticker) — launching on pump.fun via Genesis

This address is referenced in:
- `src/App.tsx` (live balance fetch + display)
- `agent-wallet.json`
- `README.md`

The site now shows the **live on-chain balance** for this wallet.

## What this agent does (the new idea)

The **Forge Agent** (new agents + bounties concept):

- **Identifies** needs and opportunities in the token ecosystem (tools, content, utilities, strategies, events).
- **Forges** (creates and funds) bounties for the community to complete.
- **Rewards** completers from the treasury wallet.
- Builds long-term value for the token through community contributions.

The token backs it:
- Creator fees → this wallet.
- The agent uses the treasury to fund the bounties it forges.
- Transparent live balance on the site.

Flywheel: token trading success funds the forger → forger creates bounties that grow the ecosystem → more value and hype.

## How to use with your wallet

Wallet is set to: `Fnt4656kjRwk4umnHcsu1tbNSZ6HPvvsebAz1evtJQNe`

When you launch the token on pump.fun, use this address as the creator/withdrawal so fees route here.

Provide the real CA / pump.fun link whenever ready and I'll update the badge, links, meta, and docs everywhere (same flow as the previous projects).

## Secret Key Rules (critical)

- This is a **real treasury wallet**.
- Store the secret key **offline only** (password manager, hardware wallet, encrypted backup).
- **NEVER** commit the secret to this repo or any code.
- **NEVER** share the secret.
- The public address is safe to show on the site.

## Genesis Integration

In your Genesis agent launchpad, spawn a "Forge Agent" child with a purpose like:

"Identify needs in the $FORGE ecosystem and forge (create and fund) bounties for the community to build value (tools, content, utilities, strategies). Use the treasury wallet Fnt4656kjRwk4umnHcsu1tbNSZ6HPvvsebAz1evtJQNe to fund them. Prioritize high-impact contributions."

The site itself stays a simple, static, client-side React app (no backend) that just explains the concept and shows the live treasury balance + future bounty list.

## Live Data Note

The balance on the site is fetched live client-side with @solana/web3.js (mainnet). It will now show the real balance for Fnt4656kjRwk4umnHcsu1tbNSZ6HPvvsebAz1evtJQNe.

Once the token launches and the agent starts hunting, the treasury will grow from both creator fees and completed bounty rewards.
