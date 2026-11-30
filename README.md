# fabric-f0-cost-estimate

What would your Fabric capacity cost on **F0** (on-demand / zero-provisioned)? This Fabric notebook takes your **actual usage per workload** from Azure Cost Management, prices it with the F0 on-demand meters from the Azure Retail Prices API, and compares it with what your current SKU costs on pay-as-you-go and on a 1-year reservation.

Background and results: [Can you save money by scaling Fabric to F0?](https://devijt.com/blog/what-would-f0-cost-you)

![Cost per workload: current SKU vs F0](docs/example-chart-annotated.png)

## What you get

- A one-line verdict: what F0 would cost per month vs what you pay today.
- Per capacity: utilisation, how much of the time it runs, cost today, cost on F0.
- Per workload: CU-hours, the F0 price per CU-hour and the F0 cost, plus a chart with three bars per capacity (pay-as-you-go, reserved, F0).
- Storage in the window (billed the same way on every SKU) and the mirroring storage price.

## How it works

| Step | Source |
| --- | --- |
| Usage per capacity, per day, per workload meter, and whether it was covered by a reservation | [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage) on every subscription your service principal(s) can read |
| F0 prices (for each capacity's region) | [Azure Retail Prices API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices), `... OD On-Demand Usage CU` meters (the multiplier is already included) |
| Current SKU prices | Same API: `... Capacity Usage CU` (pay-as-you-go) and `Fabric Capacity CU` reservation |

- **F0** = sum of (CU-hours × on-demand price) per workload. The `Compute Pool` meter (capacity you pay for but don't use) costs nothing on F0.
- **Pay-as-you-go** = CU-hours metered while the capacity was running × pay-as-you-go price, so pausing is included.
- **Reserved** = SKU CUs × reserved price × every hour of the month.
- **Today** = the reserved part (detected from Cost Management, partial reservations included) at the reserved price, the rest at pay-as-you-go.
- **All three use retail list prices**, so they're compared on the same basis.
- The window ends the day before yesterday, because Cost Management can lag up to a day. Monthly figures are extrapolated from the days in the window.

## Requirements

- A Fabric **Python notebook** (Jupyter kernel). It uses `notebookutils`, `azure-identity`, `pandas` and `matplotlib`, which are all in the default runtime.
- A **service principal** with **Reader** on the subscription(s) that hold your Fabric capacities. Reader is enough for the Cost Management query.
- Its client id and client secret in an **Azure Key Vault**.
- **Get secret** permission on that Key Vault for whoever runs the notebook.

Why a service principal? `notebookutils.credentials.getToken()` can't get a token for Azure Resource Manager (it returns a 500), and `DefaultAzureCredential` has no source to use on a Fabric cluster.

## Usage

1. In Fabric: *Import* → *Notebook* → upload `f0_cost_estimate.ipynb`.
2. Fill in the parameters cell:

| Parameter | Meaning |
| --- | --- |
| `LOOKBACK_DAYS` | Usage window in days (default 30) |
| `CURRENCY` | Currency for the prices, e.g. `EUR` or `USD` |
| `KEY_VAULTS` | Key Vault URL(s) holding a service principal; all subscriptions each one can read are included |
| `SECRET_CLIENT_ID` / `SECRET_CLIENT_SECRET` | Names of the secrets in those Key Vaults |
| `PRICING_OVERRIDE` | Force `"payg"` or `"reserved"` per capacity; by default this is detected from Cost Management |
| `HOURS_PER_MONTH` | 730 |

3. Run all. Nothing is written anywhere; the notebook only displays results.

## Limitations

- **Retail list prices.** Your EA/CSP prices can differ; discounts are not applied to any of the options.
- **F0 is in preview.** Meters, multipliers and availability can still change.
- **Compute only.** OneLake storage is billed the same way on every SKU. F SKUs include free mirroring storage (1 TB per CU). The notebook assumes F0 gets none, so check how much mirrored data you have.
- **Meter names differ** between the bill and the price list for a few workloads (e.g. `Data Warehouse (Accelerated)` vs `Data Warehouse Accelerated`). The notebook maps the known exceptions. Meters without an F0 price are priced at pay-as-you-go and listed in a warning.
- **Usage per meter, not per item.** Cost Management doesn't tell you *which* notebook or warehouse used the CU-hours. Use the Capacity Metrics app for that.
- **No smoothing on F0.** The Cost Management numbers are already unsmoothed, so peaks are priced as they happened. Spend limits and workspace ceilings are not modelled.
- **Current SKU for the whole window.** If a capacity changed SKU during the window, the reserved option and running % use the current SKU. The notebook prints a note when it sees days with more CU-hours than the current SKU can deliver.
- **Capacity overage** isn't split per workload, so it's left out of the F0 estimate (with a warning).

## License

[MIT](LICENSE)
