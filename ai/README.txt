Mixdeck STEM AI model
=====================
htdemucs-v1.part1 ... part20 are one ONNX file (HT-Demucs v4, 4 stems: drums, bass, other, vocals)
split into 20 pieces of about 8.7 MB so they can be uploaded through the GitHub website.
Mixdeck downloads and joins them by itself. Keep all 20 files in this "ai" folder next to index.html.

Model: Hybrid Transformer Demucs (htdemucs, checkpoint 955717e8) by Alexandre Defossez et al., Meta AI.
https://github.com/facebookresearch/demucs - MIT License, Copyright (c) Meta Platforms, Inc. and affiliates.
Exported to ONNX with demucs-onnx (MIT), constant-folded, weights stored as float16 (compute in float32).
