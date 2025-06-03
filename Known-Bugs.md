_Last updated: 6 June 2025_

## Timeline Canvas
- Multi-select starting/ending a "wait" action makes canvas selection shading extend to 0 ([#119](https://github.com/xivintheshell/xivintheshell/issues/119))

- 从“等时间”开始的多选会显示出到零秒的阴影（[#119](https://github.com/xivintheshell/xivintheshell/issues/119)）。

## Timeline Editor
These bugs pertain to changing the active timeline slot while an edit is in-progress.
- Swapping timelines with an active edit will save the edit instead of discarding it as intended.
- "Add timeline slot" currently discards edits, but does not render the discard until swapping back to the original timeline (instead just showing the staged changes).
- While deleting a skill from the canvas with backspace or adding a new skill, it will be properly reverted by the "discard" button. However, swapping the active slot or refreshing the page will cause the changes to be locked in incorrectly.

这些问题和有进行中的编辑时换选中的时间轴有关。
- 有编辑再换时间轴会应用编辑，而应该会放弃。
- 《添加时间轴》按钮现在会放弃编辑，但到换到原来的时间轴才会显示（临时会显示有编辑的时间轴）。
- 从时间轴画面中添加或删除技能的变化会正确地被《放弃编辑》按钮回复。但是，换时间轴或刷新页面会错误地保存编辑。