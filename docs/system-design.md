# System design

The IDesign decomposition of ha-ems ([ADR 0001](adr/0001-idesign-method.md)). Terms are in the [glossary](../GLOSSARY.md). The two layers and the order of a control cycle are decided in [ADR 0008](adr/0008-two-layers-clock-and-triggers.md).

## Components

![Components per layer](diagrams/components.svg)

| Layer | Component | Encapsulates | Changes when | Use cases |
|---|---|---|---|---|
| Client | Facts and inputs | The entities ha-ems exposes and owns. A fact subscribes to what a Manager published | A fact or an input is added | All |
| Client | Config flow | Mapping entities and configuring settings | A setting or a mapping is added | All |
| Client | Control clock | The interval of the control cycle | The pace of the real-time loop changes | Steer, Guard |
| Client | Planner triggers | The quarter-hour boundary and the planner triggers | A trigger is added | Plan |
| Manager | PlanManager | The sequence of a planner run | The steps of planning change | Plan |
| Manager | ControlManager | The sequence of a control cycle | The steps of a control cycle change | Steer, Guard |
| Engine | PlanningEngine | How the quarter-hours for the grid and the peak limit are chosen | The planner becomes an optimiser | Plan |
| Engine | ProfileEngine | Which charge mode and which charge limit apply, per profile | A profile is added | Plan |
| Engine | BalanceEngine | The charger draw, the household baseline and the solar surplus | A flexible asset is added | Steer, Guard |
| Engine | ChargeModeEngine | The current each charge mode wants. One implementation per charge mode behind one interface | A charge mode is added or its rule changes | Steer |
| Engine | ProtectionEngine | Peak protection, the fuse clamp and the fallback on a stale meter | The grid operator's peak rule or the grid connection changes | Steer, Guard |
| Engine | AntiCyclingEngine | Starting and stopping: hold time, cooldown, start condition | A car or charger tolerates starts and stops differently | Steer, Guard |
| ResourceAccess | MeterAccess | The meter: grid power, current per phase, quarter-hour average, month peak, stale or not | Another kind of meter is mapped | Steer, Guard, Plan |
| ResourceAccess | ChargerAccess | The charger: setpoint, read-back and whether the setpoint landed, plug state, power, energy delivered, stale or not | Another kind of charger is mapped | Steer, Guard, Plan |
| ResourceAccess | VehicleAccess | The vehicles: SOC, charge limit, which one is at the charger | Another kind of vehicle is mapped | Plan |
| ResourceAccess | PriceAccess | The price curves, from the price entities and the stored week ([ADR 0006](adr/0006-price-curve-from-all-in-entities.md)) | Another price source is mapped | Plan, Steer |
| ResourceAccess | ForecastAccess | The solar forecast | Another forecast source is mapped | Plan |
| ResourceAccess | SettingsAccess | What the user set: the configuration and the values of the inputs | Where settings are kept changes | All |
| ResourceAccess | StateAccess | What ha-ems keeps: the planner result and the cycle state in memory, the charge session saved | What must survive a restart changes | All |
| Resource | Mapped entities | Meter, charger, vehicle, price and forecast entities | | |
| Resource | Config entry | The configuration | | |
| Resource | Home Assistant store | The data ha-ems saves | | |
| Utility | Publisher | Publish and subscribe: a Manager publishes, a fact subscribes, so no call goes up | | |
| Utility | Logging | | | |

- Engines keep no state. A Manager reads it, passes it in and hands back what comes out.
- The Access components give every reading in one unit, whatever unit the mapped entity uses.
- The config flow writes the config entry directly, and a change reloads ha-ems. This is Home Assistant's own path and the one exception to the call rules.
- SettingsAccess saves an input at every change; the input entities do not restore themselves. The simulation switch is on when nothing is saved.
- The ProfileEngine and the other components only Plan uses are confirmed with the call chain of Plan.

## Steer

One control cycle. Guard details steps 9 and 10.

![Call chain of Steer](diagrams/steer.svg)

| Step | Caller | Called | Content |
|---|---|---|---|
| 1 | Control clock | ControlManager | Every 10 s by default. A tick that arrives while a cycle runs is skipped |
| 2 | ControlManager | SettingsAccess | Simulation, minimum current, margins, fuse rating, hold time, cooldown, the current of Fixed, "respect peak" |
| 3 | ControlManager | StateAccess | The planner result and the cycle state |
| 4 | ControlManager | MeterAccess | Grid power, current per phase, quarter-hour average, stale or not |
| 5 | ControlManager | ChargerAccess | Plug state, power, read-back, whether the setpoint landed, stale or not |
| 6 | ControlManager | BalanceEngine | The charger draw: the lower of its last reading and the setpoint times the voltage. From it the household baseline and the solar surplus. The solar surplus is averaged over a configured time (default 40 s) for step 7 only |
| 7 | ControlManager | ChargeModeEngine | The current the charge mode wants. Solar rounds up to a whole ampere, SolarOnly down |
| 8 | ChargeModeEngine | PriceAccess | Only in Solar with solar surplus below the minimum current: the blended price against the lowest import price up to the end of the horizon |
| 9 | ControlManager | ProtectionEngine | The lowest of the wanted current, the headroom and the fuse clamp. "Must stop" when the quarter-hour budget or the fuse no longer covers the minimum current. On a stale meter the fallback of [ADR 0007](adr/0007-safety-net-outside-ha-ems.md), in every charge mode. Fixed with "respect peak" off skips the headroom and the quarter-hour budget only |
| 10 | ControlManager | AntiCyclingEngine | Below the minimum current: the minimum current for the hold time, or zero on "must stop" or after a change of charge mode. Before a start: the cooldown, and the start condition except in Fixed with "respect peak" off. Returns the setpoint, the new cycle state and the decision reason |
| 11 | ControlManager | ChargerAccess | Writes the setpoint, every cycle, changed or not. Skipped in simulation |
| 12 | ControlManager | StateAccess | The new cycle state |
| 13 | ControlManager | Publisher | The cycle result for the facts. Then liveness on its own, only outside simulation and only when the write of step 11 succeeded, never the same value twice |

| Kept between steps | Content | Written by |
|---|---|---|
| Planner result | The charge mode of now, the peak limit, the quarter-hours chosen for the grid, the end of the horizon | PlanManager, at every planner run |
| Cycle state | The charge mode of the previous cycle, since when the hold time runs, since when charging is stopped, since when the car does not draw, the readings the average needs | ControlManager, step 12 |

### Situations

| Situation | Outcome |
|---|---|
| Solar with 3 kW surplus | Steps 1 to 13. Step 6 gives 3 kW, step 7 wants 14 A, step 8 is skipped, steps 9 and 10 leave it, step 11 writes it, step 13 moves liveness |
| 10 A written, the charger keeps reporting 16 A | Step 5 reports "not landed" once 16 A is no value written in the last 30 s. Step 13 publishes "charger not responding". Step 11 keeps writing |
| Simulation on | Step 11 is skipped and liveness does not move. Nothing was written, so step 5 has nothing to compare. The other facts show what ha-ems would do |
| Profile to Manual with Fixed 16 A, "respect peak" off | The changed input is a planner trigger. The planner result gets Fixed; the next cycle reads it in step 3. Step 9 applies the fuse clamp and the stale fallback only |
| A microwave drops the headroom to 3 A in CapTar | Step 9 gives 3 A without "must stop", because the quarter-hour budget still covers the minimum current. Step 10 holds the minimum current for the hold time |
| The car stops at its charge limit | The setpoint landed and the charger draw of step 6 stays zero for longer than the landing time. Step 10 then starts no hold time and no cooldown and does not raise the setpoint, until the car draws again. The household baseline counts the charger draw, so the headroom is free |
| Restart in a charge session | ha-ems waits until Home Assistant has started. The planner runs once, then the control clock starts. The cycle state is empty, liveness is unknown until the first cycle outside simulation, and the charge session comes from StateAccess |
| Another car replaces this one | Other entities are mapped in the config flow. No component changes |
| The home battery arrives | Expected: a BatteryAccess is added and the BalanceEngine divides solar surplus and headroom over two flexible assets. The PlanningEngine may become an optimiser ([ADR 0005](adr/0005-profiles-choose-charge-modes.md)) |

## Planner triggers

The planner runs on every quarter-hour boundary and on each trigger below. Triggers within 2 s of each other give one run.

| Trigger | Example |
|---|---|
| Plug-in or unplug | The charger reports another plug state |
| SOC reported | The vehicle integration polls at 13:07 |
| An input changes | Profile, charge mode, SOC target, departure time, last day home |
| The car's charge limit changes | The user sets 90% in the car's app |
| A price changes | The night tariff starts, or a real price replaces an estimate |
| The month peak changes | A new highest quarter-hour |
| A new solar forecast | The forecast source updates |
| Sunrise or sunset | The charge limit goes back to the SOC target |
| A wait time ends | The SOC wait time at 13:22 after plug-in at 13:07 |
| Start or reload of ha-ems | Home Assistant restarts |

## Decisions

Detail below the level of an ADR.

| Decision | Why |
|---|---|
| A setpoint has landed when the read-back equals a value ChargerAccess wrote in the last 30 s (the landing time, configured with the charger), within 0.5 A. Otherwise the fact "charger not responding" is on, and it goes off when the read-back matches again | The charger entity is polled, so the read-back lags a cycle or two. With nothing written, in simulation or after a start, there is nothing to compare. It also works while the setpoint changes every cycle |
| The cycle state starts empty at a start, at a reload and when simulation is turned on or off. Nothing of it is saved | A stop from before a restart is already undone by the charger's safe current, and a pause in simulation is not a stop ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)) |
| After a start or a reload ha-ems waits until Home Assistant has started. The planner then runs once, and only after that the control clock starts. The planner result is not saved | The control cycle never steers on an old planner result, and the mapped entities exist when the first cycle reads them |
| The interval of the control cycle is a setting | It is a control interval tied to the charger's validity time, not the polling of a device |
| Liveness is recorded | At 10 s it writes 8,640 recorder rows a day. An integration cannot keep its own state out of the recorder, so the user documentation gives the exclusion. Values that change every cycle are not recorded as attributes |

## Agreements of issue 14 for the next part

| Agreement | Comes with |
|---|---|
| When an SOC counts as reported | Plan |
| Writing the charge limit | Plan |
| Deadline inputs | Plan |
| Format of the decision reason | Plan |
| Sunset from Home Assistant's location | Plan |
| Unplug is a plug state; unavailable or unknown is not unplug | Plan |
| Maximum age of the month peak | Guard |
| `force_update` for discovered MQTT sensors | Guard |
| Default of the fuse margin | Guard |
