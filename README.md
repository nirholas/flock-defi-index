# Flock DeFi Index (FDI)

The Flock DeFi Index (FDI) is a rules-based index of Solana DeFi governance tokens: a published methodology, a TypeScript screen that applies it to Jupiter's live data, and every composition it has produced, all in this repository. It is a specification and a screen, not a live fund: nothing is deployed (see [Status](#status)).

The index is meant to run on [flock-protocol](https://github.com/nirholas/flock-protocol), the index engine: in-kind issuance and redemption, no privileged party able to move the fund's assets, and rebalances that clear as public Dutch auctions.

## Composition, 2026-09-07

| Weight | Symbol | Market cap | On-chain liquidity |
|---|---|---|---|
| 35.00% | RAY | $312.7M | $12.6M |
| 34.63% | JUP | $835.1M | $4.3M |
| 15.77% | KMNO | $136.4M | $1.9M |
| 14.60% | MET | $109.6M | $1.8M |

Screened from Jupiter's 3,203-token verified set, 126 of which carry the `defi` tag. The full
working, including every candidate that failed and why, is in
[`data/screen-2026-09-07.json`](data/screen-2026-09-07.json).

## Run it yourself

```bash
npm install
npm run screen -- --verbose     # live universe, writes data/latest.json and the working
npm test                        # the methodology's arithmetic
npm run propose                 # the exact flock command to launch or rebalance
```

The screen hits Jupiter's public API. No key, no account, and no hardcoded token list: the universe
is a published list and the composition falls out of the rules.

## What is in here

```
METHODOLOGY.md     the rulebook, in English
src/methodology.ts the same rulebook, in code, with every threshold as a named constant
src/screen.ts      runs it against the live universe and writes the result
src/propose.ts     turns a composition into the launch or rebalance command
src/jupiter.ts     the market data client
data/              every composition and every screen, committed and dated
site/              a page that renders the current composition against live prices
test/              the arithmetic: screening, liquidity adjustment, capping, rounding
```

## The two decisions worth arguing about

**Market cap is capped at 25x on-chain liquidity before weighting.** An index has to be able to
rebalance into and out of what it holds, through an auction, on this chain. JUP has the largest
market cap in the index and the second largest weight, because $4.3M of depth cannot support a
$835.1M weighting. Ignoring that is how an index ends up with a paper composition it cannot trade.

**Unknown is not the same as safe.** Jupiter reports mint and freeze authority status as unknown for
some tokens. The screen treats unknown as not disabled and excludes them, which currently costs the
index several large names (JLP, HYPE, SKR). An index that could be frozen or diluted by its
components' issuers is not an index, it is a promise.

## Status

The index is specified and screened; it is not deployed. The engine it runs on is unaudited and
deployed nowhere, and this repository does not hold a launch key. `npm run propose` prints the exact
command that would launch it.

## FAQ

### What is the Flock DeFi Index?

A methodology (`METHODOLOGY.md`, version 1.0.0) and the code that runs it. It selects tokens from Jupiter's verified set that carry the `defi` tag, screens them for custody safety, size, liquidity and quality, weights the top ten by a liquidity-adjusted market cap, and caps the weights. The 2026-09-07 run produced four constituents.

### Can I buy FDI today?

No. The index is specified and screened, not deployed. The engine it targets is unaudited and deployed nowhere, and this repository holds no launch key. `npm run propose` prints the `flock` command that would launch it.

### How are the weights calculated?

Each token is scored at `min(market cap, 25 x on-chain liquidity)`, the top 10 are kept, and weights are capped at 35% and floored at 3%, redistributing proportionally and repeating until stable. They are then rounded to whole basis points by largest remainder so they sum to exactly 10000. A set of four names cannot each be under 35% and sum to 100%, so the result there is equal weight. The code is `src/methodology.ts`.

### Which tokens are excluded?

Anything with the Jupiter tags `lst`, `original-lst`, `stable`, `rwa`, `stocks`, `xstocks`, `prestocks`, `equities` or `token-2022`, any token whose mint or freeze authority is not provably disabled (unknown counts as not disabled), and any token that fails the thresholds: $50M market cap, $1M on-chain liquidity, 20,000 holders, 180 days since its first pool, organic score 50, and FDV at most 4x market cap. Token-2022 mints cannot be held by the engine yet.

### How often does it rebalance?

The methodology says monthly on the first Tuesday, with a quarterly reconstitution. A rebalance is proposed with a 24-hour timelock, a 2-hour auction, a premium band of -50 to +150 bps and a 100 bps NAV floor. Because the engine fixes the component set at sealing, adding or removing a name means a new index token.

### Where does the data come from, and do I need an API key?

From Jupiter's public API (`src/jupiter.ts`). No key and no account. Every screen is committed under `data/` with the full working, including each candidate that failed and why.

### How do I reproduce a composition?

`npm install`, then `npm run screen -- --verbose` to screen the live universe, and `npm test` for the arithmetic. Results change with market data, so compare against the dated files in `data/`.

### What license is it under?

MIT is the license the project declares. The repository does not yet contain a `LICENSE` file.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/flock-defi-index&type=Date)](https://www.star-history.com/#nirholas/flock-defi-index&Date)

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
