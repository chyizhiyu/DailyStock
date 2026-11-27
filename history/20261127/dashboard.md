# DailyStock Funnel Dashboard

- As of: `2026-11-27`
- Markets: `CN,HK`
- Dry run: `True`

## Funnel

| Step | Input | Output | Rejections | Seconds |
| --- | ---: | ---: | --- | ---: |
| step1_fetch_meta | 0 | 9879 | - | 419.767 |
| step2_hard_filters | 9879 | 2448 | risk_screen: 3015, listing_age: 490, liquidity: 1404, market_cap: 2159, missing_financials: 25, performance_floor: 338 | 0.386 |
| step3_financial_quality | 2448 | 252 | profitability: 1979, leverage: 39, cash_flow_quality: 100, growth: 78 | 0.047 |
| step4_valuation | 252 | 35 | missing_valuation_data: 4, pe_valuation_percentile: 90, pb_valuation_percentile: 99, dividend_yield: 24 | 0.181 |
| step5_futu_executor | 35 | 35 | spread_too_wide: 29 | 0.004 |

## Market Coverage

| Step | CN Out | CN Rejected | HK Out | HK Rejected |
| --- | ---: | ---: | ---: | ---: |
| step1_fetch_meta | 5117 | 0 | 4762 | 0 |
| step2_hard_filters | 2218 | 2899 | 230 | 4532 |
| step3_financial_quality | 219 | 1999 | 33 | 197 |
| step4_valuation | 34 | 185 | 1 | 32 |
| step5_futu_executor | 34 | 28 | 1 | 1 |

## Rejection Breakdown By Market

| Step | Reason | CN | HK |
| --- | --- | ---: | ---: |
| step2_hard_filters | risk_screen | 0 | 3015 |
| step2_hard_filters | listing_age | 189 | 301 |
| step2_hard_filters | liquidity | 429 | 975 |
| step2_hard_filters | market_cap | 1963 | 196 |
| step2_hard_filters | missing_financials | 0 | 25 |
| step2_hard_filters | performance_floor | 318 | 20 |
| step3_financial_quality | profitability | 1802 | 177 |
| step3_financial_quality | leverage | 33 | 6 |
| step3_financial_quality | cash_flow_quality | 96 | 4 |
| step3_financial_quality | growth | 68 | 10 |
| step4_valuation | missing_valuation_data | 3 | 1 |
| step4_valuation | pe_valuation_percentile | 65 | 25 |
| step4_valuation | pb_valuation_percentile | 94 | 5 |
| step4_valuation | dividend_yield | 23 | 1 |
| step5_futu_executor | spread_too_wide | 28 | 1 |

## Final Candidates

| code | name | market | industry | roe | pe_ttm | pe_percentile | pb | pb_percentile | dividend_yield | fcf_yield |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 000598 | 兴蓉环境 | CN | SW_760102 | 0.106 | 9.07 | 0.375 | 1.05 | 0.375 | 0.03439 | 0.1694 |
| 000848 | 承德露露 | CN | SW_340701 | 0.1778 | 15.12 | 0.25 | 2.27 | 0.375 | 0.05821 | 0.1342 |
| 000975 | 山金国际 | CN | SW_240401 | 0.2156 | 15.36 | 0.3 | 3.93 | 0.5 | 0.01703 | 0.07138 |
| 002020 | 京新药业 | CN | SW_370102 | 0.1328 | 13.48 | 0.3204 | 1.58 | 0.2524 | 0.02778 | 0.0825 |
| 002128 | 电投能源 | CN | SW_740101 | 0.1494 | 7.65 | 0.2 | 1.42 | 0.4667 | 0.0331 | 0.1175 |
| 002130 | 沃尔核材 | CN | SW_270401 | 0.1905 | 15.99 | 0.3636 | 1.96 | 0.06061 | 0.009532 | 0.06203 |
| 002158 | 汉钟精机 | CN | SW_640105 | 0.1098 | 19.49 | 0.3529 | 2.35 | 0.4706 | 0.01537 | 0.07398 |
| 002273 | 水晶光电 | CN | SW_270303 | 0.1245 | 23.07 | 0.2308 | 3.02 | 0.2692 | 0.003877 | 0.04194 |
| 002487 | 大金重工 | CN | SW_630602 | 0.1418 | 20.39 | 0.48 | 1.32 | 0.4 | 0.002217 | 0.06355 |
| 002545 | 东方铁塔 | CN | SW_220804 | 0.1297 | 8.62 | 0 | 1.32 | 0 | 0.008045 | 0.1737 |
| 002558 | 巨人网络 | CN | SW_720401 | 0.1245 | 9.3 | 0.2917 | 2.27 | 0.3333 | 0.03227 | 0.08341 |
| 002611 | 东方精工 | CN | SW_640208 | 0.1339 | 3.19 | 0.3333 | 1.74 | 0.25 | 0.01238 | 0.05567 |
| 002833 | 弘亚数控 | CN | SW_640209 | 0.1481 | 14.93 | 0.3293 | 2.35 | 0.378 | 0.01586 | 0.08869 |
| 300015 | 爱尔眼科 | CN | SW_370604 | 0.1497 | 26.72 | 0.4286 | 3.61 | 0.5 | 0.0111 | 0.07296 |
| 300130 | 新国都 | CN | SW_710103 | 0.108 | 17.24 | 0.4068 | 2.01 | 0.2203 | 0.0125 | 0.04471 |
| 300360 | 炬华科技 | CN | SW_630804 | 0.1362 | 14.08 | 0.2857 | 1.3 | 0.1429 | 0.01379 | 0.09064 |
| 300476 | 胜宏科技 | CN | SW_270202 | 0.3556 | 31.01 | 0.4222 | 3.65 | 0.2 | 0.007024 | 0.0329 |
| 300896 | 爱美客 | CN | SW_770301 | 0.1701 | 23.62 | 0 | 3.18 | 0.3333 | 0.01078 | 0.05314 |
| 301029 | 怡合达 | CN | SW_640704 | 0.1209 | 22.62 | 0.2174 | 3.55 | 0.3913 | 0.009716 | 0.03247 |
| 600598 | 北大荒 | CN | SW_110102 | 0.149 | -76.6 | 0 | 3.44 | 0.5 | 0.03645 | 0.05307 |
| 600862 | 中航高科 | CN | SW_650201 | 0.1394 | 24.54 | 0.3261 | 2.94 | 0.4783 | 0.01159 | 0.05023 |
| 600897 | 厦门空港 | CN | SW_421002 | 0.1113 | 10.58 | 0 | 1.31 | 0.5 | 0.02557 | 0.1417 |
| 600933 | 爱柯迪 | CN | SW_280203 | 0.1321 | 13.97 | 0.2772 | 1.34 | 0.2178 | 0.02672 | 0.1541 |
| 600938 | 中国海油 | CN | SW_750101 | 0.1564 | 9.27 | 0 | 1.74 | 0.5 | 0.02338 | 0.142 |
| 601567 | 三星电气 | CN | SW_630802 | 0.1059 | 17.08 | 0.25 | 1.33 | 0.1667 | 0.009791 | 0.1112 |
| 601882 | 海天精工 | CN | SW_640101 | 0.1535 | 18.16 | 0.3333 | 3.11 | 0.4444 | 0.01499 | 0.05955 |
| 601965 | 中国汽研 | CN | SW_280303 | 0.1431 | 15.93 | 0.2 | 1.77 | 0.4 | 0.006793 | 0.08315 |
| 603100 | 川仪股份 | CN | SW_640107 | 0.1413 | 14.92 | 0.1754 | 1.8 | 0.2105 | 0.01039 | 0.06742 |
| 603659 | 璞泰来 | CN | SW_630702 | 0.1215 | 12.57 | 0.325 | 1.72 | 0.5 | 0.006417 | 0.07071 |
| 603816 | 顾家家居 | CN | SW_360307 | 0.1768 | 12.71 | 0.2857 | 1.84 | 0.5 | 0.05941 | 0.118 |
| 688016 | 心脉医疗 | CN | SW_370503 | 0.1431 | 16.72 | 0.1667 | 2.46 | 0.4792 | 0.01532 | 0.0573 |
| 688049 | 炬芯科技 | CN | SW_270104 | 0.1046 | 31.94 | 0.5 | 3.52 | 0.28 | 0.005702 | 0.03273 |
| 688123 | 聚辰股份 | CN | SW_270104 | 0.1511 | 19.93 | 0.38 | 4.12 | 0.38 | 0.005761 | 0.0309 |
| 688401 | 路维光电 | CN | SW_270103 | 0.1654 | 33.43 | 0.08 | 3.51 | 0.2 | 0.005536 | 0.03678 |
| 02877 | 神威药业 | HK | 药品及生物科技 | 0.1223 | 7.496 | 0.4762 | 0.7283 | 0.2925 | 0.2755 | 0.1703 |

## Execution Plan

| code | action | decision_reason | bid | ask | spread_bps | volume_signal | tradable | planned_notional | planned_position_pct | risk_status | risk_reason | dry_run |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 000598 | WATCH | passed_depth_scan | 2.183 | 2.185 | 10 | normal | True | 0 | 0 | OK |  | True |
| 000848 | WATCH | passed_depth_scan | 0.999 | 1.001 | 14 | normal | True | 0 | 0 | OK |  | True |
| 000975 | WATCH | passed_depth_scan | 6.551 | 6.563 | 18 | normal | True | 0 | 0 | OK |  | True |
| 002020 | WATCH | passed_depth_scan | 0.999 | 1.001 | 22 | normal | True | 0 | 0 | OK |  | True |
| 002128 | WATCH | passed_depth_scan | 7.828 | 7.848 | 26 | normal | True | 0 | 0 | OK |  | True |
| 002130 | WATCH | passed_depth_scan | 1.867 | 1.873 | 30 | normal | True | 0 | 0 | OK |  | True |
| 002158 | SKIP | spread_too_wide | 1.051 | 1.054 | 34 | normal | True | 0 | 0 | OK |  | True |
| 002273 | SKIP | spread_too_wide | 3.206 | 3.218 | 38 | normal | True | 0 | 0 | OK |  | True |
| 002487 | SKIP | spread_too_wide | 1.927 | 1.935 | 42 | normal | True | 0 | 0 | OK |  | True |
| 002545 | SKIP | spread_too_wide | 1.372 | 1.378 | 46 | normal | True | 0 | 0 | OK |  | True |
| 002558 | SKIP | spread_too_wide | 3.57 | 3.588 | 50 | normal | True | 0 | 0 | OK |  | True |
| 002611 | SKIP | spread_too_wide | 1.566 | 1.575 | 54 | normal | True | 0 | 0 | OK |  | True |
| 002833 | SKIP | spread_too_wide | 0.997 | 1.003 | 58 | normal | True | 0 | 0 | OK |  | True |
| 300015 | SKIP | spread_too_wide | 8.16 | 8.211 | 62 | normal | True | 0 | 0 | OK |  | True |
| 300130 | SKIP | spread_too_wide | 0.997 | 1.003 | 66 | normal | True | 0 | 0 | OK |  | True |
| 300360 | SKIP | spread_too_wide | 0.997 | 1.004 | 70 | normal | True | 0 | 0 | OK |  | True |
| 300476 | SKIP | spread_too_wide | 13.94 | 14.04 | 74 | normal | True | 0 | 0 | OK |  | True |
| 300896 | SKIP | spread_too_wide | 2.482 | 2.502 | 78 | normal | True | 0 | 0 | OK |  | True |
| 301029 | SKIP | spread_too_wide | 1.56 | 1.572 | 82 | normal | True | 0 | 0 | OK |  | True |
| 600598 | SKIP | spread_too_wide | 2.328 | 2.348 | 86 | normal | True | 0 | 0 | OK |  | True |
| 600862 | SKIP | spread_too_wide | 2.369 | 2.39 | 90 | normal | True | 0 | 0 | OK |  | True |
| 600897 | SKIP | spread_too_wide | 0.995 | 1.005 | 94 | normal | True | 0 | 0 | OK |  | True |
| 600933 | SKIP | spread_too_wide | 1.308 | 1.321 | 98 | normal | True | 0 | 0 | OK |  | True |
| 600938 | SKIP | spread_too_wide | 146.4 | 148 | 102 | normal | True | 0 | 0 | OK |  | True |
| 601567 | SKIP | spread_too_wide | 1.585 | 1.601 | 106 | normal | True | 0 | 0 | OK |  | True |
| 601882 | SKIP | spread_too_wide | 0.995 | 1.006 | 110 | normal | True | 0 | 0 | OK |  | True |
| 601965 | SKIP | spread_too_wide | 1.467 | 1.484 | 114 | normal | True | 0 | 0 | OK |  | True |
| 603100 | SKIP | spread_too_wide | 0.994 | 1.006 | 118 | normal | True | 0 | 0 | OK |  | True |
| 603659 | SKIP | spread_too_wide | 3.791 | 3.838 | 122 | normal | True | 0 | 0 | OK |  | True |
| 603816 | SKIP | spread_too_wide | 2.335 | 2.365 | 126 | normal | True | 0 | 0 | OK |  | True |
| 688016 | SKIP | spread_too_wide | 0.994 | 1.007 | 130 | normal | True | 0 | 0 | OK |  | True |
| 688049 | SKIP | spread_too_wide | 0.993 | 1.007 | 134 | normal | True | 0 | 0 | OK |  | True |
| 688123 | SKIP | spread_too_wide | 1.283 | 1.301 | 138 | normal | True | 0 | 0 | OK |  | True |
| 688401 | SKIP | spread_too_wide | 0.993 | 1.007 | 142 | normal | True | 0 | 0 | OK |  | True |
| 02877 | SKIP | spread_too_wide | 0.993 | 1.007 | 146 | normal | True | 0 | 0 | OK |  | True |
