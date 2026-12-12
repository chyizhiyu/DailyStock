# DailyStock Funnel Dashboard

- As of: `2026-12-11`
- Markets: `CN,HK`
- Dry run: `True`

## Funnel

| Step | Input | Output | Rejections | Seconds |
| --- | ---: | ---: | --- | ---: |
| step1_fetch_meta | 0 | 7930 | - | 212.997 |
| step2_hard_filters | 7930 | 35 | risk_screen: 1525, listing_age: 485, liquidity: 5864, market_cap: 18, performance_floor: 3 | 0.043 |
| step3_financial_quality | 35 | 8 | profitability: 25, leverage: 1, cash_flow_quality: 1 | 0.012 |
| step4_valuation | 8 | 0 | pe_valuation_percentile: 8 | 0.014 |
| step5_futu_executor | 0 | 0 | - | 0.000 |

## Market Coverage

| Step | CN Out | CN Rejected | HK Out | HK Rejected |
| --- | ---: | ---: | ---: | ---: |
| step1_fetch_meta | 5117 | 0 | 2813 | 0 |
| step2_hard_filters | 0 | 5117 | 35 | 2778 |
| step3_financial_quality | 0 | 0 | 8 | 27 |
| step4_valuation | 0 | 0 | 0 | 8 |
| step5_futu_executor | 0 | 0 | 0 | 0 |

## Rejection Breakdown By Market

| Step | Reason | CN | HK |
| --- | --- | ---: | ---: |
| step2_hard_filters | risk_screen | 3 | 1522 |
| step2_hard_filters | listing_age | 181 | 304 |
| step2_hard_filters | liquidity | 4933 | 931 |
| step2_hard_filters | market_cap | 0 | 18 |
| step2_hard_filters | performance_floor | 0 | 3 |
| step3_financial_quality | profitability | 0 | 25 |
| step3_financial_quality | leverage | 0 | 1 |
| step3_financial_quality | cash_flow_quality | 0 | 1 |
| step4_valuation | pe_valuation_percentile | 0 | 8 |

## Final Candidates

_No candidates survived the valuation funnel._

## Execution Plan

_No execution plan was produced._
