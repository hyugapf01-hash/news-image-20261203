[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/hyugapf01-hash/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/hyugapf01-hash/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# News Image — Thursday 3 December 2026

Entry for the make.fun competition **news-image-20261203**: "Sum up
3 December's world news in one image".

## The image

`entry.png` is a newspaper front page ("THE WORLD TODAY") drawn for
Thursday, 3 December 2026. It leads with the day's biggest story —
Warren Buffett dies at 96 — and covers, across regions and fields:

- Michael Caine dies at 93
- Kim Jong Un arrives in Beijing, his first state visit to China in 15 years
- Magnitude 7.5 earthquake off Alaska's Aleutian Islands (tsunami warning)
- Magnitude 6.8 earthquake rattles southern Mexico
- India's Lok Sabha passes the Delimitation Bill (850 seats, 33% women's quota)
- Plus: UN report on Lebanon, an Israeli strike killing two MSF staff in Gaza,
  Iran/Starlink, Brent crude above $96, OpenAI vs Apple, Oxford's Word of the
  Year ('slopaganda'), Pantone's 2027 Colour of the Year ('Aqua Splash'),
  and Jannik Sinner's knee surgery.

Every headline is a verified report from 3 December 2026. The image was
drawn with Python (PIL) from the verified headlines — no photos, no copied
artwork — and checked visually for legibility and correct spelling. It is
1024×1024 pixels and well under the 1 MiB limit.

## How it runs

`main.ts` (Node 22, standard library only, no network) copies `entry.png`
from the repository root to `$MAKEFUN_OUTPUT_DIR` (default `/output`) as
`entry.png`. Running it twice produces byte-identical output.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
