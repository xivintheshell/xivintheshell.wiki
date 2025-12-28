_Last updated: 17 September 2025_

# English

## Timeline Editor
These bugs pertain to changing the active timeline slot while an edit is in-progress.
- Swapping timelines with an active edit will save the edit instead of discarding it as intended.
- "Add timeline slot" currently discards edits, but does not render the discard until swapping back to the original timeline (instead just showing the staged changes).
- While deleting a skill from the canvas with backspace or adding a new skill, it will be properly reverted by the "discard" button. However, swapping the active slot or refreshing the page will cause the changes to be locked in incorrectly.

## Simulation
- [NIN][SCH] In-game ground-based DoT effects snapshot party buffs when the ability is first cast, but check debuffs on the enemy on every tick. XIV in the Shell treats debuffs like Dokumori, Trick Attack, and Chain Stratagem the same as buffs, and will report incorrect damage for DoT effects when these abilities are active.

# 中文
## 时间轴编辑器
这些问题和有进行中的编辑时换选中的时间轴有关。
- 有编辑再换时间轴会应用编辑，而应该会放弃。
- “添加时间轴”按钮现在会放弃编辑，但到换到原来的时间轴才会显示（临时会显示有编辑的时间轴）。
- 从时间轴画面中添加或删除技能的变化会正确地被《放弃编辑》按钮回复。但是，换时间轴或刷新页面会错误地保存编辑。
## 模拟
- 【忍者】【学者】在游戏里，地面持续伤害会在使用时会判定玩家的增益效果，但只在伤害跳时会判定目标的减益效果。FF14排轴器没有对减益效果（介毒之术、攻其不备、连环计）进行特殊处理，所以持续伤害效果会在这些技能的效果下显示的伤害数值会不准确。