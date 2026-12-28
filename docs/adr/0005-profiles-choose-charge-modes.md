# Charging decisions: profiles choose charge modes

ha-ems decides in two parts, so that a charge mode says how to charge and a profile says when. The planner sets the charge mode per quarter-hour as the active profile directs; under Manual the user sets it. The real-time loop runs that charge mode and guards the limits: the fuse clamp always, peak protection except in Fixed with respect peak off. With peak protection off, CapTar and "respect peak" do not exist and Fixed stands where this record gives CapTar ([ADR 0009](0009-peak-protection-is-a-setting.md)).

## Charge modes

A charge mode behaves the same under every profile.

| Charge mode | Rule |
|---|---|
| **Solar** | Follows the solar surplus. With surplus below the minimum current it tops up from the grid to the minimum current, never further, and only while the blended price is below the lowest import price still to come within the horizon. With no surplus at all it does not charge |
| **SolarOnly** | Follows the solar surplus with no grid top-up. With surplus below the minimum current it does not charge |
| **Fixed** | Charges at the current the user sets, from the minimum current to the maximum current. "Respect peak" on: limited to the headroom. Off: only the fuse clamp and the fallback on a stale meter apply |
| **CapTar** | Charges as fast as the headroom allows |
| **Off** | Does not charge |

The hold time bridges a dip: a car that charges in Solar or SolarOnly and may no longer do so by the rule above stays at the minimum current for the hold time and then stops.

The minimum current and the maximum current are settings of the charger. No charge mode asks for more than the maximum current.

Defaults: hold time 5 min, cooldown 2 min, minimum current 6 A, maximum current 16 A.

When the headroom is below the minimum current, CapTar and Fixed with "respect peak" on stay at the minimum current for the hold time and then stop. Peak protection stops any charge mode it guards at once when the quarter-hour budget no longer covers the minimum current until the quarter-hour ends.

A change of charge mode ends a running hold time and gives no new one: the car stops at once unless the new charge mode lets it charge at that moment.

## Profiles

Optimized and Deadline first are one planner with two sets of settings.

| Setting | Optimized | Deadline first |
|---|---|---|
| Time margin | Default 1 h | Default 2 h |
| The catch-up rule counts the time up to | The deadline | The deadline minus the time margin |
| Uses the time margin ([ADR 0004](0004-objective-and-peak-policy.md)) | Before the peak limit is raised | Only after the peak limit is raised |
| Target margin | Applies | None |
| Peak ceiling | The configured maximum | Its own configured maximum ([ADR 0004](0004-objective-and-peak-policy.md)) |

Manual is the third profile. A fourth, Battery first, comes with the home battery.

## Deadline

The deadline is the next departure time, from a departure time per weekday. The "last day home" date names the last day the vehicle stays home: the deadline is then the first departure time on a later day. A weekday without a departure time is skipped. A mapped entity can override the deadline in a later version.

## Planner

The planner plans only the quarter-hours that charge from the grid. The section "Which charge mode applies" gives the charge mode of every other quarter-hour.

| Rule | Content |
|---|---|
| Ranking | Cheapest first, on the price curves of [ADR 0006](0006-price-curve-from-all-in-entities.md): expected solar surplus counts at the export price, grid at the import price |
| Expected solar surplus | The solar forecast times the forecast factor (default 100%), less the household baseline |
| Waiting for sun | Only within the catch-up rule |
| Equal prices | The latest quarter-hours before the deadline minus the time margin. Without a deadline: the earliest |
| Re-planning | On what was actually charged, and when real prices replace an estimate |

## Which charge mode applies

Under Optimized and Deadline first, for a managed vehicle whose SOC was reported in this charge session:

| Situation | Charge mode |
|---|---|
| Below the SOC floor (default 50%) | CapTar at once, up to the SOC floor. The SOC floor alone never raises the peak limit; a raise the deadline needs applies below the floor too |
| A quarter-hour the planner chose for the grid | CapTar |
| Any other quarter-hour below the SOC target | Solar |
| From the SOC target to the solar max | SolarOnly |
| At the solar max | Off |

| Other case | Behaviour |
|---|---|
| Manual | The charge mode the user picked holds, at once and without the SOC wait time. Nothing is planned, and the peak limit stays at the peak target |
| Guest vehicle | Under Optimized and Deadline first it charges in the configured guest mode (default CapTar), under Manual in the charge mode the user picked. ha-ems knows no SOC and no charge limit, so the car decides when charging stops. The peak limit is never raised for it |
| Managed vehicle with no SOC entity | The guest mode at once, without the SOC wait time. The peak limit is never raised for it |
| Managed vehicle, no SOC reported yet since plug-in | Under Optimized and Deadline first: Off for the SOC wait time (default 15 min), then the guest mode until an SOC is reported, and the peak limit is never raised meanwhile |
| Managed vehicle with no departure time on any weekday | There is no deadline. The planner looks 24 h ahead, ranks as usual with the expected solar surplus included, and takes from the grid only what is then missing to the SOC target. The catch-up rule has nothing to guard, and the peak limit is never raised |
| The SOC goes unavailable after it was reported | The SOC is estimated ([ADR 0007](0007-safety-net-outside-ha-ems.md)) and the vehicle stays planned |

The SOC wait time can be switched off per vehicle, for a source that does not report an unchanged value: the value shown at plug-in then counts. What ha-ems knows of the charge session survives a restart.

## Charge limit

For a managed vehicle ha-ems writes the car's charge limit, under every profile and outside simulation, so that the car itself stops.

| Situation | Charge limit |
|---|---|
| Below the SOC target, or at it while charging on surplus cannot start | The SOC target |
| At or above the SOC target, from the moment charging on surplus can start: under Optimized and Deadline first, or with SolarOnly picked under Manual | The solar max |
| Charging on surplus has then been stopped for a configured time (default 15 min), or sunset | Back to the SOC target, until charging on surplus can start again |
| Any other charge mode under Manual | The SOC target |
| No SOC reported in this charge session | The SOC target, never the solar max |

A temporary target has priority over the table until unplug. The user sets it through the ha-ems input or on the car: a charge limit that changes without a write by ha-ems becomes the temporary target. One set through the input is written to the car's charge limit once. ha-ems plans to the temporary target and then leaves the charge limit alone for that charge session, so the car does not charge above it, not on surplus either, and the solar max does not apply. A change to or from unavailable or unknown is never a user change.

When the charge limit cannot be written, ha-ems exposes that as a fact and stops the charger itself at the same SOC, once an SOC is known.

The charge limit stays in the car as last set, by ha-ems or by the user. It replaces what the user set before plug-in, it stays after unplug, and when ha-ems hangs or Home Assistant is down it bounds what the charger's safe current can still deliver ([ADR 0007](0007-safety-net-outside-ha-ems.md)).

## Decision reason

Every change of charge mode, every raise of the peak limit above the peak target, and every start of an intervention by peak protection or the fuse clamp exposes its decision reason, with the values it rests on, as a fact.

## Why

- **One place per concern:** a new strategy is a new profile and touches no charge mode.
- **Profiles as settings:** the planner has no rule per profile. A new planning profile is a new column in the table.
- **Sun needs no plan:** Solar and SolarOnly take surplus whenever it is there, so the planner only decides when to use the grid.
- **Simple planner:** with one flexible asset, cheapest-first gives the same answer as an optimiser. The planner is one Engine, so an LP or MPC optimiser can replace it when the home battery arrives.
- **Catch-up rule:** it caps the loss of a wrong forecast at the difference between two grid prices, which is why the forecast factor can default to 100%.

## Considered options

- **Three charge modes (Automatic, Charge now, Off)** with the solar logic hidden in the planner. Rejected: a charge mode would no longer have one clear behaviour.
- **Deadline first charging at once.** Rejected: Optimized already plans to the deadline, so charging at once would only cost more.
- **Solar first profile**, which ignores the forecast and bets on sun. Dropped: it only beats Optimized when the forecast is far too low. It replaces "Maximum solar" from issue #5.
- **A full optimiser now.** Deferred until several flexible assets compete.
- **A configured grid share.** Rejected: a fixed share refuses charging that is cheaper than the night. The prices decide whether the grid share is allowed.
- **A hold time of its own after a change to CapTar or Fixed.** Rejected: one rule covers every change of charge mode, and the charge mode changes too seldom for the saved stop to matter.
- **A current of Fixed below the minimum current.** Rejected: the charger cannot charge below its minimum current, so such a Fixed would never charge.
- **Bounds of their own for the current of Fixed.** Rejected: the limits of the charger hold for every charge mode.
- **Off outside the planned quarter-hours.** Rejected: unexpected surplus would go to the grid.
