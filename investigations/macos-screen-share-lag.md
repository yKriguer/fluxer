# Scrolling stutter during macOS screen sharing

## Live reproduction

On November 30, 2026, a MacBook Air M4 (Mac16,12) running Fluxer Desktop `2026.1124.64728` began to feel hotter after about five minutes of screen sharing. Scrolling websites on the sharing Mac felt laggy and appeared to flicker. The encoder preference was **Hardware preferred**. The negotiated codec, active encoder, capture source type, selected resolution, and FPS were unrecorded. The macOS version checked on this machine was 27.0.1 (26A434).

| Local time (UTC−3) | Observation | macOS thermal state | Aggregate Fluxer CPU |
| --- | --- | --- | --- |
| 12:39 | Screen share started | — | — |
| 12:40:26 | Scrolling felt smooth | Nominal | 45.9% |
| 12:44:42 | Heat, flicker, and stutter reported | Fair | 60.5% |

Thermal state came from `ProcessInfo.processInfo.thermalState`. CPU values are point samples from `ps`, summed across eight Fluxer processes and expressed as a percentage of one logical CPU. These observations show when the symptoms appeared. Thermal throttling and encoder involvement remain unverified.

## Reproduction steps

1. On an Apple silicon Mac, record the macOS version, Fluxer Desktop build and channel, and whether the session is on battery or AC. Wait for nominal thermal state before each run.
2. Join a voice call with a viewer. Select **Hardware preferred** and share a non-sensitive browser window. Record the capture source, selected preset, resolution, FPS, and whether stream audio is enabled. If the original settings are unavailable, use the default **Screen Share** preset as a starting point.
3. Scroll the same long webpage periodically for 5–10 minutes. Record whether flicker or stutter appears on the sharing Mac, in the viewer's stream, or both, and how long after sharing it begins.
4. Capture voice diagnostics near the start and again at symptom onset. Record the negotiated codec, encoder implementation, captured and encoded dimensions, delivered FPS, and quality limitation reason when available. Sample Fluxer CPU and macOS thermal state at the same times.
5. Stop sharing and repeat the same scrolling workload as a control. If the symptom reproduces, repeat the screen share on an earlier known-good Fluxer build or the latest Canary with the same source, streaming settings, and browser workload. Report which builds reproduce and share relevant diagnostic fields with account and call identifiers removed.

## Sender scaling experiment

A local experiment on source revision `962e490d` applied the preset's pixel budget when the WebRTC sender used `maintain-framerate`. The default **Screen Share** preset uses a text content hint and already takes the scaling branch. The experiment was reverted.

Chromium 158.0.8127.37 sent a synthetic 3840 × 2160 canvas with scrolling text over a local WebRTC loopback on the M4. The sender target was 1920 × 1080 at 60 FPS with a 9 Mbps ceiling. Encoded dimensions are point samples after each phase.

| Codec | Test order | Original output | Experimental output | Sampled FPS in both phases |
| --- | --- | --- | --- | --- |
| VP8 | Original, then experiment | 1280 × 720 | 640 × 360 | 60 |
| VP8 | Experiment, then original | 1280 × 720 | 480 × 270 | 60 |
| H.264 | Experiment, then original | 2560 × 1440 | 1280 × 720 | 60 |

The experiment reduced encoded resolution while sampled FPS stayed at 60. The loopback used a canvas in place of desktop capture and did not identify a hardware encoder or reproduce the live heat and flicker.

## Validation requested

Can someone with an Apple silicon Mac reproduce the scrolling symptoms and identify a last known-good build, if one is available? A matched run with the active encoder and sender stats at onset would help establish whether this is a regression and where to investigate.
