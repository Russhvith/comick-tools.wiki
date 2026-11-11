# Troubleshooting

Find the message you're seeing, or the closest match.

## Installing and starting

### "Python not found" (or Python opens the Microsoft Store)

Python isn't installed, or Windows can't find it.

1. Install it from [python.org/downloads](https://www.python.org/downloads/).
2. On the first screen of the installer, tick **Add python.exe to PATH**.
3. Restart your computer and double click the starter again.

If Windows keeps opening the Store, turn off the "App execution aliases" for `python.exe` and `python3.exe` in Windows Settings (search for "Manage app execution aliases").

### "Node.js not found" or "20.9 or newer is needed"

Install the **LTS** version from [nodejs.org/en/download](https://nodejs.org/en/download), then restart your computer. On Windows 7 the web page can't run, use `run\windows\win7\start.bat` instead.

### "Windows protected your PC" when double clicking the starter

Windows is wary of files downloaded from the internet. Click **More info**, then **Run anyway**. It only happens the first time.

### On a Mac: "cannot be opened" or nothing happens

Right click `start.command`, choose **Open**, then **Open** again. If it says you don't have permission, open Terminal in the ComicK Tools folder and run:

```bash
chmod +x run/macos/*.command run/linux/*.sh
```

### On Linux: "Permission denied"

```bash
chmod +x run/linux/*.sh
```

### "address already in use 127.0.0.1:4321" (or similar)

ComicK Tools is already running, maybe in another window or hidden behind others. Use that one, or close it first. If something else entirely uses port 4321, start it with the `COMICK_TOOLS_PORT` environment variable set to another number, like `4322`.

### The first start takes a long time

The first start downloads the page's parts and builds it, which can take a few minutes on a slow connection or computer. Later starts are quick.

## Using the tools

### "Accept the Terms of Service before running a tool"

Accept them in the window that appears, or under **Settings**. On the command line, answer `Y` when asked.

### "Session cookie was rejected"

The cookie expired or you signed out of ComicK. Copy a fresh one, see [[Getting your ComicK cookie]].

### "No ComicK session cookie saved yet"

Save one under **Settings**, see [[Getting your ComicK cookie]].

### The Mass Deleter is crossed out

It needs a trusted, moderator or admin account. The account card on the homepage shows your role.

### "Got an HTML page instead of JSON", "probably a Cloudflare challenge"

ComicK's protection asked for a check that a script can't answer. Wait a few minutes and try again.

### "ComicK says we've hit a limit"

ComicK limits how much one account can do in a day. Wait, then run it again. Anything already done is skipped.

### "Rate limited, waiting ..."

Normal. The tool is pausing to stay inside ComicK's limits, and carries on by itself.

### "Can't add episodes to this anime"

Check the anime's link is right, and that your account is allowed to add episodes to it.

### The Crunchyroll response won't save, or no episodes are found

You likely copied from **Preview** instead of **Response**, or copied a different request. See step 1 of [[Crunchyroll Importer]]. The text should start with `{"data":[`.

### Episode titles aren't in English

Crunchyroll sends titles in your account's language. Switch your Crunchyroll account to English and copy the response again.

## The page

### The page says "Only reachable from this computer"

You opened it from another device without network mode on. See [[Network mode]].

### Something looks broken after updating

Close ComicK Tools and start it again with the starter.

## Still stuck?

- Ask on Discord: **@russhvith**, or email **me@russhvithdesign.in**.
- [Open a bug report](https://github.com/Russhvith/comick-tools/issues/new/choose) with what you did, what you expected and what happened. **Don't include your cookie.**
