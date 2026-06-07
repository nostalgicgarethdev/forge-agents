<p align="center">
  <img src="public/logo.png" width="160" alt="Forge Agents logo">
</p>

**New logo:** An anvil and hammer forging a bounty coin — representing the agent *forging* bounties for the community to build ecosystem value. (Completely new design.)

# Forge Agents • $FORGE

**Agents forge. Community builds. The token backs it.**

**🌐 Live site:** https://nostalgicgarethdev.github.io/forge-agents/

**Token CA:** TBD (update when launched on pump.fun via Genesis)

A new agents + bounties concept: an autonomous **Forge Agent** (powered by Genesis) that forges bounties for the community to build tools, content, utilities and strategies that strengthen the token and its ecosystem.

## The Idea

The **Forge Agent** creates bounties instead of hunting existing ones:

- It analyzes the ecosystem and forges (creates and funds) high-value bounties for builders, creators, artists and community members.
- Tasks include building tools, creating content, developing utilities, executing growth strategies, etc.
- The community completes the agent's forged bounties and gets paid from the treasury.

The token backs it:
- Creator fees from trading on pump.fun go 100% to this wallet.
- The agent uses the treasury to fund the bounties it forges.
- More trading = more fees = more forged bounties = more ecosystem value.

Full on-chain transparency via the live balance on the site.

## Website

This minimal, professional, new-age site (Vite + React + Tailwind) does exactly what you asked:

- Explains what the (bounty hunter) agent does.
- Shows the "bounties" section (hunts the agent has claimed/completed — placeholder until live).
- Displays the agent's wallet address + live SOL balance fetched directly from Solana mainnet.
- Prominent token CA badge (copy + pump.fun link).
- Clean buy CTA.
- Centered, less text, sleek dark design.

## Agent Wallet (Treasury)

This is the wallet the agent uses / that receives the fees and funds the bounties it forges.

**Public address:** `Fnt4656kjRwk4umnHcsu1tbNSZ6HPvvsebAz1evtJQNe`

This is the live treasury address (using the same one as the prior Bounty Hunter Agents for consistency).

The site fetches the real-time balance from on-chain.

## Launch Flow (typical)

1. You provide the wallet address.
2. I update all references in the site + docs.
3. You launch the token on pump.fun (using Genesis if wanted), setting the provided wallet as the creator so fees route there.
4. You give me the real CA / pump.fun link.
5. I update the badge, links, meta, README everywhere.
6. (Optional) Spawn the actual "Bounty Hunter Agent" child in Genesis configured to hunt and complete bounties using this treasury.

## Development

```bash
npm install
npm run dev
```

Build:

```bash
npm run build
```

## Project Structure

- `src/App.tsx` — the entire minimal site (hero explanation, bounties placeholder, live wallet, CA badge)
- `public/logo.svg` + `logo.png`
- Supporting docs for the concept and wallet setup

## License

MIT
