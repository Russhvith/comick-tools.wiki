# Getting your ComicK cookie

ComicK Tools acts as you on ComicK. To do that it needs your **session cookie**: a long code your browser keeps after you sign in to comick.dev. No password is ever needed or stored.

> [!WARNING]
> **Treat the cookie like a password.** Anyone who has it can act as you on ComicK. Never paste it in a chat, an issue or a screenshot. ComicK Tools keeps it in a file on your computer and only ever sends it to ComicK.

## Copy it (about a minute)

1. **Sign in** to [comick.dev](https://comick.dev) in your browser, with the account the tools should use.
2. **Open the developer tools** by pressing `F12` (on a Mac, `Cmd + Option + I`).
3. **Find the cookies:**
   - **Chrome, Edge, Brave, Opera**: the **Application** tab, then **Cookies** on the left, then the comick.dev entry.
   - **Firefox**: the **Storage** tab, then **Cookies**, then the comick.dev entry.
4. **Find the row** named `__Secure-comick-auth.session_token`.
5. **Copy its Value**: double click the value, then `Ctrl + C` (`Cmd + C` on a Mac).

> [!TIP]
> If the tabs are hidden, look for `>>` at the top of the developer tools to show more.

## Save it

1. In ComicK Tools, open **Settings** from the menu on the left.
2. Paste the value into **Cookie value**.
3. Click **Save**.

The page shows **Saved, 85 characters** (or similar). It never shows the cookie itself again, only that one is saved.

![The Settings page with the cookie saved](images/settings.jpg)

It's fine to paste it with its name in front (`__Secure-comick-auth.session_token=...`) or with quotes. Settings tidies that up.

## When it stops working

Cookies expire, and signing out of ComicK ends them straight away. If a tool says **"Session cookie was rejected"**, copy a fresh one the same way and save it again.

## If you think it leaked

Sign out of comick.dev in your browser. That ends the session, so the leaked cookie stops working. Then sign in again and save the new cookie.

## Without the web page

The cookie lives in a file called `.env` in the ComicK Tools folder, on a line like this:

```
COMICK_SESSION_TOKEN=paste-it-here
```

You can edit that file in any text editor instead of using Settings.
