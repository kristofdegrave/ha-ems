# Tariff: a price curve from all-in price entities

The planner works on two price curves, import and export, with one price per quarter-hour over the horizon. ha-ems builds them from two mapped entities that give the all-in price of the moment. It holds no contract, no time windows and no surcharge formula.

| Part of the curve | Source |
|---|---|
| Now | The mapped import and export price entities, including taxes and grid fees |
| Later, when a price outlook is mapped (dynamic contract, not in the first version) | The price outlook, as far as it reaches |
| Later, otherwise | The latest price ha-ems stored for that weekday and quarter-hour, in Home Assistant's time zone. ha-ems keeps one price per weekday and quarter-hour itself, with no expiry; in the repeated hour at the end of summer time the later price wins |
| Nothing stored for that quarter-hour | The price of now, or the last known price when the price entity is stale. A fact says last week's prices are missing |

The planner re-plans when real prices replace an estimate. The catch-up rule keeps protecting the deadline meanwhile.

Solar surplus is priced at the export price, because charging from it gives up that income. Grid energy is priced at the import price. One cheapest-first rule then covers both sources, negative prices included.

## Why

- **Volatility:** the tariff, the supplier formula and taxes change. They stay in HA config, in line with [ADR 0002](0002-system-boundary.md).
- **One source of truth:** the tariff lives in the price entity only. A fixed tariff and a day, night and weekend tariff both repeat weekly, so the stored week reproduces them without configuration.
- **Robust ranking:** when a variable tariff changes level, last week's amounts are off by cents but the order of the quarter-hours holds.

## Consequences

- A price outlook must be all-in too. Comparing a wholesale outlook with an all-in price of now misleads the planner.
- A public holiday billed as weekend is estimated wrong.
- Translating a source into the curve stays in ResourceAccess.
- ha-ems keeps data of its own: the stored prices survive a restart and a reload, and are deleted with the config entry.

## Considered options

- **Contract, windows and an all-in formula in ha-ems** (the earlier decision in issue #5). Dropped: the tariff would live in two places and every supplier formula would be ha-ems code.
- **Time windows configured in ha-ems as the fallback.** Rejected for the same duplication.
- **Last week's prices from the HA recorder.** Rejected: states are purged after 10 days by default, an excluded entity has no history, and long-term statistics are hourly. A shorter purge window would silently remove last week's prices.
- **Solar as free.** Rejected: it is wrong whenever the export price is negative or exceeds a later import price.
