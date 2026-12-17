# Can a buyer compare a single chair with a carton?

**Procurement workflow · Proposed test case**. A team needs 12 chairs. The quotes below are fictional and use the same currency.

| Quote | Pack size | Packs needed | Goods | Delivery | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| A at $24 | 1 | 12 | $288 | $12 | $300 |
| B at $94 | 4 | 3 | $282 | Unknown | Pending |

Quote B looks cheaper until shipping enters the calculation. At **$18** delivery the two totals match. Above $18 the first quote costs less.

## Where should the workflow stop?

A useful assistant would surface the missing field and attach a source to each extracted price. A human reviewer could then check the pack size and decide whether to request delivery terms. Contacting suppliers and placing orders require independent authorization.

This repository contains the comparison design only. There are no vendor connections, purchasing tools or measured savings.
