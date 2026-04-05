# Dataset Summary: King Gold & Pawn - NY Local Silver Bullion Market Valuation

## Overview
This dataset provides granular market valuation data for various silver bullion products within the New York local market, sourced from King Gold & Pawn. It includes historical bid, ask, and calculated spread prices, offering a focused view on the dynamics of physical silver trading in a specific regional context. Designed for data scientists, it facilitates in-depth analysis of price movements, market liquidity, and product-specific valuations.

## Key Tables and Columns (SQL Perspective)

The primary table in this dataset is typically named `silver_bullion_prices` (or a similar variant derived from the data.world file name). Below are its expected columns and their descriptions:

*   **`record_date`** (DATE/DATETIME): The date and, if available, time of the price observation. Crucial for time-series analysis.
*   **`bullion_type`** (VARCHAR): A descriptive string identifying the specific silver product (e.g., '1 oz Silver American Eagle', '10 oz Silver Bar .999 Fine', 'Junk Silver 90%').
*   **`purity_percent`** (DECIMAL/NUMERIC): The silver purity as a percentage (e.g., 0.999 for 99.9% fine silver, 0.900 for 90% junk silver). Useful for normalizing prices.
*   **`unit_weight_troy_oz`** (DECIMAL/NUMERIC): The standard weight of the bullion unit in Troy Ounces. Allows for per-ounce calculations.
*   **`bid_price_usd`** (DECIMAL/NUMERIC): The price in USD at which King Gold & Pawn is willing to buy the bullion unit.
*   **`ask_price_usd`** (DECIMAL/NUMERIC): The price in USD at which King Gold & Pawn is willing to sell the bullion unit.
*   **`spread_usd`** (DECIMAL/NUMERIC): The calculated difference between `ask_price_usd` and `bid_price_usd`. Indicates market liquidity and transaction cost.
*   **`market_location`** (VARCHAR): Explicitly states "NY Local Market" for all records, confirming the geographical scope.
*   **`source_firm`** (VARCHAR): Identifies "King Gold & Pawn" as the data provider.

## Potential Use Cases for Data Scientists

This dataset is valuable for:
*   **Time-Series Analysis**: Tracking historical price trends for different silver bullion types in the NY local market.
*   **Price Prediction**: Developing predictive models for silver bid/ask prices based on historical data and potentially external economic indicators.
*   **Market Liquidity Assessment**: Analyzing `spread_usd` to understand the liquidity and efficiency of transactions for various bullion products.
*   **Arbitrage Identification**: Potentially identifying opportunities by comparing prices across different bullion types or against external market benchmarks (requires integration with other datasets).
*   **Product Performance Evaluation**: Comparing the price performance and volatility of specific silver coins vs. bars vs. junk silver.

## Data Quality and Considerations

*   **Source Specificity**: Data reflects the pricing practices of "King Gold & Pawn." While representative of a local market participant, it may not perfectly mirror broader institutional or global market prices.
*   **Granularity**: Assume daily price points. Intra-day fluctuations are not captured unless specifically indicated by `record_date` timestamps.
*   **Completeness**: Users should check for missing `record_date` entries or `NULL` values in price columns, especially for less common `bullion_type` entries.
*   **Consistency**: Verify the consistency of `bullion_type` strings and `unit_weight_troy_oz` values for accurate aggregation and comparison.
*   **External Factors**: The dataset provides raw price data. For deeper insights, consider integrating with macro-economic data, precious metal futures, or global spot prices.

## SQL Access
This dataset is hosted on data.world. Data scientists can query it directly using SQL via the data.world platform or its APIs. For example:
`SELECT record_date, bullion_type, bid_price_usd, ask_price_usd FROM <your_data_world_user_id>.<dataset_id>.silver_bullion_prices WHERE record_date >= '2023-01-01';`