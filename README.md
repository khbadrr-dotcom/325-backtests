# 325 backtests: 73.5% of the winners lost money on other years

We ran 325 futures backtests on two years of data, and 147 made money. On the three years before, with the same rules, 108 of those 147 lost.

This is the paper and the full table of results, including the variants that failed.

**Paper:** *Do Profitable Backtests Survive? Evidence from 325 Futures Strategy Variants Across Ten Markets*. Khaled Badr, working paper, 25 December 2026. Not peer reviewed.

- Research page: https://badredge.com/research/profitable-backtests/
- Zenodo: https://doi.org/10.5281/zenodo.25633415
- SSRN: https://ssrn.com/abstract=7865138 (submitted, under review)

## Main result

We tested 325 intraday futures strategy variants from 67 strategies on two years of data, with fees and slippage. Then we ran the same rules, unchanged, on the three years before.

| Step | Variants |
|---|---|
| Tested | 325 |
| Profitable over the two years | 147 |
| Of those, lost money on the three years before | 108 (73.5%) |
| Passed all four historical checks | 23 |

The 23 are candidates for prospective validation on new data. The evidence is preliminary, and 13 of the 23 never went through the stress tests. The list will be updated after six months.

## Follow the research

The 23 candidates are now being followed on new data. Updates and free tools are here:

- Website: https://badredge.com
- TradingView: https://www.tradingview.com/u/kh_badrr/
- YouTube: https://www.youtube.com/@badredge
- Instagram: https://www.instagram.com/badr_edge/
- X: https://x.com/Badredge

## Files

| File | Contents |
|---|---|
| `paper/do-profitable-backtests-survive.pdf` | Full paper, 43 pages |
| `paper/executive-summary.pdf` | Summary, 2 pages |
| `paper/methodology-supplement.pdf` | Method details, 10 pages |
| `data/badr-edge-325-variants.csv` | Results of all 325 variants |
| `data/badr-edge-325-variants.xlsx` | The same results in Excel, with the original and optimized pairs and the dictionary |
| `data/data-dictionary.csv` | Meaning and unit of every column |

## What is not included

Entry rules, exact settings and source code are proprietary and are not disclosed. Raw market data are licensed and cannot be redistributed. The results can be checked against the paper, but the individual strategies cannot be replicated from these files.

## How to cite

Badr, K. (2026). *Do Profitable Backtests Survive? Evidence from 325 Futures Strategy Variants Across Ten Markets* (Working paper, version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25633415

## Declarations

No outside funding was received. The author trades futures and runs Badr Edge, which offers trading tools and research. Generative AI tools (Claude, Anthropic) were used as described in the Declarations section of the paper. The author is responsible for the content.

This is research, not investment advice. Past and simulated results do not guarantee future results.

## Licence

The paper, the dataset and the other files here are shared under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You can share and adapt them for non-commercial use with credit to the author.
