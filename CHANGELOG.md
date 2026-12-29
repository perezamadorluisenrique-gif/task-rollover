# Changelog

The release workflow uses the section named after the version being released
as the release description, so every version needs one. `npm version <x.y.z>`
renames the `Unreleased` heading below to that version.

## 0.4.1

- Settings: a last row in the list of other plugins opens my shop. This plugin stays free and has no paid version.

## 0.4.0

- New command "Send the task at the cursor to tomorrow's daily note": moves the task and its nested lines, creating tomorrow's note from your template if needed. "Undo the last rollover" undoes it.

## 0.3.0

- Interface available in 8 more languages (Simplified Chinese, Japanese, Korean, Spanish, German, French, Brazilian Portuguese and Russian), following Obsidian's language setting.

## 0.2.1

- Tasks inside a comment (`%% … %%` or `<!-- … -->`) no longer roll over.
- With “Mark as moved”, the open tasks nested under a moved task are marked too, so they don't roll over a second time.

## 0.2.0

- New command "Gather unfinished tasks from past daily notes…": pick the last 7, 30 or 90 days or all of them, review the unfinished tasks grouped by note, untick any, and move the rest into today's note in one go. Identical tasks are listed once, from the newest note.
- "Undo the last rollover" undoes a whole gather in one step.

## 0.1.1

- Type the date helper this plugin uses, so the directory review no longer reports unsafe calls. No change in behavior.

## 0.1.0

- First release.
