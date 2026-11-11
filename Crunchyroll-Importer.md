# Crunchyroll Importer

Turns a season from Crunchyroll into episodes on ComicK, with titles, aired dates, durations, descriptions and preview images. **Any ComicK account can use it.**

![The Crunchyroll Importer's four steps](images/crunchyroll-importer.jpg)

## Before you start

- ComicK Tools is running and your cookie is saved. See [[Installing]] and [[Getting your ComicK cookie]].
- The anime already has a page on ComicK. Note its link, like `https://comick.dev/anime/that-time-i-got-reincarnated-as-a-slime`.
- You can watch the season on Crunchyroll. A free account works, and set its language to **English** so the titles come out in English.

Open **Crunchyroll Importer** from the menu on the left. It has four numbered steps, and each one unlocks when the one before it is done.

## Step 1: Paste the Crunchyroll response

Crunchyroll's own page loads the season's episode list in the background. You copy that list and paste it in.

1. On [crunchyroll.com](https://www.crunchyroll.com), open the anime's page. If it has several seasons, pick the one you want from the season menu.
2. Press `F12` to open the developer tools and click the **Network** tab.
3. Paste this into the **Filter** box at the top left of the Network tab:

   ```
   https://www.crunchyroll.com/content/v2/cms/seasons
   ```

4. Press `F5` to reload the page. One row appears, starting with `episodes?preferred_audio_language=`:

   ![The Network tab showing the episodes request](images/network-tab.png)

5. Click that row, then the **Response** tab on the right (not **Preview**).
6. Click inside the text, press `Ctrl + A` to select it all, then `Ctrl + C` to copy.
7. Back in ComicK Tools, paste it into the box in step 1 and click **Save** (or press `Ctrl + S`).

When it's right, the step shows the series, the season and how many episodes it found.

> [!TIP]
> Two `episodes?...` rows usually means the page loaded a second season. Click each, and under **Headers** the one whose address matches the season you picked is the right one.

## Step 2: Format the episodes

Click **Run format episodes**. The tool turns the list into a readable file and downloads each episode's preview picture.

Options you can switch on first:

| Option | What it does |
| --- | --- |
| **Keep Crunchyroll's episode numbers** | Crunchyroll often numbers a third season 49 to 72. Normally the tool renumbers it 1 to 24. Switch this on to keep 49 to 72. |
| **Skip downloading preview images** | Faster, but the episodes go up without a preview picture. Previews are optional on ComicK. |

## Step 3: Check the episode types

Every episode starts as **Main**. Crunchyroll doesn't say which are recaps or fillers, so this is the one part that needs you.

- Click **Main**, **Recap** or **Filler** on each row. Changes save straight away, and there's an **Undo**.
- Click an episode to open it and change anything else: titles, dates, duration, description or the preview.

Episodes like **12.5** are often recaps or specials, so they're worth a look.

## Step 4: Upload to ComicK

1. Paste the anime's ComicK link (or just the last part of it) into **Anime**.
2. Optionally write a **Moderator note**. It's only sent when your episodes go to community review, and the importer adds a short credit line after it.
3. Switch on **Dry run, upload nothing** first if you want to see what would happen without sending anything.
4. Click **Run upload to comick**, then confirm in the console (or switch on **Upload without asking first** to skip that).

Each episode shows a line as it finishes. At the end you'll see:

- **Uploaded**: what went up.
- **Already on ComicK with the same date**: skipped, nothing to do.
- **Already on ComicK but different**: skipped. The uploader **never overwrites** existing episodes, so fix these on the website if needed.
- **Failed** or **Not sent**: with the reason. Running the upload again is safe, anything that made it is skipped.

### Where do my episodes go?

| Your account | What happens |
| --- | --- |
| Regular user | Episodes go to **community review**. They stay private until trusted users vote them in (2 net votes each). Your moderator note is what reviewers read. |
| Uploader | Published straight away. |
| Trusted, moderator or admin | Published straight away. |

The page tells you which applies to you above the steps.

## Doing the next season

Click **Start over** at the top right. It clears the pasted list, the formatted file and the downloaded pictures, so you begin step 1 fresh. It asks first.

## Common problems

| Message | What to do |
| --- | --- |
| The step 1 box won't accept it | You copied **Preview** instead of **Response**, or the wrong request. It should start with `{"data":[`. |
| English titles are missing | Your Crunchyroll account language isn't English. Change it, then copy the response again. |
| "Session cookie was rejected" | Save a fresh cookie, see [[Getting your ComicK cookie]]. |
| "Can't add episodes to this anime" | Check the anime link, and that your account can add episodes to it. |
| "ComicK says we've hit a limit" | ComicK has a daily limit. Wait and run the upload again, it carries on where it stopped. |

More in [[Troubleshooting]].
