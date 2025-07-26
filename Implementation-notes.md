Here are some implementation details that may not be obvious from job descriptions.

We try our best to make the jobs match their in-game behaviors, but if you believe something is implemented wrong, please let us know.

# BLM

[DT] Ice spells seem to grant MP when they land on target(s), aka skillApplicationDelay seconds after snapshot. See [this screen recording](https://drive.google.com/file/d/1fnjBoXlbIQR1StFlfrwH6eQYE90rV1V5/view?usp=drive_link). Note that Umbral Soul also has ~0.633s skill application delay.

[DT] Manafont now has a much shorter (~0.2s) skill application delay compared to in EW. In fact only MP regen from Manafont has this delay; all other effects seem instant.

[DT] I re-measured some buff timings from [screen recordings](https://drive.google.com/drive/folders/1Jp6UEGRLlruERpyQ9CuEMXFsOaVixx48?usp=drive_link). Lmk if you have something more exact.

Galahad found that slidecast window size is linear with respect to cast time. I made a [script](https://github.com/miyehn/ffxiv-blm-rotation/tree/main/scripts), parsed a few logs and confirmed this. Albeit the slope is tiny (~0.02) so I'm just using 0.5s here for simplicity.
Astral fire / umbral ice refresh happens at slidecast timing (0.5s before cast finishes)

Thanks to Galahad and Blink, skill application delays (see the last function argument [here](https://github.com/miyehn/ffxiv-blm-rotation/blob/main/src/Game/Skills.ts#L48)) should be pretty accurate now: looking at the logs, the ones for spells are between "prepare XX" to actual damage, the others from between "casts XX" to whatever the effect is (mostly buff apply/refresh times). Please contact me if you know how to measure the rest of missing data.

Lucid dreaming and thunder ticks have independent tick timers. They each have a random time offset relative to MP ticks. See Config section for the current offsets. For lucid dreaming, the earliest first tick time is 0.623s after you press the skill button. It ticks 7 times.

7/29/24 cast time precision update: Unlike GCDs with 2 digits of precision, cast times are now updated to use 3 digits of precision, because it matches with the game more closely. Here is an [updated full SPS chart](https://docs.google.com/spreadsheets/d/18IN-ygAXd2zCR1A3umV3efYcy8xz6O3f/edit?usp=sharing&ouid=104672178485330237849&rtpof=true&sd=true). I also [spammed some spells](https://docs.google.com/spreadsheets/d/1d_oPA34tZ-ZOxZSMI6JQDssLiXHUIVv6qmvMTFzoqL8/edit?usp=sharing) and the results are in line with this chart. If you would like to learn more, here it is: [writeup by 米露可丝沐希@延夏 et al. translated to English by shanzhe](https://docs.google.com/document/d/1zxUd7vFfs24cGteOeCnEsoCzfDxIvKNROIvDUqG-6no/pub). More resources (in Chinese): [some tests results and steps to reproduce](https://miyehn.me/ffxiv-blm-rotation/misc/%E5%85%B3%E4%BA%8E%E8%AF%BB%E6%9D%A1%E6%8A%80%E8%83%BD%E4%B8%8E%E7%9E%AC%E5%8F%91%E6%8A%80%E8%83%BD%E5%8F%96%E6%95%B4%E7%B2%BE%E5%BA%A6%E7%9A%84%E7%8C%9C%E6%83%B3%E4%B8%8E%E5%AE%9E%E9%AA%8C.pdf).

8/23/24 FPS tax: the previous "caster tax" config is now replaced by 0.1s + FPS tax, which is also explained in the above writeup. [Linking here again](https://docs.google.com/document/d/1zxUd7vFfs24cGteOeCnEsoCzfDxIvKNROIvDUqG-6no/pub).

# DNC

Party member esprit generation has been a thorn in my (Akairyu) side since I started writing xivanalysis support for it back at the start of Shadowbringers. The latest theorycrafting on it shows that the chance of generating the ten esprit per party member GCD normalizes roughly to 20% per 2.5s GCD. Rather than try to code some recurring event (which now that I'm writing this, might become what gets done later), this simulation just checks for the presence of the Technical Finish and/or Dance Partner Esprit buffs when the player executes a damaging weaponskill, and grants the appropriate amount of Esprit based on the set Proc mode (RNG grants it 20% of the time per simulated party member, Always and Never do exactly what they sound like they do).

If you're planning for a fight with a smaller number of party members (such as for Criterions), you can set a resource override for the PartySize to make sure the Technical Finish granted Esprit remains within an the approximate levels as they should for that fight.

# MCH

Queen's punches and Wildfire are both treated as pseudo DoT effects for the purposes of this simulation. Both have variable potencies per "dot tick" (Arm Punch vs. a finisher, or the number of weaponskills landed during Wildfire) and have differing snapshot rules, so they aren't coded exactly like Thunder or Higanbana, but they follow some of the same logic. Wildfire also has the distinction of being unable to crit or direct hit, which isn't typical of other DoT effects. Bioblaster follows the standard pattern for DoT handling in other jobs, for whatever situations actually call for it in fights worth planning for.

# SMN

Despite being the simplest job to pilot in-game, SMN is not the simplest job to model because of the menace of FFXIV's pet AI. Pet weirdness is split into three categories:
1. Pet potency modifiers

From the Balance's ["Summary of known pet scaling" sheet](https://docs.google.com/spreadsheets/d/1Yt7Px7VHuKG1eJR9CRKs3RpvcR5IZKAAA3xjekvv0LY/edit?gid=0#gid=0):
> Pets use regular damage and healing formulas but with different parameters than the player character. They do not receive party bonus, They copy main stat gains the player receives from gear and potions but have their own base main stat.

In short, damaging actions performed by pets (primal/egi summons, demi auto-attacks, and enkindles) deal damage lower than their tooltip potency would imply. Per the spreadsheet, with the full 5% party bonus, SMN's pet actions do about 80% of the listed potency. This is reflected in our codebase with the `Modifiers.SmnPet` constant.

2. Summon attacks

When a primal "summon" ability is used, the relevant primal/egi will appear, cast a damaging spell on the boss, and leave. Until it leaves the field, the player is locked out of other "summon" actions, as well as Radiant Aegis (which is cast by the carbuncle). These lockouts vary slightly in duration (and at lvl 80 and below can be affected by the player's distance to the boss); we choose to use averaged values instead ([source](https://discord.com/channels/277897135515762698/277968477233479680/1332867750640750602)).

Summoning a primal involves three different delays:
1. Player presses the button, and the primal takes the field after some delay (`SUMMON_DELAYS` map in code)
2. Pet deals damage to the target(s) (`PET_APPLICATION_DELAYS`)
3. Pet leaves the field and player can act again (`PET_LOCK_DURATIONS`)

In xivintheshell, (1) and (3) are enqueued simultaneously when the corresponding button is pressed, and (2) is enqueued once the summon delay has elapsed. These abilities generate special potency events in the timeline that have the name of the corresponding primal attack (e.g. "Inferno" rather than "Summon Ifrit II"), though they will still be attributed to the summon ability in the damage table aggregation.

3. Auto-attacks and queued pet actions

When a demi-primal (Bahamut, Phoenix, or Solar Bahamut) is summoned, it will take the field and perform up to 5 auto-attacks before the timer expires and the summon leaves. The summoned demi-primal is also responsible for performing "enkindle" actions (Akh Morn, Revelation, or Exodus, respectively), and these actions are highly likely to not apply if the button is pressed in the last weave window of the summon timer.

In-game, pets appear to maintain an internal "queue" of actions, and the player pressing an "enkindle" button will add the corresponding ability to the queue. Per SMN mentor Hauffen, the interval between demi autos is usually 3.16 seconds, but is sometimes shorter for reasons that are not fully understood; enkindle actions appear to temporarily pause the auto timer, but the position of the enkindle execution in the queue is not fully consistent. ([source](https://discord.com/channels/277897135515762698/277968477233479680/1331536933230350368)). The canonical SMN rotation spreadsheets assume pet abilities are used immediately for simplicity.

Though we would love to fully model the intricacies of pet AI, it would serve us little practical purpose to do so since it ultimately does not meaningfully affect the decisions a player needs to make. As such, xivintheshell uses a fixed 3.16s auto interval, with enkindle abilities immediately executed without effect on the pet's auto timer.

# PLD

Most of the research for this section was done by Sterling Sylva (@namm100) when implementing PLD in the Shell.

For ease of use, XIV in the Shell diverges slightly from the strict in-game behavior of automatic auto-attack behavior. Auto-attack timers are controlled by a few resources:
- `AUTOS_ENGAGED`: 1 if the auto-attack timer is active, 0 if not. Can be toggled by the user, similar to positional buffs.
- implicit event `"aa event"`: tracks the remaining duration to the end of the auto-attack timer.
- `STORED_AUTO`: 1 if the auto-attack timer has completed but `AUTOS_ENGAGED` is inactive, 0 otherwise. This resource models situations where the player has disengaged from the boss while the auto-attack timer is running, and an auto-attack would happen as soon as they return to melee range. It is "consumed" and set to 0 when `AUTOS_ENGAGED` becomes 1 again, whether by manual toggling `AUTOS_ENGAGED`, or by using a skill or ability that automatically resumes auto-attacks.

Auto-attacks have an application delay of approximately 0.53 seconds; when the auto-attack timer reaches 0, an auto-attack application event is enqueued for that amount of time in the future.

The `startsAuto` field determines if a skill should begin auto-attacks. In-game, all weaponskills (including Shield Lob) and enemy-affecting oGCDs like Reprisal and Interject begin auto-attack, and Holy Spirit + Confiteor combo spells also automatically trigger autos. When the user toggles auto-attacks off by clicking the buff bar icon, auto-attacks will automatically reactivate after using an ability that resumes autos. To allow for easier management of disengagements, XIV in the Shell does not trigger/resume auto-attacks on spell (Holy Spirit/Confiteor) casts or Shield Lob; to simulate disengagement, users can thus toggle the buff off once to begin the disengagement, use ranged filler abilities without having to toggle auto-attacks on every usage, then have auto-attacks resume automatically with the next melee skill usage or explicit re-toggle.

Actions with cast bars will delay the auto timer for the duration of the cast bar (including sps/sks and the slidecast window, but excluding caster tax).

At the time of writing (5/15/25), we do not currently provide a way to "macro" pull, where the first weaponskill usage is performed with a macro in order to not trigger auto-attacks and delay initial aggro from the boss.

# SCH

xivintheshell does not currently model Embrace, because pet behavior is weird. We also ignore any delays from using fairy abilities in quick succession.

If a fairy ability is used soon before Summon Seraph/Dissipation, or the end of the Summon Seraph timer, we report a warning that the ability is likely to ghost.

All fairy abilities (Fey Blessing, Whispering Dawn/Angel's Whisper, Consolation, Fey Union, and Fey Illumination) are assumed to have a 0.09s delay between the player pressing the skill and the fairy's "prepares" event. We then assume a fixed application delay for each of these skills (values provided courtesy of Caro):
<table>
<tr><th>Ability</th><th>Pet Prepares -> Application</th></tr>
<tr><td>Fey Blessing</td><td>0.667</td></tr>
<tr><td>Whispering Dawn</td><td>1.156</td></tr>
<tr><td>Angel's Whisper</td><td>1.029</td></tr>
<tr><td>Consolation</td><td>0.889</td></tr>
<tr><td>Fey Union/Aetherpact*</td><td>0.668</td></tr>
<tr><td>Fey Illumination</td><td>1.205</td></tr>
</table>

\*Aetherpact's healing occurs on a 3s server tick independent of when the ability was used.