# UK Rail Performance and Revenue Dashboard (Power BI)

A Power BI report on UK rail ticket transactions, covering revenue and ticket mix, delays and their causes by route, customer purchasing behaviour, and a ride and revenue forecast. Built during the Digital Egypt Pioneers Initiative (DEPI).

## Data model

A star schema built in Power Query:

```mermaid
erDiagram
    FactTransactions }o--|| dimDate : "date"
    FactTransactions }o--|| dimRoute : "route"
    FactTransactions }o--|| dimTicketDetails : "ticket"
    FactTransactions }o--|| dimDelayReason : "delay reason"
    FactTransactions {
        id TransactionID
        decimal Price
        int DelayMinutes
        string PurchasePeriod
    }
    dimRoute {
        string DepartureStation
        string ArrivalDestination
    }
    dimTicketDetails {
        string TicketClass
        string TicketType
        string PurchaseType
        string PaymentMethod
        string Railcard
    }
    dimDelayReason {
        string ReasonForDelay
    }
```

A separate forecast table holds projected rides (standard and first class) and revenue.

## Report pages

| Page | Content |
|:--|:--|
| KPIs | Total revenue, total delay minutes, total refunds; revenue over time (year → quarter → month); revenue by ticket class; busiest routes |
| Delay Analysis | Delays by reason (count and minutes), delay minutes by route, transactions by weekday |
| Sales & Customer Behavior | Purchase lead time, payment method, ticket class and type, railcard use |
| Forecasting Dashboard | Forecast against actual rides and revenue, by ticket class |
| Insights, Insights 2 | Written findings with supporting visuals |

## Opening the report

Open `Project DEPI Power BI.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).

## To add

- Page screenshots in this README, since `.pbix` files cannot be previewed on GitHub.
- The dataset source and the forecasting method used for the forecast table.
