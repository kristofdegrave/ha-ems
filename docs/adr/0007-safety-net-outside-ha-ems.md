# Safety net: ha-ems guards, the charger falls back

ha-ems applies the fuse clamp and peak protection in every control cycle, but it reacts in seconds and can hang or restart, so it is not the last line of defence. The fallback lives in the charger, and ha-ems exposes the fact that lets it trigger. This record also fixes what ha-ems does on stale readings and in simulation. With peak protection off, peak protection, the start condition and the month peak play no part ([ADR 0009](0009-peak-protection-is-a-setting.md)).

| Layer | Owner | Behaviour |
|---|---|---|
| Fuse clamp | ha-ems | Per phase, in every charge mode: the charger gets at most the fuse rating minus the other current on that phase minus a fuse margin, configured separately from the safety margin. The current on a phase is the one the meter measures, with its direction from the import and export power of that phase: export counts as negative. The charger gets one current for all its phases, so the busiest phase decides, also for a single-phase charger on a three-phase grid connection: its current counts on every phase |
| Liveness | ha-ems | A fact holds the time of the last control cycle outside simulation. Every such cycle first writes its setpoint and then gives the fact a new value, never the same value twice. The cycle interval is at least one second and well below the charger's validity time. The liveness fact is unknown until the first such cycle after a start or reload, and it is not restored |
| Heartbeat | HA config | Forwards the setpoint to the charger each time the liveness fact gets a new value, and never on a change of the setpoint entity alone. A change to or from unknown or unavailable forwards nothing. The setpoint entity must show the written value as soon as the write returns, as an `input_number` does |
| Safe current | Charger | When the setpoint is not renewed within the validity time, the charger falls back to its safe current |

The Alfen documents this fallback: validity time 60 s by default, safe current set in the ACE Service Installer, both read-only over Modbus ("Configuration Guide, Modbus for ACE", v1.0, 05/2025).

The safe current is the user's choice, and ha-ems prescribes no value. Above zero, the car keeps charging at the safe current whenever ha-ems hangs, Home Assistant is down or simulation is on with no other controller: with no fuse clamp and no peak protection, at any price, up to the car's charge limit. At zero, the car does not charge until ha-ems is back.

Because an automation forwards the setpoint, the read-back is mapped to the value the charger reports, not to the entity ha-ems writes.

Heartbeat, validity time and safe current are the charger's own terms, not ha-ems vocabulary.

## Stale readings

A mapped entity that is unavailable or unknown is stale at once. Only the meter and the charger also have a maximum age, measured from their last report (`last_reported`, not the last change) and configured with the mapping (default 90 s for the meter and 180 s for the charger; as guidance, at least twice the source's reporting interval). The meter is stale as soon as one of its mapped entities is. The month peak does not count for this: only the planner reads it, and it is never stale by age. The maximum age can be switched off for the charger, which may report only when its value changes, and never for the meter. The meter must be a source that reports an unchanged value too: it is mapped to the entity its device integration writes, not to a template or helper derived from it. Some integrations drop an unchanged value unless `force_update` is set on the source: MQTT and ESPHome sensors need it. A source that cannot is not usable as the meter. A price or a forecast can hold for hours and is never stale by age. ha-ems falls back to the cautious side and exposes the fallback as a fact.

| Mapped entity | Fallback |
|---|---|
| Meter | While the meter is silent but within its maximum age, the last setpoint holds. Once it is stale (at once when unavailable or unknown): at most the minimum current, a stopped charger stays stopped, and a stop a fixed 5 min after it went stale. The first fresh reading resumes normal control; after a stop, cooldown and the start condition apply |
| Charger | Keep writing the setpoint, expose "charger not responding" |
| Month peak | The last value reported in the current calendar month, in Home Assistant's time zone. Without one, the peak target is the peak floor and the peak ceiling its configured maximum ([ADR 0004](0004-objective-and-peak-policy.md)) |
| Vehicle SOC | Once it was reported in the charge session: estimate from the energy the charger delivered. Before that: the SOC wait time, then guest mode ([ADR 0005](0005-profiles-choose-charge-modes.md)) |
| Price | Last week's prices ([ADR 0006](0006-price-curve-from-all-in-entities.md)) |
| Solar forecast | Zero sun |

The fuse clamp reads the meter, so it guards only while the meter reports. With a silent meter the exposure is bounded: the last setpoint holds for at most the maximum age, and after that the charger draws at most the minimum current.

A 3 x 230 V grid without neutral is not supported. A meter on such a grid reports no usable power per phase, and some report no current on one phase, so the fuse clamp cannot guard it.

## Simulation

ha-ems has a "simulation" switch. While on, ha-ems computes everything and exposes what it would do, but writes no setpoint. It is on at first setup. ha-ems saves the switch's state at every change and restores it after a restart. The switch is on when nothing can be restored. Simulation can run next to an existing controller, and two controllers never write to the same charger. Because liveness gets no new value, turning simulation on stops the heartbeat and the charger falls back to its safe current. Turning simulation off resumes normal control in the next control cycle: the pause during simulation is not a stop by ha-ems, so the cooldown does not apply. Another controller that still drives the charger keeps its own heartbeat, so the charger does not fall back.

## Why

- **A heartbeat that resends the last value hides a hung controller.** Tying it to the liveness fact makes the charger's own timer catch both a dead HA and a hung ha-ems.
- **Boundary:** the heartbeat and the safe current are device specifics ([ADR 0002](0002-system-boundary.md)).
- **A short meter gap must not stop charging:** some cars refuse to resume after repeated stops.

## Considered options

- **ha-ems as the only protection.** Rejected: nothing watches the fuse while HA is down.
- **Heartbeat inside ha-ems.** Rejected: it is device code.
- **The meter's current per phase as it is, without direction.** Rejected: a DSMR meter reports it unsigned, so export would count as load and the fuse clamp would shrink as export grows.
- **A current computed from the power per phase.** Rejected: the fuse carries the measured current, and a computed one is off by the voltage and the power factor.
- **A setting for the phase of a single-phase charger.** Not chosen: counting its current on every phase is on the safe side and needs no setting. It is stricter than needed when another phase is the busiest.
- **The month peak as one of the meter's entities.** Rejected: a value only the planner reads would stop charging 5 min after it went unavailable.
- **A maximum age of its own for the month peak.** Rejected: a month peak can stay unchanged for days, so a source that does not report an unchanged value would count as stale.
- **The last value read of the month peak, whatever its month.** Rejected: in a new month it would let the house set the peak of the month before again.
- **Requiring a signed current.** Rejected: a DSMR meter has none, and a template is no meter.
