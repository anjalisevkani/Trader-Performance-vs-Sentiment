# Trader Performance vs Market Sentiment Analysis

## Objective
Analyze how market sentiment (Fear vs Greed) impacts trader performance and behavior using Hyperliquid trade data and sentiment indicators.

## Dataset
- Trade-level transaction data
- Daily market sentiment classification (Fear / Greed)

## Methodology
1. Cleaned and inspected both datasets for missing values and duplicates.
2. Converted timestamps and aligned both datasets at a daily level.
3. Aggregated trade data to compute daily trader-level metrics such as PnL and average trade size.
4. Merged trader performance with daily market sentiment.
5. Analyzed performance and behavioral changes across sentiment regimes.
6. Derived actionable strategy recommendations.

## Key Insights
- Trader profitability differs between Fear and Greed periods.
- Traders tend to allocate larger position sizes during Greed phases.
- Market sentiment influences trader behavior and risk exposure.

## Strategy Recommendations
- Reduce risk exposure during Fear periods.
- Allow controlled increase in activity or position size during Greed periods for consistently profitable traders.

## How to Run
1. Open the notebook in Jupyter or Google Colab.
2. Ensure required Python libraries are installed (pandas, matplotlib, seaborn).
3. Run all cells from top to bottom.
