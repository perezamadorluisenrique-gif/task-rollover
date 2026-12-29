# Task Rollover

Open today’s daily note and yesterday’s unfinished tasks are already in it.

[![Install free](https://raw.githubusercontent.com/perezamadorluisenrique-gif/task-rollover/main/docs/install-free.svg)](https://obsidian.md/plugins?id=task-rollover)

![Yesterday’s note has one finished and two unfinished tasks; today’s note opens and the two unfinished ones are there, with a notice and an Undo button](https://raw.githubusercontent.com/perezamadorluisenrique-gif/task-rollover/main/docs/cover.gif)

**Start here:** open today’s daily note and run **Roll over unfinished tasks now** to see it at once. From then on it happens by itself each time a new daily note is created.

## Why this one

- **Yesterday’s note is safe.** Tasks are copied and the old note is left as it is, unless you choose to mark them as moved or take them out. **Undo** is in the notice.
- **No doubles, nothing lost.** A task already in today’s note is not added again, and sub-items travel with their task.
- **It waits for Templater** and other templates to finish before adding anything.
- **Back from a week away?** One command gathers the tasks you left in older notes and lets you tick the ones you still want.
- **Private.** It only works on your daily notes, and there are no network requests.

Free and open source, on desktop and mobile.

By the same author: [35 more free plugins](https://perezamadorluisenrique-gif.github.io/catalog/) and [a small shop](https://plugins.bolsterfy.com/obsidian-plugins?ref=readme-top-task-rollover).

## Example

Yesterday's note:

```markdown
## Tasks
- [x] Send the invoice
- [ ] Write the report
    - the draft is in Drive
- [ ] Call the plumber
```

Today's note, when you open it:

```markdown
## Tasks
- [ ] Water the plants
- [ ] Write the report
    - the draft is in Drive
- [ ] Call the plumber
```

A notice says how many tasks rolled over and has an **Undo** button. Anything that is
not marked finished counts as unfinished, so tasks with custom status
characters (`[/]`, `[?]`, `[!]`) roll over too. By default they go to the end of the
note; name a heading in the settings to put them under it, as here.

Works on desktop and mobile. It reads the folder and date format from the core
**Daily notes** plugin, or from **Periodic Notes** when its daily notes are on.

## Tasks
- [x] Send the invoice
- [ ] Write the report
  - the draft is in Drive
- [/] Review Ana's pull request
```

Today's note, when you open it:

```markdown
## Tasks
- [ ] Write the report
  - the draft is in Drive
- [/] Review Ana's pull request
```

![Today's daily note with the three unfinished tasks under the Tasks heading and a notice "3 unfinished tasks rolled over" with an Undo button](https://raw.githubusercontent.com/perezamadorluisenrique-gif/task-rollover/main/docs/rollover.png)

A notice says how many tasks moved and has an **Undo** button. Anything that is
not marked finished counts as unfinished, so tasks with custom status
characters (`[/]`, `[?]`, `[!]`) roll over too.

Works on desktop and mobile. It reads the folder and date format from the core
**Daily notes** plugin, or from **Periodic Notes** when its daily notes are on.

## The details

- **Waits for your template.** If another plugin such as Templater fills the
  new note a moment after it is created, the tasks are added once the note has
  stopped changing, not on top of a half-written template.
- **No duplicates.** A task whose text is already a checkbox in today's note is
  not added again, so running the command twice is harmless.
- **Puts tasks where you want them.** Give a heading and they go at the end of
  that section (made if it is missing). Optionally only take tasks from under
  certain headings of the earlier note.
- **Keeps nested lines with their task**, and moves a nested task to the top
  level when it rolls alone.
- **Leaves code alone.** Checkboxes inside fenced code blocks are ignored.
- **Cannot delete the wrong line.** When the earlier note is changed after a
  rollover, each moved task is found again and checked before it is touched, so
  a line you edited in the meantime is left as it is, and removing one task
  never removes another line that happens to read the same.
- **Catches up after a long break.** "Gather unfinished tasks from past daily
  notes" looks back 7, 30 or 90 days, or all the way, and lists every
  unfinished task grouped by the note it sits in, newest note first. All are
  ticked; untick what you do not want, and press the button to move the rest
  into today's note (created if it does not exist yet). The same rules as a
  normal rollover apply: finished markers, source headings, empty tasks, tasks
  already in today's note and your choice for the earlier notes. A task that
  appears in several notes is listed once, from the newest.
- **A real undo.** It puts all the notes back exactly as they were, for as long as
  neither has changed since. If one has, it says so instead of overwriting your
  work.

## Settings

| Setting | Default | What it does |
|---|---|---|
| Roll over when the daily note is created | on | Turn off to roll over only with the command. |
| In the earlier note, a rolled task | Leave it as it is | Or mark it as moved (`[>]`, it never rolls again), or remove it with its nested lines. |
| Moved marker | `>` | The checkbox character for "moved". |
| Bring nested lines along | on | Sub-bullets, notes and sub-tasks move with their task. |
| Skip empty tasks | on | A checkbox with no text does not roll over. |
| Skip tasks already in the note | on | No repeats in today's note. |
| Finished markers | `xX-` | Checkbox characters that mean finished. |
| Only roll over tasks under these headings | none | One heading per line, such as `## Tasks`. |
| Put them under this heading | none | A heading of today's note, such as `## Tasks`. Empty means the end of the note. |
| Daily notes folder, date format | from the plugin | Only needed when no Daily notes plugin is on. |

## Commands

| Command | What it does |
|---|---|
| Roll over unfinished tasks now | Into the daily note in front of you, or today's if you are elsewhere, from the most recent earlier daily note. |
| Roll over unfinished tasks from another daily note | Pick which earlier note to take them from, for example after a week away. |
| Gather unfinished tasks from past daily notes… | Choose how far back to look, review the tasks by note, and move the ticked ones into today's note. |
| Send the task at the cursor to tomorrow's daily note | Moves the task under the cursor, with its nested lines, to tomorrow's note (created from your template if it does not exist yet). Undo covers it. |
| Undo the last rollover | Puts every note it changed back, a whole gather included. Only shown while there is something to undo. |

## Coming from Rollover Daily Todos

This plugin does what
[Rollover Daily Todos](https://github.com/lumoe/obsidian-rollover-daily-todos)
does, and adds the items above plus the moved marker and choosing another note
to roll from. On first run it copies that plugin's settings (heading, delete,
children, finished markers, automatic rollover), and **Settings → Import from
Rollover Daily Todos** does it again at any time. Turn the old plugin off, or
every new daily note gets its tasks twice.

## More plugins by Siulved54

Free, like this one:

- **[Task Archive](https://obsidian.md/plugins?id=task-archive)**: Moves completed tasks, with their sub-items, into an archive section or note.
- **[Revisit Later](https://obsidian.md/plugins?id=revisit-later)**: Link the current note into a future daily note, with a date typed in plain English, so it comes back when you want to review it.
- **[List Item Callouts](https://obsidian.md/plugins?id=list-item-callouts)**: Colour a single list item as a callout by starting it with a character such as `&`, `!` or `?`.

[All 36 free plugins, with demos](https://perezamadorluisenrique-gif.github.io/catalog/)

### The shop

[![Visit the shop](https://raw.githubusercontent.com/perezamadorluisenrique-gif/task-rollover/main/docs/shop.svg)](https://plugins.bolsterfy.com/obsidian-plugins?ref=readme-task-rollover)

Task Rollover is free and complete: it has no paid version. The shop sells optional extras for some of my other plugins, one payment each, no subscription. [Book Studio Pro](https://plugins.bolsterfy.com/plugins/book-studio-pro?ref=readme-task-rollover) lays out a book ready to print, [Update Radar Pro](https://plugins.bolsterfy.com/plugins/update-radar-pro?ref=readme-task-rollover) takes your plugins back to a day that worked, and there are ready-made vaults for [a book](https://plugins.bolsterfy.com/plugins/kdp-book-vault?ref=readme-task-rollover) or [a thesis](https://plugins.bolsterfy.com/plugins/thesis-report-vault?ref=readme-task-rollover).

The settings tab ends with a short version of this list. It is fixed text: it loads nothing and sends nothing.

Follow new plugins and updates on X: [@luenpereza](https://x.com/luenpereza)

## Languages

**Interface languages:** English, 简体中文, 日本語, 한국어, Español, Deutsch, Français, Português (Brasil) and Русский, following Obsidian's language setting. A translation that reads wrong? [Open an issue](https://github.com/perezamadorluisenrique-gif/task-rollover/issues/new/choose) with the text and what it should say.

## Installation

In Obsidian, open **Settings → Community plugins → Browse** and search for
"Task Rollover".

## License

MIT
