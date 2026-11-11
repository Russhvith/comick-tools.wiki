# Updating

The version is shown at the top right of the page, for example **v1.0.0**. What changed in each version is on the homepage and in the [changelog](https://github.com/Russhvith/comick-tools/blob/main/CHANGELOG.md).

## If you downloaded it with git

The page checks for new versions by itself. When one is out, an **Update** button appears at the top right.

1. Click **Update**. The console shows each step.
2. It fetches the new version, installs anything new, rebuilds the page and restarts.
3. The page reloads by itself when it's back.

It won't update while a tool is running, or if files in the folder were changed by hand (your settings and tool data don't count, they're kept). You can also check for updates from the command menu (`Ctrl K`).

## If you downloaded the ZIP

The **Update** button needs git, so update by hand:

1. Download the new ZIP from the [repository](https://github.com/Russhvith/comick-tools) and unzip it to a new folder.
2. Copy these from the old folder into the new one, to keep your settings and history:
   - `.env` (your settings and cookie)
   - `.state` (your run history)
   - each tool's `data` folder, if you want to keep work in progress
3. Start it from the new folder with the usual starter.

> [!TIP]
> Installing git and downloading with `git clone` once means every later update is a single click. See [[Installing]].

## After updating

If something looks wrong after an update, stop ComicK Tools and start it again with the starter. Still wrong? See [[Troubleshooting]].
