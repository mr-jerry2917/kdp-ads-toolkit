# KDP Ads Toolkit

A small, dependency-free Python toolkit that helps Amazon KDP authors and
advertisers understand the economics behind their ads before they increase
spend.

Many authors judge a campaign only by ACOS. ACOS alone does not tell you
whether a book is profitable: the answer depends on list price, royalty rate,
printing cost, conversion rate, and the royalty earned per sale. This project
turns those inputs into clear break-even limits and campaign verdicts.

## What it calculates

- Estimated royalty per paperback sale
- Break-even ACOS
- Maximum break-even cost per click (CPC) at a given conversion rate
- CTR, CPC, conversion rate, ACOS, and ROAS
- Estimated ad profit or loss
- A plain-language campaign verdict: `scale`, `hold`, `cut`, or
  `not_enough_data`

## Install

```bash
pip install kdp-ads-toolkit
```

For local development:

```bash
git clone https://github.com/adnanzahid2917-bot/kdp-ads-toolkit.git
cd kdp-ads-toolkit
python -m pip install -e .
```

## Command-line example

```bash
kdp-ads --price 14.99 --royalty-rate 0.60 --printing-cost 3.50 --conversion-rate 0.10
```

Example output:

```text
Royalty per sale: $5.49
Break-even ACOS: 36.65%
Max break-even CPC: $0.55
```

## Python example

```python
from kdp_ads_toolkit import Campaign, evaluate_campaign

result = evaluate_campaign(
    Campaign(
        impressions=10_000,
        clicks=80,
        spend=42.00,
        purchases=7,
        sales=104.93,
        royalty_per_sale=5.49,
    )
)

print(result.acos)             # 0.4003...
print(result.estimated_profit) # -3.57
print(result.verdict)          # cut
```

## Why this exists

Independent authors often receive campaign reports without the royalty maths
needed to interpret them. A campaign can look acceptable on ACOS while still
losing money after printing costs, or look expensive while remaining
profitable on a high-royalty title. This toolkit makes that check repeatable,
transparent, and easy to share with authors, assistants, and PPC managers.

## Roadmap

- Kindle Unlimited page-read royalty estimates
- Multi-marketplace currency and royalty presets
- CSV import for Amazon Ads reports
- Search-term waste detection
- Budget pacing and placement-bid planning
- A browser-based calculator using the same tested formulas

## Contributing

Issues, documentation improvements, tests, and pull requests are welcome.
Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

MIT. See [LICENSE](LICENSE).
