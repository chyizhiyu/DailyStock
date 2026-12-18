# DailyStock Funnel Dashboard

- As of: `2026-12-18`
- Markets: `CN,HK`
- Dry run: `True`

## Funnel

| Step | Input | Output | Rejections | Seconds |
| --- | ---: | ---: | --- | ---: |
| step1_fetch_meta | 0 | 7931 | - | 268.381 |
| step2_hard_filters | 7931 | 221 | risk_screen: 1534, listing_age: 477, liquidity: 5515, market_cap: 163, performance_floor: 21 | 0.100 |
| step3_financial_quality | 221 | 26 | profitability: 176, leverage: 7, cash_flow_quality: 3, growth: 9 | 0.023 |
| step4_valuation | 26 | 0 | pe_valuation_percentile: 26 | 0.035 |
| step5_futu_executor | 0 | 0 | - | 0.001 |

## Market Coverage

| Step | CN Out | CN Rejected | HK Out | HK Rejected |
| --- | ---: | ---: | ---: | ---: |
| step1_fetch_meta | 5117 | 0 | 2814 | 0 |
| step2_hard_filters | 0 | 5117 | 221 | 2593 |
| step3_financial_quality | 0 | 0 | 26 | 195 |
| step4_valuation | 0 | 0 | 0 | 26 |
| step5_futu_executor | 0 | 0 | 0 | 0 |

## Rejection Breakdown By Market

| Step | Reason | CN | HK |
| --- | --- | ---: | ---: |
| step2_hard_filters | risk_screen | 7 | 1527 |
| step2_hard_filters | listing_age | 175 | 302 |
| step2_hard_filters | liquidity | 4935 | 580 |
| step2_hard_filters | market_cap | 0 | 163 |
| step2_hard_filters | performance_floor | 0 | 21 |
| step3_financial_quality | profitability | 0 | 176 |
| step3_financial_quality | leverage | 0 | 7 |
| step3_financial_quality | cash_flow_quality | 0 | 3 |
| step3_financial_quality | growth | 0 | 9 |
| step4_valuation | pe_valuation_percentile | 0 | 26 |

## Final Candidates

_No candidates survived the valuation funnel._

## Execution Plan

_No execution plan was produced._
