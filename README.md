# 🖤 FLUX.2 Klein 9B Workflow: LoRA + Reference + Upscale

A text-to-image ComfyUI workflow for FLUX.2 Klein 9B (base, fp8). It includes three optional LoRA slots, a reference-image edit path, and a 1.5x detail upscale pass. Both optional groups start bypassed, so a first run is plain text-to-image. Size cheat sheet built in.

by BloodRaiNxp

![Workflow overview](images/WorkFlow.png?v=2)

## Also available

- **Klein_xp Finisher**: finish a picture you already have with inpaint and a 2x detail upscale. [GitHub](https://github.com/BloodRaiNxp/klein-xp-finisher-comfyui-workflow) ([Civitai](https://civitai.com/models/3076687))
- **Klein_xp Advanced**: text to image, reference edit, hires fix, inpaint, and a 2x detail upscale in one graph with a switch panel. [GitHub](https://github.com/BloodRaiNxp/klein-xp-advanced-comfyui-workflow) ([Civitai](https://civitai.com/models/3076663))

## Requirements

Use a recent ComfyUI build with FLUX.2 support. Every node in this graph is from `comfy-core` (v0.8.2). No third-party custom node packs are required. If nodes appear red or missing, update ComfyUI.

### Models

Put these files in the usual ComfyUI model folders, then confirm the names in the loader dropdowns:

| Role | Filename (as set in the workflow) | Typical folder |
| --- | --- | --- |
| Diffusion model | `flux-2-klein-base-9b-fp8.safetensors` | `models/diffusion_models` (or UNET) |
| Text encoder | `qwen_3_8b_fp8mixed.safetensors` | `models/text_encoders` (or CLIP) |
| VAE | `flux2-vae.safetensors` | `models/vae` |
| LoRA (optional) | `your_lora.safetensors` (placeholder) | `models/loras` |

In **Load Qwen3 8B (type flux2)**, the CLIP type must be `flux2`. A 4B text encoder, or any type other than `flux2`, will error or look wrong.

The three LoRA slots are pre-filled with the placeholder name `your_lora.safetensors`. Pick your own file in each slot you turn on. LoRA 1 starts on at strength `0.85`. LoRA 2 and LoRA 3 start bypassed at strength `1.0`. Only un-bypass a slot after a real LoRA file is selected.

## How to load

1. Open ComfyUI.
2. Drag `flux2_klein_9b_v2.json` onto the canvas, or use **Load**.
3. Confirm the diffusion model, text encoder, and VAE in the loader nodes.
4. If you are using a LoRA, select it in **LoRA 1** and add any trigger word the LoRA needs to the positive prompt.
5. Queue Prompt.

## Key settings

These defaults are already set in the graph:

| Setting | Value |
| --- | --- |
| Steps | 20 (try 28–30 for more detail; 50 max) |
| CFG | 5 (try 4 if colors look overcooked) |
| Sampler | euler (not euler ancestral) |
| Scheduler | Flux2Scheduler (not basic / normal / simple) |
| Size | 1024 × 1024 (any aspect ratio works) |
| LoRA 1 strength | 0.85 |
| Negative prompt | Works at CFG 4–5 |

Change size only on the **Width** and **Height** nodes. They feed both the scheduler and the empty latent, so those sizes stay matched.

If an image looks blurry or soft, the usual causes are the wrong scheduler, too few steps, or a size mismatch.

### Bypass vs mute

- Bypass a node with **Ctrl+B** (it turns purple; the signal still passes through).
- Do not use **Ctrl+M** (mute, grey). Muting breaks the chain and gives a "Missing connection" error.
- For a group, right-click the group title and choose **Set Group Nodes to Always** (on) or **Bypass Group Nodes** (off). Never choose **Set Group Nodes to Never** (that is mute).

### Reference Image group (starts bypassed)

Turn the group on, then load an image in **Reference Image**. It is scaled to about 1 megapixel, encoded, and attached to both prompts with `ReferenceLatent`, the same approach as ComfyUI's official Klein edit template. Output size still comes from Width and Height; set those to the reference image's aspect ratio for edits. While the group is on, an image must be selected or the run will error. When the group is bypassed, no image is needed.

### Upscale group (starts bypassed)

No extra upscale model is required. The base image is scaled 1.5× with lanczos, then a detail pass runs with the same model, LoRAs, prompt, and seed. Denoise defaults to `0.35` on the **Denoise 0.35** node: `0.25` stays closer to the base, `0.40`–`0.45` adds more new detail (and can drift). The upscale scheduler reads the new size automatically (1024 → 1536). Both images are saved: `Klein9B_LoRA` (base) and `Klein9B_upscaled`. 1.5× is a comfortable fit on 12 GB of VRAM; 2× (2048 px) should work but is slower.

Optional sharper upscale (not wired in): put `4x-UltraSharp.pth` in `models/upscale_models`, then replace **Upscale 1.5x** with Load Upscale Model → Upscale Image (using Model) → ImageScaleBy `0.375` (4× × 0.375 = 1.5× total).

### If you swap in a distilled Klein checkpoint

Use 4 steps, CFG `1.0`, and euler. The negative prompt is ignored at CFG 1. This workflow is set up for the base 9B model, not the distilled one.

## Files

- `flux2_klein_9b_v2.json` — the workflow
- `LICENSE` — CC BY 4.0 license

## License

This workflow is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You're free to use and share it, including commercially, as long as you credit **BloodRaiNxp** ([@BloodRaiNxp on X](https://x.com/BloodRaiNxp)).
