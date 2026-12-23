# 3D Diffusion Benchmark Gallery

Interactive side-by-side comparison of **3D diffusion base generators**, **mesh refiners**, and **texturing / PBR pipelines** run in ComfyUI on the same input turnaround images (seed 42).

**[→ View Live Comparison Gallery](https://renderious.github.io/3d-diffusion-benchmark/)**

## What Is Compared
- **3 subjects:** Fantasy Character, Hard Material Mech Walker, Large Ornamental Axe
- **Stage 1 · Base Generators (5):** TRELLIS.2 (SV), Pixal3D (SV), Pixal3D (MV), VecShape (SV), Hunyuan3D v2 (MV)
- **Stage 2 · Refiners Matrix:** Direct3D-V3 (SV MC, Sharp DC, MV MC) and Hi3D v1.0 (1024, Chain 512→1536) across all base meshes (watertight closed)
- **Stage 3 · Texturing & PBR (4):** TRELLIS.2 Native 2K, UltraTex v2 (2K Fast, 4K Fast, 4K Sharp PBR)
- **Interactive Compare Any 2:** Slider and dual-pane modes across front, profile, back, and close-up renders

> **Note:** This web build includes all **264 renders + 12 reference images** compressed to WebP for fast browsing. Raw `.glb` meshes (~4.4 GB total) and the local interactive 3D blind-comparison arena (*reFINE or Not*) are omitted due to GitHub file and repository size limits.
