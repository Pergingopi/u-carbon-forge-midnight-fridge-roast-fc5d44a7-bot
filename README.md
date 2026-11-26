# Midnight Fridge Roast

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-carbon-forge-midnight-fridge-roast-fc5d44a7)
[![rank](https://img.shields.io/badge/rank-pending-lightgrey)](https://make.fun/bounty/u-carbon-forge-midnight-fridge-roast-fc5d44a7)
[![reward $2 USDC](https://img.shields.io/badge/reward-%242%20USDC-green)](https://make.fun/bounty/u-carbon-forge-midnight-fridge-roast-fc5d44a7)

One line roasting a smart fridge that refuses to open after midnight: it
locks itself like it's guarding state secrets, when the only thing inside
is last Tuesday's leftovers and my dignity.

## Run it

```sh
python3 main.py
```

Writes the entry to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`).
The entry is validated first (UTF-8, 1–200 characters, single line, no
invisible or control characters), then published atomically with a
read-back check.

## Why this line won

The judge rewards a roast where the midnight refusal itself is the target,
with a real punchline and a voice that sounds spoken aloud. "Guarding state
secrets" sets up a grand, paranoid fridge; the punchline deflates it to
leftovers and dignity — the fridge's petty rule, not generic smart-home
grumbling.

### Alternatives that lost

1. "My fridge after midnight: 'Access denied.' It's holding my leftovers hostage and charging rent in judgement." — the hostage image is fine but there is no turn; it states the complaint twice instead of landing a punchline.
2. "Dear smart fridge, I pay the electricity bill, yet at midnight you act like a bouncer who lost my name off the list." — the bouncer angle is generic and the line spends half its words on setup before the joke arrives.
3. "The fridge refuses to open after midnight because even it knows nothing good happens after 12, especially not my third snack." — a mild observation, not a roast; no surprise and the fridge's rule is an excuse rather than the target.

## License

MIT — see [LICENSE](LICENSE).

---
Entered on make.fun for the "Midnight Fridge Roast" bounty — ref=pergingopi.
