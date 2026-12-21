# Offlens model packs

On-demand model packs downloaded by the [Offlens](https://github.com/owlzworks/offlens) app at first use. Packs are distributed as GitHub Release assets.

| Pack | Model | License | Size |
|---|---|---|---|
| face-restore v1 | GFPGAN v1.4 (fp16) | Apache-2.0 — © Tencent ARC ([GFPGAN](https://github.com/TencentARC/GFPGAN)) | 170 MB |
| depth v1 | Depth Anything V2 **Small** (fp16 weight storage) | Apache-2.0 — ([Depth-Anything-V2](https://github.com/DepthAnything/Depth-Anything-V2); only the Small checkpoint is Apache-2.0) | 50 MB |
| select v1 | MobileSAM encoder + SAM mask decoder (fp16 weight storage) | Apache-2.0 — ([MobileSAM](https://github.com/ChaoningZhang/MobileSAM), [Segment Anything](https://github.com/facebookresearch/segment-anything)) | 25 MB |

The fp16 conversion is byte-checked against fp32 (PSNR 74 dB on reference inputs). Each release lists the SHA-256 the app verifies after download.

The depth pack stores float32 weights as float16 + Cast (ONNX Runtime folds the casts at load, compute stays float32); its output matches the fp32 model (correlation 1.0000 on reference photos).
