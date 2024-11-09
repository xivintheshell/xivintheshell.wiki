This page (wip) walks you through the process of adding a new job to FFXIV in the Shell.

# Setup
This document assumes basic familiarity with Typescript + nodejs. Run `npm install` to pull dependencies and get started.

`npm start` will start a webpack server, and open the latest version of the page at `localhost:3000` by default. Any changes you make to code will be reflected live.

`npm test` runs our humble test suites.

`npm build` produces the minified artifacts necessary to deploy the site. The site is all static JS + image assets, so you theoretically can just move the output files to a webserver/cloud deployment service of your choice and it will work out of the box.

# High-Level Project Structure
The `src` folder is split into three broad subfolders:
- `Components`: `*.tsx` files that describe the frontend and rendering logic
- `Controller`: maintains simulation state, I/O, and forces rendering updates outside the react lifecycle when necessary
- `Game`: describes game skills and other job-specific logic

All logic is routed through the global `controller` object, exported by `Controller/Controller.ts`. This is not very idiomatic React, and logic should avoid using it when possible as it lives outside of the React lifecycle.

When adding a new job, the majority of your changes will occur in `Components/Jobs/JOB_NAME.tsx` and `Game/Jobs/JOB_NAME.ts`. You will also need to change some parts of `Controller/Controller.ts` to glue these elements together; if you make changes to implement additional game systems/features, you will likely need to touch other files as well.

## Control Flow and Data Model

# Implementing a New Job

## 1. Downloading Assets
Assets for skill and buff icons are pulled from [xivapi](https://xivapi.com/docs/Icons). We choose to download them and serve them ourselves because the images are fairly small, and we have a sizable userbase in China that may be impacted by the Great Firewall if we serve assets from another domain ([discord discussion](https://discord.com/channels/277897135515762698/1255782490862387360/1276735130748063764)).

You will need to manually comb the icon sets to find and download the appropriate icons (either `curl`ing the link or right-click + save from a browser suffices). At the time of writing (patch 7.05), skill icons are in sets [002000](https://xivapi.com/docs/Icons?set=icons002000) and [003000](https://xivapi.com/docs/Icons?set=icons003000); and buff icons in [010000](https://xivapi.com/docs/Icons?set=icons010000), [012000](https://xivapi.com/docs/Icons?set=icons012000), and [013000](https://xivapi.com/docs/Icons?set=icons013000).

Stacking buffs are somewhere between [018000](https://xivapi.com/docs/Icons?set=icons018000), [019000](https://xivapi.com/docs/Icons?set=icons019000), and [200000](https://xivapi.com/docs/Icons?set=icons200000). You may need to look pretty hard to find the desired ones.

#### Skill Icons
Create a folder under `src/Components/Asset/Skills/` with the abbreviation of your job, like [`src/Components/Asset/Skills/PCT`](https://github.com/xivintheshell/xivintheshell/tree/main/src/Components/Asset/Skills/PCT). Move your downloaded `.png` files here, and rename each with the name of the skill as it appears in game (including spaces and punctuation). **If the skill has a colon (`:`) in it, omit the colon character from the name**, since some file systems don't like it. For example, `Tengetsu's Foresight.png` is an acceptable name, but `Hissatsu: Senei.png` should be named `Hissatsu Senei.png` instead.

These assets will be semi-automatically mapped to the corresponding skill later on.

#### Buff Icons
Create a folder under `src/Components/Asset/Buffs/` with the abbreviation of your job, like [`src/Components/Asset/Buffs/PCT`](https://github.com/xivintheshell/xivintheshell/tree/main/src/Components/Asset/Buffs/PCT). As with skills, move your downloaded `*.png` files here, and rename them according to their in-game names.

**If a buff has multiple stacks to it:** xivapi will contain separate images for every possible number of stacks. Rename the 1-stack image to the name of the buff (e.g. `Triplecast.png`), and append the number of stacks to the end of the name for higher numbers (`Triplecast2.png` and `Triplecast3.png`); these will be semi-automatically recognized by the codebase.

## 2. Declaring Job Logic
`src/Game/` is the folder where all the game-related magic happens. Let's take a look inside.

Before you write any substantive code, you will first be declaring a metric ton of constants. Well, not "metric" since Eorzea uses yalms and onzes and whatever, but you get the point.

[`src/Game/Common.ts`](https://github.com/xivintheshell/xivintheshell/blob/main/src/Game/Common.ts) is home to a litany of constant declarations. The ones we're interested in are `SkillName`, `BuffType`, and `ResourceType`. Members of these enums are essentially used as type-checked lookup keys; we'll be declaring actual information (like skill effects and buff durations) later on.

_`SkillName`_: Add skills with their in-game names here, ensuring that these match the asset paths you declared in `src/Components/Asset/Skills`. `Tincture` and `Sprint` are already added, and some role actions may also already be present if another job in the same role was already implemented.

_`BuffType`_: If you have any buffs that you want to have highlighted in the timeline display, then add a member to `BuffType` with the appropriate name. Party-wide raid buffs are already added here. For example, BLM has `Ley Lines` and `Tincture` present, so spells snapshotted under those buffs will have colored underlines, and mousing over a skill will show that those buffs are active:

> ![image](https://github.com/user-attachments/assets/56e9a11f-ef93-4b9a-a274-46d20493a469)

_`ResourceType`_: Add any job gauge elements, buffs/debuffs, and cooldowns to the `ResourceType` enum (including any that were already added to `BuffType`). This includes any items that you want displayed on the buff bar and job gauge, as well as any secret internal state that you want for other nefarious ends. Also add a member named `cd_CooldownName` for any ability recasts/cooldowns other than the GCD.

### Describing Buffs and Resources
Create a file under `src/Game/Jobs/` with your job's tri-code (like [`src/Game/Jobs/PCT.ts`](https://github.com/xivintheshell/xivintheshell/blob/main/src/Game/Jobs/PCT.ts)) to get started.



### Adding Job Gauge and State

## 3. Adding Skills
_Tip_: When adding a new job, don't try to add everything at once--start with one or two very simple skills (like a combo GCD or party buff), then skip ahead to steps 4+5 to make sure everything is in working order.

### Role Actions

## 4. Adding Display Logic
## 5. Gluing it All Together

# Testing

# Non-Code Stuff

# Miscellaneous
## Excluding your own job's buffs from the marker menu
## Raising xivanalysis-style warnings
## Help! I named a skill wrong and I need to fix it without breaking timelines!
## Exporting to Amarantine's Combat Simulator

# Unimplemented Game Features
The following game features are not currently supported by xivintheshell.

<table>
<thead><tr>
<th>Feature</th>
<th>Implementation Difficulty</th>
</tr></thead>
<tbody>
<tr><td>Positionals and melee combo GCDs</td> <td>Coming soon (TM)</td></tr>
<tr><td>Weaponskills with recast (not changing the GCD length), like MCH Drill and RPR Soul Scythe</td> <td>Should be simple (just need to add an extra field to skills)</td></tr>
<tr><td>Pet potencies</td> <td>Requires rewriting math, and some pets (like Living Shadow) use different racial bonuses and stuff</td></tr>
<tr><td>"Channeled" moves like NIN's TCJ</td> <td>Probably not too hard</td></tr>
<tr><td>Auto-attacks</td> <td>Requires figuring out a fair bit of math, and adding the ability to specify engage/disengage times</td></tr>
</tbody>
</table>
