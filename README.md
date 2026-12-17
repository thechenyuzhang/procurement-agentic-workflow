# Procurement agent workflow

A planning note for a procurement workflow. The repository contains no executable application, vendor integrations, price data or approval engine.

## A request worth testing

A team requests 12 chairs. One quote prices each chair separately. A second quote prices cartons of four and lists shipping as a separate charge. Comparing the two displayed unit prices would answer the wrong question.

For this example, a reviewer could record the requested quantity, pack size, pack price, currency and shipping for each quote. The second supplier requires three cartons. If its shipping charge is unknown, leave the delivered total open and flag the missing information.

## Where an agent might help

An initial prototype could turn two fictional quotes into a comparison table with a source reference for every number. A reviewer could then verify the arithmetic, inspect any missing fields and decide whether to proceed. The comparison itself would confer no authority to contact a supplier or place an order.

The first useful test case would contain both fictional quotes and a hand-checked expected table. This repository has no measured cost or time savings.
