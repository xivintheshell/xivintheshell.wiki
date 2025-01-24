This page walks you through the process of adding a new job to FFXIV in the Shell.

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

When adding a new job, the majority of your changes will occur in `Components/Jobs/JOB_NAME.tsx`, `Game/Data/Jobs/JOB_NAME.ts`, and `Game/Jobs/JOB_NAME.ts`. If you make changes to implement additional game systems/features, you will likely need to touch other files as well.

## Control Flow and Data Model
The global `controller` singleton tracks all timelines that the user has created, as well as the state of the currently-simulated timeline. For the most part, all the logic you'll need to worry about lies within the `controller.game` `GameState` object, which is responsible for the simulation state of the active timeline. This object is re-initialized whenever the active timeline is changed.

The `GameState` (`src/Game/GameState.ts`) class maintains job-specific gauge and hotbar information, most of which is defined in a job child class like `BLMState` (`src/Game/Jobs/BLM.ts`). Most importantly, the base class contains a `resources` property and a `cooldowns` property, which as you might expect, track the player's currently available resources (job gauges, ability charges, and buffs) and cooldowns. For the most part, all job-specific logic follows a very predictable structure:

1. Declare properties of job-specific resources (initial/default values, buff durations, maximum stacks)
2. Add convenience methods for accessing and manipulating these resources (example: [`PCTState::cycleAetherhues`](https://github.com/xivintheshell/xivintheshell/blob/3f517fa9e22fa07a829e6b2134b41db74a9826ab/src/Game/Jobs/PCT.ts#L125))
3. Declare properties of skills (cast time, cooldown durations, potencies, etc.) and their effects on the job's resources when executed

We'll discuss the specifics of how to do all this in code later in the document.

(TODO: add a simple diagram)

# Implementing a New Job

This section breaks down the steps for implementing a new job. We recommend that you don't try to follow the steps for every skill/interaction in your job at once, and instead pick a few simpler skills/resources and try to implement the end-to-end logic for it first, then come back and re-read the relevant sections when you turn to implementing more complex features.

## 0. Adding a New ShellJob
Open `src/Game/Data/Jobs.ts` and find the appropriate `Job` role record. Update the `ImplementationLevel` property of the job you're implementing to `"TESTING"`. This will allow it to be displayed in the job selection dropdown, with a notation that it's still being tested so players know it's a newly added job and can expect bugs and breaking updates. You can change this property to `"LIVE"` once it's fairly stable.



## 1. Downloading Assets
Assets for skill and buff icons are pulled from [xivapi](https://xivapi.com/docs/Icons). We choose to download them and serve them ourselves because the images are fairly small, and we have a sizable userbase in China that may be impacted by the Great Firewall if we serve assets from another domain ([discord discussion](https://discord.com/channels/277897135515762698/1255782490862387360/1276735130748063764)).

You will need to manually comb the icon sets to identify the appropriate icons for your job. At the time of writing (patch 7.05), skill icons are in sets [002000](https://xivapi.com/docs/Icons?set=icons002000) and [003000](https://xivapi.com/docs/Icons?set=icons003000); and buff icons in [010000](https://xivapi.com/docs/Icons?set=icons010000), [012000](https://xivapi.com/docs/Icons?set=icons012000), and [013000](https://xivapi.com/docs/Icons?set=icons013000). Skill icons for skills learned by base classes (not jobs) are found in set [000000](https://xivapi.com/docs/Icons?set=icons000000).

Stacking buffs are somewhere between [017000](https://xivapi.com/docs/Icons?set=icons017000), [018000](https://xivapi.com/docs/Icons?set=icons018000), [019000](https://xivapi.com/docs/Icons?set=icons019000), and [200000](https://xivapi.com/docs/Icons?set=icons200000). You may need to look pretty hard to find the desired ones.

You can download images manually (either via `curl`/`wget` or by right-click + download from your browser), but you'll have to write a fair amount of boilerplate to make these assets accessible to code. Instead, you should modify `scripts/download_xivapi_icons.sh` script to automatically download and organize them.

#### Skill Icons
**If you used `download_xivapi_icons.sh`, this portion was already done automatically for you.** If you did not, then create a folder under `src/Components/Asset/Skills/` with the abbreviation of your job, like [`src/Components/Asset/Skills/PCT`](https://github.com/xivintheshell/xivintheshell/tree/main/src/Components/Asset/Skills/PCT). Move your downloaded `.png` files here, and rename each with the name of the skill as it appears in game (including spaces and punctuation). **If the skill has a colon (`:`) in it, omit the colon character from the name**, since some file systems don't like it. For example, `Tengentsu's Foresight.png` is an acceptable name, but `Hissatsu: Senei.png` should be named `Hissatsu Senei.png` instead.

These assets will be semi-automatically mapped to the corresponding skill later on.

#### Buff Icons
**If you used `download_xivapi_icons.sh`, this portion was already done automatically for you.** If you did not, then create a folder under `src/Components/Asset/Buffs/` with the abbreviation of your job, like [`src/Components/Asset/Buffs/PCT`](https://github.com/xivintheshell/xivintheshell/tree/main/src/Components/Asset/Buffs/PCT). As with skills, move your downloaded `*.png` files here, and rename them according to their in-game names. If a buff has multiple stacks to it, xivapi will contain separate images for every possible number of stacks. Rename the 1-stack image to the name of the buff (e.g. `Triplecast.png`), and append the number of stacks to the end of the name for higher numbers (`Triplecast2.png` and `Triplecast3.png`); these will be semi-automatically recognized by the codebase.

## 2. Declaring Job Logic
`src/Game/` is the folder where all the game-related magic happens. Let's take a look inside.

Before you write any substantive code, you will first be declaring a metric ton of data in `src/Game/Data/Jobs/JOB_NAME.ts`, `src/Game/Common.ts` and `src/Game/Jobs/`. Well, not "metric" since Eorzea uses yalms and onzes and whatever, but you get the point.

The majority of the data a job needs to define will be housed in it's `JOB_NAME.ts` file under `src/Game/Data/Jobs`. This consists of size different `Record` objects that define the various kinds of data a job needs:
- `JOB`_ACTIONS: The actions a job can take (ie. GCDs and oGCDs)
- `JOB`_COOLDOWNS: Cooldown tracking objects for any actions that have a cooldown other than the GCD
- `JOB`_GAUGES: The job's gauge resources (ie. Polyglot, Esprit, Paint, etc.)
- `JOB`_STATUSES: The status effects the job's actions can apply (personal and party damage buffs, proc statuses, shields, damage over time effects, etc.)
- `JOB`_TRACKERS: Internal trackers to help implement job logic (Combo states, for example)
- `JOB`_TRAITS: Traits that may impact job logic (ie. traits that upgrade actions to improved versions, affect potencies, or modify cooldowns)

By convention, keys within each record should be in ALL_CAPS, with the exception of cooldowns with are prefixed with 'cd_'. These keys are how you'll refer to these data elsewhere in your job's implementation. Each object should have at least a `name` property that defines the English display name of that action, cooldown, or resource (cooldowns should be formatted as "cd_CooldownName"). The remainder of the required properties varies by data type. Take a look at other job's data and the interfaces for guidance on what to include here. Your editor's intellisense should also give you a hand.

[`src/Game/Common.ts`](https://github.com/xivintheshell/xivintheshell/blob/main/src/Game/Common.ts) contains one major remaining type declaration. Members of these enums are essentially used as type-checked lookup keys; we'll be declaring actual information (like skill effects and buff durations) later on. The delcarations for all these enums are split across the `Game/Constants` folder for readability, but you should add your declarations to these const objects so they can be accessed throughout the codebase.

_`BuffType`_: If you have any buffs that you want to have highlighted in the timeline display, then add a member to your class's `BuffType` with the appropriate name. Party-wide raid buffs are already added here. For example, BLM has `Ley Lines` and `Tincture` present, so spells snapshotted under those buffs will have colored underlines, and mousing over a skill will show that those buffs are active:

> ![image](https://github.com/user-attachments/assets/56e9a11f-ef93-4b9a-a274-46d20493a469)

To summarize: Declare the data for your job within the appropriate file in `src/Game/Data/Jobs`. Declare any buffs you want to highlight on the timeline display in the `BuffType` enum in `src/Game/Common.ts`.

### Describing Properties for Buffs and Resources
Create a file under `src/Game/Jobs/` with your job's tri-code (like [`src/Game/Jobs/PCT.ts`](https://github.com/xivintheshell/xivintheshell/blob/main/src/Game/Jobs/PCT.ts)) to get started.

We'll be making use of the `makeResource` function here:

```ts
function makeResource(
    job: ShellJob,          // The job you're writing
    rsc: ResourceKey,       // A key in the JOB STATUSES, GAUGES, or TRACKERS objects you filled out in the last step
    maxValue: number,       // The maximum value of the resource at level cap
    params: {
        default?: number,   // The amount of the resource at the start of a fight (defaults to 0)
        timeout?: number,   // The number of seconds it takes for the resource to expire after being applied (no expiration by default)
    },
)
```

Any resources declared via this function will automatically be initalized to `GameState.resources`. We strongly recommend making a helper function (like `makeBLMResource` that just calls `makeResource("BLM", ...)`) to avoid extra typing. You'll use this function for job gauge elements, buffs, and combo trackers alike; we'll determine how they're displayed to users later on.

***

#### Gauge example: Astral Soul
A BLM's Astral Soul gauge starts at 0 every time they enter a fire phase, gaining stacks when certain spells are cast.
```
makeBLMResource("ASTRAL_SOUL", 6);
```
And that's it! It's really that simple. We'll deal with the logic of manipulating this gauge when we declare skills.

***

#### Buff example: Triplecast
Using Triplecast applies a 3-stack buff to the BLM that lasts for 15.7 seconds. Although the official tooltip claims its duration to be 15 seconds, empirical measurements consistently find its duration to be longer.
```
makeBLMResource("TRIPLECAST", 3, {timeout: 15.7});
```
Once again pretty painless. Note that most in-game buffs have durations longer than that stated in the tooltip; whether or not you need to put in the effort to find the more precise value is up to you and largely depends on the buff in question.

***

#### Combo example: RDM's Melee Combos
RDM has three combo trees: the melee combo (Riposte -> Zwerchhau -> Redoublement and their enchanted variants), the finisher combo (Verholy/Verflare -> Scorch -> Resolution), and the AoE combo (Moulinets). We declare three distinct resources to track progress through each combo.

```
makeRDMResource("RDM_MELEE_COUNTER", 2, {timeout: 30});
makeRDMResource("RDM_FINISHER_COUNTER", 2, {timeout: 30});
makeRDMResource("RDM_AOE_COUNTER", 2, {timeout: 30});
```

Note that combos are treated the same as any other resource with a timeout. Though RDM's combo actions all break each other, the generic nature of this implementation helps facilitate job-specific behaviors like having multiple active combo trees, and adding on-hit effects that only occur when combo'd--we will discuss how to implement these later on.

***

### Adding Job State
Create a class that extends the abstract `GameState` class, like `BLMState`. The constructor is called once at the start of a simulation, and takes as argument a `GameConfig` object that describes the active timeline's level, spell speed, and other combat stats/simulation parameters. Don't forget to call `super(config)`, which initializes the object's `resources` and `cooldowns` states.

Also make sure to call `this.registerRecurringEvents()` at the end of the constructor to start any timers, such as the actor tick (responsible for MP/HP regen) and DoT trackers.

#### Timer-based events
Timer-based recurring events (including DoT effects) are handled by the `registerRecurringEvents` function, which _must_ be called explicitly at the end of the constructor. Typical 3-second DoT events should be described as arguments to `this.registerRecurringEvents`:
```
[
	{
		reportName: localizeResourceType("STORMBITE"),
		groupedDots: [
			{
				dotName: "STORMBITE",
				appliedBy: ["STORMBITE", "IRON_JAWS"],
			},
		],
	},
	{
		reportName: localizeResourceType("CAUSTIC_BITE"),
		groupedDots: [
			{
				dotName: "CAUSTIC_BITE",
				appliedBy: ["CAUSTIC_BITE", "IRON_JAWS"],
			},
		],
	},
]
```

For other recurring events, like a gauge that fills on a timer, override the `jobSpecificRegisterRecurringEvents function. Within this, define a function that calls `this.resources.addResourceEvent`, and set the `fnOnRsc` callback to recursively call this function. You can more or less follow the structure of BLM's `recurringPolyglotGain` function, which gains a stack of `Polyglot` every thirty seconds:
```ts
let recurringPolyglotGain = (rsc: Resource) => {
    if (this.hasEnochian()) {
        if (rsc.availableAmount() === rsc.maxValue) {
            controller.reportWarning(WarningType.PolyglotOvercap);
        }
        rsc.gain(1);
    }
    this.resources.addResourceEvent({
        rscType: "POLYGLOT",
        name: "gain polyglot if currently has enochian",
        delay: 30,
        fnOnRsc: recurringPolyglotGain
    });
};
recurringPolyglotGain(this.resources.get("POLYGLOT"));
```

#### Accessing gauges and timer durations
To access the current amount of a particular job gauge associated with `resource`, call `this.resources.get(resource).availableAmount()`. To get the duration remaining on a buff, use `this.resources.timeTillReady(resource)`.

We very very strongly recommend that you create helper functions on your job state class to describe common behavior. These can be both very simple, like [`PCTState::getHammerStacks`](https://github.com/xivintheshell/xivintheshell/blob/3f517fa9e22fa07a829e6b2134b41db74a9826ab/src/Game/Jobs/PCT.ts#L113), which determines the amount of stacks remaining on the "Hammer Time" buff, or more complex, like [`PCTState::doFiller`](https://github.com/xivintheshell/xivintheshell/blob/3f517fa9e22fa07a829e6b2134b41db74a9826ab/src/Game/Jobs/PCT.ts#L117), which determines buff consumption and gauge generation for PCT's filler spells.

Here are a few pre-defined `GameState` helper functions you may find useful:

***

```ts
function hasResourceAvailable(rscType: ResourceKey, atLeast?: number): boolean
```
Checks if `rscType` has at least `atLeast ?? 1` stacks available.

***

```ts
function enqueueResourceDrop(rscType: ResourceKey, delay?: number, toConsume?: number)
```
Starts a timer that will consume `toConsume` (or all available if unspecified) stacks of `rscType` after `delay` seconds, automatically canceling any existing timers on the resource. If `delay` is unspecified, then the method will try to determine the timeout from its `makeResource` declaration.

***

```ts
function tryConsumeResource(rscType: ResourceKey, consumeAll: boolean = false)
```
Attempts to consume a single stack of the resource, canceling its drop timer if the resource reaches 0 stacks. When `consumeAll` is set, this will instead try to consume all remaining stacks.

***

```ts
function setComboState(rscType: ResourceKey, newValue: number)
```
Attempts to set a resource representing a combo counter to the specified value, and resets its timer to 30 seconds. If `newValue` is 0, existing timers are canceled and no new timer is set.

***

## 3. Adding Skills
_Tip_: When adding a new job, don't try to add everything at once--start by picking one or two very simple skills (like a combo GCD or party buff), figure out what buffs/resources it manipulates, and then skip ahead to steps 4+5 to make sure everything is in working order.

All skills should be declared through the `makeSpell`/`makeWeaponskill` and `makeAbility`/`makeResourceAbility` functions. Let's take a look at the signature of `makeSpell`, defined in `src/Game/Skills.ts`:

```ts
type SkillAutoReplace = {
    trait: TraitKey,
    otherSkill: ActionKey,
}
type ConditionalSkillReplace<T extends GameState> = {
    newSkill: ActionKey,
    condition: (state: Readonly<T>) => boolean,
}
type ResourceCalculationFn<T> = (state: Readonly<T>) => number;
type StatePredicate<T> = (state: Readonly<T>) => boolean;
type EffectFn<T> = (state: T, node: ActionNode) => void;
type PotencyModifierFn<T> = (state: Readonly<T>) => PotencyModifier[];

function makeSpell<T extends GameState>(
    jobs: ShellJob | ShellJob[],
    name: ActionKey,
    unlockLevel: number,
    params: Partial<{
	assetPath: string;
	autoUpgrade: SkillAutoReplace;
	autoDowngrade: SkillAutoReplace;
	aspect: Aspect;
	replaceIf: ConditionalSkillReplace<T>[];
	startOnHotbar: boolean;
	highlightIf: StatePredicate<T>;
	castTime: number | ResourceCalculationFn<T>;
	recastTime: number | ResourceCalculationFn<T>;
	animationLock: number | ResourceCalculationFn<T>;
	manaCost: number | ResourceCalculationFn<T>;
	potency: number | ResourceCalculationFn<T> | Array<[TraitKey, number]>;
	jobPotencyModifiers: PotencyModifierFn<T>;
	applicationDelay: number;
	validateAttempt: StatePredicate<T>;
	isInstantFn: StatePredicate<T>;
	onExecute: EffectFn<T>;
	onConfirm: EffectFn<T>;
	onApplication: EffectFn<T>;
	secondaryCooldown?: CooldownGroupProperties;
    }>
): Spell<T> 
```
Here's a breakdown of the parameters:
- Mandatory for all skills:
    - `jobs`: The job you're currently writing, or a list of jobs if this is a role action.
    - `name`: The key of the skill.
    - `unlockLevel`: The level where this skil is first unlocked (consult the official job guide for help). This is used for level syncing; when starting out feel free to just set it to the level cap and come back to it later.
- Cosmetic hotbar display properties:
    - `assetPath`: The path to the skill's PNG icon, relative to `src/Components/Assets`. If left unspecified, this is inferred from the job and skill name (note that this is the English `name` property of the action, not the key).
    - `autoUpgrade`/`autoDowngrade`: Ability replacements when level syncing up/down, like High Fire II vs. Fire II and High Thunder vs. Thunder IV on BLM. If one of these fields is specified for a skill, the hotbar (and any line presets) will automatically replace the skill with the appropriate upgraded/downgraded version.
    - `replaceIf`: Hotbar replacements that occur when certain conditions on the current game state are true, such as PCT's filler GCD changing between Fire in Red/Aero in Green/Water in Blue. These replacements will also be applied to preset lines and imports.
    - `startOnHotbar`: Whether or not a skill should start on the hotbar (defaults to true). Set this to false if the skill is only displayed as a replacement of another skill's hotbar slot, like Paradox on BLM or Aero in Green/Water in Blue on PCT.
    - `highlightIf`: Determines if a skill should be highlighted (yellow dashed border) on the hotbar in the current game state.
- Skill game data and properties:
    - `aspect`: The aspect (Fire, Ice, Thunder, Physical, etc.) of the damage this skill applies. Pretty much only relevant for BLM.
    - `castTime`: The cast time of the ability, either a static number or a function of the current game state. This value is not automatically scaled to sps/sks or haste buffs: if the ability's recast is affected by sks/sps/haste, the value/function that is passed in must explicitly reflect this. Defaults to 0 (instant cast).
    - `recastTime`: The GCD recast time of the ability, also either a static number or function. Defaults to 2.5 (not scaled to sps/sks). Defaults to 2.5.
    - `manaCost`: The MP cost of the ability, again either a number or function of the game state. Defaults to 0.
    - `potency`: The base, tooltip potency value of the ability. You should almost always specify this as a scalar and encode any self-buffs via `jobPotencyModifiers`, but you may specify a function of the state instead as a backdoor. If the ability's potency is affected by level sync traits, then you can pass an array of traits + the potency of the skill when that trait is active; feel free to ignore this field if you're just starting out. Defaults to 0.
    - `jobPotencyModifiers`: Called when the spell snapshots to determines any self-buffs that should be applied to the damage. Tinctures and party buffs are automatically captured outside of this function.
    - `applicationDelay`: The time (in seconds) between the spell's snapshot and when damage actually applies to the boss. Most values can be found in [this spreadsheet](https://docs.google.com/spreadsheets/d/1Emevsz5_oJdmkXy23hZQUXimirZQaoo5BejSzL3hZ9I/edit?gid=1868377879#gid=1868377879). Defaults to 0
    - `validateAttempt`: A predicate that determines whether or not the skill can be used in the current state.
    - `isInstantFn`: A predicate that checks whether this ability is instant cast. Defaults to always return true.
- Additional skill side effects:
    - `onExecute`: A function that takes the job's state when the button is pressed, and modifies the state in-place. Mostly used to cancel channeled actions like DNC's Improvisation and SAM's Meditate.
    - `onConfirm`: A function that takes the job state at the skill's snapshot (slidecast) window, and modifies the state in-place. Most resource consumption/generation should be performed here.
    - `onApplication`: A function that takes the job state at the skill's damage application time, and modifies the state in-place. If you have an effect that takes place on damage application, but needs to know the state during the skill's snapshot, then you should instead modify `onConfirm` to add a call to `state.addEvent` with the application delay.
    - `secondaryCooldown`: An object describing the non-GCD cooldown of the skill, if any. For example, MCH's Drill has 2 charges that refill on a 20s cooldown, which is specified by this property.

As with resource declarations, it is highly recommended that you make a helper function like `makeGCD_BLM` that calls `makeSpell`/`makeWeaponskill` with common parameters like the job and cast/recast formulae (accessible via `state.config.adjustedCastTime` and `state.config.adjustedGCD`.

`makeAbility` (used for oGCDs) functions very similarly, with a few additional parameters. In particular, the `cooldown` argument that determines the recast of the ability, and the corresponding `CooldownKey` for the cooldown.

Be sure to make liberal use of the helper functions mentioned above in "Accessing gauge and job durations;" your life will be a lot easier for it.

_Tip_: Functions like `jobPotencyModifiers` and `validateAttempt` are always called before a skill's side effects (`onConfirm`/`onApplication`) are performed, and may possibly be called multiple times. As such, they MUST not mutate the input state.

### Should I put special logic in my `makeGCD_JOB` function, or in each skill's declaration?

Suppose you want to encode some common behavior for a job that has certain edge cases, such as spending Swiftcast to make a spell instant, but ensuring it's not consumed for spells that are inherently instant-cast. You can approach this in one of two ways:
1. Expose `isInstantFn` in your job's `makeGCD_JOB` function, and force each relevant GCD declaration to check `state.hasResource("SWIFTCAST")` and consume the Swiftcast buff on confirmation, or
2. Define `isInstantFn` entirely within `makeGCD_JOB`'s body, and add an if/else tree that checks the `ActionKey` and relevant resources.

All three implemented casters (BLM, RDM, PCT) pick the second option because it requires less code to be written; the behavior of BLM's Triplecast and RDM's Dualcast are also declared entirely within their respective `makeGCD_JOB` functions. Take this excerpt from `makeSpell_RDM`, which handles several pieces of logic on spell confirmation:

```ts
const onConfirm: EffectFn<RDMState> = combineEffects(
    (state) => state.processManafic(),
    // onConfirm must be checked before acceleration is consumed
    // to make sure procs are properly gained
    params.onConfirm ?? NO_EFFECT,
    (state) => state.processDualcastAndInstants(name),
    (state) => state.processComboStatus(name),
);
```

The `combineEffects` helper function causes all the listed transition functions to be performed in sequence.
1. We check whether the GCD should consume any stacks of Manafication (a stacking buff that is reduced every time a GCD is performed),
2. We perform any skill-specific side effects,
3. We check whether the spell consumed Acceleration/Swiftcast/Dualcast, and if it should in turn generate a Dualcast proc
4. We check whether to progress any combo counters if this spell was a melee combo finisher.

**Note that the effects are applied in order--these functions can, will, and should mutate state, so you should be very careful with ordering if you need to check buffs or resources within logic.**

The tradeoff with this approach is that the logic becomes a little harder to read; if you (or somebody else) need to figure out where the Swift/Triple/Dualcast buffs are being consumed, you need to check both the individual skill declaration as well as the common helper function. Whether the gain of brevity is worth the loss of legibility is for you to decide.

### Example: Adding Combos

As mentioned earlier, combo logic is not explicitly encoded inside the skill constructors. Instead, combo counters are treated as generic resources with 30-second timers.

Combo actions usually have increased potency if performed as a combo. This can be effectively captured within your job's `makeGCD_JOB` helper function by adding an extra parameter, like this example for implementing RDM's melee combo (abridged for readability):

```ts
class RDMState extends GameState {
    // ... rest of class omitted
    processComboStatus(skill: ActionKey) {
        const meleeComboCounter = this.resources.get("RDM_MELEE_COUNTER").availableAmount();
        // 3-element array of melee, finisher, aoe
        let counters: number[];
        if (skill === "ENCHANTED_RIPOSTE") {
            // First combo tree: Riposte -> Zwerchhau -> Redoublement
            counters = [1, 0, 0];
        } else if (skill === "ENCHANTED_ZWERCHHAU") {
            // If the skill was not combo'd, then keep the combo counter at 0
            counters = [meleeComboCounter === 1 ? 2: 0, 0, 0];
        } else if (skill === "ENCHANTED_REDOUBLEMENT") {
            counters = [0, 0, 0];
        } else if (skill === "VERHOLY" || skill === "VERFLARE") {
            // Second combo tree: Verholy/Verflare -> Scorch -> Resolution
            counters = [0, 1, 0];
        } else if (skill === "SCORCH") {
            counters = [0, 2, 0];
        } else if (skill === "RESOLUTION") {
            counters = [0, 0, 0];
        } else if (skill === "ENCHANTED_MOULINET") {
            // Third combo tree: Moulinet -> Moulinet Deux -> Molinet Trois
            counters = [0, 0, 1];
        } else if (skill === "ENCHANTED_MOULINET_II") {
            // no need to check aoe combo status (was already validated before skill usage)
            counters = [0, 0, 2];
        } else if (skill === "ENCHANTED_MOULINET_III") {
            counters = [0, 0, 0];
        } else {
            // Non-combo abilities should cancel all combos
            counters = [0, 0, 0]
        }
        if (skill === "ENCHANTED_REPRISE") {
            // Enchanted Reprise does not touch existing combo timers
            // Otherwise, advance the newly computed combo counters
            this.setComboState("RDM_MELEE_COUNTER", counters[0]);
            this.setComboState("RDM_FINISHER_COUNTER", counters[1]);
            this.setComboState("RDM_AOE_COUNTER", counters[2]);
        }
    }
    // ... rest of class omitted
}

const makeMeleeGCD = (name: ActionKey, unlockLevel: number, params: {
    potency: number | Array<[TraitKey, number]>,
    combo?: {
        potency: number | Array<[TraitKey, number]>,
        resource: ResourceKey,
        resourceValue: number,
    },
    ... // etc.
}): Weaponskill<RDMState> => {
    // Un-enchanted melee hits are not magic damage
    const isPhysical = !name.toString().startsWith("ENCHANTED");
    const onConfirm: EffectFn<RDMState> = combineEffects(
        (state) => state.processManafic(),
        params.onConfirm ?? NO_EFFECT,
        (state) => state.processComboStatus(name),
    );
    return makeWeaponskill(ShellJob.RDM, name, unlockLevel, {
        ...params,
        aspect: isPhysical ? Aspect.Physical : undefined,
        onConfirm: onConfirm,
        jobPotencyModifiers: (state) => {
            const mods: PotencyModifier[] = [];
            if (params.combo && state.resources.get(params.combo.resource).availableAmount() === params.combo.resourceValue) {
                mods.push(makeComboModifier(getBasePotency(state, params.combo.potency) - getBasePotency(state, params.potency)));
            }
            if (!isPhysical) {
                if (state.hasResourceAvailable("EMBOLDEN")) {
                    mods.push(Modifiers.EmboldenMagic);
                }
                if (state.hasResourceAvailable("MANAFICATION")) {
                    mods.push(Modifiers.Manafication);
                }
            }
            return mods;
        },
    });
}
```

The `jobPotencyModifiers` checks that the initial combo state matches the proscribed `resourceValue`, and upgrades the potency of the attack if so. The `getBasePotency` helper function determines the actual potency at that level when given a scalar or array of trait-potency pairs as argument. The `makeComboModifier` function then creates an additive potency modifier (always applied before any multiplicative buffs) that displays in the damage table.

![image](https://github.com/user-attachments/assets/16e28040-4f37-4443-9ec8-494e42fdebc0)

Meanwhile, the `processComboStatus` function defines the mutually exclusive nature of RDM combos: RDM has three combo lines (single-target melee, combo finisher, and AoE) and performing any action in one combo set always resets the counters of the others to 0. Other jobs that can have multiple active combos can handle this differently.

To encode any effects that occur from a combo'd action, you can check the value of the appropriate combo counter in the skill's `onConfirm`. RDM has no such effects, but if it did, they would have to be applied before `processComboStatus` is called to ensure the state of the combo counters is checked before they're advanced.

## 4. Adding Display Logic
### Colors
`src/Components/ColorTheme.tsx` contains hex strings declaring colors for various UI elements throughout the site, including job-specific resources. Declare a new type for your job (like `RDMResourceColors`), add a new member to `JobAccentColors`, and add a new field for your job to the `ThemeColors` type.

XIV in the Shell supports both a light and a dark mode, so you will need to pick colors for each. Modify the objects returned by `getCurrentThemeColors` with the fields you just added. To start out, consider copying existing colors from other job resources.

When finalizing color choices, try to pick colors that resemble the corresponding gauge in-game. Also look at the color in both dark and light modes to ensure they contrast well, and do not become confused with other display elements.

### Buffs, Debuffs, and Job Gauge
Create a file under `src/Components/Jobs` with your job's tri-code, like `src/Components/Jobs/RDM.tsx`. This file will determine which buff/debuff icon assets to import, and how your job's gauge and resources are displayed.

At the top of the file, declare a list of `ResourceType` buffs/debuffs for which you need icon images, and call `registerBuffIcon` on each member. If a buff's image has more than 1 stack, append the number as a string to the relevant `ResourceType`.

At the top of the file, add the following code snippet to register all of your jobs status effect icons, replacing `JOB` with the tri-code of the job you're implementing:

```ts
(Object.keys(JOB_STATUSES) as JOBResourceKey[]).forEach((buff) =>
    registerBuffIcon(buff, `JOB/${RESOURCES[buff].name}.png`),
);
```

Now, for the meat and bones: declare a class `JOBStatusPropsGenerator extends StatusPropsGenerator<JOBState>`. This will be responsible for determining how buffs, debuffs, and the job gauge is displayed. This class requires you to implement three functions: `jobSpecificOtherTargetedBuffViewProps`, `jobSpecificSelfTargetedBuffViewProps`, and `jobSpecificResourceViewProps`; each function returns an array of objects that determine how to render the resources of `this.state`. Let's look in more detail at the types returned by these functions:

- `BuffProp[]`: For the specified `ResourceKey`, displays the number of current stacks and time remaining. If the buff is indefinite and does not expire on a timer, leave `timeRemaining` undefined. Use `this.state.resources.get(rscType).availableAmount()` to determine remaining stacks, and `this.state.resources.timeTillReady(rscType)` to determine remaining duration.
- `ResourceDisplayProps[]`: Displays job gauge elements. XIV in the Shell provides a few pre-defined types of gauges:
    - `ResourceBarProps`: A continuous-appearing bar that fills from left to right.
    - `ResourceCounterProps`: A counter that fills in a circle for each available stack of a resource, with empty circles representing remaining stacks to be gained.
    - `ResourceTextProps`: A simple text display. Avoid this when possible, as it will require additional localization work.

_Tip_: You do not need to add buffs for general actions (notably Sprint, Tincture, and buffs from role actions)--these are added automatically for you.

## 5. Gluing it All Together
Now, to make all your hard work actually show up. Go back to your `src/Game/Jobs/JOB.ts` file and add the following snippet to specify the `StatusPropsGenerator` class you just created as the generator for your job:

```ts
override get statusPropsGenerator(): StatusPropsGenerator<JOBState> {
    return new JOBStatusPropsGenerator(this);
}
```

Finally, open `src/Game/Data/index.ts` and add a new case to the switch statement in `getGameState` to return your job's `JOBState` class when `config.job` is set to your job.

If all went well, everything should work, congrats! If things did not go well, things won't work! If you encounter an error you can't track down, feel free to ask in our [support thread](https://discord.com/channels/277897135515762698/1308820073976168448) in the Balance (you'll need the "Misc. Support" role).

## 6. I Hope You Have More Glue

XIV in the Shell is an evolving codebase, and while most skill/resource declarations are, for lack of a better word, very declarative, some features still require digging into some darker corners of the codebase. This section covers some of these loose ends not yet tied up, as of writing (early 7.1)--either they're too complicated to easily refactor, or used too infrequently to justify the effort. If you have suggestions on how to implement these, feel free to raise them or make a PR.

### The Damage Table
The damage table (`src/Components/DamageStatistics.tsx` and `src/Controller/DamageStatistics.ts`) displays a list of skill applications, their potencies, and any associated damage modifiers. Rendering logic for the displayed modifiers must explicitly be added to `buffName` (which controls the text that displays when hovering the potency breakdown tooltip) and `BuffTag` (which controls the colored abbreviations shown after a skill name).

If you wish to exclude any potency modifiers from display (e.g. BLM's Enochian tag is not shown because Astral Fire/Umbral Ice imply its presence), then modify the `expandNode` function in `src/Controller/DamageStatistics.ts` to prevent the specified buffs from being added to the `displayedModifiers` array.

### Buffs in the Timeline
Buff highlights in the timeline window (the little rectangles displayed below ability icons) are not controlled by potency modifiers. Instead, they're determined by the `BuffType` class, and must be explicitly defined by overriding `GameState::jobSpecificAddDamageBuffCovers` and `GameState::jobSpecificAddSpeedBuffCovers`. Here's the example definitoin of these functions from `PCTState`:

```ts
override jobSpecificAddDamageBuffCovers(node: ActionNode, _skill: Skill<PlayerState>): void {
	if (this.hasResourceAvailable("STARRY_MUSE")) {
		node.addBuff(BuffType.StarryMuse);
	}
}

override jobSpecificAddSpeedBuffCovers(node: ActionNode, skill: Skill<PlayerState>): void {
	if (
		this.hasResourceAvailable("INSPIRATION") &&
		HYPERPHANTASIA_SKILLS.includes(skill.name)
	) {
		node.addBuff(BuffType.Hyperphantasia);
	}
}
```

We cannot directly use potency modifiers for all buffs because cast time reductions like Ley Lines/Hyperphantasia are not included, and some potency buffs may not be significant enough to merit an underline in the timeline. In the future, we may look to refactor this system to allow declarations similar to `jobPotencyModifiers`.

To render the rectangles for these buffs, you will also need to modify the `drawSkills` function in `src/Components/TimelineCanvas.tsx`. Add your `BuffType` object to the `coverInfo` map, and specify the color of the square and whether to show the buff's icon when mousing over the skill on the timeline.

## 7. Summary of Files Changed
At the end of it all, a PR for a fully-supported job (including level sync, which we haven't really covered in this section) should touch at least the following files:

```
└── src
    ├── Components
    │   ├── Asset
    │   │   ├── Buffs
    │   │   │   ├── $YOUR_JOB
    │   │   │   │   └── (a bunch of png files)
    │   │   │   └── Role (if you added role actions)
    │   │   │       └── (a bunch of png files)
    │   │   └── Skills
    │   │       ├── $YOUR_JOB
    │   │       │   └── (a bunch of png files)
    │   │       └── Role (if you added role actions)
    │   │           └── (a bunch of png files)
    │   ├── ColorTheme.tsx
    │   ├── DamageStatistics.tsx
    │   ├── Jobs
    │   │   └── $YOUR_JOB.tsx
    │   ├── StatusDisplay.tsx
    │   └── TimelineCanvas.tsx
    ├── Controller
    │   ├── Common.ts
    │   └── Controller.ts
    └── Game
        ├── Data
        │   ├── index.ts
        │   └── Jobs
        │       └── $YOUR_JOB.ts
        └── Jobs
            └── $YOUR_JOB.ts
```

# Testing

## Automated
XIV in the Shell runs only minimal UI tests in `sanity.test.js`. Most interactions should be tested manually.

`src/__test__/*Rotations.test.ts` check the potency and state changes effected by performing a specified sequence of actions. Check these files for examples.

When verifying damage, we do not test specific potency numbers, instead only checking the displayed modifiers. This is because exact potency values are liable to change between patches--looking at you, ye olde Enochian % knob. Tests for potency modifiers are easier to maintain, and give us most of the information we need.

## Manual
When adding a new job, make sure to manually hit buttons, and ensure that you can at least peform your job's opener and basic rotation accurately. Also make sure that gauges and buffs have their expected values displayed properly.

I (shanzhe) keep around a corpus of test timeline files, some solicited from users, and some constructed myself. These cover a wide spread of optimization use cases, and help ensure that user timelines are not broken between updates. I manually check their integrity by loading files to my local build of the site and ensuring there are no crashes, and in some cases, I eyeball the entries in the potency tables side-by-side with the same table generated from the live site to make sure nothing has changed. Some timelines are OK to share (particularly if they were posted publicly in Discord), but some are sent in confidence--if you received a timeline via private communication, make sure you have a user's permission before sharing it with others.

In the future, we will look into adding tests that automatically load timelines to ensure they don't cause errors.

### Useful things to manually test for a new job
- Completing your job's opener at level cap
- Setting stats/gear export in the job config
- Doing things at lower level syncs
- Setting initial resource overrides
- Potency modifiers actually show up as expected
- Letting buffs naturally expire
- Overwriting buffs
- Saving/loading presets
- Saving/loading timelines
- Potency calculations from party buffs

# Non-Code Stuff

## Knowing your job
FFXIV in the Shell does its best to faithfully replicate the combat system of FFXIV. Most logic for stuff common to all jobs (caster tax, FPS adjustments, the actor tick) is already implemented for you, but you should still know the ins and outs of whatever job you're implementing. Looking through application delay spreadsheets and the official job guide will get you a decent chunk of the way, but when adding code for a job, you'll have to consider edge-case interactions that you might never encounter in normal game play. Such cases are too numerous to count, but here are a few questions to ask yourself before you put code to text editor:
- What happens if I let a buff naturally expire without consuming it? Example: a very common PCT opti trick is to let the Aetherhues buff time out under Subtractive Palette to possibly increase the job's gauge generation by gaining a cast of Water in Blue.
- What happens if I try to click off a buff before it would time out? Some buffs (like PCT Aetherhues) actually can't be clicked off at all.
- What if there are multiple buffs that could possibly be consumed at once? Example: if a BLM has both Swiftcast and Triplecast active, Swiftcast will be consumed first. If Firestarter is also active and you try to cast Fire III, then the Firestarter buff will be consumed, and Swift/Triple left alone. Interactions like this tend to intuitively make sense, but may require some extra thought to properly encode.

You don't have to answer all of these questions right away: start things simple, and make fixes and changes iteratively. It's OK to not know everything at first (after all, that's what user bug reports are for), but you should be ready to test and verify edge case interactions.

If you ever have questions about game mechanics, try asking around in the FFXIV in the Shell dev channel, your job's channel in The Balance, or in [#battle_system_discussion](https://discord.com/channels/277897135515762698/1199477934075953242) (requires the "Battle System" role). Also see the [External Resources](https://github.com/xivintheshell/xivintheshell/wiki/External-Resources) page on our wiki for other helpful documents and projects.

## Maintaining a job implementation
FFXIV in the Shell doesn't have any sort of SLA or formal contributor agreement, and in general we expect contributors that add new jobs to be primarily responsible for making fixes/changes for their jobs. Please keep in mind that we (the core devs behind FFXIV in the Shell) maintain this site entirely as a passion project, and we have full-time jobs and lives outside of FFXIV: we try our best to be available and respond to questions/bug reports quickly, but this project is not anybody's #1 priority. If you become a job maintainer, try your best to make these expectations clear to those users for yourself.

As mentioned earlier, we highly recommend leaving the `ImplementationLevel` of your job as `"TESTING"` for at least a week so you can iron out bugs. Like any other software, no code survives first contact with real users. Please direct users to our [support channel](https://discord.com/channels/277897135515762698/1307922201726685236) in The Balance for centralized bug reports.

# Miscellaneous
## Implementing additional job features
### Level syncing and traits
The `potency` field of the `useSpell`/`useWeaponskill`/`useAbility` skill constructors can take an array of `[TraitKey, number]` pairs, used to denote potency values after the corresponding trait is applied. The simulation loop automatically determines the correct potency value given the level of the simulated config. As an emergency escape hatch, you can also specify potency as a function of the current game state, though this should be avoided for readability.

### Animation locks
The default animation lock for all actions is configurable by users, and set to 0.7s by default. You can customize the animation lock for specific skills with the `animationLock` parameter, though this value cannot be changed by users.

Gap closers are hard-coded to have an animation lock of 0.8s, defined by the `MOVEMENT_SKILL_ANIMATION_LOCK` constant.

Certain actions like PCT's Tempera Coat and SAM's Tengentsu have effects when a shield is broken by external damage, which we model as a special "pop" action. These are assigned the arbitrarily small animation lock of 0.01s, which is defined in `FAKE_SKILL_ANIMATION_LOCK`.

### On-hit effects
On-hit effects can be added via the `onApplication` handle of skill constructors, which reads the state _at time of application_. If you need to snapshot the state at time of cast confirmation, but perform the action at damage application, then perform a call to `state.resources.addResourceEvent` with the application delay within `onConfirm` instead.

### Positionals
Users can toggle whether skills will trigger flank/rear positional bonuses by toggling a pair of always-present buffs in the skill window.

As with combo status, positionals are not given any special treatment in a skill definition, and use the generic potency modifier system. Use the helper `makePositionalModifier` and `makeComboModifier` functions to create these modifier objects.

For example, SAM implements positional potencies with the extra `positional` argument in the `makeGCD_SAM` constructor:
```
positional?: {
	potency: number | Array<[TraitKey, number]>;
	comboPotency: number | Array<[TraitKey, number]>;
	location: "flank" | "rear";
};
```

This is accessed as follows in the `jobPotencyModifiers` function:
```
const jobPotencyModifiers = (state: Readonly<SAMState>) => {
	const mods: PotencyModifier[] = state.hasResourceAvailable("FUGETSU")
		? [state.getFugetsuModifier()]
		: [];
	if (params.jobPotencyModifiers) {
		mods.push(...params.jobPotencyModifiers(state));
	}
	const hitPositional =
		params.positional &&
		(state.hasResourceAvailable("TRUE_NORTH") ||
			(params.positional.location === "flank" &&
				state.hasResourceAvailable("FLANK_POSITIONAL")) ||
			(params.positional.location === "rear" &&
				state.hasResourceAvailable("REAR_POSITIONAL")));
	if (params.combo && state.checkCombo(params.combo.resource)) {
		mods.push(
			makeComboModifier(
				getBasePotency(state, params.combo.potency) -
					getBasePotency(state, params.basePotency),
			),
		);
		// typescript isn't smart enough to elide the null check
		if (params.positional && hitPositional) {
			mods.push(
				makePositionalModifier(
					getBasePotency(state, params.positional.comboPotency) -
						getBasePotency(state, params.combo.potency),
				),
			);
		}
	} else if (params.positional && hitPositional) {
		mods.push(
			makePositionalModifier(
				getBasePotency(state, params.positional.potency) -
					getBasePotency(state, params.basePotency),
			),
		);
	}
	return mods;
};
```

### Abilities that require being in combat
Certain abilities (like PCT's Starry Muse and Striking Muse, and RDM's Manafication) require being in combat to use. To model this, the `InCombat` resource starts set to 0, and is automatically set to 1 when the first damage application event of the timeline occurs.

If you want to let users to double-click the skill to execute as soon as a damage event occurs, specify the `requiresCombat` parameter in the `makeAbility` constructor. Setting this flag also automatically checks the status of the `InCombat` resource when `validateAttempt` is called.

### Auto-crit/DH
Setting the `critBonus`/`dhBonus` of a modifier to 1 will automatically adjust the potency calculation formula to account for the increased damage dealt by auto-crit and auto-direct hit abilities.

### Help! I named a skill wrong and I need to fix it without breaking existing timelines!
Who would do such a thing? Definitely not shanzhe, who had "Thunder in Magenta" as "Thunder In Magenta" (capitalized "In") for several weeks before fixing it.

Enter the `getNormalizedSkillName` function in `src/Game/Skills.ts`. This reads a string as argument, and converts it to the appropriate `SkillName` enum value. If you made a typo, add an if-statement to match the original (incorrect) value, and return the correct updated one if the branch is hit.

## Display customization
### Localization
XIV in the Shell supports English and Simplified Chinese translations, with a Japanese translation in progress.

It is perfectly acceptable to start an implementation with display elements exclusively in English (or whatever language(s) you're familiar with), and ask for localization help later on. However, you should ensure that all frontend display elements that may require localization are wrapped in the `localize` function to make it easier to identify which elements may require localization in the future.

### Dynamically changing the favicon
__Note: This should now be done for all jobs from Dawntrail and prior expansions. Leaving this info here when we get a new expansion so we remember how we got these icons.__

The favicon and site title change to match the job of the currently active timeline. This is accomplished by the `setJob` function in `src/Components/Main.tsx`; just download an image from the xivapi [classjob-icons](https://github.com/xivapi/classjob-icons) repository, convert it to a favicon, and then modify the if-else tree.

To convert a PNG to a favicon, run the following ImageMagick command ([StackOverflow post](https://stackoverflow.com/questions/3185677/converting-gifs-pngs-and-jpgs-to-ico-files-using-imagemagick)):

```
convert -background transparent "MY_ICON.png" -define icon:auto-resize=16,24,32,48,64,72,96,128,256 "MY_ICON.ico"
```

### Excluding your own job's buffs from the marker menu
Though it is possible to have two identical raid buff jobs in the same party, we have not tested the interaction between manually added "Buff" timeline markers and a skill usage that applies that same buff (e.g. adding "Starry Muse" from the markers menu and then casting Starry Muse as a PCT). To prevent potential confusion, we choose to exclude any buffs provided by the active class from the buff marker dropdown.

To do this for your class, modify `TimelineMarkers::render` in `src/Components/TimelineMarkers.tsx`. An if-statement checks the active job and prevents its own buffs from populating the dropdown.

```tsx
let buffCollection: JSX.Element[] = [];
buffInfos.forEach(info => {
    // prevent starry from being selectable if we're the pictomancer
    const activeJob = controller.getActiveJob();
    if (!(activeJob === "PCT" && info.name === BuffType.StarryMuse)
        && !(activeJob === ShellJob.RDM && info.name === BuffType.Embolden)
    ) {
        buffCollection.push(<option key={info.name} value={info.name}>{localizeBuffType(info.name)}</option>)
    }
});
```

### Preventing buffs from being clicked off
Users can click on a buff's icon to disable it, as they can in game. Some buffs (especially area buffs like Ley Lines) are toggleable, and instead of disappearing, are greyed out and can be reactivated by clicking its icon again.

This behavior is controlled in `GameState::requestToggleBuff` in `src/Game/GameState.ts`. If your buff cannot be clicked off in-game, or if the buff should be toggled, you can indicate this by setting the `mayNotBeCanceled` or `mayBeToggled` properties in the `JOB_STATUSES` data definition. If there is special behavior for your buff, like for SAM's Meditate, follow the examples of existing buffs and add your `ResourceKey` to the relevant if-statement.

## Other XIV in the Shell features
### Raising xivanalysis-style warnings
XIV in the Shell displays warnings in the timeline in the form of small yellow ! triangles, which display more detailed information when hovered. These should be raised from a skill's `onConfirm`/`onApplication` via `controller.reportWarning` when an undesirable state change (e.g. gauge overcap, buff drop) occurs.

Avoid raising warnings for actions that already fail loudly. For example, if a cast is canceled the users will already see an error, and there is no need to warn them again.

In general, the warnings we raise should be more conservative than those provided by xivanalysis. If you can imagine edge-case behaviors like deliberate buff timeouts or combo breaks being used in optimization, then avoid warning for these cases. Instead, raise warnings for actions that are almost certainly unintentional.

For example, PCT raises a warning for paint gauge overcap because it takes 3 GCDs to generate a single increase in the gauge, and there are almost always better GCDs to perform in a scenario where you would have overcapped. By contrast, RDM does _not_ warn when the white/black mana gauges are overcapped, as gauge is generated in small-ish increments every GCD, and some slight overcap can be expected in a planned fight.

### Supporting resource overrides
Most resource overrides are generated for free with a resource's declaration. However, if buffs are related to each other in some way (e.g. BLM's Astral Fire/Umbral Ice are mutually exclusive), then some extra work is necessary to prevent users from breaking invariants related to these resources.

This validation logic is handled in `Config::#resourceOverridesAreValid` in `src/Components/PlaybackControl.tsx`. If a specified set of overrides is invalid, raise a `window.alert` from this function and return `false`.

### etro.gg/xivgear.app Gearset Import
XIV in the Shell supports importing combat stats from etro.gg and xivgear.app. All logic should work out of the box, but make sure gearsets for your job can be imported.

### Exporting to Amarantine's Combat Simulator
XIV in the Shell supports export to [Amarantine's Combat Simulator](https://github.com/Amarantine-xiv/Amas-FF14-Combat-Sim_source/), an open-source DPS simulator used by speeds and optimization groups to calculate distributions for damage and kill times. We provide our own [Google Colab notebook](https://colab.research.google.com/github/zqsz-xiv/xivintheshell-ama-sim-notebook/blob/main/in_the_shell_with_ama_sim.ipynb) to use with the simulator.

All of the timeline's actions and buff markers are automatically exported in the appropriate format, but some additional work may be necessary to match the exact schema expected by the simulator. Moreover, the sim does not support skills like Surecast and Sprint with no damage-related effects, so you may need to filter out such skills in the export process.

Exporting is performed by `Controller::getAmaSimCsv` in `src/Controller/Controller.ts`, which includes logic for skill renaming, filtering, and buff applications. You may need to manually test running a timeline through the simulator to determine which skills are valid.

# Unimplemented Game Features
The following game features are not currently supported by FFXIV in the Shell.

<table>
<thead><tr>
<th>Feature</th>
<th>Implementation Difficulty</th>
</tr></thead>
<tbody>
<tr><td>Pet potencies</td> <td>Requires rewriting math, and some pets (like Living Shadow) use different racial bonuses and stuff. MCH's implementation used a relatively naive 89% multiplier on the stated potency, but we may want to be more detailed for other jobs.</td></tr>
<tr><td>"Channeled" moves like NIN's TCJ</td> <td>Probably not too hard. And not relevant for NIN anymore!</td></tr>
<tr><td>Auto-attacks</td> <td>Requires figuring out a fair bit of math, and adding the ability to specify engage/disengage times.</td></tr>
</tbody>
</table>

## Evaluation of Unimplemented Jobs
My (shanzhe's) quick, vibes-based evaluation of how hard it would be to implement other jobs in the Shell. I have all jobs at level cap but I really only play casters, tanks, and healers, so take these with a grain of salt.
- DRK: Fray is a pet and has weird modifiers; Salted Earth needs to be modeled as a DoT (This last should be accommodated by the core DoT handling now)
- PLD: straightforward unless we want to model oath gauge
- All healers: easy, unless we want to be accurate about SCH pet jank
  - Akairyu's note: Healing potencies in addition to damage potencies is turning out to be a headache. Might be better to wait on any others of these until I have Sage done...
- DRG: easy
- MNK: easy, except for chakra generation under brotherhood (could just assume nothing is generated by party members, or add an RNG to simulate it)
- NIN: easy except for pet potency, mudras might need some special handling since we don't account for "non-spell/weaponskill abilities that roll the GCD" currently (Akairyu - can start from the Dance Step actions in DNC and go from there, they should be somewhat similar)
- VPR: easy
- SMN: easy except for pet potencies, which i don't want to think about
- BLU: don't wanna think about it
- FSH: maybe
