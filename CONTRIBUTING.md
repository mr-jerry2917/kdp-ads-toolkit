# Contributing

Thanks for helping independent authors make better advertising decisions.

## Good first contributions

- Add tests for edge cases and other marketplaces
- Improve examples and documentation
- Add Kindle Unlimited royalty estimates
- Add CSV import for Amazon Ads reports
- Report unclear formulas or terminology

## Development

```bash
python -m pip install -e .
python -m unittest discover -s tests -v
```

Please keep formulas transparent, cite the source of any marketplace-specific
assumption, and add tests for every calculation change. Do not include private
client data, credentials, or screenshots containing account information.
