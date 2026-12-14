# Excel Project 2 — Logistics Analysis

Independent practice using synthetic shipment data for an Intel Logistics Student interview. This is not an official Intel assessment or real Intel data.

## Skills practiced
- Conditional aggregation: SUMIFS, COUNTIFS, AVERAGEIFS; SUBTOTAL for filtered rows.
- XLOOKUP using Carrier_ID to retrieve carrier attributes and SLA targets.
- IF/IFS and missing-date handling to calculate Is_Late and Delay_Days.
- PivotTables: grouping by carrier, filtering Delivered shipments, counting shipments, summing and averaging costs, splitting by transportation mode, and showing percentages of row totals.

## Results from the practice screenshots

| Carrier ID | Delivered shipments | Total cost (USD) | Average cost (USD) | Air | Ocean | Road |
|---|---:|---:|---:|---:|---:|---:|
| C01 | 18 | 38565 | 2142.50 | 7 | 5 | 6 |
| C02 | 15 | 34864 | 2324.27 | 3 | 9 | 3 |
| C03 | 21 | 42909 | 2043.29 | 10 | 9 | 2 |
| C04 | 12 | 25774 | 2147.83 | 3 | 7 | 2 |
| C05 | 16 | 28470 | 1779.38 | 7 | 5 | 4 |
| Total | 82 | 170582 | 2080.27 | 30 | 35 | 17 |

C99 was excluded from the above view. In an earlier delivery performance view including C99, 43 of 83 shipments were on time (51.81%), and 40 were late (48.19%). C03 had 18 late shipments out of 21 (85.71%). Unknown carrier IDs and missing delivery dates should be investigated rather than silently discarded.

## Formula examples
```excel
=SUMIFS(ShipmentData[Cost_USD],ShipmentData[Transport_Mode],"Air",ShipmentData[Site],"Kiryat Gat")
=XLOOKUP([@Carrier_ID],CarrierData[Carrier_ID],CarrierData[SLA_Target],"Not Found")
=IF(OR([@Actual_Delivery]="",[@Expected_Delivery]=""),"",IF([@Actual_Delivery]>[@Expected_Delivery],1,0))
=IFS([@Is_Late]="","Missing Data",[@Is_Late]=1,[@Actual_Delivery]-[@Expected_Delivery],TRUE,0)
```

Results are transcribed from the completed practice views in the conversation, not independently recomputed from the workbook. The supplied workbook has the original Shipments, Carriers and Questions sheets, without saved PivotTables. SLA gap analysis was introduced but not completed in the session.
