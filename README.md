# Mistic Spatial-VLM-2B Stage 7

Stage 7 (`rover-r7-g1-math`) is a 2B vision-language model fine-tuned from Qwen2-VL-2B-Instruct for simulated cross-embodiment spatial reasoning. The same vision-language weights propose single-waypoint actions for the 4WD Rover and Unitree G1. The G1 trials used a separate System 0 locomotion policy.

## Model files

Download `spatial-vlm-2b-rover-r7-g1-math-Q4_K_M-mmproj-Q8_0.zip` from the [Stage 7 release](https://github.com/tomamateimihaii/mistic-spatial-vlm/releases/tag/stage-7). Extract both GGUF files into the same directory. With a Qwen2-VL-compatible llama.cpp build, use `spatial-vlm-2b-Q4_K_M.gguf` as the language model and `mmproj-spatial-vlm-2b-Q8_0.gguf` as the vision projector.

- Variant `rover-r7-g1-math`, checkpoint `checkpoint-600`
- Q4_K_M language weights and Q8_0 vision projector
- Archive size 1,698,952,726 bytes
- SHA-256 `47d3de6b625a63f5ae2b756dbfee5eaae0cebdaff23ee4cd3e919eb50d7fa5cf`
- Apache 2.0 license included in the archive

## Verified simulator results

| Metric | Stage 7 |
|---|---:|
| Collision-free navigation | 93/100 |
| 4WD Rover | 49/50 |
| Unitree G1 | 44/50 |
| Collisions | 0 |
| Median inference on RTX 3050 Laptop 4 GB | 258 ms |
| Sampled peak VRAM | 2.56 GB |
| Visual math at 128 visual tokens | 59/100 |

Navigation uses the single-slot n-gram profile with a 64-visual-token limit and a 50 Hz local safety shield. Inference latency measures the model request. The simulated motion controller runs separately.
