# Mass Deleter

Removes many chapters or anime episodes from ComicK at once. **Only for trusted users, moderators and admins.** For anyone else it's crossed out in the menu.

![The Mass Deleter's steps](images/mass-deleter.jpg)

> [!CAUTION]
> **Deleting can't be undone.** Use **Dry run** first whenever you're not completely sure about the selection.

## Before you start

- ComicK Tools is running and your cookie is saved. See [[Installing]] and [[Getting your ComicK cookie]].
- Your ComicK account is trusted, a moderator or an admin. The tool checks this before doing anything.

Open **Mass Deleter** from the menu on the left and follow the steps.

## Step 1: Where to delete from

Pick one:

| Choice | Deletes from | Paste in |
| --- | --- | --- |
| **A comic** | Its chapters | The comic's link, like `https://comick.dev/comic/solo-leveling`, or just `solo-leveling` |
| **An anime** | Its episodes | The anime's link, or the last part of it |
| **One user's uploads** | Every chapter a user uploaded | Their profile link, like `https://comick.dev/user/<id>/uploaded-chapters`, or just the id |

## Step 2: What to delete

Narrow it down. Anything you leave empty, the tool asks about in the console.

- **Language**: a code like `en`, or `all`.
- **Only from group**: for a comic, one scanlation group's chapters.
- **Only from comic**: for a user's uploads, one comic.
- **Which numbers**: like `1-10, 12.5` or `all`. Ranges include half chapters, so `12-13` also picks `12.5`.

## Step 3: Why

Write a short **reason**. Reviewers and the audit log see it, with a credit line added after it. It has to fit in 500 characters.

## Step 4: Delete

1. Switch on **Dry run, delete nothing** the first time (the step is then called **Try it out**) and click **Start dry run**. Nothing is deleted. The console lists exactly what would be.
2. Check the list.
3. Switch dry run off and click **Start deleting**.
4. The console lists everything once more and asks you to type **`DELETE`**. Anything else cancels. No setting skips this.

Each item shows a line as it's deleted.

## What the results mean

| Result | Meaning |
| --- | --- |
| Deleted | Gone. |
| Already gone | Someone deleted it first. Not counted as a failure. |
| Not allowed | Your account can't delete that one. It's listed and left alone. |
| Failed | Shown with the reason. The rest carry on. |
| Not sent | The run stopped early (a rejected cookie, or a ComicK limit). Run it again later. |

## From the command line

```bash
python tools/admin/mass-deleter/mass_delete.py
```

It asks for everything. Every question also has an option, for example:

```bash
python tools/admin/mass-deleter/mass_delete.py --slug=some-manga --type=chapter --lang=en --select=1-30 --dry-run
```

The `DELETE` confirmation is always asked. See [[Command line]].
