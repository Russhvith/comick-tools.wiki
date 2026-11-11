# Settings

Open **Settings** from the menu on the left. Everything here is saved in a file called `.env` in the ComicK Tools folder, which the command line tools read too.

![The Settings page](images/settings.jpg)

## Terms of Service

Shows whether you've accepted the [Terms](https://github.com/Russhvith/comick-tools/blob/main/legal/terms.txt). Nothing runs, and nothing is sent to ComicK, until you have.

## ComicK session cookie

The cookie that lets the tools act as you. See [[Getting your ComicK cookie]] for how to copy it.

- Paste it and click **Save**. The page then shows **Saved** and how many characters it has, never the cookie itself.
- To replace it, paste the new one. Leaving the box empty keeps the saved one.
- **Remove the saved cookie** deletes it from `.env`.

## Speed limits

How fast the tools may talk to ComicK. The defaults are right for almost everyone.

| Setting | Default | Meaning |
| --- | --- | --- |
| Requests a second | 5 | The most requests started in any one second. Decimals work, like `0.5`. |
| Requests a minute | 200 | The most in any rolling minute. 200 is ComicK's own limit. |

Leave them empty to use the defaults. Going above ComicK's limits only gets requests refused.

## Network access

Lets your phone or another computer on the same Wi-Fi open ComicK Tools. Off unless you turn it on. See [[Network mode]].

## Advanced

**ComicK API address**: where the tools send requests. Leave it empty for `https://api.comick.dev`. Only change it to test against your own copy of ComicK, since your cookie is sent wherever this points.

## Editing `.env` by hand

Everything above is a line in `.env`, which you can also edit in any text editor:

```
COMICK_SESSION_TOKEN=
COMICK_UPLOADS_PER_SECOND=
COMICK_REQUESTS_PER_MINUTE=
COMICK_API_BASE=
COMICK_AGREED_TO_TERMS=
COMICK_TOOLS_NETWORK=
```

`.env.example` in the same folder lists every setting with a short note.
