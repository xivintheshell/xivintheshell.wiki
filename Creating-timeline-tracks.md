Though XIV in the Shell supports track creation within the browser, the process of manually adding individual markers can become quite tedious for longer fights. We recommend using our [csv2track](https://github.com/xivintheshell/xivintheshell/blob/main/scripts/csv2track.py) Python script (or the [colab notebook](https://colab.research.google.com/drive/1XiVqn-W5teCaXGMtLoq3Zqx5zrk50Fh3?usp=sharing) for non-technical users) to convert an annotated FFLogs cast event CSV to the shell marker format.

## Getting a log

To export a log of boss "cast" events (which acounts for most casts and telegraphs), select "enemies" below the encounter name, switch the log to the "events" view, and select the "casts" tab.
![image](https://github.com/user-attachments/assets/a7fef965-f109-4bf1-ad4e-0ac456aa7b73)

Make sure "include all begin casts" (above the table of events) is selected. Scroll to the bottom of the page, and click the "CSV" button to the bottom right of the events table. Import the resulting file in the spreadsheet editing software of your choice.

## Annotating the log

_See [this folder](https://drive.google.com/drive/folders/1t7y2hpB3eV9FPvN5QCIN8tK49V8gCHmP?usp=drive_link) for examples of previous official tracks created in Google Sheets._

Add the following 4 columns to the log export:
- `Track`: the number of the track (-1 for the untargetable track, 0 for the bottom track, and increasing integers for higher tracks)
- `Color`: the case-sensitive string of the color the use (see the manual marker adding tab in XIV in the Shell for available colors)
- `Override Description`: text to display on the marker (otherwise will be the name in the `Ability` column)
- `Hide Text`: if "y", then hides text and only displays it on mouseover
- `No Adjust`: if non-empty and the row is a "Begin Cast" event, then do not add 0.3s to this event's duration. Events on the untargetable track never receive a 0.3s adjustment.

**Only rows that have populated Track and Color fields will be processed by the csv2track script.**

You will most likely need to add more rows to account for visual telegraphs or mechanic resolutions that are not included in the cast events. Consider highlighting these rows to ensure its clear which events were sourced from a log and which were manually added.

When choosing what to include in the spreadsheet, consider these factors:
- Does the boss have a visible cast bar for the move? Even if the cast itself doesn't do anything, players may use this as an in-game reference for parts of their rotation.
- Does the ability have multiple variations (e.g. stack first, then spread; vs. spread first, then stack)? Make sure the displayed cast names account for this, and use the "Override Description" column as needed.
- Are there telegraphs or critical timing windows that are visible in-game, but not by any cast or log events? For example, if a boss does an extremely long teleport across the room, it may not be visible in a log, but is still important for players to know when to use gap-closers or move.
- Is the mechanic a long sequence of repeated hits/dodges, like an Akh Morn multi-hit stack or an Exaflare dodge? Consider making the text label only for the first hit, and showing the remaining hits as hidden-text dots.

## Coloring convention

I (shanzhe) roughly adhere to a coloring convention inspired by graphics like [this](https://www.reddit.com/media?url=https%3A%2F%2Fpreview.redd.it%2Fhotx831qwgse1.png%3Fwidth%3D1785%26format%3Dpng%26auto%3Dwebp%26s%3D3d488fdbe40f7d40fd0aa1009d2137a57807f43d) to represent different types of mechanics. However, there are many more mechanic types than primary colors, so don't hesitate to diverge from these rules for any reason, whether aesthetic or practical.

- Red: tankbusters, stuns, down for the count, or extreme danger mechanics
- Orange: telegraphed mechanic or dodge needed
- Yellow: cast bar storing information for later
- Green: unused
- Cyan: debuff appearance or resolution, or an instance of a mechanic appearance/resolution
- Blue: raidwide or other unavoidable damage
- Purple: tower soaks, mechanics with long casts/resolutions, or enrage
- Pink: mechanic-provided buffs or LB generation
- Grey: targetability changes, adds spawn, or general information (technically unavailable in the web UI for anything other than untargetability)

## Useful filter expressions
The following FFLogs filter expressions are extremely useful for analyzing logs, and reveal events that are not necessarily included in boss casts.
- `type="targetabilityupdate"`: All targetable/untargetable transition events. Some boss/add deaths are included here, but not all; check the enemy "deaths" tab of the log to be sure.
- `type="headmarker"`: Represents when a head marker (stack, spread, defamation, etc.) becomes visible. Useful for telegraphs that don't immediately follow a cast bar.
- `type="tether"`: Shows when a tether attaches to a player or object.

Also check other log tabs (especially Debuffs, Damage Taken, and Resources) to find timings that aren't included in the cast list.

## NOTE
For some reason, most castbars in a log are 0.3s shorter than they actually appear in-game (for example, a 3.00s cast will typically be shown with a  "2.70 sec" Begin Cast event). To compensate for this, newer versions of the script add 0.3 to all cast durations; all manually-entered Begin Cast events not on the Untargetable track should therefore be shortened by 0.3s to compensate. To avoid this compensation, add a value in the "No Adjust" column for this row.