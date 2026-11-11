# Privacy and safety

The short version: **everything stays on your computer**, your cookie only ever goes to ComicK, and nothing is sent to us.

![The Privacy Policy page](images/legal.jpg)

## Your cookie

- It's saved in the `.env` file in the ComicK Tools folder, on your computer.
- It's only sent to ComicK's API, the same place your browser sends it.
- The web page never shows it, only whether one is saved.
- If you think it leaked, sign out of comick.dev to end that session, then save a fresh one.

## What's kept on your computer

| What | Where |
| --- | --- |
| Settings and your cookie | `.env` |
| What you paste in, and what the tools make | each tool's `data` folder |
| The last 100 runs and their output | `.state/runs` |

Deleting the ComicK Tools folder removes all of it. **Start over** in a tool clears that tool's files.

## Where it connects

Only when you use the feature that needs it:

| Where | Why |
| --- | --- |
| ComicK's API | Everything the tools do, and showing which account you're signed in as. With your cookie. |
| Crunchyroll's image server | Downloading preview pictures. No cookie, no account details. |
| Gravatar | Your profile picture on the homepage, the same one comick.dev shows. |
| GitHub | Checking for updates. |

Nothing connects to ComicK until you've accepted the Terms of Service.

## Keeping yourself safe

- **Keep `.env` private.** Don't share it, upload it or show it in screenshots.
- **Network mode only at home.** It has no login, see [[Network mode]].
- **Never paste code into the browser console** because someone told you to. The page warns about this too.
- **Use Dry run** before deleting anything you're not sure about.

## The full documents

- [Privacy Policy](https://github.com/Russhvith/comick-tools/blob/main/legal/privacy.txt)
- [Terms of Service](https://github.com/Russhvith/comick-tools/blob/main/legal/terms.txt)
- [Open-source packages](https://github.com/Russhvith/comick-tools/blob/main/legal/packages.txt)

They're also under **Legal** at the bottom of the menu in ComicK Tools.

## Found a security problem?

Please report it privately, see [Security](https://github.com/Russhvith/comick-tools/blob/main/SECURITY.md).
