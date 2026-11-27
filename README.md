# fabric-f0-cost-estimate

What would your Fabric capacity cost on **F0** (on-demand / zero-provisioned)? This Fabric notebook takes your **actual usage per workload** from Azure Cost Management, prices it with the F0 on-demand meters from the Azure Retail Prices API, and compares it with what your current SKU costs on pay-as-you-go and on a 1-year reservation.

Background and results: [Are you saving money by scaling Fabric to F0?](https://devijt.com/blog/what-would-f0-cost-you)

![Cost per workload: current SKU vs F0](docs/example-chart.png)

## What you get

- A one-line verdict: what F0 would cost per month vs what you pay today.
- Per capacity: utilisation, how much of the time it runs, cost today, cost on F0.
- Per workload: CU-hours, the F0 price per CU-hour and the F0 cost, plus a chart with three bars per capacity (pay-as-you-go, reserved, F0).
- CU-hours per day, as a starting point for an F0 spend limit.
- Storage in the window (billed the same way on every SKU) and the mirroring storage price.

## How it works

| Step | Source |
| --- | --- |
| Usage per capacity, per day, per workload meter | [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage) on every subscription your service principal(s) can read |
| F0 prices | [Azure Retail Prices API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices), `... OD On-Demand Usage CU` meters (the multiplier is already included) |
| Current SKU prices | Same API: `... Capacity Usage CU` (pay-as-you-go) and `Fabric Capacity CU` reservation |

- **F0** = sum of (CU-hours × on-demand price) per workload. The `Compute Pool` meter (capacity you pay for but don't use) costs nothing on F0.
- **Pay-as-you-go** = what was actually billed, so pausing is already included.
- **Reserved** = SKU CUs × reserved price × every hour of the month.
- Monthly figures are extrapolated from the days in the window.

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
| `REGION` | `armRegionName` of your capacities, e.g. `westeurope` |
| `CURRENCY` | Currency for the prices, e.g. `EUR` or `USD` |
| `KEY_VAULTS` | Key Vault URL(s) holding a service principal; all subscriptions each one can read are included |
| `SECRET_CLIENT_ID` / `SECRET_CLIENT_SECRET` | Names of the secrets in those Key Vaults |
| `PRICING_OVERRIDE` | Force `"payg"` or `"reserved"` per capacity; by default a capacity with €0 usage cost is treated as reserved |
| `HOURS_PER_MONTH` | 730 |

3. Run all. Nothing is written anywhere; the notebook only displays results.

## Limitations

- **Retail list prices.** Your EA/CSP prices can differ.
- **F0 is in preview.** Meters, multipliers and availability can still change.
- **Compute only.** OneLake storage is billed the same way on every SKU. F SKUs include free mirroring storage (1 TB per CU). The notebook assumes F0 gets none, so check how much mirrored data you have.
- **Meter names differ** between the bill and the price list for a few workloads (e.g. `Data Warehouse (Accelerated)` vs `Data Warehouse Accelerated`). The notebook maps the known exceptions. Meters without an F0 price are priced at pay-as-you-go and listed in a warning.
- **Usage per meter, not per item.** Cost Management doesn't tell you *which* notebook or warehouse used the CU-hours. Use the Capacity Metrics app for that.
- **No smoothing on F0.** The Cost Management numbers are already unsmoothed, so peaks are priced as they happened. Spend limits and workspace ceilings are not modelled.

## License

[MIT](LICENSE)
