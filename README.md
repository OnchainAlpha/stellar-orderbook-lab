# Stellar order book lab

**Two markets show the same spread. Why does a 1,000-unit order cost 15.70 more in one of them?**

This is a small reference set for checking how a DEX dashboard handles order size, one-sided depth and incomplete fills. It contains three invented order books, 26 size checks and 52 expected outcomes. All figures are synthetic. They are independent of any exchange data feed.

| File | What's inside |
| --- | --- |
| [books.csv](books.csv) | Three bids and three asks per book. The quantity on either side is expressed in units of the base asset. |
| [expected-fills.csv](expected-fills.csv) | A buy and a sell for each size. Eleven cases deliberately exceed the supplied liquidity. |

## The same spread can hide a large difference

Both books below have a best bid of 0.999 and a best ask of 1.001. The midpoint is 1.000, so the gap is 20 basis points. One basis point is 0.01%.

| Buying 1,000 base units | Deep book | Thin book |
| --- | ---: | ---: |
| Units available at the best ask | 1,200 | 100 |
| Units filled at the best ask | 1,000 | 100 |
| Units filled at the second ask | 0 | 100 |
| Units filled at the third ask | 0 | 800 |
| Total paid in quote units | 1,001.00 | 1,016.70 |
| Average price | 1.0010 | 1.0167 |
| Average cost above midpoint | 10 bp | 167 bp |
| Last price above midpoint | 10 bp | 200 bp |

The thin book spends 100 × 1.001 + 100 × 1.006 + 800 × 1.020 = 1,016.70. The last ask contributes 800 of the 1,000 units. Charging that last price for the entire order would overstate its cost by 3.30.

Now reverse the direction. Both books have a bid for 1,000 units at 0.999. Selling the same quantity returns 999 in either book. A single headline depth number would miss which side changed.

## Reproduce it without installing anything

1. Open the [Stellar liquidity checker](https://onchainbureau.com/academy/liquidity-check) and choose **Paste my own book**.
2. Paste the following three rows into **Bids**. Each row is price, then base quantity.

```text
0.999,1000
0.995,500
0.980,1500
```

3. Paste the next three rows into **Asks**.

```text
1.001,100
1.006,100
1.020,800
```

4. Set the order value at the midpoint to **1000** and select **Check depth**. Compare both sides with the thin book above.
5. Change the value to **1001** and select **Check depth** again. There are only 1,000 base units for sale. The buy should now report insufficient visible liquidity. The sell still completes.

## Rules for checking another implementation

- Sort bids high to low and asks low to high. Start each test from the original snapshot. Do not subtract a previous test's fills.
- Set the midpoint to the average of the best bid and best ask. Divide the order value at the midpoint by that midpoint to obtain the target base quantity. The quote amount paid or received can differ from the initial order value.
- Walk asks for a buy and bids for a sell. At each price, take the smaller of remaining quantity and available quantity. Count a partly used final level once.
- Divide the sum of price times filled quantity by the target quantity to obtain the average price for a complete fill.
- For a buy, cost in basis points equals 10,000 × (average price − midpoint) / midpoint. For a sell, reverse the subtraction. For the final-level column, substitute the last consumed price for the average.
- If supplied levels run out early, mark the side **insufficient**. Empty numeric results mean the full order has no observed execution price. Do not use zero or extrapolate beyond the book.
- Expected numbers are rounded to at most ten decimal places. An absolute tolerance of 0.00000001 accommodates ordinary floating-point arithmetic.

## Three edge cases worth keeping in a test suite

| Book | Value at midpoint | Check |
| --- | ---: | --- |
| thin | 150 | Buy 100 at the first ask and just 50 at the next. |
| asymmetric | 400 | The midpoint is 2. The target is 200 base units. A buy costs 402.20 and a sale returns 395.08. |
| asymmetric | 502 | The buy needs one more unit than the asks contain. The bids can still fill the sell. |

## Using a live Stellar snapshot

Read the [Horizon order book reference](https://developers.stellar.org/docs/data/apis/horizon/api-reference/retrieve-an-order-book) before comparing a live response. Record the ledger, both asset issuers, side, returned level count and which asset each amount represents. Convert each amount to base units before comparing the rows here. A truncated snapshot cannot establish the full depth outside its last visible level.

These calculations exclude fees, routing through other assets, liquidity pools, cancellations and latency. A snapshot cannot guarantee an execution. For an analysis of a different question, the [Stellar DEX study](https://onchainbureau.com/academy/market-research) compares historical activity across two pairs. Past turnover cannot tell you what is available at the current quote.

Prepared by [Onchain Bureau](https://onchainbureau.com/) · 13 December 2026
