# tela issue #94 — repro assets

Public assets for [sfumato-ai/tela#94](https://github.com/sfumato-ai/tela/issues/94)
("Dialogue loops while static framing repeats across windows").

All files here were used / produced by the **passing** run:

- engine `tela 0.5.1 (abi v4)`, Windows 11
- RTX 4080 SUPER 32 GB, driver 621.14, sm_89, 128 GB RAM
- checkpoint `Minimax-h3_Singularity_ref2va_Pruned_v1.3_int8.safetensors`
- `--sampler lcm --cfg 1.0 --steps 6 --lora pika_h3_flex_ref2va_v1_bf16:1`
- `--size 1056x608 --frames 1314` (54.75 s @ 24 fps)
- `--window-frames 209 --window-overlap 39 --window-rope local --window-blend warmup:4:5`
- 8 beats separated by `||` on standalone lines (`\n\n||\n\n`), 0 single `|`
- 7 reference images at `:0.5mp`, reference audio merged into a single `<Audio 1>` (6.58 s + 7.44 s = 14.05 s)
- wall time 16 m 33 s, peak VRAM 25.5 GB, GPU 100 %, 318–320 W, 68–70 °C

Result: **no dialogue repetition**, each beat spoken once. For contrast, the same storyboard on
`0.4.22`–`0.4.35` re-spoke the last line and re-froze the previous framing in the final window.

## Contents

| file | what |
|---|---|
| `images/P1_courtyard.png` | `--ref` #1 · `<Picture 1>` courtyard plate |
| `images/P2_li_jinghui_two_view.png` | `--ref` #2 · `<Picture 2>` male lead, two-view sheet |
| `images/P3_chuntao_two_view.png` | `--ref` #3 · `<Picture 3>` female lead, two-view sheet |
| `images/P4_cloth_shoulder_bag.png` | `--ref` #4 · `<Picture 4>` cloth shoulder bag |
| `images/P5_peach_candy.png` | `--ref` #5 · `<Picture 5>` peach-coloured candy |
| `images/P6_honey_candy.png` | `--ref` #6 · `<Picture 6>` honey-yellow candy |
| `images/P7_rice_candy.png` | `--ref` #7 · `<Picture 7>` rice-white candy |
| `audio/ref_merged_6.58s_plus_7.44s.wav` | the exact merged `<Audio 1>` (14.05 s) fed to the engine |
| `prompt.txt` | the exact 10296-char prompt file, verbatim |
| `cli.txt` | the exact CLI the frontend built |
| `video/out_55s_1056x608_0.5.1.mp4` | output, 54.75 s, 1056×608, 24 fps, AAC |

Note: the run produced **one continuous take** rather than the 8 hard cuts in our storyboard —
blocking, props and all 8 lines are correct, so this is a framing/storyboard question, not the loop bug.
