# ashport-flux-comfyui

RunPod serverless ComfyUI endpoint for ashport DTG design generation using **Flux.1** + **DenRakEiw LayerDiffusion** for native transparent RGBA output.

## Workflow

**`ashport_flux_1024_to_4096_workflow.json`** — 1024px Flux generation → 4x upscale to 4096px → RGBA PNG

### Pipeline (12 nodes):
1. `UNETLoader` — loads `flux1-dev-fp8.safetensors`
2. `DualCLIPLoader` — loads `clip_l.safetensors` + `t5xxl_fp8_e4m3fn.safetensors`
3. `LoraLoaderModelOnly` — applies `layerlora.safetensors` (LayerDiffusion)
4. `EmptySD3LatentImage` — 1024×1024 latent canvas
5. `VAELoader` — loads `ae.sft`
6. `FluxLayerDiffuseStandaloneLoader` — initializes TransparentVAE from `TransparentVAE.pth`
7. `CLIPTextEncode` — positive prompt conditioning
8. `ConditioningZeroOut` — negative conditioning (empty)
9. `KSampler` — generates at 1024×1024, 20 steps, Euler
10. `FluxLayerDiffuseDecoderSimple` — decodes latent → RGBA at 1024×1024
11. `ImageScaleBy` — upscales 4x to 4096×4096 (lanczos)
12. `SaveTransparentImage` — outputs RGBA PNG

### Why 1024→4096 instead of direct 4096?
- Flux.1 at 1024px is fast and produces good DTG designs
- High-res fix adds denoising passes, LoRA complexity, and often breaks transparent output
- Upscaling at the end (ImageScaleBy) is reliable and fast
- 4096px gives the detail needed for print (DTG usually prints at 300dpi ~12"x12" = 3600px)

## DenRakEiw LayerDiffusion

Custom nodes: `FluxLayerDiffuseStandaloneLoader`, `FluxLayerDiffuseDecoderSimple`, `SaveTransparentImage`
Source: https://github.com/DenRakEiw/DenRakEiw_Nodes

## Build & Deploy

1. Go to [comfy.getrunpod.io](https://comfy.getrunpod.io)
2. Sign in with GitHub → select repo: **`614frako/ashport-flux-comfyui`**
3. Upload `ashport_flux_1024_to_4096_workflow.json`
4. Click Build → Deploys to RunPod serverless automatically

## Required Models (auto-downloaded by Dockerfile)

- `flux1-dev-fp8.safetensors` (~12GB)
- `clip_l.safetensors`, `t5xxl_fp8_e4m3fn.safetensors`
- `ae.sft`, `layerlora.safetensors`
- `TransparentVAE.pth`

## Endpoint Configuration

- **GPU**: RTX 4090 | **Idle timeout**: 300s | **Max workers**: 2
