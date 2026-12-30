# IPL Auction Value Analysis

**Question:** how well does past IPL performance explain 2024 auction prices?

**Short answer:** not very well. The best model had only about 8% lower error than guessing the median price.

## Data

- Ball-by-ball deliveries, 2008 to 2024 (2,60,920 records)
- IPL 2024 auction list
- Past IPL auction prices

Source: Kaggle

## What I did

1. Separated retained and traded players from unsold ones
2. Matched full names in auction data with initials in ball-by-ball data, raising matched 2024 signings from 15 to 58 of 72
3. Built player stats using only seasons before each auction, to avoid data leakage
4. Trained Random Forest and Gradient Boosting on past auctions, picked on 2022, tested on 2024
5. Compared both with a median baseline
6. Summarised franchise spending with SQL (SQLite)

## Results on the 2024 auction

| Model | MAE (Cr) | R2 | Rank correlation |
|---|---|---|---|
| Median baseline | 2.86 | -0.237 | - |
| Random Forest | 2.62 | -0.109 | 0.414 |
| Gradient Boosting | 2.67 | -0.188 | 0.404 |

![Actual vs predicted](actual_vs_predicted.png)

## Limitations

- Only 39 of 72 players sold in 2024 had IPL history before the auction
- Only 29 of 72 had enough data for a value index
- No data from international or domestic cricket
- Name matching uses rules and hand corrections; see `name_map.csv`

## Files

| File | Purpose |
|---|---|
| `ipl_auction_analysis_v2.ipynb` | Full analysis |
| `name_map.csv` | Player name matching |
| `player_valuation_v2.csv` | Price, value index and predicted price |
| `franchise_spend_v2.csv` | Spend by franchise |
| `deliveries_updated_mens_ipl_upto_2024.zip` | Ball-by-ball data (unzip before running) |
| `IPL_2024_Players_Auction_Dataset.csv` | 2024 auction data |
| `IPLPlayerAuctionData.csv` | Past auction data |

## How to run

1. `pip install pandas numpy matplotlib scikit-learn jupyter`
2. Unzip the deliveries file into the same folder
3. Run `ipl_auction_analysis_v2.ipynb`

## Author

**Ghanashyam Kumbhar**
[LinkedIn](https://www.linkedin.com/in/shyamkumbhar01) | [GitHub](https://github.com/shyam-0121)
