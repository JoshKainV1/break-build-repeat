---
title: "Painting my own wallpapers on an AMD graphics card"
description: "I made two themes for my Linux desktop and generated some of the backgrounds on my own PC. Here's how it works, and what it took to get the picture I had in my head."
tags: ["linux", "omarchy", "stable-diffusion", "comfyui", "amd"]
pubDate: 2026-12-07
draft: false
---

I made two themes for [Omarchy](/blog/migrating-ubuntu-to-omarchy): a Viking one called Valhalla, and one inspired by Assassin's Creed that I called Creed. A theme is mostly a list of colours and a folder of wallpapers. The colours were quick. The wallpapers were the interesting part.

Some are old paintings in the public domain, from Wikimedia Commons. The rest I generated on my own PC with Stable Diffusion XL. I did it with Claude Code running the commands while I said what I wanted changed.

![A longship with a dragon prow in a dark fjord](/blog/local-wallpapers/valhalla-longship.jpg)

I've written up every part of the setup in a [separate guide](/blog/stable-diffusion-xl-amd-comfyui-guide).

## The setup

- An AMD Radeon RX 6700 XT
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI), which runs the models
- SDXL base 1.0, a 6.5GB model that makes the picture
- Real-ESRGAN x4plus, a 64MB model that enlarges it

Most guides assume an Nvidia card. AMD uses ROCm, and ROCm doesn't officially list the 6700 XT. One environment variable tells it to treat the card as its supported sibling:

```bash
cd ~/code/repos/ComfyUI
HSA_OVERRIDE_GFX_VERSION=10.3.0 .venv/bin/python main.py --listen 127.0.0.1 --port 8188
```

`--listen 127.0.0.1` keeps it on my machine only. The first image took 574 seconds. Later ones took under a minute, though a few ran to about two.

## How a picture gets made

The model starts with random noise and removes it a step at a time, nudged by your text, until a picture is left.

1. **Text encoding.** The prompt is turned into numbers the model can use.
2. **Noise.** A small grid of random values is created. It's 168 by 96 for a 1344 by 768 picture.
3. **Sampling.** The model cleans up that grid over 30 steps, steering towards the prompt.
4. **Decoding.** The grid is turned into real pixels.
5. **Upscaling.** The second model enlarges it, and it's resized to 2560 by 1440.

The settings that mattered:

| Setting | What it does | What I used |
|---|---|---|
| Seed | Picks the starting noise. Same seed and settings, same picture. | any number, written down |
| Steps | How many passes of cleaning up | 30 |
| CFG | How hard it follows the prompt | 7 |
| Negative prompt | Things to steer away from | text, logos, watermarks |
| Denoise | How much of an existing picture gets repainted | 0.5 to 0.8 |

## Getting the picture I wanted

My first Creed image was a hooded figure sitting on a rooftop. It looked good, but it was calm. I wanted it ominous, with the figure crouching and metal glinting under the cloak.

![The first try: a figure in a red cloak sitting above a city at dusk](/blog/local-wallpapers/creed-first-try.jpg)

**Repainting the old image barely helped.** Image-to-image starts from your picture instead of pure noise. At the strengths I tried, it got somewhat darker, but the layout and pose stayed put.

**New images with plain wording didn't crouch.** I asked for "crouching" and mostly got people standing. This worked much better: "crouched low on his haunches, perched like a gargoyle", with "standing upright" in the negative prompt.

**Drafts first.** I skipped the upscale, made several seeds, and picked one. Then I ran that seed again at full size.

![The final version: a crouched figure holding a blade under a red sky](/blog/local-wallpapers/creed-crouch.jpg)

## Fixing one part of a picture

My second image had the right pose and no blade.

![Before: a crouched figure above a city, with empty hands](/blog/local-wallpapers/wall-before.jpg)

Generating again would have lost the pose. Instead I used inpainting: draw a mask over the hands, and only that area gets repainted, with its own prompt about a steel dagger. I tried three seeds. One gave me a dagger.

![After: the same picture with a dagger in the figure's hand](/blog/local-wallpapers/wall-after.jpg)

## One thing that caught me out

Omarchy copies a theme when you apply it. I added two wallpapers after applying Creed and they never showed up. Applying the theme again fixed it:

```bash
omarchy theme set creed
```

## What I learnt

- Write down the prompt and seed for anything you like. Without them you can't make it again.
- Words about pose and layout are suggestions. Make several and choose.
- Change a small area with a mask rather than rolling the whole picture again.
- Check the licence for old paintings, and leave other people's logos and game art out.
