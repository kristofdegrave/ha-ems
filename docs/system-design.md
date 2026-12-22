# System design

The IDesign decomposition of ha-ems ([ADR 0001](adr/0001-idesign-method.md)). Terms are in the [glossary](../GLOSSARY.md).

## Components

![Components per layer](diagrams/components.svg)

| Layer | Component | Encapsulates | Use cases |
|---|---|---|---|
| Client | Facts and inputs | The entities ha-ems exposes and owns. A fact shows what a Manager published; a changed input is a planner event | All |
| Client | Config flow | Mapping entities and configuring settings. It is Home Assistant's own path to the config entry; a change reloads ha-ems | All |
| Client | Control clock | The interval of the control cycle | Steer, Guard |
| Client | Planner triggers | The planner events | Plan |
| Manager | PlanManager | The sequence of a planner run | Plan |
| Manager | ControlManager | The sequence of a control cycle | Steer, Guard |
| Engine | PlanningEngine | How the quarter-hours for the grid and the peak limit are chosen. An optimiser can replace it | Plan |
| Engine | ProfileEngine | Which charge mode and which charge limit apply, per profile | Plan |
| Engine | ChargeModeEngine | How each charge mode turns solar surplus and limits into a current, with anti-cycling. One implementation per charge mode behind one interface | Steer |
| Engine | ProtectionEngine | Peak protection, the fuse clamp and the fallback on a stale meter | Guard |
| ResourceAccess | MeterAccess | The meter: grid power, current per phase, quarter-hour average, month peak, stale or not | Steer, Guard, Plan |
| ResourceAccess | ChargerAccess | The charger: setpoint, read-back, plug state, power, energy delivered | Steer, Plan |
| ResourceAccess | VehicleAccess | The vehicles: SOC, charge limit, which one is at the charger | Plan |
| ResourceAccess | PriceAccess | The price curves, from the price entities and the stored week ([ADR 0006](adr/0006-price-curve-from-all-in-entities.md)) | Plan, Steer |
| ResourceAccess | ForecastAccess | The solar forecast | Plan |
| ResourceAccess | SettingsAccess | What the user set: the configuration and the values of the inputs | All |
| ResourceAccess | StateAccess | What ha-ems keeps: the planner result, the charge session, the cycle state. It saves what must survive a restart when it changes | All |
| Resource | Mapped entities | Meter, charger, vehicle, price and forecast entities | |
| Resource | Config entry | The configuration | |
| Resource | Home Assistant store | The data ha-ems keeps itself | |
| Utility | Publisher | Passing a Manager's result to the facts without a call upwards | |
| Utility | Logging | | |

Engines keep no state. A Manager reads it, passes it in and saves what comes back.

The components that only Plan and Guard use are confirmed with their call chains.

## Steer

One control cycle. Guard details steps 6 and 9.

![Call chain of Steer](diagrams/steer.svg)

| Step | Call | Content |
|---|---|---|
| 1 | Control clock to ControlManager | Every 10 s by default |
| 2 | SettingsAccess | Simulation, minimum current, margins, the current of Fixed, "respect peak" |
| 3 | StateAccess | The planner result: charge mode and peak limit. The cycle state: the last setpoint written, and since when charging holds, stopped or started |
| 4 | MeterAccess | Grid power, current per phase, quarter-hour average, and whether the meter is stale |
| 5 | ChargerAccess | Plug state, applied current, power. An applied current that differs from the last setpoint written sets the fact "charger not responding" |
| 6 | ProtectionEngine, limits | The headroom, whether the quarter-hour budget covers the minimum current, the highest current the fuse clamp allows, and the fallback when the meter is stale |
| 7 | ChargeModeEngine | The current the charge mode wants within the limits, from the solar surplus and the cycle state. It applies the hold time, the cooldown and the start condition, and returns the new cycle state and the decision reason |
| 8 | PriceAccess | Only in Solar: the blended price against the lowest import price still to come |
| 9 | ProtectionEngine, clamp | Never above the limits of step 6. Fixed with "respect peak" off is clamped by the fuse clamp only |
| 10 | ChargerAccess | Writes the setpoint, every cycle, changed or not. Skipped in simulation |
| 11 | StateAccess | The new cycle state |
| 12 | Publisher | The cycle result for the facts: setpoint, solar surplus, headroom, decision reason, "charger not responding". Liveness gets its new value last, and only outside simulation |

### Situations

| Situation | Outcome |
|---|---|
| Solar with 3 kW surplus | Steps 1 to 12. Step 7 turns the surplus into a current, step 9 leaves it, step 10 writes it, step 12 moves liveness |
| 10 A written, the charger reports 16 A | Step 5 of the next cycle sets "charger not responding". Step 10 keeps writing |
| Simulation on | Step 10 is skipped and liveness does not move. The other facts show what ha-ems would do |
| Profile to Manual with Fixed 16 A, "respect peak" off | The changed input is a planner event. The PlanManager saves Fixed as the charge mode; the next cycle reads it in step 3, and step 9 applies the fuse clamp only |
| The car stops at its charge limit | Step 5 shows a plugged car that draws nothing at a setpoint above zero. Step 7 keeps the setpoint, and starts no hold time and no cooldown. The household baseline is computed from what the charger draws, so the headroom is free |
| Restart in a charge session | Step 3 reads the planner result and the cycle state StateAccess kept. Liveness is unknown until the first cycle outside simulation. The start is a planner event |
| Another car replaces this one | Other entities are mapped in the config flow. No component changes |
| The home battery arrives | A BatteryAccess is added, the ProfileEngine gains Battery first, an optimiser replaces the PlanningEngine, and the ControlManager divides solar surplus and headroom over two flexible assets |

## Decisions

| # | Decision | Why |
|---|---|---|
| 1 | A fixed clock starts every control cycle. The interval is configured, default 10 s, minimum 1 s. The cycle reads the latest states; no entity change starts one | One trigger. A silent meter cannot stop the cycle, so the stale rule of [ADR 0007](adr/0007-safety-net-outside-ha-ems.md) keeps working |
| 2 | One ChargeModeEngine holds the five charge modes: one implementation per charge mode behind one interface. It only says which current the charge mode wants | The charge modes take the same input and give the same output. Without limits and timers a charge mode stays small |
| 3 | The planner alone sets the charge mode. It runs on every quarter-hour boundary and on each planner event below. The real-time loop only steers the power within that charge mode and guards the limits | A change by the user or the car takes effect at once, and the charge mode is chosen in one place. The quarter-hour boundary catches an event the list misses |
| 4 | The PlanManager hands over the planner result (the charge mode of now, the peak limit, the quarter-hours chosen for the grid) through StateAccess. The ControlManager reads it at the start of every control cycle. Neither Manager calls the other | The clock stays the only trigger of the control cycle |
| 5 | A control cycle decides the current in three steps. The ChargeModeEngine gives the current the charge mode wants. The ProtectionEngine leaves the lowest of that, the headroom and the fuse clamp, and says "must stop" when the quarter-hour budget or the fuse no longer covers the minimum current, or the meter is stale. The AntiCyclingEngine decides last on starting and stopping: below the minimum current it holds the minimum current for the hold time, or stops on "must stop"; it applies the cooldown and the start condition, and returns the cycle state and the decision reason | Each step does one thing, and one component decides on starting and stopping, so the cooldown and the decision reason follow every stop |
| 6 | A BalanceEngine computes the charger draw, the household baseline and the solar surplus from the meter and charger readings, before any other step of the control cycle. The solar surplus is averaged over a configured time (default 40 s) for the charge mode only; peak protection and the fuse clamp use the raw readings | The formulas stand in one place, and every later step uses the same numbers |
| 7 | A setpoint has landed when the read-back equals a value ChargerAccess wrote in the last 30 s (configured with the charger), within 0.5 A. Otherwise the fact "charger not responding" is on; it goes off when the read-back matches again. ChargerAccess remembers what it wrote and reports whether the setpoint landed | The charger entity is polled, so the read-back lags a cycle or two. With nothing written, in simulation or after a start, there is nothing to compare. It also works while the setpoint changes every cycle |
| 8 | The cycle state starts empty at a start, at a reload and when simulation is turned on or off. Nothing of it is saved. The charge session is saved | A stop from before a restart is already undone by the charger's safe current, and a pause in simulation is not a stop ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)) |
| 9 | After a start or a reload ha-ems waits until Home Assistant has started. The planner then runs once, and only after that the control clock starts. The planner result is not saved | The control cycle never steers on an old planner result, and the mapped entities exist when the first cycle reads them |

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
