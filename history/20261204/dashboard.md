# DailyStock Funnel Dashboard

- As of: `2026-12-04`
- Markets: `CN,HK`
- Dry run: `True`

## Funnel

| Step | Input | Output | Rejections | Seconds |
| --- | ---: | ---: | --- | ---: |
| step1_fetch_meta | 0 | 7926 | - | 216.887 |
| step2_hard_filters | 7926 | 212 | risk_screen: 1526, listing_age: 486, liquidity: 5516, market_cap: 165, performance_floor: 21 | 0.066 |
| step3_financial_quality | 212 | 27 | profitability: 168, leverage: 6, cash_flow_quality: 3, growth: 8 | 0.015 |
| step4_valuation | 27 | 0 | pe_valuation_percentile: 26, pb_valuation_percentile: 1 | 0.022 |
| step5_futu_executor | 0 | 0 | - | 0.000 |

## Market Coverage

| Step | CN Out | CN Rejected | HK Out | HK Rejected |
| --- | ---: | ---: | ---: | ---: |
| step1_fetch_meta | 5117 | 0 | 2809 | 0 |
| step2_hard_filters | 0 | 5117 | 212 | 2597 |
| step3_financial_quality | 0 | 0 | 27 | 185 |
| step4_valuation | 0 | 0 | 0 | 27 |
| step5_futu_executor | 0 | 0 | 0 | 0 |

## Rejection Breakdown By Market

| Step | Reason | CN | HK |
| --- | --- | ---: | ---: |
| step2_hard_filters | risk_screen | 3 | 1523 |
| step2_hard_filters | listing_age | 185 | 301 |
| step2_hard_filters | liquidity | 4929 | 587 |
| step2_hard_filters | market_cap | 0 | 165 |
| step2_hard_filters | performance_floor | 0 | 21 |
| step3_financial_quality | profitability | 0 | 168 |
| step3_financial_quality | leverage | 0 | 6 |
| step3_financial_quality | cash_flow_quality | 0 | 3 |
| step3_financial_quality | growth | 0 | 8 |
| step4_valuation | pe_valuation_percentile | 0 | 26 |
| step4_valuation | pb_valuation_percentile | 0 | 1 |

## Final Candidates

_No candidates survived the valuation funnel._

## Execution Plan

_No execution plan was produced._
