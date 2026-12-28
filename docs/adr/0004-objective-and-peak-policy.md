# Objective: lowest cost, with the month peak as a price

ha-ems minimises the energy cost of the house. Two limits are hard for the planner: the fuse clamp and the peak ceiling. Everything else, the month peak included, is a cost that the deadline may spend. With peak protection off there is no peak ceiling and no peak target, and the planner follows [ADR 0009](0009-peak-protection-is-a-setting.md) instead.

| Limit | Value | Who may exceed it |
|---|---|---|
| **Fuse clamp** | The fuse rating minus the fuse margin, per phase | Nobody, while the meter reports ([ADR 0007](0007-safety-net-outside-ha-ems.md)) |
| **Peak ceiling** | The configured maximum (default 4 kW), or the month peak when that is already higher. Deadline first has a configured maximum of its own, by default equal to this one, and the month peak replaces it in the same way | Only the Fixed charge mode, when the user turns "respect peak" off |
| **Peak target** | The month peak, at least the peak floor (default and minimum 2.5 kW) | The deadline, up to the peak ceiling. Fixed, when the user turns "respect peak" off |

The safety margin (default 250 W) is kept free under the peak limit.

## Exceeding the peak target

When the SOC target cannot be reached under the peak target, the planner acts in this order:

| Step | Optimized | Deadline first |
|---|---|---|
| 1 | Every quarter-hour under the peak target up to the deadline minus the time margin, including the expensive ones | The same |
| 2 | The time margin as well | Raise the peak limit, for the full SOC target |
| 3 | Raise the peak limit, only to reach the SOC target minus the **target margin** of the vehicle (default 5 percentage points of SOC) | The time margin as well, at the raised peak limit |

Optimized gives up time before money, Deadline first money before time. A raise is to the lowest peak limit that suffices, never above the peak ceiling of the profile.

Three facts report the outcome under Optimized and Deadline first, whenever a deadline and an SOC exist; otherwise all three are unknown. The expected SOC at the deadline is a number. "Deadline unreachable" is on when, after all three steps, the car ends below what the profile aims for: the SOC target minus the target margin in Optimized, the SOC target in Deadline first. The expected ready time is the third.

A cheap price never lifts the peak limit above the peak target.

## Why

- **Cost:** one extra kW in one month costs about 4.81 EUR (VREG average for 2027, spread over 12 bills). An expensive quarter-hour costs cents per kWh, so time is spent before peak.
- **Cheap hours don't pay:** moving 0.5 kWh into a negative-price hour saves about 0.18 EUR and costs 2.40 EUR of peak. Break-even needs a forecast of the rest of the month.
- **Peak floor:** a house that reaches 3.5 kW every month by cooking gains nothing from charging under 2.5 kW in the first days.
- **Charging reimbursement:** an optional mapped entity per managed vehicle gives the amount per kWh. It lowers every source by the same amount, so it changes no decision. It only feeds the cost facts.
- **Own ceiling for Deadline first:** the user decides beforehand what a met deadline may cost at most.

## Considered options

- **Peak target as a hard limit.** Rejected: a car that is not ready costs more than a few euros of peak.
- **Trade peak against prices.** Deferred: it can become a profile once data shows it pays.
