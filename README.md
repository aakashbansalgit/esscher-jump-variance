# esscher-jump-variance

SPY option quotes for my notebook on ψ as the price of jump variance.

- `data/spy_options.csv` has end-of-day bids and asks for SPY calls and puts on 35 dates between January 2020 and January 2026. There is one row per option, with the date, expiration, strike and type.

The quotes come from the [post-no-preference/options](https://www.dolthub.com/repositories/post-no-preference/options) database on DoltHub, which is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). I kept only SPY on these dates and only the columns above. The file here is under the same licence.

The notebook reads the S&P 500 and the three-month T-bill rate from FRED, so they are not in this repo.
