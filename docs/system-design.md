# System design

The IDesign decomposition of ha-ems ([ADR 0001](adr/0001-idesign-method.md)). Terms are in the [glossary](../GLOSSARY.md).

## Decisions

| # | Decision | Why |
|---|---|---|
| 1 | A fixed clock starts every control cycle. The interval is configured, default 10 s, minimum 1 s. The cycle reads the latest states; no entity change starts one | One trigger. A silent meter cannot stop the cycle, so the stale rule of [ADR 0007](adr/0007-safety-net-outside-ha-ems.md) keeps working |
| 2 | One ChargeModeEngine holds the five charge modes: one implementation per charge mode behind one interface, with the hold time and the cooldown shared | The charge modes take the same input and give the same output, and change together with anti-cycling |
| 3 | The planner alone sets the charge mode. It runs on every quarter-hour boundary and on each planner event below. The real-time loop only steers the power within that charge mode and guards the limits | A change by the user or the car takes effect at once, and the charge mode is chosen in one place. The quarter-hour boundary catches an event the list misses |

### Planner events

| Event | Example |
|---|---|
| Quarter-hour boundary | 13:15 |
| SOC reported | The vehicle integration polls at 13:07 |
| Plug-in or unplug | The charger reports another plug state |
| An input changes | Profile, charge mode, SOC target, departure time, last day home |
| The car's charge limit changes | The user sets 90% in the car's app |
| A price changes | The night tariff starts, or a real price replaces an estimate |
| Start or reload of ha-ems | Home Assistant restarts |

Events that arrive shortly after each other are taken together in one run.
