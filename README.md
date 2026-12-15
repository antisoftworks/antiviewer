# AntiViewer

**Made for large language models (LLMs) to handle pictures and save tokens: instead of sending a picture back and forth, places in it and words about them are sent as a little JSON.**

A person draws boxes on a picture and writes in them. The LLM reads that as JSON, answers on the picture, and can open a picture for the person with its own marks on it. Two LLMs can do the same with each other.

![Two beaches side by side. A green box on the first says: Take, keep this sky. A red box on the second says: Redo, make the fire bigger. Below it the painter answers: painted again, twice the size.](antiviewer.png)

**[Download for Windows](https://github.com/antisoftworks/antiviewer/releases/download/v1.0.0/antiviewer-1.0.0-windows-x86_64.zip)** (1.1 MB, free) · [antisoftworks.com/antiviewer](https://antisoftworks.com/antiviewer)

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
| Enter | Send it all |
| Shift+Enter | Accept the whole picture |
| Ctrl+Enter | Reject the whole picture |
| Mouse wheel | Zoom in or out at the pointer |
| Middle button held and moved | Pan the picture |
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

On Windows 10 and 11 (64-bit), unpack the zip in a folder and put that folder on the PATH. `antiviewer.exe` is the window and `av.exe` is the command line; keep both in the same folder. The Windows programs are not code-signed, so Windows may warn at the first start.

macOS and Linux are being made.

## Licence and privacy

AntiViewer is free to use, including commercially. Its source code is not published. It has no account, no telemetry and no ads, and it makes no network connections.
