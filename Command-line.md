# Command line

Every tool also runs without the web page, straight from a terminal. That's how Windows 7 uses them, and it's handy for scripts.

## Running a tool

Open a terminal in the ComicK Tools folder and run the script with Python:

```bash
python tools/public/crunchyroll-importer/format_episodes.py
python tools/public/crunchyroll-importer/upload_episodes.py
python tools/admin/mass-deleter/mass_delete.py
```

On macOS and Linux, use `python3` instead of `python` if that's what your system calls it.

The first time, it asks you to accept the Terms of Service with `[Y/n]`. Press Enter to accept.

## Questions and options

Anything a tool needs, it asks for. Every question also has an option, so you can answer up front:

```bash
python tools/public/crunchyroll-importer/upload_episodes.py --slug=that-time-i-got-reincarnated-as-a-slime --dry-run
python tools/admin/mass-deleter/mass_delete.py --slug=some-manga --type=chapter --lang=en --select=1-30
```

Add `--help` to any script to list its options.

| Option | Works with | Does |
| --- | --- | --- |
| `--accept-terms` | every tool | Accepts the Terms without asking, for runs with nobody to answer |
| `--dry-run` | uploader, deleter | Checks everything, sends nothing |
| `--yes` | uploader | Uploads without asking first |
| `--no-images` | formatter | Skips downloading preview pictures |
| `--keep-numbers` | formatter | Keeps Crunchyroll's episode numbers |

The Mass Deleter always asks you to type `DELETE`. No option skips that.

Each tool's full list of options is in its guide on GitHub: [Crunchyroll Importer](https://github.com/Russhvith/comick-tools/blob/main/tools/public/crunchyroll-importer/README.md), [Mass Deleter](https://github.com/Russhvith/comick-tools/blob/main/tools/admin/mass-deleter/README.md).

## Settings

The command line reads the same `.env` file as the web page. Edit it in a text editor, see [[Settings]].

## Windows 7 menu

On Windows 7, `run\windows\win7\start.bat` shows a numbered menu of every tool, so there's no need to type the commands.
