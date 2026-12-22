# Planner and real-time loop: profiles choose charge modes

ha-ems decides in two parts. The planner picks one charge mode per quarter-hour, as the active profile directs; under Manual the user picks it. The real-time loop runs that mode and guards the limits. The fuse clamp always has the last word, and so does peak protection except in Fixed with respect peak off. The planner re-plans on what was actually charged.

## Charge modes

A charge mode behaves the same under every profile.

| Charge mode | Rule |
|---|---|
| **Solar** | Follows the solar surplus and tops up from the grid while the blended price is below the cheapest grid quarter-hour still to come |
| **SolarOnly** | Follows the solar surplus with no grid top-up. The hold time still applies |
| **Fixed** | Charges at the current the user sets. "Respect peak" on: stays under the peak target. Off: only the fuse clamp applies |
| **CapTar** | Charges as fast as the headroom allows |
| **Off** | Does not charge |

## Profiles

| Profile | Behaviour |
|---|---|
| **Manual** | The user picks the charge mode, and the mode does what it always does. The planner's rules below do not apply |
| **Optimized** | Lowest cost: fills the cheapest quarter-hours first, on the price curves of [ADR 0006](0006-price-curve-from-all-in-entities.md) |
| **Deadline first** | Plans like Optimized, but puts the deadline before cost |

A fourth profile, Battery first, comes with the home battery.

Rules of Optimized and Deadline first:

- Below the SOC floor the car charges at once, in CapTar.
- Below the SOC target, a quarter-hour planned on solar surplus uses Solar and one planned on the grid uses CapTar. From the SOC target to the solar max the mode is SolarOnly.
- The catch-up rule applies.
- The solar forecast counts for the forecast factor (default 100%).
- Among quarter-hours of equal price the planner takes the latest ones before the time margin.

| Difference | Optimized | Deadline first |
|---|---|---|
| Time margin | Default 1 h | Its own setting, default 2 h |
| Target margin | Applies | None: the peak limit is raised for the full SOC target |
| Peak ceiling | The configured maximum | Its own configured maximum ([ADR 0004](0004-objective-and-peak-policy.md)) |

A vehicle with no readable SOC, a guest vehicle included, cannot be planned. Under Optimized and Deadline first it charges in the configured guest mode (default CapTar) until the car stops, and the peak limit is never raised for it.

The deadline comes from a departure time per weekday and the "home until" date. A mapped entity can override it later.

Defaults carried over from the review in issue #5: hold time 5 min, cooldown 2 min.

Every change of charge mode, and every start of an intervention by peak protection or the fuse clamp, exposes its decision reason as a fact: a short reason code as the state, the values it rests on as attributes.

## Why

- **One place per concern:** a mode says how to charge, a profile says when. A new strategy is a new profile and touches no mode.
- **Simple planner:** with one flexible asset, cheapest-first gives the same answer as an optimiser. The planner is one Engine, so an LP or MPC optimiser can replace it when the home battery arrives.
- **Deadline first as a variant:** Optimized already plans to the deadline. A profile that charges at once would only cost more, so Deadline first differs by its margins and its ceiling.
- **Catch-up rule:** it caps the loss of a wrong forecast at the difference between two grid prices, which is why the forecast factor can default to 100%.

## Considered options

- **Three modes (Automatic, Charge now, Off)** with the solar logic hidden in the planner. Rejected: a mode would no longer have one clear behaviour.
- **Solar first profile**, which ignores the forecast and bets on sun. Dropped: it only beats Optimized when the forecast is far too low. It replaces "Maximum solar" from issue #5.
- **A full optimiser now.** Deferred until several flexible assets compete.
- **A configured grid share.** Rejected: a fixed share refuses charging that is cheaper than the night. The grid share follows from the prices.
