This page (wip) walks you through the process of adding a new job to FFXIV in the Shell.

TODO so I don't forget:
- jobPotencyModifiers etc. are called before onConfirm, all functions should be stateless except onConfirm
- two different ways to define skill effects: either in skill's onConfirm function or use `combineEffect` in your custom `makeGCD_JOB` function
- last mile stuff (connecting buffs to the frontend, displaying buff covers + images on mouseover, removing own job's buff from party buff list, favicon change)
- animation locks
- evaluation of difficulty for each job
- summarize files that should be changed at the end
- resources for finding info (official job guide, consolegameswiki, delay sheet)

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
The global `controller` singleton tracks all timelines that the user has created, as well as the state of the currently-simulated timeline. For the most part, all the logic you'll need to worry about lies within the `controller.game` `GameState` object, which is responsible for the simulation state of the active timeline. This object is re-initialized whenever the active timeline is changed.

The `GameState` (`src/Game/GameState.ts`) class maintains job-specific gauge and hotbar information, most of which is defined in a job child class like `BLMState` (`src/Game/Jobs/BLM.ts`). Most importantly, the base class contains a `resources` property and a `cooldowns` property, which as you might expect, track the player's currently available resources (job gauges, ability charges, and buffs) and cooldowns. For the most part, all job-specific logic follows a very predictable structure:

1. Declare properties of job-specific resources (initial/default values, buff durations, maximum stacks)
2. Add convenience methods for accessing and manipulating these resources (example: [`PCTState::cycleAetherhues`](https://github.com/xivintheshell/xivintheshell/blob/3f517fa9e22fa07a829e6b2134b41db74a9826ab/src/Game/Jobs/PCT.ts#L125))
3. Declare properties of skills (cast time, cooldown durations, potencies, etc.) and their effects on the job's resources when executed

We'll discuss the specifics of how to do all this in code later in the document.

(TODO: add a simple diagram)

# Implementing a New Job

## 1. Downloading Assets
Assets for skill and buff icons are pulled from [xivapi](https://xivapi.com/docs/Icons). We choose to download them and serve them ourselves because the images are fairly small, and we have a sizable userbase in China that may be impacted by the Great Firewall if we serve assets from another domain ([discord discussion](https://discord.com/channels/277897135515762698/1255782490862387360/1276735130748063764)).

You will need to manually comb the icon sets to find and download the appropriate icons (either `curl`ing the link or right-click + save from a browser suffices). At the time of writing (patch 7.05), skill icons are in sets [002000](https://xivapi.com/docs/Icons?set=icons002000) and [003000](https://xivapi.com/docs/Icons?set=icons003000); and buff icons in [010000](https://xivapi.com/docs/Icons?set=icons010000), [012000](https://xivapi.com/docs/Icons?set=icons012000), and [013000](https://xivapi.com/docs/Icons?set=icons013000).

Stacking buffs are somewhere between [017000](https://xivapi.com/docs/Icons?set=icons017000), [018000](https://xivapi.com/docs/Icons?set=icons018000), [019000](https://xivapi.com/docs/Icons?set=icons019000), and [200000](https://xivapi.com/docs/Icons?set=icons200000). You may need to look pretty hard to find the desired ones.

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

We'll be making use of the `makeResource` function here:

```ts
function makeResource(
    job: ShellJob,          // The job you're writing
    rsc: ResourceType,      // The ResourceType enum member you declared in the last step
    maxValue: number,       // The maximum value of the resource at level cap
    params: {
        default?: number,   // The amount of the resource at the start of a fight (defaults to 0)
        timeout?: number,   // The number of seconds it takes for the resource to expire after being applied (no expiration by default)
    },
)
```

Any resources declared via this function will automatically be initalized to `GameState.resources`. We strongly recommend making a helper function (like `makeBLMResource` that just calls `makeResource(ShellJob.BLM, ...)`) to avoid extra typing. You'll use this function for both job gauge elements and buffs; we'll determine how they're rendered later on.

***

#### Gauge example: Astral Soul
A BLM's Astral Soul gauge starts at 0 every time they enter a fire phase, gaining stacks when certain spells are cast.
```
makeBLMResource(ResourceType.AstralSoul, 6);
```
And that's it! It's really that simple. We'll deal with the logic of manipulating this gauge when we declare skills.

***

#### Buff example: Triplecast
Using Triplecast applies a 3-stack buff to the BLM that lasts for 15.7 seconds. Although the official tooltip claims its duration to be 15 seconds, empirical measurements consistently find its duration to be longer.
```
makeBLMResource(ResourceType.Triplecast, 3, {timeout: 15.7});
```
Once again pretty painless. Note that most in-game buffs have durations longer than that stated in the tooltip; whether or not you need to put in the effort to find the more precise value is up to you and largely depends on the buff in question.

***

### Adding Job State
Create a class that extends the abstract `GameState` class, like `BLMState`. The constructor is called once at the start of a simulation, and takes as argument a `GameConfig` object that describes the active timeline's level, spell speed, and other combat stats/simulation parameters. Don't forget to call `super(config)`, which initializes the object's `resources` and `cooldowns` states.

Also make sure to call `this.registerRecurringEvents()` at the end of the constructor to start any timers, such as the actor tick (responsible for MP/HP regen) and DoT trackers.

#### Timer-based events
If you need to define any custom timer-based repeating events (including DoT effects), define `registerRecurringEvents` yourself, again making sure to call the superclass method within.

The logic for specifying DoTs is a little messy and may change in the near future; for now, just copy BLM's [`recurringThunderTick`](https://github.com/xivintheshell/xivintheshell/blob/3f517fa9e22fa07a829e6b2134b41db74a9826ab/src/Game/Jobs/BLM.ts#L87) function and change the names of variables a little.

For other recurring events, like a gauge that fills on a timer, define a function that calls `this.resources.addResourceEvent`, and set the `fnOnRsc` callback to recursively call this function. You can more or less follow the structure of BLM's `recurringPolyglotGain` function, which gains a stack of `Polyglot` every thirty seconds:
```ts
let recurringPolyglotGain = (rsc: Resource) => {
    if (this.hasEnochian()) {
        if (rsc.availableAmount() === rsc.maxValue) {
            controller.reportWarning(WarningType.PolyglotOvercap);
        }
        rsc.gain(1);
    }
    this.resources.addResourceEvent({
        rscType: ResourceType.Polyglot,
        name: "gain polyglot if currently has enochian",
        delay: 30,
        fnOnRsc: recurringPolyglotGain
    });
};
recurringPolyglotGain(this.resources.get(ResourceType.Polyglot));
```

#### Accessing gauges and timer durations
To access the current amount of a particular job gauge associated with `resource`, call `this.resources.get(resource).availableAmount()`. To get the duration remaining on a buff, use `this.resources.timeTillReady(resource)`.

We very very strongly recommend that you create helper functions on your job state class to describe common behavior. These can be both very simple, like [`PCTState::getHammerStacks`](https://github.com/xivintheshell/xivintheshell/blob/3f517fa9e22fa07a829e6b2134b41db74a9826ab/src/Game/Jobs/PCT.ts#L113), which determines the amount of stacks remaining on the "Hammer Time" buff, or more complex, like [`PCTState::doFiller`](https://github.com/xivintheshell/xivintheshell/blob/3f517fa9e22fa07a829e6b2134b41db74a9826ab/src/Game/Jobs/PCT.ts#L117), which determines buff consumption and gauge generation for PCT's filler spells.

Here are a few pre-defined `GameState` helper functions you may find useful:

***

```ts
function hasResourceAvailable(rscType: ResourceType, atLeast?: number): boolean
```
Checks if `rscType` has at least `atLeast ?? 1` stacks available.

***

```ts
function enqueueResourceDrop(rscType: ResourceType, delay?: number, toConsume?: number)
```
Starts a timer that will consume `toConsume` (or all available if unspecified) stacks of `rscType` after `delay` seconds. If `delay` is unspecified, then the method will try to determine the timeout from its `makeResource` declaration.

***

```ts
function tryConsumeResource(rscType: ResourceType, removeTimerIfEmpty=true)
```
Attempts to consume a single stack of the resource, canceling its drop timer if the resource reaches 0 stacks.

***

## 3. Adding Skills
_Tip_: When adding a new job, don't try to add everything at once--start by picking one or two very simple skills (like a combo GCD or party buff), figure out what buffs/resources it manipulates, and then skip ahead to steps 4+5 to make sure everything is in working order.

All skills should be declared through the `makeSpell`/`makeWeaponskill` and `makeAbility`/`makeResourceAbility` functions. Let's take a look at the signature of `makeSpell`, defined in `src/Game/Skills.ts`:

```ts
type SkillAutoReplace = {
    trait: TraitName,
    otherSkill: SkillName,
}
type ConditionalSkillReplace<T extends GameState> = {
    newSkill: SkillName,
    condition: (state: Readonly<T>) => boolean,
}
type ResourceCalculationFn<T> = (state: Readonly<T>) => number;
type StatePredicate<T> = (state: Readonly<T>) => boolean;
type EffectFn<T> = (state: T, node: ActionNode) => void;
type PotencyModifierFn<T> = (state: Readonly<T>) => PotencyModifier[];

function makeSpell<T extends GameState>(
    jobs: ShellJob | ShellJob[],
    name: SkillName,
    unlockLevel: number,
    params: Partial<{
        assetPath: string,
        autoUpgrade: SkillAutoReplace,
        autoDowngrade: SkillAutoReplace,
        aspect: Aspect,
        replaceIf: ConditionalSkillReplace<T>[],
        startOnHotbar: boolean,
        highlightIf: StatePredicate<T>,
        castTime: number | ResourceCalculationFn<T>,
        recastTime: number | ResourceCalculationFn<T>,
        manaCost: number | ResourceCalculationFn<T>,
        potency: number | ResourceCalculationFn<T> | Array<[TraitName, number]>,
        jobPotencyModifiers: PotencyModifierFn<T>,
        applicationDelay: number,
        validateAttempt: StatePredicate<T>,
        isInstantFn: StatePredicate<T>,
        onConfirm: EffectFn<T>,
        onApplication: EffectFn<T>,
    }>
): Spell<T> 
```
Here's a breakdown of the parameters:
- Mandatory for all skills:
    - `jobs`: The job you're currently writing, or a list of jobs if this is a role action.
    - `name`: The name of the skill.
    - `unlockLevel`: The level where this skil is first unlocked (consult the official job guide for help). This is used for level syncing; when starting out feel free to just set it to the level cap and come back to it later.
- Cosmetic hotbar display properties:
    - `assetPath`: The path to the skill's PNG icon, relative to `src/Components/Assets`. If left unspecified, this is inferred from the job and skill name.
    - `autoUpgrade`/`autoDowngrade`: Ability replacements when level syncing up/down, like High Fire II vs. Fire II and High Thunder vs. Thunder IV on BLM. If one of these fields is specified for a skill, the hotbar (and any line presets) will automatically replace the skill with the appropriate upgraded/downgraded version.
    - `replaceIf`: Hotbar replacements that occur when certain conditions on the current game state are true, such as PCT's filler GCD changing between Fire in Red/Aero in Green/Water in Blue. These replacements will also be applied to preset lines and imports.
    - `startOnHotbar`: Whether or not a skill should start on the hotbar (defaults to true). Set this to false if the skill is only displayed as a replacement of another skill's hotbar slot, like Paradox on BLM or Aero in Green/Water in Blue on PCT.
    - `highlightIf`: Determines if a skill should be highlighted (yellow dashed border) on the hotbar in the current game state.
- Skill game data and properties:
    - `aspect`: The aspect (Fire, Ice, Thunder, etc.) of the damage this skill applies. Pretty much only relevant for BLM.
    - `castTime`: The cast time of the ability, either a static number or a function of the current game state. If the ability in question scales off sps/sks, or can be affected by a haste buff, the value/function should explicitly reflect this. Defaults to 0 (instant cast).
    - `recastTime`: The GCD recast time of the ability, also either a static number or function. Defaults to 2.5 (not scaled to sps/sks).
    - `manaCost`: The MP cost of the ability, again either a number or function of the game state. Defaults to 0.
    - `potency`: The base, tooltip potency value of the ability. You should almost always specify this as a scalar and encode any self-buffs via `jobPotencyModifiers`, but you may specify a function of the state instead as a backdoor. If the ability's potency is affected by level sync traits, then you can pass an array of traits + the potency of the skill when that trait is active; feel free to ignore this aspect if you're just starting out. Defaults to 0.
    - `jobPotencyModifiers`: Called when the spell snapshots to determines any self-buffs that should be applied to the damage. Tinctures and party buffs are automatically captured outside of this function.
    - `applicationDelay`: The time (in seconds) between the spell's snapshot and when damage actually applies to the boss. Most values can be found in [this spreadsheet](https://docs.google.com/spreadsheets/d/1Emevsz5_oJdmkXy23hZQUXimirZQaoo5BejSzL3hZ9I/edit?gid=1868377879#gid=1868377879). Defaults to 0
    - `validateAttempt`: A predicate that determines whether or not the skill can be used in the current state.
    - `isInstantFn`: A predicate that checks whether this ability is instant cast. Defaults to always return true.
- Side effects:
    - `onConfirm`: A function that takes the job state at the skill's snapshot (slidecast) window, and modifies the state in-place. Most resource consumption/generation should be performed here.
    - `onApplication`: A function that takes the job state at the skill's damage application time, and modifies the state in-place. If you have an effect that takes place on damage application, but needs to know the state during the skill's snapshot, then you should instead modify `onConfirm` to add a call to `state.addEvent` with the application delay.

As with resource declarations, it is highly recommended that you make a helper function like `makeGCD_BLM` that calls `makeSpell`/`makeWeaponskill` with common parameters like the job and cast/recast formulae (accessible via `state.config.adjustedCastTime` and `state.config.adjustedGCD`.

`makeAbility` (used for oGCDs) functions very similarly, with the only additional parameter an extra `cooldown` argument that determines the recast of the ability, and the corresponding `ResourceType` object for the cooldown.

Be sure to make liberal use of the helper functions mentioned above in "Accessing gauge and job durations;" your life will be a lot easier for it.

## 4. Adding Display Logic
## 5. Gluing it All Together

# Testing

# Non-Code Stuff

## Maintaining a job implementation
At the time of writing, FFXIV in the Shell still only has two jobs in this codebase: BLM and PCT. The process for adding support for a new job is still very much up in the air, but we will most likely ask contributors that add new jobs to be primarily responsible for making fixes/changes for their jobs. Please keep in mind that we (the core devs behind FFXIV in the Shell) maintain this site entirely as a passion project, and we have full-time jobs and lives outside of FFXIV: we try our best to be available and respond to questions/bug reports quickly, but this project is not anybody's #1 priority. If you become a job maintainer, try your best to make these expectations clear to those users for yourself.

## In-depth game knowledge
FFXIV in the Shell does its best to faithfully replicate the combat system of FFXIV. Most logic for stuff common to all jobs (caster tax, FPS adjustments, the actor tick) is already implemented for you, but you should still know the ins and outs of whatever job you're implementing. Looking through application delay spreadsheets and the official job guide will get you a decent chunk of the way, but when adding code for a job, you'll have to consider edge-case interactions that you might never encounter in normal game play. Such cases are too numerous to count, but here are a few questions to ask yourself before you put code to text editor:
- What happens if I let a buff naturally expire without consuming it? Example: a very common PCT opti trick is to let the Aetherhues buff time out under Subtractive Palette to possibly increase the job's gauge generation by gaining a cast of Water in Blue.
- What happens if I try to click off a buff before it would time out? Some buffs (like PCT Aetherhues) actually can't be clicked off at all.
- What if there are multiple buffs that could possibly be consumed at once? Example: if a BLM has both Swiftcast and Triplecast active, Swiftcast will be consumed first. If Firestarter is also active and you try to cast Fire III, then the Firestarter buff will be consumed, and Swift/Triple left alone. Interactions like this tend to intuitively make sense, but may require some extra thought to properly encode.

You don't have to answer all of these questions right away: start things simple, and make fixes and changes iteratively. It's OK to not know everything at first (after all, that's what user bug reports are for), but you should be ready to test and verify edge case interactions.

If you ever have questions about game mechanics, try asking around in the FFXIV in the Shell dev channel, your job's channel in The Balance, or in [#battle_system_discussion](https://discord.com/channels/277897135515762698/1199477934075953242) (requires the "Battle System" role).

# Miscellaneous
## Implementing additional job features
### Level syncing and traits
### Adding on-hit effects
### Excluding your own job's buffs from the marker menu
### Preventing buffs from being clicked off
### Adding buff highlights to the timeline display
### Raising xivanalysis-style warnings
### Supporting resource overrides
## Help! I named a skill wrong and I need to fix it without breaking timelines!
## Exporting to Amarantine's Combat Simulator

# Unimplemented Game Features
The following game features are not currently supported by FFXIV in the Shell.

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
