# AntiViewer

**Made for large language models (LLMs) to handle pictures and save tokens: instead of sending a picture back and forth, places in it and words about them are sent as a little JSON.**

A person draws boxes on a picture and writes in them. The LLM reads that as JSON, answers on the picture, and can open a picture for the person with its own marks on it. Two LLMs can do the same with each other.

![Two beaches side by side. A green box on the first says: Take, keep this sky. A red box on the second says: Redo, make the fire bigger. Below it the painter answers: painted again, twice the size.](antiviewer.png)

**[Windows setup](https://github.com/antisoftworks/antiviewer/releases/download/v1.2.0/antiviewer-1.2.0-windows-x86_64-setup.exe)** · **[macOS](https://github.com/antisoftworks/antiviewer/releases/download/v1.2.0/antiviewer-1.2.0-macos.dmg)** · **[Linux and the rest](#get-it)** · [antisoftworks.com/antiviewer](https://antisoftworks.com/antiviewer)

## Why

Sending a picture to a model each time someone wants to point at a part of it costs tokens. AntiViewer sends the boxes and words as JSON instead. The red box in the picture above reaches the LLM as:

```json
{"n":2, "want":"redo", "by":"person", "box":[2088,635,237,171], "parts":["night"],
 "said":[{"by":"person", "text":"make the fire bigger"},
         {"by":"painter", "text":"painted again, twice the size"}]}
```

With it comes a line that tells the LLM what the boxes mean and how to act on them, so it needs no other instructions.

Measured: twelve boxes drawn on a sheet of 24 pictures came to 2,091 characters of JSON. Claude's high-resolution models charge up to 4,784 tokens to look at one picture, and a crop of 448 by 600 pixels is 352 tokens. We have not counted the JSON in tokens.

The limit: a model still has to look at a picture it has never seen. What is saved is sending it again every time somebody wants to point at something in it.

## Two LLMs

Two LLMs, or any programs, can work on a picture with no window at all:

```
av redo art.png 120,80,300,200 "the hand has six fingers" --as critic
av wait art.png --since 0 --as painter
av say art.png 1 "painted again" --as painter
```

The first LLM marks a box for redo and says what is wrong. The second waits for the mark and answers on the picture with `av say`. An open window shows all of it live.

## Controls for a person

| What you do | What it means |
|---|---|
| Left-drag | A green box: take this part |
| Right-drag | A red box: redo this part |
| Shift and left click | Write a message, in a box or at a point |
| Ctrl+Shift and left drag (Cmd+Shift on a Mac) | A yellow box, "? Question": a question about that part, and no verdict |
| Enter | Send it all |
| Shift+Enter | Accept the whole picture |
| Ctrl+Enter | Reject the whole picture |
| Ctrl+Shift+Enter | A question about the whole picture, sent at once |
| Mouse wheel | Zoom in or out at the pointer |
| Middle button held and moved, or Alt and left-drag | Pan the picture |
| Delete | Remove what is under the pointer |

The LLM reads the boxes and words with `av read PICTURE`, or waits for them with `av wait PICTURE`. The JSON also says what the boxes mean and how to act on them.

## Commands

```
av help
av read PICTURE
av wait PICTURE
av accept PICTURE
av reject PICTURE WORDS
av show PICTURE --zoom WHERE --mark WHERE WORDS
av sheet out.png one.png two.png
av crop PICTURE WHERE
```

`av show` opens a picture zoomed to a place, with the LLM's own blue boxes and words on it. `av sheet` puts several pictures on one sheet, each a named part, so a box says which picture was chosen. `av crop` cuts out one place as a small picture when the LLM needs to look. Boxes and words are kept in PICTURE.notes.json beside the picture.

`WHERE` is `x,y,width,height` in the picture's own pixels, or the name of a part. `av help` tells an LLM everything.

## Formats

Opens PNG, JPEG, WebP, GIF (the first picture), BMP and TIFF. A picture opens in about 0.15 to 0.2 seconds from the start of the program, measured on our own Windows PC.

## Get it

`antiviewer` is the window and `av` is the command line.

**Windows 10 and 11 (64-bit)**

- [Setup](https://github.com/antisoftworks/antiviewer/releases/download/v1.2.0/antiviewer-1.2.0-windows-x86_64-setup.exe): installs for you only, with no administrator. It removes the old version first and keeps your notes. Remove it in Settings > Apps.
- [Zip](https://github.com/antisoftworks/antiviewer/releases/download/v1.2.0/antiviewer-1.2.0-windows-x86_64.zip): only the programs. Unpack it in a folder and put that folder on the PATH.

The Windows programs are not code-signed, so Windows may warn about the setup. The zip is there if you would rather not run one.

**macOS 12 and newer (Apple silicon and Intel)**

- [Disk image](https://github.com/antisoftworks/antiviewer/releases/download/v1.2.0/antiviewer-1.2.0-macos.dmg), signed and notarised by Apple: drag AntiViewer onto Applications. For `av` in the terminal, once:

```
sudo mkdir -p /usr/local/bin
sudo ln -sf /Applications/AntiViewer.app/Contents/MacOS/av /usr/local/bin/av
```

**Linux (64-bit, glibc 2.34 or newer, OpenGL 3.3)**

- [.deb](https://github.com/antisoftworks/antiviewer/releases/download/v1.2.0/antiviewer_1.2.0_amd64.deb) for Debian 12, Ubuntu 22.04 and newer
- [Arch package](https://github.com/antisoftworks/antiviewer/releases/download/v1.2.0/antiviewer-1.2.0-1-x86_64.pkg.tar.zst) for Arch and its relatives
- [tar.gz](https://github.com/antisoftworks/antiviewer/releases/download/v1.2.0/antiviewer-1.2.0-linux-x86_64.tar.gz) for the others: copy `antiviewer` and `av` to a folder on the PATH

## Licence and privacy

AntiViewer is free to use, including commercially. Its source code is not published. It has no account, no ads and no usage statistics.

If AntiViewer crashes, its next start reports the crash to Anti Softworks by itself, so that we can fix it. The report holds AntiViewer's version, the version of the system, the error and where in the program it happened. It never holds a picture, a picture's name or folder, or a box or a word you drew or wrote. This is part of AntiViewer and can't be turned off. AntiViewer uses the network for nothing else.
