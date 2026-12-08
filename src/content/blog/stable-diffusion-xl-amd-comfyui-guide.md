---
title: "A guide to local image generation on an AMD card"
description: "Every part of running Stable Diffusion XL on your own PC with ComfyUI: the install, what each node and setting does, upscaling, repainting and inpainting."
tags: ["guide", "stable-diffusion", "comfyui", "amd", "linux"]
pubDate: 2026-12-07
draft: false
---

This is the setup behind [the wallpapers I made](/blog/local-ai-wallpapers-amd), explained part by part. I run it on Omarchy (Arch) with an AMD Radeon RX 6700 XT, which has 12GB of memory. Everything runs on the PC, with no account and no per-image cost.

## The parts

| Part | What it is | Its job |
|---|---|---|
| Graphics card | The hardware | Does the maths |
| ROCm | AMD's compute software | Lets programs use the card for more than graphics |
| PyTorch | A Python library | Runs the models on the card |
| ComfyUI | An app you use in the browser | Connects the steps together |
| SDXL base 1.0 | A model file, about 6.5GB | Makes the picture |
| Real-ESRGAN x4plus | A model file, about 64MB | Makes it bigger |

A model is a large file of numbers learnt from training. It doesn't hold a library of pictures to paste together. It holds what it learnt about what pictures look like.

## Install

You need about 25GB of free disk, `git` and [`uv`](https://docs.astral.sh/uv/).

```bash
git clone --depth 1 https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python torch torchvision torchaudio \
  --index-url https://download.pytorch.org/whl/rocm7.1
uv pip install --python .venv/bin/python -r requirements.txt
```

The `.venv` folder is a private copy of Python for this one project, so nothing here touches the system's Python. The `--index-url` part matters: it fetches the AMD build of PyTorch.

Then the two models, each into its own folder:

```bash
curl -L -o models/checkpoints/sd_xl_base_1.0.safetensors \
  https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/resolve/main/sd_xl_base_1.0.safetensors
curl -L -o models/upscale_models/RealESRGAN_x4plus.pth \
  https://github.com/xinntao/Real-ESRGAN/releases/download/v0.1.0/RealESRGAN_x4plus.pth
```

Each model has its own licence. Read it before you sell anything you make.

## The AMD override

Every AMD chip has a code name. Find yours:

```bash
rocminfo | grep gfx
```

The 6700 XT is `gfx1031`, which ROCm doesn't officially support. Its close relative `gfx1030` is supported, so one variable tells ROCm to treat the card as that:

```bash
HSA_OVERRIDE_GFX_VERSION=10.3.0
```

The value is specific to this family of cards. Don't copy it for a different generation without checking.

Test it before going further:

```bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 .venv/bin/python -c \
  "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

You want `True` and your card's name. PyTorch calls it `cuda` even on AMD.

## Start it

```bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 .venv/bin/python main.py --listen 127.0.0.1 --port 8188
```

Open `http://127.0.0.1:8188`. The address `127.0.0.1` means only your own machine can reach it. Press `Ctrl+C` in the terminal to stop it.

## The nodes

ComfyUI shows each step as a box, called a node, with wires between them. Double-click an empty space to search for one. The basic text to picture setup is six nodes:

```text
Load Checkpoint ─┬─> CLIP Text Encode (what you want) ──┐
                 ├─> CLIP Text Encode (what to avoid) ──┤
                 │              Empty Latent Image ─────┤
                 └──────────────────────────────────> KSampler ─> VAE Decode ─> Save Image
```

**Load Checkpoint** opens the SDXL file. It has three things inside: the model that removes noise, the text encoders (CLIP), and the VAE.

**CLIP Text Encode** turns your words into numbers. You use two: one for the prompt and one for the negative prompt.

**Empty Latent Image** sets the size. A latent is a compressed version of a picture, eight times smaller on each side. Working on it is much faster than working on full pixels. SDXL works best at around one megapixel, so I use 1344 by 768 for widescreen.

**KSampler** does the work. It fills the latent with random noise, then removes the noise step by step towards your prompt.

**VAE Decode** turns the finished latent into real pixels.

**Save Image** writes it to the `output` folder.

## The settings

All of these are on the KSampler.

- **seed** picks the starting noise. Same seed, prompt and settings give the same picture. ComfyUI changes the seed after each run by default, so set *control after generate* to *fixed* when you want to keep one.
- **steps** is how many rounds of noise removal. I use 30. More takes longer and soon stops helping.
- **cfg** is how strictly it follows the prompt. I use 7. Low values drift from your words, high values look harsh.
- **sampler_name** is the method used to remove noise. I use `dpmpp_2m`.
- **scheduler** is how much noise comes off at each step. I use `karras`.
- **denoise** is how much of the starting image gets replaced. Leave it at 1.0 when starting from nothing.

## Writing prompts

- Say the style first: "dark oil painting".
- Describe what you'd see, not the feeling alone. "Blood red glow on the horizon, crows" does more than "scary".
- Be physical about poses. "Crouched on his haunches, perched like a gargoyle" worked where "crouching" often didn't.
- Put unwanted things in the negative prompt: `text, watermark, logo, blurry, deformed`.
- Change one thing at a time with a fixed seed, so you can tell what it did.

## Making it bigger

1344 by 768 is too soft for a 1440p screen. Add three nodes after VAE Decode:

1. **Load Upscale Model**: choose Real-ESRGAN.
2. **Upscale Image (using Model)**: makes it four times wider and taller, adding detail as it goes.
3. **Upscale Image**: resize to 2560 by 1440 with `lanczos` and a `center` crop.

When you're still choosing a picture, leave these off. Draft several seeds, then run the winner again with them on.

## Repainting a picture

To start from an existing picture, swap **Empty Latent Image** for **Load Image** followed by **VAE Encode**, and lower **denoise**:

- Around 0.3: a light touch.
- Around 0.5 to 0.7: new mood and details, similar layout.
- Near 1.0: close to a brand new picture.

This keeps the layout, which also means it won't easily change a pose.

## Inpainting: changing one area

1. Load the picture, right-click it and open the mask editor.
2. Paint over the part to change, then save.
3. After **VAE Encode**, add **Set Latent Noise Mask** and connect your mask.
4. Write a prompt for that area only, such as "gloved hand holding a steel dagger".
5. Set **denoise** around 0.8 and try a few seeds.
6. Add **Image Composite Masked** after decoding, to paste only the masked area back onto the original.

The last step is there because encoding and decoding changes a picture very slightly everywhere.

## How long it takes

On my 6700 XT the very first image took 574 seconds. After that, a draft took about 36 seconds and an upscaled one usually 40 to 50, with a few nearer two minutes.

## When something goes wrong

| Problem | Try |
|---|---|
| `False` from the test command, or a crash about an invalid device function | Check the override is set on the same line as the command |
| Out of memory | Close games and other GPU-heavy apps, or lower the size |
| A different picture every run | Set the seed to *fixed* |
| The model isn't in the list | Check the file is in the right `models` folder and press `R` to refresh |
