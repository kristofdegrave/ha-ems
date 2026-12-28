# Peak protection is a setting

A grid connection whose month peak is not billed has no peak to guard. Peak protection is therefore a setting of the grid connection, set in the config flow and on by default: the user maps what it needs, or turns it off explicitly.

| Peak protection | The config flow |
|---|---|
| On | Refuses a configuration without a mapped quarter-hour average and a mapped month peak |
| Off | Asks for neither |

## Why

- **On by default:** a user who skips the setting stays protected.
- **In the config flow:** what peak protection needs is checked at the moment it is turned on, and whether the month peak is billed changes every few years at most.

## Considered options

- **No setting: no quarter-hour average mapped means no peak protection.** Rejected: a forgotten mapping would silently remove the protection.
- **An input, a switch owned by ha-ems.** Rejected: nothing can demand the mapped entities when it is turned on, and an automation or a wrong tap would silently remove the protection.
- **Off by default.** Rejected: a user with a billed month peak who skips the setting would be unprotected without knowing it.
