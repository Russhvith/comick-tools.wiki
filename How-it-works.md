# How it works

ComicK Tools is like a helper sitting at your computer. You tell it what to do on a web page, it does the repetitive clicking on ComicK for you with your account, and shows you what it's doing as it goes.

```mermaid
flowchart LR
    you(["You"]) --> page["A page in your browser"]
    page --> server["ComicK Tools<br/>on your computer"]
    server --> scripts["The tool scripts"]
    scripts -- "your cookie, only here" --> comick[("ComicK")]
    server -. "reads and saves" .-> files[("Your settings<br/>and files")]
```

1. **You** fill in a few fields on the page.
2. **The page** hands them to a small server that runs only on your computer.
3. **The server** starts the tool, which talks to ComicK with your cookie.
4. **You watch** the progress live, and can answer the tool's questions or stop it.

## The pieces

| Piece | In plain words |
| --- | --- |
| **The tools** | Small programs that each do one job, like importing a season. They can run on their own from a terminal. |
| **The web page** | A friendlier way to use the tools, with forms, steps and a live console. |
| **The local server** | The part of the web page running on your computer. It starts the tools and remembers your settings and runs. |
| **The starters** | The files in `run` you double click. They check everything's installed and start it all. |
| **`.env`** | A small file with your settings and cookie. It never leaves your computer. |

## Good to know

- **You can close the page while a tool runs.** It carries on, and the console catches up when you open it again.
- **Speed limits are always respected.** The tools wait when they need to, so ComicK doesn't turn them away.
- **Stopping is safe.** Whatever was already sent stays sent, nothing more goes out.

## In more depth

The full guide, with what happens when you press Run, how it keeps you safe, and details for developers, is in the repository: [How it works](https://github.com/Russhvith/comick-tools/blob/main/docs/architecture.md). How the page looks and why is in [Design](https://github.com/Russhvith/comick-tools/blob/main/docs/design.md).
