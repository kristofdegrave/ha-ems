# Peak protection is a setting

A grid connection whose month peak is not billed has no peak to guard. Peak protection is therefore a setting of the grid connection, set in the config flow and on by default: the user maps what it needs, or turns it off explicitly.

With peak protection on, the config flow refuses a configuration without a mapped quarter-hour average and a mapped month peak.

| Part | With peak protection off |
|---|---|
| Config flow | Asks for neither the quarter-hour average nor the month peak |
| Settings, inputs and facts | One that serves only peak protection does not exist |
| CapTar | Does not exist: without peak protection there is no headroom to follow. A saved CapTar, as the charge mode chosen under Manual or as the guest mode, becomes Fixed when ha-ems loads, and stays Fixed when peak protection is turned on again |
| Fixed | The input "respect peak" does not exist. Only the fuse clamp and the fallback on a stale meter limit Fixed |
| Planner | Fixed stands wherever [ADR 0005](0005-profiles-choose-charge-modes.md) gives CapTar: in a quarter-hour chosen for the grid, below the SOC floor, and as the default of the guest mode. It charges at the current the user set for Fixed, which the planner never raises. When the SOC target cannot be reached, both profiles use every quarter-hour up to the deadline minus the time margin, then the time margin. The target margin plays no part: "deadline unreachable" is on in both profiles when the car ends below the SOC target. The catch-up rule counts with the current the user set for Fixed |
| Control cycle | Skips the headroom and the quarter-hour budget in every charge mode. The fuse clamp and the fallback on a stale meter ([ADR 0007](0007-safety-net-outside-ha-ems.md)) are unchanged. There is no start condition: after a stop only the cooldown applies. A quarter-hour boundary plays no part |

## Why

- **On by default:** a user who skips the setting stays protected.
- **In the config flow:** what peak protection needs is checked at the moment it is turned on, and whether the month peak is billed changes every few years at most.

## Considered options

- **No setting: no quarter-hour average mapped means no peak protection.** Rejected: a forgotten mapping would silently remove the protection.
- **An input, a switch owned by ha-ems.** Rejected: nothing can demand the mapped entities when it is turned on, and an automation or a wrong tap would silently remove the protection.
- **The control cycle unchanged, with a peak limit without bound from the planner.** Rejected: the control cycle would still read the quarter-hour average, so its mapping would stay required.
- **"Respect peak" kept as an input without effect, or as an unavailable one.** Rejected: a switch that is on while no peak is respected misleads, and an entity that stays unavailable reads as a fault.
- **CapTar kept, charging as fast as the fuse clamp allows.** Rejected: a charge mode named after the capacity tariff makes no sense without peak protection.
- **Fixed at the maximum current, chosen by the planner, in the place of CapTar.** Rejected: Fixed would have two meanings, the user's current under Manual and the planner's elsewhere.
- **A charge mode of its own that charges as fast as the fuse clamp allows.** Deferred: Fixed at the user's current is enough for a first version.
- **A configured power limit for the house while peak protection is off.** Deferred: it would be a third limit next to the fuse clamp and peak protection. Until then a lower fuse rating limits the house, per phase.
- **A saved CapTar that becomes Off, or a config flow that refuses "off" while CapTar is chosen.** Rejected: the car would stop charging unnoticed, or the config flow would have to read an input. Fixed always exists.
- **The catch-up rule counting with the maximum current.** Rejected: the planner charges at the current of Fixed, so the rule would count on energy the grid cannot deliver in time.
- **Facts that stay and are unknown, and settings that stay without effect.** Rejected for the same reasons as "respect peak".
- **Off by default.** Rejected: a user with a billed month peak who skips the setting would be unprotected without knowing it.
