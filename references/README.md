# Local Reference Materials (Not Committed to Git)

This directory holds **third-party AMD ISA reference documents and XML specifications** used during development and testing of Vega 10 (`gfx900` / MI25) support.

## Intellectual Property & Redistribution Notice

AMD's ISA reference PDFs and Machine-Readable ISA XML specification files are copyrighted by **Advanced Micro Devices, Inc.** and distributed by AMD under their own Specification Agreement (see page 2 of each PDF and the `<Copyright>` / license notices in the XML distribution), which restricts redistribution.

To respect AMD's intellectual property while keeping this repository fully reproducible:

- **All downloaded PDFs, XMLs, and archives in `references/` are gitignored** (see `.gitignore`) and are **never committed** to this repository.
- Contributors and users should download the reference materials directly from AMD / GPUOpen using the official links and commands below.

---

## Expected Local Directory Layout

```text
references/
├── README.md                                       (tracked in git)
├── AMD_GPU_MR_ISA_XML_2026_08_06.zip               (gitignored)
├── pdfs/                                           (gitignored)
│   ├── vega-shader-instruction-set-architecture.pdf
│   └── Vega_7nm_Shader_ISA_26November2019.pdf      (optional / future Vega 20 reference)
└── xmls/                                           (gitignored)
    ├── amdgpu_isa_cdna1.xml
    ├── amdgpu_isa_cdna2.xml
    ├── amdgpu_isa_cdna3.xml
    ├── amdgpu_isa_cdna4.xml
    ├── amdgpu_isa_cdna5.xml
    ├── amdgpu_isa_rdna1.xml
    ├── amdgpu_isa_rdna2.xml
    ├── amdgpu_isa_rdna3.xml
    ├── amdgpu_isa_rdna3_5.xml
    └── amdgpu_isa_rdna4.xml
```

---

## How to Download & Reproduce Locally

### 1. Official AMD Machine-Readable ISA XML Specifications (GPUOpen)

- **Landing page:** <https://gpuopen.com/machine-readable-isa/>
- **Direct latest archive link:** <https://gpuopen.com/download/machine-readable-isa/latest/>
- **Why we use it:** `amdgpu_isa_cdna1.xml` (CDNA 1 / `gfx908`) shares the `gfx9` encoding family with Vega 10 (`gfx900` / MI25) and serves as the official schema (`v1.1.1`) structural reference and unit test baseline. `amdgpu_isa_rdna1.xml` provides additional reference for graphics encodings.

```bash
mkdir -p references/xmls
curl -fSL -o references/AMD_GPU_MR_ISA_XML_2026_08_06.zip \
  "https://gpuopen.com/download/machine-readable-isa/latest/"
unzip -o references/AMD_GPU_MR_ISA_XML_2026_08_06.zip -d references/xmls
```

### 2. AMD Vega 10 (`gfx900` / Instinct MI25) ISA Reference PDF *(Primary Target)*

- **Official AMD Docs viewer page:** <https://docs.amd.com/v/u/en-US/vega-shader-instruction-set-architecture>
- **Legacy AMD TechDocs redirect (MI25 ISA):** <https://www.amd.com/system/files/TechDocs/vega-shader-instruction-set-architecture.pdf> *(redirects to the `docs.amd.com` page above)*
- **Document title:** *"Vega" Instruction Set Architecture Reference Guide* (27-January-2020, 296 pages)
- **How to download:**
  - Open <https://docs.amd.com/v/u/en-US/vega-shader-instruction-set-architecture> in a browser and click **Download PDF**, saving it to `references/pdfs/vega-shader-instruction-set-architecture.pdf`; **or**
  - Download directly from the `docs.amd.com` Fluid Topics document endpoint served by that page:

```bash
mkdir -p references/pdfs
curl -fSL -o references/pdfs/vega-shader-instruction-set-architecture.pdf \
  "https://docs.amd.com/api/khub/documents/7wRUzLpZ~JcaXrupC32ZVA/content"
```

### 3. AMD Vega 20 / 7nm (`gfx906` / Instinct MI50) ISA Reference PDF *(Optional)*

- **Official GPUOpen PDF link:** <https://gpuopen.com/download/Vega_7nm_Shader_ISA_26November2019.pdf>
- **Document title:** *"Vega" 7nm Instruction Set Architecture Reference Guide* (26-November-2019, 298 pages)

```bash
mkdir -p references/pdfs
curl -fSL -o references/pdfs/Vega_7nm_Shader_ISA_26November2019.pdf \
  "https://gpuopen.com/download/Vega_7nm_Shader_ISA_26November2019.pdf"
```

### 4. Other Official AMD GPU ISA PDFs (ROCm Documentation Index)

All official CDNA, RDNA, Vega, and GCN ISA PDF links are maintained in AMD's ROCm documentation index:

- **ROCm GPU Architecture Index:** <https://rocmdocs.amd.com/en/latest/_sources/reference/gpu-arch/index.md>

---

## Verification Checksums (SHA-256)

To verify you have the exact same revisions referenced during development:

```text
8d3eee735defd9264321fe4ad51137d9b0eb38db99502adfb8b783325ae5937c  references/pdfs/vega-shader-instruction-set-architecture.pdf
d71ebb6d5d0f7451c54ce41990207e330aeca9c35aaab4023e2d8b0559bef0a2  references/pdfs/Vega_7nm_Shader_ISA_26November2019.pdf
82404f1126761b7877595b622afa7e1f311f2f41e89a3abe9aaf8ad045c082e2  references/AMD_GPU_MR_ISA_XML_2026_08_06.zip
7522b4fdb5b388153450abd3470e6eafa82b87d3ffed13929ea090ee93ddb815  references/xmls/amdgpu_isa_cdna1.xml
f60248605e8c4cb9ae29130ce3114142467d953a3f1c57a1b0ca6d8de014e722  references/xmls/amdgpu_isa_rdna1.xml
```

Verify locally with:

```bash
sha256sum references/pdfs/*.pdf references/AMD_GPU_MR_ISA_XML_2026_08_06.zip references/xmls/amdgpu_isa_cdna1.xml references/xmls/amdgpu_isa_rdna1.xml
```
