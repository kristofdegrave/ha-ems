# Two layers: profiles choose charge modes

ha-ems decides in two layers. A slow planner, the active profile, picks one charge mode per quarter-hour. A fast real-time loop runs that mode and guards the limits. Guarding always has the last word, and the planner re-plans on what was actually charged.

## Charge modes

A charge mode is one bounded way of charging. It behaves the same under every profile.

| Charge mode | Rule |
|---|---|
| **Solar** | Follows the solar surplus and tops up from the grid while the blended price is below the cheapest grid slot still to come |
| **SolarOnly** | Follows the solar surplus, no grid |
| **Fixed** | Charges at the current the user sets. "Respect peak" on: stays under the peak target. Off: only the fuse clamp applies |
| **CapTar** | Charges as fast as the peak target allows |
| **Off** | Does not charge |

The grid share of Solar is computed from the prices. It is not an input.

## Profiles

| Profile | Order of goals |
|---|---|
| **Manual** | The user picks the charge mode |
| **Deadline first** | Charges to the SOC target at once, without waiting for sun or price |
| **Optimized** | Lowest cost: fills the cheapest slots first, solar surplus priced at the export price |
| **Battery first** (later) | The home battery gets the solar surplus before the car |

Rules that hold in Deadline first and Optimized:

- Below the SOC target the solar mode is Solar. Between the SOC target and the solar max it is SolarOnly.
- Waiting for sun is allowed only while the grid can still catch up before the deadline, under the peak target.
- The solar forecast counts for the forecast factor (starts at 100%).
- Below the SOC floor the car charges at once.
- Among slots of equal price the planner takes the latest ones before the time margin.

## Why

- **One place per concern:** a mode says how to charge, a profile says when. A new strategy is a new profile and touches no mode.
- **Simple planner:** with one flexible asset, cheapest-slots-first gives the same answer as an optimiser. The planner is one Engine, so an LP or MPC optimiser can replace it when the home battery arrives.
- **Catch-up rule:** it caps the loss of a wrong forecast at the difference between two grid prices, which is why the forecast factor can start at 100%.

## Considered options

- **Three modes (Automatic, Charge now, Off)** with the solar logic hidden in the planner. Rejected: a mode would no longer have one clear behaviour.
- **Solar first profile**, which ignores the forecast and bets on sun. Dropped: it only beats Optimized when the forecast is far too low. It replaces "Maximum solar" from #5.
- **A full optimiser now.** Deferred until several flexible assets compete.
- **A configured grid share.** Rejected: a fixed share refuses charging that is cheaper than the night.
