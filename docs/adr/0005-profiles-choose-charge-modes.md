# Planner and real-time loop: profiles choose charge modes

ha-ems decides in two parts. The planner chooses the charge mode per quarter-hour; under Manual the user chooses it. The real-time loop runs that mode and guards the limits: the fuse clamp always, peak protection except in Fixed with respect peak off. The planner re-plans on what was actually charged.

## Charge modes

A charge mode behaves the same under every profile.

| Charge mode | Rule |
|---|---|
| **Solar** | Follows the solar surplus and tops up from the grid while the blended price is below the cheapest grid quarter-hour still to come, up to the deadline or, without one, 24 h ahead |
| **SolarOnly** | Follows the solar surplus with no grid top-up. The hold time still applies |
| **Fixed** | Charges at the current the user sets. "Respect peak" on: limited to the headroom. Off: only the fuse clamp applies |
| **CapTar** | Charges as fast as the headroom allows |
| **Off** | Does not charge |

## Which charge mode applies

Under Optimized and Deadline first, for a managed vehicle whose SOC was read in this charge session:

| Situation | Charge mode |
|---|---|
| Below the SOC floor (default 50%) | CapTar at once, under the peak target, up to the SOC floor |
| A quarter-hour the planner chose for the grid | CapTar |
| Any other quarter-hour below the SOC target | Solar |
| From the SOC target to the solar max | SolarOnly |
| At the solar max | Off |

The planner chooses only the grid quarter-hours: the cheapest first, on the price curves of [ADR 0006](0006-price-curve-from-all-in-entities.md), and among equal prices the latest ones before the time margin. It leaves to the sun what the solar forecast times the forecast factor (default 100%) will deliver, within the catch-up rule.

| Other case | Behaviour |
|---|---|
| Manual | The charge mode the user picked holds. ha-ems applies no SOC rule, so the car stops at its own charge limit. The peak limit stays at the peak target |
| No SOC entity, or no SOC value yet in this charge session | Under Optimized and Deadline first the vehicle charges in the configured guest mode (default CapTar) until the car stops. The peak limit is never raised for it |
| The SOC goes unavailable after a value was read | The SOC is estimated ([ADR 0007](0007-safety-net-outside-ha-ems.md)) and the vehicle stays planned |

## Profiles

Optimized and Deadline first are one planner with two sets of settings.

| Setting | Optimized | Deadline first |
|---|---|---|
| Time margin | Default 1 h | Default 2 h |
| The planner may use the time margin when the SOC target is at risk | Yes | No |
| Target margin | Default 5 percentage points of SOC | None |
| Peak ceiling | The configured maximum | Its own configured maximum ([ADR 0004](0004-objective-and-peak-policy.md)) |

The second row decides two things. In the catch-up rule, Optimized counts the time up to the deadline and Deadline first up to the deadline minus the time margin. And Optimized uses the time margin before the peak limit is raised ([ADR 0004](0004-objective-and-peak-policy.md)).

Manual is the third profile. A fourth, Battery first, comes with the home battery.

The deadline comes from a departure time per weekday and the "home until" date. A mapped entity can override it later.

Defaults carried over from the review in issue #5: hold time 5 min, cooldown 2 min.

Every change of charge mode, and every start of an intervention by peak protection or the fuse clamp, exposes its decision reason as a fact: a short reason code as the state, the values it rests on as attributes.

## Why

- **One place per concern:** a mode says how to charge, a profile says when. A new strategy is a new profile and touches no mode.
- **Profiles as settings:** the planner has no rule per profile. A new planning profile is a new column in the table.
- **Sun needs no plan:** Solar and SolarOnly take surplus whenever it is there, so the planner only decides when to use the grid.
- **Simple planner:** with one flexible asset, cheapest-first gives the same answer as an optimiser. The planner is one Engine, so an LP or MPC optimiser can replace it when the home battery arrives.
- **Catch-up rule:** it caps the loss of a wrong forecast at the difference between two grid prices, which is why the forecast factor can default to 100%.

## Considered options

- **Three modes (Automatic, Charge now, Off)** with the solar logic hidden in the planner. Rejected: a mode would no longer have one clear behaviour.
- **Deadline first charging at once.** Rejected: Optimized already plans to the deadline, so charging at once would only cost more.
- **Solar first profile**, which ignores the forecast and bets on sun. Dropped: it only beats Optimized when the forecast is far too low. It replaces "Maximum solar" from issue #5.
- **A full optimiser now.** Deferred until several flexible assets compete.
- **A configured grid share.** Rejected: a fixed share refuses charging that is cheaper than the night. The grid share follows from the prices.
- **Off outside the planned quarter-hours.** Rejected: unexpected surplus would go to the grid.
