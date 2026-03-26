# Route Profitability Analysis (2022-2024)

### Objective

Identify how routes should be prioritized to maximize profitability
under time constraints.

\---

### Key Insight

Profitability is driven by time efficiency, not distance efficiency.  
Short-haul routes are structurally time-inefficient, while long-haul
routes are more likely to be high performing.

\---

### Recommendation

* Prioritize routes with high profit per engine hour for capacity
allocation
* Deprioritize or restructure short-haul routes with high idle time
* Reallocate capacity toward longer-haul routes to increase total
profit without increasing fleet size

\---

### Project Structure

* **report.pdf**  
Executive-style analysis outlining methodology, findings, and
recommendations
* **workbook.xlsx**  
Excel model containing the route-level dataset, analytical
calculations, and dashboard
* **dashboard.png**  
Static view of the final dashboard
* **power-query-etl-structure.md**  
Documentation of the Power Query pipeline used to transform raw data
into the analytical model

\---

### Data \& Method

Data is sourced from a synthetic logistics operations dataset
(2022-2024), including trips, loads, routes, and fuel purchases.  
The data was processed in Excel using Power Query to construct a
route-level profitability model.

\---

### Key Metrics

* **Profit** = Revenue - Fuel Cost
* **Profit per Mile** = Total Profit / Total Distance
* **Profit per Engine Hour** = Total Profit / Total Engine Hours

\---

### Limitations

* Profit includes fuel costs only; other operating costs are excluded
* Synthetic data structure may overstate relationships (e.g., idle
time vs distance)
* Route-level aggregation may mask trip-level variability

