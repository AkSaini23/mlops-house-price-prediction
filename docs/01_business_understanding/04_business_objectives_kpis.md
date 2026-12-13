# Business Objectives and Success Criteria

The objectives follow the SMART principle (specific, measurable, achievable, relevant, time-bound).


```mermaid
flowchart TD
    G["Main goal:<br/>Judge whether a monthly rent is fair"]

    G --> BO1["BO1: Accurate rent estimates"]
    G --> BO2["BO2: Show if asking rent is too high, fair or too low"]
    G --> BO3["BO3: Explain what drives the rent"]
    G --> BO4["BO4: Usable, maintainable system"]

    BO1 --> SC1["MAPE < 15%"]
    BO2 --> SC2["Every prediction with an<br/>asking rent gets a label"]
    BO3 --> SC3["Top features + price contribution<br/>shown per prediction"]
    BO4 --> SC4["Docker + CI/CD + registry,<br/>latency approx 1s"]
```

## Goals

The main goal of this project is to help renters and landlords judge whether a monthly rent is fair, by providing a fast, data-driven rent estimate instead of manual comparison across listings.
* BO1  Accurate rent estimates
* BO2  Spot mispriced listings (with labels overpriced, fair or underpriced.)
* BO3  Show the features that influence the prediction the most
* BO4  A usable, maintainable system by the end of the project


## Objectives and KPIs

| ID | Objective| KPI / success criterion | Linked requirements |
|-|-|-|-|
| BO1|Provide rent estimates that are close to real prices | MAPE < 15% on the test set| BR1 |
| BO2|Show whether an asking rent is too high, fair or too low| Every prediction with an asking rent is labelled under, fair or overpriced | BR2 |
| BO3|Explain each estimate so users can trust it | Top influencing factors shown for every prediction | BR3|
| BO4|Deliver a deployed system that can be monitored and retrained | Latency approx 1s. API and UI running in Docker and dashboard working | NFR1, OR1, OR8, OR9 |

These thresholds are the first estimates. Once we have explore the data then we will update it.


