<!-- SECOURSES:START -->
<div align="center">

# rembg: Remove Image Backgrounds With Python and U2NET

**A command line tool and Python library by danielgatis that cuts out the subject of a picture. SECourses image to 3D apps use rembg to prepare your photos.**

<a href="https://www.patreon.com/posts/117470976"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="TRELLIS Image to 3D: 1-Click Installers With Multi-Image Input"></a>
<a href="https://furkangozukara.com/apps/trellis-image-to-3d-1-click-installers-with-multi-image-input/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=gwpUtV7rCbM"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[TRELLIS Image to 3D: 1-Click Installers With Multi-Image Input](https://www.patreon.com/posts/117470976)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [danielgatis/rembg](https://github.com/danielgatis/rembg)

rembg removes the background from a picture, a folder or a stream of images and saves the result with transparency. It runs on the CPU or on an NVIDIA GPU.

The SECourses TRELLIS app uses rembg with the U2NET model to cut out your object before it builds the 3D mesh. This copy is from December 2022. For hair, video and green screen work, Cutout Studio has much newer models.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=gwpUtV7rCbM"><img src="https://img.youtube.com/vi/gwpUtV7rCbM/maxresdefault.jpg" width="100%" alt="Cut Out Hair Strand by Strand: AI Background Remover for Photos and Video, Green Screen and Mocap"></a><br><a href="https://www.youtube.com/watch?v=gwpUtV7rCbM"><b>Cut Out Hair Strand by Strand: AI Background Remover for Photos and Video, Green Screen and Mocap</b></a><br><a href="https://furkangozukara.com/videos/how-to-remove-backgrounds-key-green-screen-mask-objects-and-capture/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [TRELLIS Image to 3D: 1-Click Installers With Multi-Image Input](https://furkangozukara.com/apps/trellis-image-to-3d-1-click-installers-with-multi-image-input/): TRELLIS V10 turns one image or 2 to 4 views of an object into a textured GLB mesh, a Gaussian splat PLY and an MP4 turntable preview, with low VRAM presets.
- [Remove Background With AI Locally for Free: Photos and Video](https://furkangozukara.com/guides/remove-background-ai-locally-birefnet/): Free offline background removal with BiRefNet on your own GPU or CPU, tested on Windows: steps for photos, folders and video, which model, VRAM and speed.
- [Image to 3D Model with Local AI: Pixal3D vs TRELLIS.2 Tested](https://furkangozukara.com/guides/image-to-3d-model-ai-local/): Turn one photo into a 3D model on your own GPU: Pixal3D vs TRELLIS.2 in ComfyUI and our Hi3DGen app, tested with times, VRAM, print fixes and texturing.
- [AI Background Removal 2027: Green Screen, Rotoscoping, Mocap](https://furkangozukara.com/courses/ai-background-removal-2027-green-screen-rotoscoping-mocap/): Remove background from video & photos with a local AI background remover.

## 🧩 Related SECourses apps and posts

- **[SECourses Cutout Studio V1: AI Background Remover & Motion Capture](https://www.patreon.com/posts/121679760)**: SECourses Cutout Studio V1.0 removes backgrounds from pictures and video and turns videos of people into FBX, BVH and Unreal Engine 5 motion capture. ([guide](https://furkangozukara.com/apps/secourses-cutout-studio-v1-ai-background-remover-motion-capture/))
- **[TripoSR Premium Gradio App: Fast Image to 3D With 1-Click Installers](https://www.patreon.com/posts/141896910)**: TripoSR premium app makes fast feedforward 3D reconstruction from a single image, significantly improved over the official VAST-AI-Research repo app. ([guide](https://furkangozukara.com/apps/triposr-premium-gradio-app-fast-image-to-3d-with-1-click-installers/))
- **[Ultimate Image Processing App: 1-Click Batch Cropping, SAM 3.1 Masking](https://www.patreon.com/posts/120352012)**: Ultimate Image Processing Premium turns raw photo folders into training-ready datasets with nine tools, from SAM 3.1 cropping to duplicate removal. ([guide](https://furkangozukara.com/apps/ultimate-image-processing-app-1-click-batch-cropping-sam-3-1-masking/))

## ❓ Questions and answers

**Which SECourses app uses rembg?**

The [TRELLIS image to 3D app](https://www.patreon.com/posts/117470976) prepares images without transparency with it, and its installer sets everything up.

**What is a better local background remover than rembg?**

[SECourses Cutout Studio](https://www.patreon.com/posts/121679760) runs RMBG-3.0, BEN3 and the BiRefNet models for photos, and VRMBG-3.0 for video.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# Rembg

[![Downloads](https://pepy.tech/badge/rembg)](https://pepy.tech/project/rembg)
[![Downloads](https://pepy.tech/badge/rembg/month)](https://pepy.tech/project/rembg/month)
[![Downloads](https://pepy.tech/badge/rembg/week)](https://pepy.tech/project/rembg/week)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://img.shields.io/badge/License-MIT-blue.svg)
[![Hugging Face Spaces](https://img.shields.io/badge/🤗%20Hugging%20Face-Spaces-blue)](https://huggingface.co/spaces/KenjieDec/RemBG)

Rembg is a tool to remove images background.

<p style="display: flex;align-items: center;justify-content: center;">
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/car-1.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/car-1.out.png" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/car-2.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/car-2.out.png" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/car-3.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/car-3.out.png" width="100" />
</p>

<p style="display: flex;align-items: center;justify-content: center;">
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/animal-1.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/animal-1.out.png" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/animal-2.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/animal-2.out.png" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/animal-3.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/animal-3.out.png" width="100" />
</p>

<p style="display: flex;align-items: center;justify-content: center;">
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/girl-1.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/girl-1.out.png" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/girl-2.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/girl-2.out.png" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/girl-3.jpg" width="100" />
  <img src="https://raw.githubusercontent.com/danielgatis/rembg/master/examples/girl-3.out.png" width="100" />
</p>

**If this project has helped you, please consider making a [donation](https://www.buymeacoffee.com/danielgatis).**

## Requirements

```
python: >3.7, <3.11
```

## Installation

CPU support:

```bash
pip install rembg
```

GPU support:

```bash
pip install rembg[gpu]
```

## Usage as a cli

After the installation step you can use rembg just typing `rembg` in your terminal window.

The `rembg` command has 3 subcommands, one for each input type:
- `i` for files
- `p` for folders
- `s` for http server

You can get help about the main command using:

```
rembg --help
```

As well, about all the subcommands using:

```
rembg <COMMAND> --help
```

### rembg `i`

Used when input and output are files.

Remove the background from a remote image

```
curl -s http://input.png | rembg i > output.png
```

Remove the background from a local file

```
rembg i path/to/input.png path/to/output.png
```

Remove the background specifying a model

```
rembg i -m u2netp path/to/input.png path/to/output.png
```

Remove the background returning only the mask

```
rembg i -om path/to/input.png path/to/output.png
```


Remove the background applying an alpha matting

```
rembg i -a path/to/input.png path/to/output.png
```

### rembg `p`

Used when input and output are folders.

Remove the background from all images in a folder

```
rembg p path/to/input path/to/output
```

Same as before, but watching for new/changed files to process

```
rembg p -w path/to/input path/to/output
```

### rembg `s`

Used to start http server.

To see the complete endpoints documentation, go to: `http://localhost:5000/docs`.

Remove the background from an image url

```
curl -s "http://localhost:5000/?url=http://input.png" -o output.png
```

Remove the background from an uploaded image

```
curl -s -F file=@/path/to/input.jpg "http://localhost:5000"  -o output.png
```

## Usage as a library

Input and output as bytes

```python
from rembg import remove

input_path = 'input.png'
output_path = 'output.png'

with open(input_path, 'rb') as i:
    with open(output_path, 'wb') as o:
        input = i.read()
        output = remove(input)
        o.write(output)
```

Input and output as a PIL image

```python
from rembg import remove
from PIL import Image

input_path = 'input.png'
output_path = 'output.png'

input = Image.open(input_path)
output = remove(input)
output.save(output_path)
```

Input and output as a numpy array

```python
from rembg import remove
import cv2

input_path = 'input.png'
output_path = 'output.png'

input = cv2.imread(input_path)
output = remove(input)
cv2.imwrite(output_path, output)
```

How to iterate over files in a performatic way

```python
from pathlib import Path
from rembg import remove, new_session

session = new_session()

for file in Path('path/to/folder').glob('*.png'):
    input_path = str(file)
    output_path = str(file.parent / (file.stem + ".out.png"))

    with open(input_path, 'rb') as i:
        with open(output_path, 'wb') as o:
            input = i.read()
            output = remove(input, session=session)
            o.write(output)
```

## Usage as a docker

Just replace the `rembg` command for `docker run danielgatis/rembg`.

Try this:

```
docker run danielgatis/rembg i path/to/input.png path/to/output.png
```

## Models

All models are downloaded and saved in the user home folder in the `.u2net` directory.

The available models are:

-   u2net ([download](https://github.com/danielgatis/rembg/releases/download/v0.0.0/u2net.onnx), [source](https://github.com/xuebinqin/U-2-Net)): A pre-trained model for general use cases.
-   u2netp ([download](https://github.com/danielgatis/rembg/releases/download/v0.0.0/u2netp.onnx), [source](https://github.com/xuebinqin/U-2-Net)): A lightweight version of u2net model.
-   u2net_human_seg ([download](https://github.com/danielgatis/rembg/releases/download/v0.0.0/u2net_human_seg.onnx), [source](https://github.com/xuebinqin/U-2-Net)): A pre-trained model for human segmentation.
-   u2net_cloth_seg ([download](https://github.com/danielgatis/rembg/releases/download/v0.0.0/u2net_cloth_seg.onnx), [source](https://github.com/levindabhi/cloth-segmentation)): A pre-trained model for Cloths Parsing from human portrait. Here clothes are parsed into 3 category: Upper body, Lower body and Full body.
-   silueta ([download](https://github.com/danielgatis/rembg/releases/download/v0.0.0/silueta.onnx), [source](https://github.com/xuebinqin/U-2-Net/issues/295)): Same as u2net but the size is reduced to 43Mb.

### How to train your own model

If You need more fine tunned models try this:
https://github.com/danielgatis/rembg/issues/193#issuecomment-1055534289


## Some video tutorials

- https://www.youtube.com/watch?v=3xqwpXjxyMQ
- https://www.youtube.com/watch?v=dFKRGXdkGJU
- https://www.youtube.com/watch?v=Ai-BS_T7yjE
- https://www.youtube.com/watch?v=dFKRGXdkGJU
- https://www.youtube.com/watch?v=D7W-C0urVcQ

## References

- https://arxiv.org/pdf/2005.09007.pdf
- https://github.com/NathanUA/U-2-Net
- https://github.com/pymatting/pymatting

## Buy me a coffee

Liked some of my work? Buy me a coffee (or more likely a beer)

<a href="https://www.buymeacoffee.com/danielgatis" target="_blank"><img src="https://bmc-cdn.nyc3.digitaloceanspaces.com/BMC-button-images/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: auto !important;width: auto !important;"></a>

## License

Copyright (c) 2020-present [Daniel Gatis](https://github.com/danielgatis)

Licensed under [MIT License](./LICENSE.txt)
