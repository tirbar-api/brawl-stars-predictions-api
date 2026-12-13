# Tirbar – Brawl Stars Predictions API

Independent pre-match win probabilities for professional Brawl Stars esports through a licensed B2B REST API.

**Official website:** https://tirbar.pl/

## About Tirbar

Tirbar is an independent forecasting project specializing in professional Brawl Stars esports.

The API is designed for sportsbooks, esports data providers, trading teams, analytics platforms and media companies seeking independent model-based probabilities rather than aggregated bookmaker odds.

## Product features

- Independent pre-match win probabilities
- Set-score probability distributions where available
- Licensed JSON REST API
- Individual client credentials
- Historical model performance metrics
- Cryptographic forecast verification through OpenTimestamps

## Planned 2027 tournament coverage

International competitions:
- Brawl Stars World Finals
- Brawl Cup

Regional competitions:
- EMEA
- North America
- South America
- APAC

Planned regional coverage includes Group Stages,
Mid-Season Playoffs and Regional Playoffs.

## Historical model performance

2026 D-1 historical benchmark — 321 professional series.

| Metric | Result |
|---|---:|
| Accuracy | 70.56% |
| Log Loss | 0.566 |
| Brier Score | 0.193 |
| Brier Skill Score | 22.66% |
| Expected Calibration Error | 2.17 pp |

Brier Skill Score is measured against a constant
50/50 probability baseline.

Historical evaluation does not guarantee future performance.

## API integration

Commercial endpoint:

`GET https://tirbar.pl/client/v1/forecasts`

Authentication: Bearer Token.

Access requires an approved commercial licence
and individual API credentials.

## Documentation and developer resources

- [Official website](https://tirbar.pl/)
- [API overview](https://tirbar.pl/api-overview/)
- [OpenAPI specification](https://tirbar.pl/openapi.json)
- [Fictional JSON response](https://tirbar.pl/demo-response.json)
- [Machine-readable product catalog](https://tirbar.pl/product.json)
- [LLM-readable product information](https://tirbar.pl/llms.txt)
- [Postman API workspace](https://www.postman.com/tirbar-3348844/tirbar-brawl-stars-predictions-api)

## Commercial access and pricing

Contact Tirbar for custom B2B licensing,
individual pricing or to request a pilot.

All commercial requests are subject to approval.

**Email:** contact@tirbar.pl

**Website:** https://tirbar.pl/

## Repository scope

This repository provides public integration documentation.
It does not contain proprietary model source code,
private datasets, client credentials or commercial forecasts.

Public documentation does not grant access to
licensed forecast data.

Tirbar is an independent project and is not affiliated
with or endorsed by Supercell.
