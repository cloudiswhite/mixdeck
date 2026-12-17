Mixdeck STEM AI model
=====================
htdemucs-v1.part1 ... part8 are one ONNX file (HT-Demucs v4, 4 stems: drums, bass, other, vocals)
split into 8 pieces of about 22 MB so they can be uploaded through the GitHub website (25 MB limit per file).
Mixdeck downloads and joins them by itself. Keep all 8 files in this "ai" folder next to index.html.
Model: Hybrid Transformer Demucs (htdemucs, checkpoint 955717e8) by Alexandre Defossez et al., Meta AI.
https://github.com/facebookresearch/demucs - MIT License, Copyright (c) Meta Platforms, Inc. and affiliates.
Exported to ONNX with demucs-onnx (MIT), constant-folded, weights stored as float16 (compute in float32).
