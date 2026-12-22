# System design

The IDesign decomposition of ha-ems ([ADR 0001](adr/0001-idesign-method.md)). Terms are in the [glossary](../GLOSSARY.md). The two layers and the order of a control cycle are decided in [ADR 0008](adr/0008-two-layers-clock-and-triggers.md).

## Core use cases

| Use case | Content |
|---|---|
| Plan | One planner run: sets the charge mode and the peak limit, and writes the charge limit |
| Steer | One control cycle: turns the charge mode into a setpoint |
| Guard | The part of a control cycle that applies peak protection, the fuse clamp and the fallback on a stale meter |

## Components

![Components per layer](diagrams/components.svg)

| Layer | Component | Encapsulates | Changes when | Use cases |
|---|---|---|---|---|
| Client | Facts and inputs | The entities ha-ems exposes and owns. A fact or an input shows what a Manager published. A changed input goes to the PlanManager | A fact or an input is added | All |
| Client | Config flow | Mapping entities and configuring settings | A setting or a mapping is added | All |
| Client | Control clock | The interval of the control cycle | The pace of the real-time loop changes | Steer, Guard |
| Client | Planner triggers | The quarter-hour boundary and the planner triggers, heard on Home Assistant's clock and event bus and from the Publisher | A trigger is added | Plan |
| Manager | PlanManager | The sequence of a planner run | The steps of planning change | Plan |
| Manager | ControlManager | The sequence of a control cycle | The steps of a control cycle change | Steer, Guard |
| Engine | PlanningEngine | How the quarter-hours for the grid and the peak limit are chosen | The planner becomes an optimiser | Plan |
| Engine | ProfileEngine | Which charge mode and which charge limit apply, per profile | A profile is added | Plan |
| Engine | BalanceEngine | The charger draw, the household baseline and the solar surplus | A flexible asset is added | Steer, Guard |
| Engine | ChargeModeEngine | The current each charge mode wants. One implementation per charge mode behind one interface | A charge mode is added or its rule changes | Steer |
| Engine | ProtectionEngine | Peak protection, the fuse clamp and the fallback on a stale meter | The grid operator's peak rule or the grid connection changes | Steer, Guard |
| Engine | AntiCyclingEngine | Starting and stopping: hold time, cooldown and start condition | The rules for starting and stopping change | Steer, Guard |
| ResourceAccess | MeterAccess | The meter: grid power, current per phase, quarter-hour average, month peak, and since when it is stale | Another kind of meter is mapped | Steer, Guard, Plan |
| ResourceAccess | ChargerAccess | The charger: setpoint, read-back and whether the setpoint landed, plug state, power, energy delivered, stale or not | Another kind of charger is mapped | Steer, Guard, Plan |
| ResourceAccess | VehicleAccess | The vehicles: SOC, charge limit, which one is at the charger | Another kind of vehicle is mapped | Plan |
| ResourceAccess | PriceAccess | The price curves, from the price entities and the stored week ([ADR 0006](adr/0006-price-curve-from-all-in-entities.md)) | Another price source is mapped | Plan, Steer |
| ResourceAccess | ForecastAccess | The solar forecast | Another forecast source is mapped | Plan |
| ResourceAccess | SettingsAccess | What the user set: the configuration and the values of the inputs | Where settings are kept changes | All |
| ResourceAccess | StateAccess | What ha-ems keeps: the planner result, the cycle state and the cycle result in memory, the charge session saved whenever it changes | What must survive a restart changes | All |
| Resource | Mapped entities | Meter, charger, vehicle, price and forecast entities | | |
| Resource | Config entry | The configuration | | |
| Resource | Home Assistant store | The data ha-ems saves. It is removed with the config entry | | |
| Utility | Publisher | Publish and subscribe: a Manager publishes; a fact, an input or the Planner triggers client subscribes, so no call goes up | | |
| Utility | Logging | | | |

- Engines keep no state. A Manager reads it, passes it in and hands back what comes out.
- A trigger carries no reading. The PlanManager and its Engines read everything through the Access components.
- A changed input goes from its entity to the PlanManager, which saves it through SettingsAccess at once and then counts it as a planner trigger. The input entities do not restore themselves: they show the value the PlanManager publishes. The simulation switch is on when nothing is saved.
- The Access components give every reading in one unit and write a setpoint in the unit of its mapped entity. The config flow refuses a mapped entity without a usable unit.
- The config flow writes the config entry directly, and a change reloads ha-ems. This is Home Assistant's own path, outside the call rules.
- ADR 0005 calls the planner one Engine. Whether the ProfileEngine stays apart from the PlanningEngine is decided with the call chain of Plan.

## Steer

![Call chain of Steer](diagrams/steer.svg)

| Step | Caller | Called | Content |
|---|---|---|---|
| 1 | Control clock | ControlManager | Every 10 s by default. A tick that arrives while a cycle runs is skipped |
| 2 | ControlManager | SettingsAccess | Simulation, minimum current, margins, fuse rating, voltage, number of phases, hold time, cooldown, averaging time, the current of Fixed, "respect peak" |
| 3 | ControlManager | StateAccess | The planner result and the cycle state. When simulation differs from the previous cycle, the cycle starts from an empty cycle state |
| 4 | ControlManager | MeterAccess | Grid power, current per phase, quarter-hour average, since when it is stale |
| 5 | ControlManager | ChargerAccess | Plug state, power, read-back, the last setpoint written, whether it landed, stale or not. When simulation is turned on, the ControlManager has ChargerAccess forget what it wrote |
| 6 | ControlManager | BalanceEngine | The charger draw: the lower of the charger's power reading and the last setpoint written times the voltage; with nothing written, the reading. From it the household baseline and the solar surplus. The solar surplus is averaged over the averaging time (default 40 s) for step 7 only |
| 7 | ControlManager | ChargeModeEngine | The current the charge mode wants, rounded down to a whole ampere |
| 8 | ChargeModeEngine | PriceAccess | Only in Solar with solar surplus above zero and below the minimum current: the blended price against the lowest import price up to the end of the horizon |
| 9 | ControlManager | ProtectionEngine | The lowest of the wanted current, the headroom and the fuse clamp. "Must stop" when the quarter-hour budget or the fuse no longer covers the minimum current. On a stale meter the fallback of [ADR 0007](adr/0007-safety-net-outside-ha-ems.md), in every charge mode. Fixed with "respect peak" off skips the headroom and the quarter-hour budget only |
| 10 | ControlManager | AntiCyclingEngine | Starting and stopping as in [ADR 0008](adr/0008-two-layers-clock-and-triggers.md): the hold time, the cooldown and the start condition. Returns the setpoint, the new cycle state and the decision reason |
| 11 | ControlManager | ChargerAccess | Writes the setpoint, every cycle, changed or not, with a timeout below the interval. Skipped in simulation |
| 12 | ControlManager | StateAccess | The new cycle state and the cycle result |
| 13 | ControlManager | Publisher | The cycle result for the facts, with whether charging on surplus can start. Then liveness on its own, only outside simulation and only when the write of step 11 succeeded, never the same value twice |

| Kept between cycles | Content | Written by |
|---|---|---|
| Planner result | The charge mode of now, the peak limit, the quarter-hours chosen for the grid, the end of the horizon | PlanManager, at every planner run |
| Cycle result | The setpoint, the values the facts show, whether charging on surplus can start | ControlManager, step 12 |
| Cycle state | The charge mode, the setpoint and the simulation setting of the previous cycle, since when the hold time runs, since when ha-ems stopped charging, the readings the average needs | ControlManager, step 12 |

### Situations

| Situation | Outcome |
|---|---|
| Solar with 3 kW surplus on one phase at 230 V | Steps 1 to 13. Step 6 gives 3 kW, step 7 wants 13 A, step 8 is skipped, steps 9 and 10 leave it, step 11 writes it, step 13 moves liveness |
| 10 A written, the charger keeps reporting 16 A | Step 5 reports "not landed" once 16 A is no value written within the landing time. Step 13 publishes "charger not responding". Step 11 keeps writing |
| Simulation on, later off | On: step 3 starts from an empty cycle state, step 11 is skipped and liveness does not move. ChargerAccess holds nothing written, so "charger not responding" is unknown and step 6 takes the charger's reading. Off: step 3 starts from an empty cycle state again, so no cooldown applies |
| Profile to Manual with Fixed 16 A, "respect peak" off | The PlanManager saves the changed input and runs the planner. The planner result gets Fixed; the next cycle reads it in step 3. Step 9 applies the fuse clamp and the stale fallback only |
| A kettle in CapTar: the quarter-hour budget no longer covers the minimum current | Step 9 says "must stop". Step 10 gives zero at once and the cooldown starts |
| A microwave in CapTar: the headroom drops to 3 A, the quarter-hour budget still covers the minimum current | Step 9 gives 3 A without "must stop". Step 10 holds the minimum current for the hold time |
| The car stops by itself, such as a guest vehicle that is full | Nothing special happens. Step 11 keeps writing the setpoint the charge mode gives, and the car decides whether it draws. The charger draw of step 6 is zero, so it takes nothing from the headroom. ha-ems did not stop, so no cooldown starts |
| Restart in a charge session | ha-ems waits until Home Assistant has started. The planner runs once, then the control clock starts. The cycle state is empty, liveness is unknown until the first cycle outside simulation, and the charge session comes from StateAccess |
| Another car replaces this one | Other entities are mapped in the config flow. No component changes |
| The home battery arrives | Expected: a BatteryAccess is added, the BalanceEngine divides solar surplus and headroom over two flexible assets, the ProfileEngine gains Battery first and the ControlManager writes a second setpoint. The PlanningEngine may become an optimiser ([ADR 0005](adr/0005-profiles-choose-charge-modes.md)) |

## Guard

Guard is steps 9 and 10 of the control cycle above. It adds no call, so the diagram of Steer shows its call chain.

### Step 9: ProtectionEngine

| Value | Computed by | As |
|---|---|---|
| Household baseline | BalanceEngine, step 6 | A power |
| Headroom | ProtectionEngine | A power: the peak limit minus the safety margin and the household baseline. Converted to a current for the comparison with the wanted current |
| Quarter-hour budget | ProtectionEngine | An energy: the peak limit times 15 min, minus what the quarter-hour average says was imported so far |
| Fuse clamp | ProtectionEngine | A current: the fuse rating minus the other current on the phase and the fuse margin |
| "The budget covers the minimum current" | ProtectionEngine | The quarter-hour budget is at least what the house imports with the charger at the minimum current, times the time left in the quarter-hour. The safety margin is not counted |

The limit of step 9 is the lowest of the wanted current, the headroom and the fuse clamp, rounded down to a whole ampere. "Below the minimum current" is judged on that rounded value.

The start condition and "must stop" by peak protection are one test: whether the budget covers the minimum current. When it does not, a car that charges must stop and a stopped one does not start. Fixed with "respect peak" off is outside it.

### Step 10: AntiCyclingEngine

Step 10 looks at the setpoint of the previous cycle only: ha-ems charges when it was above zero and has stopped when it was zero. The charger's power plays no part, so a car that has not started drawing yet, or one that stopped by itself, counts as charging.

Every change of the setpoint from above zero to zero starts the cooldown, whatever caused it. With no car plugged in the setpoint is zero and the cycle state starts empty, so neither a hold time nor a cooldown carries over to the next car. A plug state that is unavailable or unknown is not an unplug.

An empty cycle state counts as stopped with no cooldown running. The first cycle writes the limit of step 9 when that is at least the minimum current, and zero otherwise: no hold time, and that zero starts no cooldown.

The hold time starts when ha-ems charges and the limit of step 9 falls below the minimum current without "must stop". Its timer is cleared in the first cycle in which the limit is at least the minimum current again, so the next dip gets a full hold time.

## Planner triggers

The planner runs on every quarter-hour boundary and on each trigger below. The PlanManager takes triggers within 2 s together: the run starts 2 s after the first.

| Trigger | Example |
|---|---|
| Plug-in or unplug | The charger reports another plug state |
| SOC reported | The vehicle integration polls at 13:07 |
| An input changes | Profile, charge mode, SOC target, departure time, last day home |
| The car's charge limit changes | The user sets 90% in the car's app |
| A price changes | The night price starts, or a real price replaces an estimate |
| The month peak changes | A new highest quarter-hour |
| A new solar forecast | The forecast source updates |
| Sunrise or sunset | At sunset the charge limit goes back to the SOC target |
| Charging on surplus can start, or can no longer | The sun breaks through at 13:02 with the car at its SOC target. The Planner triggers client hears it from the Publisher; the PlanManager reads the cycle result through StateAccess |
| A wait time ends | The SOC wait time at 13:22 after plug-in at 13:07. After a restart the planner sets the timer again from the charge session |
| Start or reload of ha-ems | Home Assistant restarts |

## Decisions

Detail below the level of an ADR.

| Decision | Why |
|---|---|
| A setpoint has landed when the read-back equals a value ChargerAccess wrote within the landing time, within 0.5 A. The landing time is configured with the charger (default 30 s; as guidance, at least twice the reporting interval of the read-back). Otherwise the fact "charger not responding" is on, also when the read-back is stale. It goes off when the read-back matches again, and it is unknown while nothing was written | The charger entity is polled, so the read-back lags a cycle or two. In simulation or after a start there is nothing to compare. It also works while the setpoint changes every cycle |
| A write succeeded when the call gave no error within its timeout and the setpoint entity shows the written value when the call returns. Liveness moves only then | Home Assistant gives no error for a missing or unavailable entity. Liveness must not move with nothing written, or the charger never falls back |
| The cycle state starts empty at a start, at a reload, when simulation is turned on or off and while no car is plugged in. Nothing of it is saved | A pause in simulation is not a stop ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)), and with a safe current above zero the charger has already undone a stop from before a restart. With a safe current of zero the car can start once sooner than the cooldown allows |
| After a start or a reload ha-ems waits until Home Assistant has started. The planner then runs once, and only after that the setup of ha-ems starts the control clock. The planner result is not saved | The control cycle never steers on an old planner result. A mapped entity that is still missing then is stale |
| Every charge mode rounds the wanted current down to a whole ampere | Above the minimum current nothing comes from the grid, as [ADR 0005](adr/0005-profiles-choose-charge-modes.md) says of Solar: "to the minimum current, never further". It replaces the earlier rule that Solar rounds up |
| ha-ems does not recognise a car that stops by itself. It keeps writing the setpoint of the charge mode | The setpoint stays within the headroom and the fuse clamp, so a car that draws again fits. It replaces the earlier rule that ha-ems does not raise the current for such a car |
| The fuse margin is a setting in amperes, default 4 A. It covers the meter's error and what switches on between two control cycles. A larger jump can put the house above the fuse rating for at most one control cycle | A margin as large as the largest appliance would cost kilowatts of charging every night, and a breaker carries a short overshoot. 4 A instead of the 2 A of smart-charging: with the peak limit in force the house rarely comes that close to the fuse, so the extra margin costs little |
| The default maximum age of the meter stays 90 s ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)). For a meter entity that is written every second, the user documentation advises one control cycle (10 s) | Within the maximum age the last setpoint holds with no fuse clamp, so a short value shortens the blind time. A false stale costs little: the minimum current until the first fresh reading, and no stop. 90 s stays the default because some sources write only every 30 s |
| The ProtectionEngine computes the headroom and the quarter-hour budget from the household baseline the BalanceEngine gives. The facts show them as power and energy | Everything of the grid operator's peak rule stays in one Engine, and the BalanceEngine does not know the peak limit. Dividing the headroom over two flexible assets is decided when the home battery arrives |
| Power becomes current through two settings of the charger: the voltage (default 230 V) and the number of phases (1 or 3, no default). Step 6 and step 9 use them; the fuse clamp needs neither | An error of a few percent on the voltage lands in the safety margin, and the next cycle sees it in the meter. A measured voltage can be mapped later, from the meter: the peak is measured there, and the lower voltage at the charger would give too high a current |
| The budget test leaves the safety margin out | At a "must stop" the power of the minimum current falls away, so the house can still rise by that much for the rest of the quarter-hour |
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
| The cases of starting and stopping in step 10, also with an empty cycle state, in Off and with no car plugged in | Guard |
| The stale meter through steps 9 and 10 | Guard |
| The sensor for the quarter-hour average and the meter's reporting rate | Guard |
| Maximum age of the month peak | Guard |
| `force_update` for discovered MQTT sensors | Guard |
