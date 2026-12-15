# Browser-Local AI Image Detector — Technical Forensic Specification

Reference architecture and signal calibration notes for the client-side AI image inspection engine powering **[Image to Image Online](https://imagetoimage.online)** and the free **[AI Image Detector](https://imagetoimage.online/ai-image-detector)**.

## Why Browser-Local Forensics?
Most online AI detectors upload user photos to opaque cloud classifiers. Our implementation runs **100% locally inside the browser** (zero server upload) using deterministic binary parsing and canvas signal inspection.

## 5 Forensic Signals Evaluated
1. **Binary Metadata & Provenance (`PNG tEXt/iTXt`, `EXIF`, `XMP`, `C2PA`)**
   - Parses raw PNG chunks and JPEG/WebP headers for Stable Diffusion `parameters`, ComfyUI workflow JSON, Midjourney/DALL-E/Flux/Adobe Firefly markers, and `c2pa` / `jumb` manifests.
   - Distinguishes genuine camera hardware EXIF (`Make`, `Model`, `FocalLength`, `ISOSpeedRatings`) from stripped social-media re-encodes.
2. **Diffusion Latent Grid Geometry**
   - Checks whether pixel dimensions match common diffusion 64px latent multiples (e.g. `1024x1024`, `1024x1536`, `1344x768`, `896x1152`).
3. **Laplacian High-Frequency Noise & 8x8 Smooth Block Ratio**
   - Measures high-frequency sensor grain variance vs. overly uniform synthetic surfaces.
4. **90% JPEG Error Level Analysis (ELA) Heatmap**
   - Re-encodes the canvas at 90% JPEG quality, computes per-pixel residual magnitude (`12x` amplified visualization), and surfaces compression inconsistency anomalies.
5. **HSV Saturation & RGB Spread Distribution**
   - Flags unnaturally concentrated hyper-saturated tails typical of uncalibrated diffusion renders.

## Live Tools
- **AI Image to Image Generator (Free Online):** [https://imagetoimage.online](https://imagetoimage.online)
- **Free Browser-Local AI Image Detector:** [https://imagetoimage.online/ai-image-detector](https://imagetoimage.online/ai-image-detector)
- **JFIF to JPG Converter (No Upload):** [https://imagetoimage.online/jfif-to-jpg](https://imagetoimage.online/jfif-to-jpg)
- **Live Changelog:** [https://imagetoimage.online/changelog](https://imagetoimage.online/changelog)

## Companion Browser-Local Privacy & Provenance Tools

- [SynthID & C2PA Provenance Inspector](https://imagetoimage.online/synthid-detector) — Inspect Google AI / SynthID metadata, C2PA Content Credentials, and ELA heatmaps locally with zero upload.
- [Lossless EXIF & GPS Metadata Remover](https://imagetoimage.online/exif-remover) — Strip JPEG APP1-APP15/COM segments and PNG text chunks losslessly in your browser.
- [All Browser-Local Image Specs](https://github.com/testxu-2016/browser-local-image-tools-spec)
