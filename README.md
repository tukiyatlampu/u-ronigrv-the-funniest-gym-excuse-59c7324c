[![make.fun · u-ronigrv-the-funniest-gym-excuse-59c7324c](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![rank](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/tukiyatlampu/u-ronigrv-the-funniest-gym-excuse-59c7324c/rank.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![reward](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/tukiyatlampu/u-ronigrv-the-funniest-gym-excuse-59c7324c/reward.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)

# The funniest gym excuse

**Entry (119 of 200 characters):** "My gym bag is packed, my shoes are tied, and then the couch swallowed my keys. I am staying to negotiate their release."

The setup promises a gym trip — bag packed, shoes tied — and the couch interrupts with a specific, believable theft: it swallowed the keys. The second beat is the negotiation.

## How it works

`main.ts` holds the line as a constant, validates it against the kit gate (one line, 1–200 characters, no surrounding whitespace, no double spaces, no control characters), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), reads it back and requires a byte-identical match.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

## make.fun

Built for the make.fun bounty "The funniest gym excuse" — https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c
