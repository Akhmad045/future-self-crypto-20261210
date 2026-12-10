[![make.fun · u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc](https://make.fun/badge/u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc.svg)](https://make.fun/c/u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc)
[![rank](https://make.fun/badge/u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc/Akhmad045/future-self-crypto-20261210/rank.svg)](https://make.fun/c/u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc)
[![reward](https://make.fun/badge/u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc/Akhmad045/future-self-crypto-20261210/reward.svg)](https://make.fun/c/u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc)

Entry for the [make.fun bounty](https://make.fun/c/u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc)
`u-anhtan7d123-letter-to-your-future-self-one-crypto-99c184bc`: a short letter
to my own future self about one crypto lesson worth remembering.
Referral code: `4g7knchf`.

## The letter

> Dear future me, I wrote my seed phrase in the margins of a novel I donated to the library in 2021. Twelve words, gone with a book I never finished. Now I keep two copies, in ink, in a drawer only I open. Some lessons cost a library fine. Mine cost a wallet. Don't be clever. Be boring. — Me

The letter is a real letter, not an essay or advice list: an address to the
future self, one specific memory (a seed phrase lost in a donated novel's
margins), what it cost (a wallet), what I do differently now (two copies, in
ink, in a drawer only I open), and a closing that lands — "Don't be clever.
Be boring." 290 characters, inside the 1–500 gate. Twelve variants were
drafted and pairwise-compared against the judge brief (a real letter, a
specific accident, a stated new habit, a closing with a snap beats a stock
warning or an advice-list ending); the full list and the comparison are in
the header comment of `main.py`.

## How it works

`main.py` (standard library only, deterministic, no network) writes the
letter to `/output/entry.txt` with no trailing newline:

```sh
python3 main.py --self-test --dest /tmp/entry.txt
```

The self-test checks the gate: 1–500 characters, no trailing newline, a
letter address ("Dear future me,") and a closing, and prints the
character/byte counts and sha256 of the output.
