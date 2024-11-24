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

7/29/24 cast time precision update: Unlike GCDs with 2 digits of precision, cast times are now updated to use 3 digits of precision, because it matches with the game more closely. Here is an [updated full SPS chart](https://docs.google.com/spreadsheets/d/18IN-ygAXd2zCR1A3umV3efYcy8xz6O3f/edit?usp=sharing&ouid=104672178485330237849&rtpof=true&sd=true). I also [spammed some spells](https://docs.google.com/spreadsheets/d/1d_oPA34tZ-ZOxZSMI6JQDssLiXHUIVv6qmvMTFzoqL8/edit?usp=sharing) and the results are in line with this chart. If you would like to learn more, here it is: [writeup by 米露可丝沐希@延夏 et al. translated to English by shanzhe](https://docs.google.com/document/d/1zxUd7vFfs24cGteOeCnEsoCzfDxIvKNROIvDUqG-6no/pub). More resources (in Chinese): [some tests results and steps to reproduce](http://localhost:3001/ffxiv-blm-rotation/misc/%E5%85%B3%E4%BA%8E%E8%AF%BB%E6%9D%A1%E6%8A%80%E8%83%BD%E4%B8%8E%E7%9E%AC%E5%8F%91%E6%8A%80%E8%83%BD%E5%8F%96%E6%95%B4%E7%B2%BE%E5%BA%A6%E7%9A%84%E7%8C%9C%E6%83%B3%E4%B8%8E%E5%AE%9E%E9%AA%8C.pdf).

8/23/24 FPS tax: the previous "caster tax" config is now replaced by 0.1s + FPS tax, which is also explained in the above writeup. [Linking here again](https://docs.google.com/document/d/1zxUd7vFfs24cGteOeCnEsoCzfDxIvKNROIvDUqG-6no/pub).

# DNC

Party member esprit generation has been a thorn in my (Akairyu) side since I started writing xivanalysis support for it back at the start of Shadowbringers. The latest theorycrafting on it shows that the chance of generating the ten esprit per party member GCD normalizes roughly to 20% per 2.5s GCD. Rather than try to code some recurring event (which now that I'm writing this, might become what gets done later), this simulation just checks for the presence of the Technical Finish and/or Dance Partner Esprit buffs when the player executes a damaging weaponskill, and grants the appropriate amount of Esprit based on the set Proc mode (RNG grants it 20% of the time per simulated party member, Always and Never do exactly what they sound like they do).

If you're planning for a fight with a smaller number of party members (such as for Criterions), you can set a resource override for the PartySize to make sure the Technical Finish granted Esprit remains within an the approximate levels as they should for that fight.

# MCH

Queen's punches and Wildfire are both treated as pseudo DoT effects for the purposes of this simulation. Both have variable potencies per "dot tick" (Arm Punch vs. a finisher, or the number of weaponskills landed during Wildfire) and have differing snapshot rules, so they aren't coded exactly like Thunder or Higanbana, but they follow some of the same logic. Wildfire also has the distinction of being unable to crit or direct hit, which isn't typical of other DoT effects. Bioblaster follows the standard pattern for DoT handling in other jobs, for whatever situations actually call for it in fights worth planning for.