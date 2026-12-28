# Two layers: a clocked control cycle and a triggered planner

[ADR 0005](0005-profiles-choose-charge-modes.md) splits deciding into a planner and a real-time loop. This record fixes when each runs, how the planner result reaches the real-time loop, and in which order a control cycle decides the current.

| Question | Decision |
|---|---|
| What starts a control cycle | A fixed clock, and nothing else. The interval is configured (default 10 s, minimum 1 s) and stays well below the charger's validity time ([ADR 0007](0007-safety-net-outside-ha-ems.md)). A cycle reads the latest readings |
| What starts a planner run | Every quarter-hour boundary, and each planner trigger: a change the planner result depends on, such as plug-in, a reported SOC, a changed input, a new price, sunset or the end of a wait time. Triggers shortly after each other give one run |
| Who sets the charge mode | The planner only, in every profile. Under Manual a planner run chooses no quarter-hours and passes on the charge mode the user picked, which is what [ADR 0005](0005-profiles-choose-charge-modes.md) means by "nothing is planned". The real-time loop steers the power within that charge mode and guards the limits |
| How the planner result reaches the real-time loop | The planner leaves it where the real-time loop reads it at the start of every control cycle. Neither calls the other |
| How the planner learns what a control cycle saw | The real-time loop publishes its result every control cycle. A change in whether charging on surplus can start is a planner trigger. Again neither calls the other |
| How a control cycle decides the current | In three steps, each with one task, in this order: |

| Step | Task |
|---|---|
| Want | The current the charge mode wants, at most the charger's maximum current, without the limits of the next step or timers |
| Limit | The lowest of that current, the headroom and the fuse clamp. "Must stop" when the quarter-hour budget or the fuse no longer covers the minimum current. On a stale meter the fallback of ADR 0007 |
| Start and stop | Applies the hold time of [ADR 0005](0005-profiles-choose-charge-modes.md) when the current falls below the minimum current, and stops at once on "must stop". After a stop by ha-ems the cooldown and the start condition apply. ha-ems charges when the setpoint of the previous control cycle was above zero; the charger's power plays no part. Gives the decision reason |

With peak protection off the Limit step skips the headroom and the quarter-hour budget, and there is no start condition ([ADR 0009](0009-peak-protection-is-a-setting.md)).

## Why

- **A clock nothing can stop:** a silent meter cannot stop a clocked control cycle, so the stale rule of ADR 0007 keeps working.
- **A change works within seconds:** a planner trigger starts a run when the user or the car changes something. The quarter-hour boundary catches a trigger that is missing.
- **One place per decision:** the charge mode is chosen in the planner only, and starting and stopping in the last step only, so the cooldown and the decision reason follow every stop.
- **Small charge modes:** without limits and timers, Fixed is one number.

## Consequences

- A new charge mode takes effect in the next control cycle, at most one interval later, once the meter has a new reading ([ADR 0007](0007-safety-net-outside-ha-ems.md)). Off and an unplug take effect at once.
- A change that is not a planner trigger waits for the quarter-hour boundary. A new wait time needs a trigger for its end.
- [ADR 0001](0001-idesign-method.md) allows a Manager to call another only through a queue. This design needs no such call: what one layer tells the other is published and read, never called.

## Considered options

- **A control cycle per meter report.** Rejected: a second clock is still needed for a silent meter, and it gives 86,400 cycles a day at one report a second.
- **The planner on quarter-hour boundaries only.** Rejected: a changed input or a reached SOC target would wait up to 15 minutes.
- **The planner in every control cycle.** Rejected: there is no slow layer left, and a plan recomputed every 10 s can flip between two near-equal quarter-hours.
- **The planner on a clock of one minute.** Not chosen: quarter-hour boundaries with triggers react at once and run less often.
- **The planner checks the solar surplus itself on the quarter-hour boundary.** Rejected: when the sun breaks through, up to 15 minutes of surplus goes to the grid before the charge limit moves to the solar max.
- **The real-time loop chooses the charge mode from the plan and the SOC.** Rejected: the vehicle reports its SOC every few minutes at best, so it gains nothing, and the charge mode would be chosen in two layers.
- **A message from the planner to the real-time loop.** Rejected: the control cycle would get a second trigger.
- **One Manager for both layers.** Rejected: planning and steering are two sequences with their own pace.
- **Limits first, then one step that picks the current and decides on stopping.** Not chosen: the charge mode would also carry the timers.
- **The charge mode decides, protection clamps last.** Rejected: a stop by peak protection would start no cooldown and expose no decision reason.
- **Charging judged on the charger's power.** Rejected: a car that has not started drawing yet would get no hold time and stop at the first dip.
