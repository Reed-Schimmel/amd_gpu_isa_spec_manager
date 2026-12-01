# Vega ISA Notes & Resources

## Fork Goal

Add AMD Machine-Readable GPU ISA specification support for **Vega 10 (`gfx900` / AMD Instinct MI25)** — *primary focus* — with optional future expansion to **Vega 20 (`gfx906` / 7nm)**.

## Reference Materials (Gitignored)

All third-party AMD ISA reference PDFs and official GPUOpen XML specifications are stored locally in `references/` and **gitignored** to respect AMD's Specification Agreement and IP terms.

See **[`references/README.md`](../../references/README.md)** for:
- Exact official AMD / GPUOpen download links and `curl` / `unzip` reproduction steps
- SHA-256 verification checksums for the Vega 10 (`gfx900` / MI25) PDF, Vega 7nm PDF, and GPUOpen Machine-Readable ISA XML package (`amdgpu_isa_cdna1.xml`, etc.)

### Additional Reference Links

- AMD ROCm GPU Architecture Documentation Index (all CDNA, RDNA, Vega, and GCN ISA PDFs): <https://rocmdocs.amd.com/en/latest/_sources/reference/gpu-arch/index.md>
- AMD GPUOpen Machine-Readable ISA XML specs (CDNA 1–5 & RDNA 1–4): <https://gpuopen.com/machine-readable-isa/>
- TechPowerUp Vega ISA mirror (for reference): <https://www.techpowerup.com/gpu-specs/docs/amd-vega-isa.pdf>

## Helpful Blogs & Learning Resources

### AMD GCN / Vega ISA First Dive
- **Link:** <https://giordi91.github.io/post/vegaisa/>
- **Overview:** Practical walkthrough of disassembling and inspecting HLSL shaders on a **Vega 64 (`gfx900`)** GPU.
- **Highlights:**
  - **Tooling for generating and inspecting Vega disassembly:** Radeon GPU Analyzer (RGA, e.g. `-c gfx900`), Radeon GPU Profiler (RGP), CodeXL, PIX, and Shader Playground.
  - **ISA details explored:** `V_INTERP_P[1,2]_F32` LDS interpolation, `MAC` vs `MAD`, VOP3 output modifiers (`OMOD` and `CLAMP` for free `saturate()`), inline literal constants, and `EXP` / FP32-to-FP16 export packing.
  - **Rapid Packed Math (RPM):** Using `min16float` in HLSL to emit Vega's packed FP16 (`*_pk_*`) instructions and avoiding unnecessary FP32 up-cast/down-cast on render target export.
  - **Further references cited in the post:**
    - Michal Drobot — Digital Dragons 2014 presentation (<https://www.youtube.com/watch?v=Bmy3Tt3Ottc&t=10s>)
    - Matthäus G. Chajdas — Intro to Compute Shaders (<https://anteru.net/blog/2018/intro-to-compute-shaders/>)
    - Fabian Giesen — A trip through the graphics pipeline (<https://fgiesen.wordpress.com/2011/07/06/a-trip-through-the-graphics-pipeline-2011-part-6/>)
