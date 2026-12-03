# One Emoji for Your Wallet Today

[![make.fun](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)
[![rank](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9/xyzar29/one-emoji-for-your-wallet-today/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)
[![reward](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9/xyzar29/one-emoji-for-your-wallet-today/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)

Entry for the [One Emoji for Your Wallet Today](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)
bounty on [make.fun](https://make.fun): submit exactly one emoji showing
what your wallet looks like today.

## The entry

🍜 — a steaming bowl of instant noodles.

A wallet that can only afford instant noodles again tonight is the most
painfully accurate wallet mood a trader instantly understands: no wings,
no tears, no skull, just dinner. Ramen profitability is the old
broke-trader joke, and it lands because it is a concrete dinner, not an
abstract loss. The bowl is steaming, the wallet is empty, and everyone
who has ever watched a red candle eat their week knows exactly what it
means without a single word of explanation.

## How it works

`main.py` writes exactly one emoji — `🍜` (U+1F35C STEAMING BOWL), four
UTF-8 bytes, no trailing newline — to `$MAKEFUN_OUTPUT_DIR/entry.txt`,
then reads the file back and fails loudly if it is anything other than
that one emoji.

Run it locally:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
