# Product demo video: a Claude Skill

Turns a raw screen recording into a polished product demo.

![Using AI to Create Polished Demos](thumbnail.png)

## What it does

- Suggests a look based on your product's own colors
- Cuts waiting and dead time, then crops and highlights what matters
- Adds a title, step captions, an optional problem/solution story and an ending
- Asks before it guesses, including what to do with names on screen
- Can add calm background music or sync a voiceover you supply

## Install in Claude

1. Download [`product-demo-video.zip`](product-demo-video.zip). Don't unzip it.
2. Go to [claude.ai/plugins](https://claude.ai/plugins).
3. Click **Add**, then **Upload plugin**, and choose the ZIP.

On a Team or Enterprise plan, your admin may need to turn on code execution and skills first.

## Use it

Attach a screen recording to a new chat and write something like:

> /product-demo-video turn my screen recording into a polished demo video. Make sure to mention that...

Include anything the recording doesn't show. Check the finished video for customer names or private data before you share it.

## What's inside

- `product-demo-video/SKILL.md`: the workflow Claude follows
- `product-demo-video/references/`: the style, branding and storyboard guides
- `product-demo-video/scripts/`: the Python scripts that analyze, render and add audio

The scripts need Python 3 (numpy, Pillow, scipy) and ffmpeg.
