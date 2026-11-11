# Installing

About ten minutes the first time. After that, starting it is a double click.

## What you need

| | Version | Free download | Needed for |
| --- | --- | --- | --- |
| **Python** | 3.8 or newer | [python.org/downloads](https://www.python.org/downloads/) | Every tool |
| **Node.js** | 20.9 or newer, the **LTS** one | [nodejs.org/en/download](https://nodejs.org/en/download) | The web page |
| **git** | any | [git-scm.com/downloads](https://git-scm.com/downloads) | Optional: in-app updates and the homepage's activity |

> [!TIP]
> On Windows, tick **Add python.exe to PATH** on the first screen of the Python installer. Most "Python not found" problems come from missing that box.

## Step 1: Download ComicK Tools

**The easy way:** on the [repository page](https://github.com/Russhvith/comick-tools), click the green **Code** button, then **Download ZIP**. Unzip it somewhere easy to find, like your Documents folder.

**With git** (lets the page update itself later):

```bash
git clone https://github.com/Russhvith/comick-tools.git
```

## Step 2: Install Python and Node.js

Download them from the links above and run each installer with the default options. Restart your computer afterwards if the next step can't find them.

## Step 3: Start it

Open the ComicK Tools folder, then the `run` folder, and double click the starter for your computer:

| Your computer | Double click |
| --- | --- |
| Windows 11 | `run\windows\start.bat` |
| Windows 10 | `run\windows\win10\start.bat` |
| Windows 7 or 8 | `run\windows\win7\start.bat` (see [Windows 7](#windows-7) below) |
| Mac | `run/macos/start.command` |
| Linux | `run/linux/start.sh` |

A window opens and checks everything:

```
  ComicK Tools, checking what's installed

  + Windows 11 (build 26300)
  + Python 3.12.4    C:\Python312\python.exe
  + Node.js v22.11.0
  + npm 10.9.0
  ! git    not found, optional

  Everything needed is installed.
```

If something is missing, it says what and where to download it. Install it and double click the starter again.

The **first start takes a minute or two** while it downloads the page's parts and builds it. Then you'll see:

```
comick-tools UI on http://localhost:4321
```

**Leave that window open** (closing it stops ComicK Tools) and open **http://localhost:4321** in your browser.

## Step 4: First visit

1. **Accept the Terms of Service.** A window asks once. Nothing is sent to ComicK until you do.
2. **Add your ComicK cookie** when asked, or later under **Settings**. See [[Getting your ComicK cookie]].
3. **Pick a tool** from the menu on the left.

## Starting it again later

Double click the same starter. It's quick from now on.

To stop it, close the window, or click in it and press `Ctrl + C`.

## Just checking

Each `run` folder also has a `check` file (`check.bat`, `check.command` or `check.sh`) that only checks what's installed, without starting anything.

## Windows 7

The web page needs Node.js 20.9, which doesn't install on Windows 7. The tools themselves still work:

1. Install **Python 3.8.10**, the last one for Windows 7: [python.org/downloads/release/python-3810](https://www.python.org/downloads/release/python-3810/).
2. Double click `run\windows\win7\start.bat`.
3. A numbered menu lists every tool. Type a number and press Enter. The tool asks for everything it needs in the same window.

## Something went wrong?

See [[Troubleshooting]].
