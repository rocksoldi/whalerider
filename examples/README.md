# Research examples

[WhaleRider](../README.md) · [Studio sample reports](https://whalerider.org/#report-gallery)

These examples preserve the definitions and results from two recorded research sessions. Start with Weak IBS for a small rule set, or explore Pivot Spring for sequential criteria and financial data.

| Example | Universe | What to inspect |
| --- | --- | --- |
| [PIVOT_SPRING](pivot-spring/README.md) | Point-in-time NASDAQ-100 common stocks | Financial ratios, weekly and monthly pivots, staged criteria, and ATR controls. |
| [WEAK_IBS](weak-ibs/README.md) | SPY | Daily price measurements, a derived IBS indicator, direct entry and exit rules. |

Each directory contains a trade plan, risk policy, strategy definition, simulation definition, and recorded annual-return data. The accompanying notes explain assumptions and identify the published source run.

## Use the definitions

All four definition types can be compiled locally without an access profile. Strategies reference trade plans and risk policies by exact name; simulations reference strategy names. Deploy trade plans and risk policies first, strategies second, and simulations last. The included name references work unchanged in each destination organization.

See the [official documentation](https://whalerider.org/docs) for authoring and validation, or ask your connected AI to recreate and validate the definitions from the published session.

Historical results are evidence of the recorded runs. A fresh simulation uses the data and runtime available when it is run; these examples do not promise identical results or future performance.
