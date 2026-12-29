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
| ResourceAccess | MeterAccess | The meter: grid power, signed current per phase, quarter-hour average, month peak, and since when it is stale | Another kind of meter is mapped | Steer, Guard, Plan |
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
| 2 | ControlManager | SettingsAccess | Simulation, peak protection on or off, minimum current, maximum current, margins, fuse rating, the charger connection, hold time, cooldown, averaging time, the current of Fixed, "respect peak" |
| 3 | ControlManager | StateAccess | The planner result and the cycle state. When simulation differs from the previous cycle, the cycle starts from an empty cycle state |
| 4 | ControlManager | MeterAccess | Grid power, signed current per phase, the quarter-hour average while peak protection is on, since when it is stale |
| 5 | ControlManager | ChargerAccess | Plug state, power, read-back, the last setpoint written, whether it landed, stale or not. When simulation is turned on, the ControlManager has ChargerAccess forget what it wrote |
| 6 | ControlManager | BalanceEngine | The charger draw: the lower of the charger's power reading and the power of the last setpoint written on the charger connection; with nothing written, the reading. From it the household baseline and the solar surplus. The solar surplus is averaged over the averaging time (default 40 s) for step 7 only |
| 7 | ControlManager | ChargeModeEngine | The current the charge mode wants, at most the maximum current, rounded down to a whole ampere |
| 8 | ChargeModeEngine | PriceAccess | Only in Solar with solar surplus above zero and below the minimum current: the blended price against the lowest import price up to the end of the horizon |
| 9 | ControlManager | ProtectionEngine | The lowest of the wanted current, the headroom and the fuse clamp. "Must stop" when the quarter-hour budget or the fuse no longer covers the minimum current. On a stale meter the fallback of [ADR 0007](adr/0007-safety-net-outside-ha-ems.md), in every charge mode. Peak protection off, like Fixed with "respect peak" off, skips the headroom and the quarter-hour budget only ([ADR 0009](adr/0009-peak-protection-is-a-setting.md)) |
| 10 | ControlManager | AntiCyclingEngine | Starting and stopping as in [ADR 0008](adr/0008-two-layers-clock-and-triggers.md): the hold time, the cooldown and the start condition. Returns the setpoint, the new cycle state and the decision reason |
| 11 | ControlManager | ChargerAccess | Writes the setpoint, every cycle, changed or not, with a timeout below the interval. Skipped in simulation |
| 12 | ControlManager | StateAccess | The new cycle state and the cycle result |
| 13 | ControlManager | Publisher | The cycle result for the facts, with whether charging on surplus can start. Then liveness on its own, only outside simulation and only when the write of step 11 succeeded, never the same value twice |

| Kept between cycles | Content | Written by |
|---|---|---|
| Planner result | The charge mode of now, the peak limit, the quarter-hours chosen for the grid, the end of the horizon | PlanManager, at every planner run |
| Cycle result | The setpoint, the values the facts show, whether charging on surplus can start | ControlManager, step 12 |
| Cycle state | The charge mode, the setpoint and the simulation setting of the previous cycle, since when the hold time runs, since when ha-ems stopped charging, when the meter reading it used was reported, the readings the average needs | ControlManager, step 12 |

### Situations

| Situation | Outcome |
|---|---|
| Solar with 3 kW surplus, charger connection single-phase 230 V | Steps 1 to 13. Step 6 gives 3 kW, step 7 wants 13 A, step 8 is skipped, steps 9 and 10 leave it, step 11 writes it, step 13 moves liveness |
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
| "The budget covers the minimum current" | ProtectionEngine | The quarter-hour budget is at least what the house imports with the charger at the minimum current, times the time left in the quarter-hour. The safety margin is not counted |
| Fuse clamp | ProtectionEngine | A current, per phase: the fuse rating minus the fuse margin and the other current on that phase, which is the meter's signed current less the charger draw. The charger's current is the charger draw through the charger connection. The lowest phase counts |

Step 9 returns a limit, rounded down to a whole ampere, which of the values set it, and at most one of three signals. The first case that fits decides. "Below the minimum current" is judged on the rounded limit.

| Case | Limit | Signal |
|---|---|---|
| The meter is stale | The minimum current, whatever the charge mode wants | "Stale", with since when |
| The meter gave no reading that is newer than the one the previous cycle used and reported in the current quarter-hour. With peak protection off the quarter-hour plays no part: newer is enough | None | "No new reading" |
| The fuse clamp is below the minimum current | The fuse clamp | "Must stop" |
| The budget does not cover the minimum current, except with peak protection off or in Fixed with "respect peak" off | The lowest of the wanted current, the headroom and the fuse clamp | "Must stop" |
| Peak protection is off, or Fixed with "respect peak" off | The lowest of the wanted current and the fuse clamp | |
| Any other case | The lowest of the wanted current, the headroom and the fuse clamp | |

- The start condition and "must stop" by peak protection are one test: whether the budget covers the minimum current.
- A reading of an earlier quarter-hour would count its quarter-hour average against the new budget, and an old meter reading next to a newer charger reading would raise the limit. So without a new reading the setpoint holds, as [ADR 0007](adr/0007-safety-net-outside-ha-ems.md) says. With an empty cycle state every reading reported in the current quarter-hour is new. With an empty cycle state and peak protection off, every reading is new.

### Step 10: AntiCyclingEngine

Step 10 looks at the setpoint of the previous cycle only: ha-ems charges when it was above zero and has stopped when it was zero. The charger's power plays no part, so a car that has not started drawing yet, or one that stopped by itself, counts as charging. An empty cycle state counts as stopped with no cooldown running.

The first row that fits decides.

| # | Case | Setpoint | Cycle state |
|---|---|---|---|
| 1 | No car is plugged in. A plug state that is unavailable or unknown is not an unplug | Zero | The previous setpoint, the charge mode and both timers are emptied |
| 2 | The charge mode is Off | Zero | |
| 3 | "Stale", ha-ems charges, and the meter went stale less than 5 min ago | The minimum current | The hold time no longer runs |
| 4 | "Stale" otherwise | Zero | |
| 5 | "No new reading" | The setpoint of the previous cycle, zero with an empty cycle state | Unchanged |
| 6 | "Must stop" | Zero | |
| 7 | The limit is at least the minimum current, and ha-ems charges | The limit | The hold time no longer runs |
| 8 | The limit is at least the minimum current, ha-ems has stopped, and the cooldown is over | The limit | |
| 9 | The limit is at least the minimum current, ha-ems has stopped, and the cooldown runs | Zero | |
| 10 | The limit is below the minimum current, ha-ems charges, the charge mode is that of the previous cycle, and the hold time is not over | The minimum current | The hold time starts if it was not running |
| 11 | The limit is below the minimum current otherwise | Zero | |

- Every change of the setpoint from above zero to zero starts the cooldown and ends the hold time, in every row but row 1. A zero after zero, or after an empty cycle state, starts no cooldown.
- The 5 min of row 3 are fixed and count from when the meter went stale. The hold time is not added to them.
- Each row gives the decision reason that names it, with the value that set the limit in step 9.
- After a restart the cycle state is empty, so a meter that is still stale gives row 4, whenever it went stale.

### Situations

Minimum current 6 A, maximum current 32 A, charger connection single-phase 230 V, fuse rating 40 A, fuse margin 4 A, hold time 5 min, cooldown 2 min.

| Situation | Outcome |
|---|---|
| A kettle in CapTar: the budget no longer covers the minimum current | Step 9: "must stop". Row 6: zero, the cooldown starts. After the cooldown row 8 starts again once the limit is at least the minimum current and the budget covers it |
| A microwave in CapTar: the headroom drops to 0.7 kW, which is 3 A, and the budget still covers | Step 9: 3 A. Row 10: 6 A and the hold time starts. Off after 2 min: row 7, the limit again. Still on after 5 min: row 11, zero and the cooldown |
| The house draws 13.4 A while Fixed with "respect peak" off wants 32 A | The fuse clamp is 40 − 4 − 13.4 = 22.6 A. Step 9: 22 A. Row 7 |
| Full sun with the car not charging: the house uses 2 A and the inverter gives 17.4 A, so the meter reports 15.4 A and 3.54 kW of export | The signed current is −15.4 A. The fuse clamp is 40 − 4 + 15.4 = 51.4 A and does not limit |
| A single-phase charger at 16 A on L1 of a 3 x 25 A grid connection, while L2 carries 24 A | The charger's current counts on every phase: L2 gives 25 − 4 − (24 − 16) = 13 A. Step 9: 13 A, and less in each next cycle until "must stop". The charger is not on L2, so this is stricter than needed |
| The house draws 30.5 A | The fuse clamp is 5.5 A. Step 9: 5 A and "must stop". Row 6, in every charge mode |
| Fixed 16 A with "respect peak" off and a kettle | Step 9 skips the headroom and the budget: 16 A. Row 7. The fuse clamp and "stale" still apply |
| Peak protection is off, Fixed is set to 32 A and the house draws 8 A | Step 9 skips the headroom and the budget. The fuse clamp is 40 − 4 − 8 = 28 A. Step 9: 28 A. Row 7 |
| The same, and a kettle adds 8.7 A | The fuse clamp is 40 − 4 − 16.7 = 19.3 A. Step 9: 19 A. Row 7: no "must stop" and no hold time |
| The meter is silent for 25 s at a maximum age of 90 s | Step 9: "no new reading" in each cycle without a report since the one before. Row 5: the setpoint of the previous cycle |
| The cycle of 14:15:00 still reads the quarter-hour average of the quarter-hour before | The same: row 5, until the meter reports in the new quarter-hour |
| The same cycle with peak protection off: the last reading is of 14:14:59 | It is newer than the one the previous cycle used, so it is new. Step 9 applies the fuse clamp as in every cycle |
| The meter goes stale at 14:00:10 while CapTar charges at 16 A | Row 3: 6 A. At 14:05:10 row 4: zero, and the cooldown runs to 14:07:10 |
| The meter goes stale while ha-ems has stopped | Row 4: zero, also after the cooldown |
| The meter is back at 14:03:00, before the stop | Normal control at once: row 7 when the limit is at least the minimum current |
| The meter is back at 14:06:00, after the stop | Zero until 14:07:10, then row 8 when the limit is at least the minimum current and the budget covers it |
| First cycle after a restart, CapTar, the limit is 3 A | The cycle state is empty, so ha-ems counts as stopped. Row 11: zero, and no cooldown starts. When the limit is back, row 8 starts at once |
| Simulation is turned off | The same: an empty cycle state. Row 8 when the limit is at least the minimum current, and "must stop" applies as in every cycle |
| CapTar or Solar becomes Off | Row 2: zero at once, no hold time. The cooldown starts |
| The car is unplugged at 08:00:00 and another is plugged in at 08:00:40 | Row 1 until 08:00:40. Then an empty cycle state: no cooldown runs |
| A cloud in Solar at 13:00:00 | Row 10: 6 A to 13:05:00. Then row 11: zero, and the cooldown runs to 13:07:00. Row 8 when the surplus is back after that |
| The planner goes from CapTar to Solar with no surplus | The charge mode differs from the previous cycle. Row 11: zero, in the first cycle with a new reading |
| Solar holds 6 A in its hold time when the user picks CapTar; the headroom is 1.25 kW, which is 5 A, and the budget covers | The charge mode differs from the previous cycle, so the hold time ends. Row 11: zero, in the first cycle with a new reading, and the cooldown starts. After the cooldown row 8, once the limit is at least the minimum current and the budget covers it |
| 14:13:30, the cooldown is over, the budget does not cover the minimum current | Step 9: "must stop". Row 6: zero. In the new quarter-hour row 8, once the budget covers the minimum current |
| 6 A was written 10 s ago, the car does not draw yet, and the headroom dips | ha-ems charges, since the previous setpoint was 6 A. Row 10 |
| The car stopped by itself and the solar surplus dips | The same: row 10, then row 11 and the cooldown. The car drew nothing, so it costs nothing |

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
| The cycle state starts empty at a start, at a reload, and when simulation is turned on or off. While no car is plugged in, the part step 10 uses is emptied. Nothing of it is saved | A pause in simulation is not a stop ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)), and with a safe current above zero the charger has already undone a stop from before a restart. With a safe current of zero the car can start once sooner than the cooldown allows |
| After a start or a reload ha-ems waits until Home Assistant has started. The planner then runs once, and only after that the setup of ha-ems starts the control clock. The planner result is not saved | The control cycle never steers on an old planner result. A mapped entity that is still missing then is stale |
| Every charge mode rounds the wanted current down to a whole ampere | Above the minimum current nothing comes from the grid, as [ADR 0005](adr/0005-profiles-choose-charge-modes.md) says of Solar: "to the minimum current, never further". It replaces the earlier rule that Solar rounds up |
| ha-ems does not recognise a car that stops by itself. It keeps writing the setpoint of the charge mode | The setpoint stays within the headroom and the fuse clamp, so a car that draws again fits. It replaces the earlier rule that ha-ems does not raise the current for such a car |
| The maximum current is a setting of the charger (default 16 A), next to the minimum current (default 6 A). Step 7 caps what every charge mode wants at it, and the current of Fixed runs from the minimum current to the maximum current. A saved current of Fixed outside that range goes to the nearest bound when ha-ems loads, and the config flow refuses a minimum current above the maximum current | The fuse clamp and the headroom do not know what the charger can carry: an Alfen charges above 16 A only with a licence. A current of Fixed below the minimum current would get the hold time of row 10 and then never charge |
| The fuse margin is a setting in amperes, default 4 A. It covers the meter's error and what switches on between two control cycles. A larger jump can put the house above the fuse rating until the first control cycle after the meter's next report | A margin as large as the largest appliance would cost kilowatts of charging every night, and a breaker carries a short overshoot. 4 A instead of the 2 A of smart-charging: with the peak limit in force the house rarely comes that close to the fuse, so the extra margin costs little |
| Per phase the meter is three mapped entities: the current, the import power and the export power. MeterAccess gives the current a minus sign when the export power is the higher of the two. All three fall under the meter's maximum age | A DSMR meter reports the current per phase unsigned and the power per phase in two entities, one for each direction ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)) |
| The default maximum age of the meter stays 90 s ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)). For a meter entity that is written every second, the user documentation advises one control cycle (10 s) | Within the maximum age the last setpoint holds with no fuse clamp, so a short value shortens the blind time. A false stale costs little: the minimum current until the first fresh reading, and no stop. 90 s stays the default because some sources write only every 30 s |
| The ProtectionEngine computes the headroom and the quarter-hour budget from the household baseline the BalanceEngine gives. The facts show them as power and energy | Everything of the grid operator's peak rule stays in one Engine, and the BalanceEngine does not know the peak limit. Dividing the headroom over two flexible assets is decided when the home battery arrives |
| Power becomes current through one setting of the charger, the charger connection: single-phase 230 V or three-phase 400 V, named by its voltage (no default). Power is the current times 230 V or times √3 x 400 V. Steps 6, 7 and 9 use it. The description of the field in the config flow says that a 3 x 230 V grid without neutral is not supported ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)) | The voltage is fixed by the charger connection, so no combination of settings can contradict itself. An error of a few percent on the voltage lands in the safety margin, and the next cycle sees it in the meter. A measured voltage can be mapped later, from the meter: the peak is measured there, and the lower voltage at the charger would give too high a current. A single-phase charger on a three-phase grid is set as single-phase 230 V |
| The budget test leaves the safety margin out | At a "must stop" the power of the minimum current falls away, so the house can still rise by that much for the rest of the quarter-hour |
| The running quarter-hour average of the meter is a required mapped entity while peak protection is on ([ADR 0009](adr/0009-peak-protection-is-a-setting.md)). It falls under the meter's maximum age | It follows the meter's clock, so it is what the grid operator bills. Computing it from the import counter can come later inside MeterAccess |
| The last value reported of the month peak is kept in memory with the month it was reported in and is not saved. After a start or a reload without a readable month peak the peak floor holds ([ADR 0007](adr/0007-safety-net-outside-ha-ems.md)) | Saving it would add a stored value for a case that may never occur, and it would help for the rest of that month only |
| ha-ems does not check `force_update` on the meter. For a discovered MQTT sensor it comes from the device's discovery payload, which the user documentation says | Home Assistant gives no supported way to read that setting of another integration. A meter that drops unchanged values goes stale, and the fallback is the cautious side |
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
