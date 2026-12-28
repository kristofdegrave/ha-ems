# Glossary

The shared language of ha-ems. One entry per term; edit via the `domain-modeling` skill.

## Energy

**Solar surplus**:
The power the **flexible assets** could use without importing: what they draw now plus what the house sends to the grid, less what it takes from the grid. One value for the whole house.
_Avoid_: excess

**Averaging time**:
The time over which the **solar surplus** is averaged before a **charge mode** uses it. **Peak protection** and the **fuse clamp** use the readings of the moment.

**Solar forecast**:
The expected solar production for the coming hours and days.

**Forecast factor**:
The share of the **solar forecast** the **planner** counts on.

**Expected solar surplus**:
The **solar surplus** the **planner** counts on for a future quarter-hour: the **solar forecast** times the **forecast factor**, less the **household baseline**.

**Grid share**:
The part of a **flexible asset**'s power that comes from the grid while it follows the **solar surplus**. It is what the **minimum current** needs beyond the surplus; the prices decide whether it is allowed, and it is not an **input**.

**Tariff**:
The price structure of the user's energy contract, such as fixed, day and night, or dynamic. ha-ems sees it only through the **import price** and the **export price**.
_Avoid_: contract type

**All-in price**:
A price per kWh with taxes, grid fees and supplier charges included.

**Import price**:
The **all-in price** of a kWh taken from the grid.

**Export price**:
The **all-in price** paid for a kWh sent to the grid. It is also what charging from **solar surplus** costs.

**Price curve**:
The **import price** or **export price** per quarter-hour over the **horizon**.

**Price outlook**:
The future **all-in prices** a **mapped entity** provides, as far as they are known.

**Blended price**:
The price per kWh of charging on **solar surplus** topped up from the grid, weighted by the **grid share**.

**Charging reimbursement**:
An amount a **managed vehicle** earns per kWh charged, whatever the source, given by an optional **mapped entity**.

**Home battery**:
The stationary battery that stores and releases energy for the house.

## Peak and fuse

**Quarter-hour average**:
The average import power over one quarter-hour of the grid operator. While the quarter-hour runs, it is the energy imported so far divided by the whole quarter-hour, so it starts at zero and climbs.

**Month peak**:
The highest **quarter-hour average** of the current month.

**Peak floor**:
The configured minimum of the **peak target**, never under the 2.5 kW the grid operator always bills.

**Peak target**:
The quarter-hour import the house stays under whenever the **deadline** allows: the **month peak**, at least the **peak floor**.
_Avoid_: effective peak limit, peak cap

**Peak ceiling**:
The quarter-hour import the **deadline** may never exceed: the configured maximum, or the **month peak** when that is already higher. **Deadline first** has its own configured maximum.

**Peak limit**:
The quarter-hour import limit in force: the **peak target**, or a higher value up to the **peak ceiling** when the **deadline** needs it.

**Safety margin**:
The power kept free under the **peak limit** to absorb sudden rises of the **household baseline**.

**Quarter-hour budget**:
The energy the house may still import in the current quarter-hour of the grid operator without exceeding the **peak limit**.

**Peak protection**:
Keeping every quarter-hour within the **peak limit** by steering the **flexible assets**. A setting turns it off for a grid connection whose **month peak** is not billed. **Fixed** with **respect peak** off is exempt.

**Charger draw**:
The power the charger takes now, as ha-ems counts it: never more than the **setpoint** allows.

**Household baseline**:
The power drawn by everything in the house that is not a **flexible asset**.

**Headroom**:
The power left for the **flexible assets**: the **peak limit** minus the **safety margin** and the **household baseline**. One value for the whole house.

**Fuse rating**:
The current the main fuse of the grid connection is rated for: one value, which holds for each phase.

**Fuse clamp**:
The hard, instantaneous limit on the grid connection current, above every profile.
_Avoid_: fuse protection

**Fuse margin**:
The current the **fuse clamp** keeps free under the **fuse rating**, set apart from the **safety margin**.

## Assets and vehicles

**Flexible asset**:
A device whose power ha-ems steers, such as the charger or the home battery.
_Avoid_: load, consumer

**Charger connection**:
How the charger is connected: single-phase 230 V or three-phase 400 V, named by its voltage. It turns a current into a power.
_Avoid_: number of phases, voltage as a setting

**Managed vehicle**:
A vehicle configured in ha-ems with its own location and, where the car provides them, **SOC** and **charge limit**.

**Charge limit**:
The **SOC** at which the car itself stops charging.

**Guest vehicle**:
A vehicle at the charger that is not a managed vehicle. It has no SOC target, solar max or deadline.

**Guest mode**:
The configured **charge mode** in which a vehicle with no **SOC** reported in its **charge session**, a **guest vehicle** included, charges under **Optimized** and **Deadline first**.

**SOC wait time**:
How long a **managed vehicle** waits without charging after plug-in for its **SOC** to be reported, under **Optimized** and **Deadline first**, before it falls to the **guest mode**.

**Vehicle at charger**:
The vehicle currently plugged into the charger: a managed vehicle or a guest vehicle.

**Charge session**:
One EV charging run, from plug-in to unplug.

## Charge modes and profiles

**Charge mode**:
One bounded way of charging: **Solar**, **SolarOnly**, **Fixed**, **CapTar** or **Off**. It behaves the same under every **profile**.

**Solar**:
The **charge mode** that follows the **solar surplus** and tops up from the grid to the **minimum current** when the **blended price** makes that cheaper than waiting.

**SolarOnly**:
The **charge mode** that follows the **solar surplus** with no grid top-up outside the **hold time**.

**Fixed**:
The **charge mode** that charges at a current the user sets, from the **minimum current** to the **maximum current**.

**Respect peak**:
The **input** of **Fixed** that says whether it stays within the **headroom**. When off, only the **fuse clamp** and the fallback on a **stale** meter limit it. It exists only while **peak protection** is on.

**CapTar**:
The **charge mode** that charges as fast as the **headroom** allows. It exists only while **peak protection** is on.

**Off**:
The **charge mode** that does not charge.

**Profile**:
A named strategy that sets the priority order between goals and between **flexible assets**, and so decides who chooses the **charge mode**: **Manual**, **Deadline first** or **Optimized**, and later **Battery first**.
_Avoid_: mode (that is the charge mode)

**Manual**:
The **profile** in which the user chooses the **charge mode**.

**Deadline first**:
The **profile** that plans like **Optimized** but puts the **deadline** before cost.

**Optimized**:
The **profile** that reaches the **SOC target** by the **deadline** at the lowest cost.
_Avoid_: Cheapest

**Battery first**:
The **profile**, to come with the **home battery**, that gives it the **solar surplus** before the car.

**Catch-up rule**:
The rule that waiting for sun is allowed only while the grid can still deliver the missing energy under the **peak target**: before the **deadline** in **Optimized**, before the **deadline** minus the **time margin** in **Deadline first**. With **peak protection** off it counts with the current the user set for **Fixed**.

**Planner**:
The slow layer of ha-ems, which sets the **charge mode** as the active **profile** directs, by planning the quarter-hours of the **horizon** that charge from the grid.

**Planner run**:
One pass of the **planner**, on a quarter-hour boundary or a **planner trigger**.

**Planner trigger**:
A change the **planner result** depends on, such as plug-in, a reported **SOC** or a changed **input**, which starts a **planner run** without waiting for the quarter-hour boundary.

**Planner result**:
What a **planner run** hands to the **real-time loop**: the **charge mode** of now, the **peak limit**, the quarter-hours chosen for the grid and the end of the **horizon**.

**Cycle result**:
What a **control cycle** hands on when it ends: the **setpoint**, the values the **facts** show, and whether charging on **solar surplus** can start.

**Cycle state**:
What the **real-time loop** remembers from one **control cycle** to the next, such as since when the **hold time** runs. It is never saved.

**Real-time loop**:
The fast layer of ha-ems, which runs the chosen **charge mode** and applies **peak protection** and the **fuse clamp** in every **control cycle**.

**Control cycle**:
One pass of the **real-time loop**: read, decide, write the **setpoint**.

## Charging goals

**SOC**:
The state of charge of a vehicle, in percent.

**SOC target**:
The **SOC** a **managed vehicle** must reach by the **deadline**. A **temporary target** replaces it until unplug.

**Temporary target**:
The target the user sets for one **charge session**, through the ha-ems **input** or by changing the car's **charge limit**, which replaces the **SOC target** and the **solar max** until unplug.

**SOC floor**:
The **SOC** below which a **managed vehicle** charges at once under **Optimized** and **Deadline first**.

**Target margin**:
How far below its **SOC target**, in percentage points of **SOC**, a **managed vehicle** may end under **Optimized** before the **peak limit** is raised above the **peak target** for it.

**Solar max**:
The SOC above the SOC target up to which a vehicle charges from solar surplus only.

**Deadline**:
The next future departure of the **vehicle at charger**, or the first one after its **last day home**.
_Avoid_: departure time (that is the input the deadline comes from)

**Last day home**:
The date up to and including which a **managed vehicle** stays home, so that no departure before the next day counts as its **deadline**.
_Avoid_: home until

**Required power**:
The power needed to reach the SOC target by the deadline, counting charging loss and the time margin.

**Time margin**:
The time before the **deadline** by which charging aims to be finished. **Optimized** and **Deadline first** each have their own.

**Horizon**:
The period from now until the **deadline**, or 24 h ahead without one.

**Solar reserve**:
The part of the **SOC target** left for the **expected solar surplus** to fill within the **horizon**, instead of charging it from the grid.

## Anti-cycling

**Anti-cycling**:
Limiting how often charging starts and stops, as opposed to how often the current changes.

**Hold time**:
How long charging stays at the **minimum current** before it stops, once **Solar** or **SolarOnly** may no longer charge on the **solar surplus** of that moment, or the **headroom** drops below the minimum current.

**Minimum current**:
The lowest current at which the charger can charge.

**Maximum current**:
The highest current at which the charger can charge. No **charge mode** asks for more.

**Cooldown**:
The minimum time after ha-ems stops charging before it may start again.

**Start condition**:
The check that the **quarter-hour budget** covers the **minimum current** until the quarter-hour ends, required before charging starts in a **charge mode** that **peak protection** guards. Peak protection stops on the same check.

## System boundary

**Fact**:
A sensor or binary sensor ha-ems exposes for people and automations.
_Avoid_: notification, alert

**Input**:
A switch, select, date or number owned by ha-ems through which a person steers it.

**Mapped entity**:
An HA entity outside ha-ems that the user links to something ha-ems reads or controls, such as the charger current.

**Setpoint**:
A value ha-ems writes to a mapped entity to control a device.
_Avoid_: command

**Read-back**:
The applied value a device reports after a setpoint, confirming it landed.

**Landing time**:
How long a **setpoint** may take to show in the **read-back** before it counts as not landed.

**Expected SOC**:
The **SOC** ha-ems expects the **vehicle at charger** to have at the **deadline**, exposed as a **fact**.

**Expected ready time**:
The time at which ha-ems expects the **vehicle at charger** to reach its **SOC target**, exposed as a **fact**.

**Deadline unreachable**:
The **fact** that is on when the **expected SOC** stays below what the active **profile** aims for, even at its **peak ceiling** and with its **time margin** used.

**Decision reason**:
The reason for a change of **charge mode**, a raise of the **peak limit** above the **peak target**, or an intervention of **peak protection** or the **fuse clamp**, with the values it rests on, exposed as a **fact**.

**Stale**:
Said of a **mapped entity** whose reading is unavailable, unknown or older than its **maximum age**.

**Maximum age**:
How long the meter or the charger may go without reporting before its reading is **stale**. The meter always has one.

**Liveness**:
The **fact** that holds when the **real-time loop** last completed a **control cycle** outside **simulation**.

**Simulation**:
ha-ems computing and exposing what it would do while it writes no **setpoint**.
_Avoid_: shadow run, dry run

**Blueprint**:
An optional HA automation template, shipped with ha-ems, that turns facts into notifications or prompts.

## IDesign Method

**Volatility**:
An area of likely change that the design encapsulates in one component.

**Core use case**:
One of the few essential behaviours of the system. Every other use case is a variation of one.

**Client**:
An entry point through which HA, people and time reach ha-ems: its facts, inputs and services, its configuration, and the clocks and triggers that start a use case.

**Manager**:
A component that encapsulates the volatility of a sequence: it orchestrates a use case.

**Engine**:
A component that encapsulates the volatility of an activity, such as a calculation or a rule.

**ResourceAccess**:
A component that encapsulates access to a Resource behind business verbs.

**Resource**:
A store or device outside ha-ems, such as the meter, the charger or a mapped entity.

**Utility**:
A cross-cutting service any component may use, such as logging.
