_Last updated: 6 June 2025_

## Timeline Canvas
- Multi-select starting/ending a "wait" action makes canvas selection shading extend to 0 ([#119](https://github.com/xivintheshell/xivintheshell/issues/119))

## Timeline Editor
Most of these bugs pertain to changing the active timeline slot while an edit is in-progress.
- Swapping timelines with an active edit will save the edit instead of discarding it as intended.
- "Add timeline slot" currently discards edits, but does not render the discard until swapping back to the original timeline (instead just showing the staged changes).
- While deleting a skill from the canvas with backspace or adding a new skill, it will be properly reverted by the "discard" button. However, swapping the active slot or refreshing the page will cause the changes to be locked in incorrectly.