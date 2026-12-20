<div align="center">

# HYPERFLOW NODE STUDIO

**Node-based AI studio for images and video. Runs locally on your own NVIDIA GPU.**

Powered by [WanGP](https://github.com/deepbeepmeep/Wan2GP) · Stable v3.2.8 · Windows · Free

[**Download for Windows**](../../releases/latest) · [Website](https://hyperflow-wgp.pages.dev) · [Discord](https://discord.gg/NyEMczx6a)

<img src="docs/images/01-hero.jpg" alt="Hyperflow Node Studio, Stable release" width="100%">

</div>

---

## What is HYPERFLOW NODE STUDIO?

HYPERFLOW NODE STUDIO is a desktop app that turns AI image and video generation into a visual workflow. You wire nodes together on a canvas (prompts, reference pictures, LoRAs, models, outputs) and press **Generate**. Generation runs on your own PC through the WanGP inference engine, so there is no subscription and no cloud queue. Cloud providers such as ChatGPT and Gemini can be used from the same canvas when you want them.

The app is built with Rust and Tauri v2 (Windows, 64-bit). It ships as a normal installer, keeps your projects on your own disk, and downloads AI models only with your permission.

> Bahasa Indonesia: ringkasan ada di bagian [Ringkasan Bahasa Indonesia](#ringkasan-bahasa-indonesia) di bawah.

## Highlights

| | |
|---|---|
| **Node workflow canvas** | Build prompts, references, LoRAs and outputs visually. Groups / Frames have their own Picture and Video output port, so a whole group of references can be wired straight into Generate. Save and reuse workflows as Templates. |
| **Local generation** | Text-to-image, multi-reference image editing, text/image-to-video with Start and End frames, Extend / Continue Video, all on your GPU through WanGP (Wan, Qwen, Z-Image, LTX and more, depending on the models you install). |
| **Cloud and agent providers** | Use ChatGPT, Google Gemini or Claude accounts from the Generate and Vision nodes next to your local models. Local Ollama models are supported for prompt help. |
| **AI Agents** | A chat agent that reads the engines and models on your PC, wires nodes for you, tidies the canvas, and helps write prompts. It builds nodes together and arranges them in a clean grid. |
| **Image Studio** | Layered editor with AI Edit brush (inpaint), Expand (outpaint) with smooth seams, crop, paint, upscale and PSD export. |
| **Video Studio and Enhancement** | Trim and assemble clips, import and export ProRes / MOV, image and video upscaling with Real-ESRGAN, SwinIR, HAT, SeedVR2 and FlashVSR, optional FastDVDnet denoise. |
| **RotoMask and Chroma Key** | Pick a subject by text, box or click with SAM 3 and track it through video (alpha PNG, ProRes 4444 alpha, mask export), or key out a background with Chroma Key Studio. |
| **3D Studio** | A Blender-style viewport that exports depth and ambient-occlusion passes for use as references. |
| **LoRA Manager** | Pick LoRAs from a popup, search Civitai and Hugging Face, convert to safetensors automatically. |
| **Storyboard and Shot List** | Plan shots, generate a picture per shot with `@Picture` references, then move on to video. |
| **Prompt tools** | A Short Prompt Auto-Translate node (Indonesian to English) between a Text Prompt and Generate, a Training / Prompt Agent that learns your style, and `@mention` references inside prompts. |
| **Monitor and housekeeping** | CPU, GPU, VRAM, RAM and Disk monitor on the canvas, automatic cache cleaner, project dashboard, built-in update check. |
| **Look and feel** | HYPERFLOW purple and orange theme with a ComfyUI-style grid canvas, optional skins, English and Indonesian UI, and touch / LAN access from a phone on your own network. |

## Gallery

<table>
<tr>
<td width="50%"><img src="docs/images/02-nodes.jpg" alt="Node workflow"><br><b>Node workflow.</b> Connect prompts, pictures, video and audio on one canvas, or let the built-in agent build the graph for you.</td>
<td width="50%"><img src="docs/images/03-image.jpg" alt="Image Studio"><br><b>Image Studio.</b> Layers, AI Edit brush, and Expand that extends any picture beyond its borders.</td>
</tr>
<tr>
<td><img src="docs/images/04-video.jpg" alt="Video Studio"><br><b>Video Studio.</b> Plan scenes on a storyboard, generate clips with local models, then extend and continue them shot by shot.</td>
<td><img src="docs/images/05-enhance.jpg" alt="Enhancement Studio"><br><b>Enhancement Studio.</b> Upscale images and video, denoise, and interpolate frames, with before/after compare.</td>
</tr>
<tr>
<td><img src="docs/images/06-studios.jpg" alt="Chroma Key, RotoMask and 3D Studio"><br><b>More studios.</b> Chroma Key, RotoMask (click to select and track subjects through video) and 3D Studio.</td>
<td><img src="docs/images/07-templates.jpg" alt="Templates"><br><b>Templates.</b> Browse the community gallery, open a ready-made workflow in one click, or share your own.</td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/08-ai.jpg" alt="Cloud or local"><br><b>Cloud or local, your choice.</b> Plug in ChatGPT, Google or Claude, or run open models on your own GPU, powered by WanGP. Sign-up is open to everyone.</td>
</tr>
</table>

> Some features need extra models that you download inside the app. Nothing is downloaded without your confirmation.

## System requirements

- Windows 10 or 11, 64-bit
- NVIDIA GPU (RTX 30-series or newer recommended, 12 GB VRAM or more is ideal)
- 32 GB RAM recommended (16 GB minimum)
- About 20 GB of disk for the app and runtime, plus space for models (often tens of GB)
- Internet is needed for sign-in, model downloads and update checks only. Generation runs locally.

macOS and Linux are not supported yet.

## Install

1. Open the [latest release](../../releases/latest) and download `Hyperflow Node Studio Stable v3.2.8.exe`.
2. Optional: check the file against the `.sha256` file from the same release.
   ```powershell
   Get-FileHash ".\Hyperflow Node Studio Stable v3.2.8.exe" -Algorithm SHA256
   ```
3. Run the installer. Windows SmartScreen may warn about an unrecognised publisher; choose **More info**, then **Run anyway**.
4. Start **HYPERFLOW NODE STUDIO** from the shortcut.

## First run

1. **Create an account.** Sign-up is open to everyone. Choose *Create an account* on the sign-in page, enter your email and a password, confirm the email we send you, then sign in.
2. **Follow the setup guide.** It installs the WanGP runtime and asks you to accept its license.
3. **Pick a model and generate.** Download the models you want (always with confirmation), wire Prompt, Picture and Generate nodes, and press Generate.

## Credits and licenses

HYPERFLOW NODE STUDIO is built on top of other people's work:

- **[WanGP](https://github.com/deepbeepmeep/Wan2GP)** by deepbeepmeep is the local inference engine. HYPERFLOW wraps it in a node canvas. WanGP is installed separately from inside the app, under its own license, which restricts commercial use. HYPERFLOW is **not officially affiliated with or endorsed by** the WanGP project. Full credit to its developers.
- AI models (Wan, Qwen, Z-Image, LTX, SAM 3, and others) belong to their creators and are used under their own licenses. Check each model's license before any commercial use.
- Upscalers and tools: Real-ESRGAN, SwinIR, HAT, SeedVR2, FlashVSR and FastDVDnet, each under its own license.
- App framework: Rust, [Tauri](https://tauri.app), React, React Flow and many other open-source libraries, under their respective licenses.
- Optional agent integrations (ChatGPT / Codex, Gemini, Claude, Ollama) are separate products with their own terms. Their command-line tools are installed with your permission.

HYPERFLOW NODE STUDIO is free and non-commercial. It is shared in the spirit of the WanGP license.

## Support and community

- Website: https://hyperflow-wgp.pages.dev
- Discord: https://discord.gg/NyEMczx6a (bug reports, feedback, help)
- Bugs and ideas can also be posted in this repository's **Issues**.

Developed by **Ypixel**.

---

## Ringkasan Bahasa Indonesia

**HYPERFLOW NODE STUDIO** adalah aplikasi desktop untuk membuat gambar dan video AI lewat alur kerja berbasis node. Kamu menyambungkan node (prompt, gambar acuan, LoRA, model, output) di kanvas lalu menekan **Generate**. Proses berjalan lokal di GPU NVIDIA milikmu lewat mesin WanGP, tanpa langganan dan tanpa antrean cloud.

**Fitur utama:** kanvas node dengan Group/Frame yang punya port Picture dan Video sendiri, generate lokal (gambar, video, Extend Video), ChatGPT / Gemini / Claude sebagai opsi, AI Agent yang menyusun node, Image Studio berlapis (AI Edit, Expand, PSD), Video Studio dan Enhancement (upscale, denoise, ProRes), RotoMask dan Chroma Key, 3D Studio, LoRA Manager, Storyboard, node Auto-Translate (ID ke EN), monitor CPU/GPU/RAM/Disk, dan UI dua bahasa.

**Kebutuhan:** Windows 10/11 64-bit, GPU NVIDIA (RTX 30 ke atas, VRAM 12 GB ideal), RAM 32 GB disarankan, sekitar 20 GB disk ditambah ruang untuk model.

**Instal:** unduh `Hyperflow Node Studio Stable v3.2.8.exe` dari [Releases](../../releases/latest), jalankan, lalu buat akun di dalam aplikasi (pendaftaran terbuka untuk semua). Ikuti panduan pertama untuk memasang runtime WanGP.

**Catatan:** gratis dan non-komersial sesuai lisensi WanGP. Aplikasi ini tidak berafiliasi resmi dengan WanGP. Model AI diunduh terpisah dan hanya dengan izinmu.
