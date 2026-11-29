# PW Automated Annotation System

An AI-powered web tool that automatically generates teacher-like, audio-synchronized annotations (pen strokes, underlines, highlights, arrows, boxes, and ticks) over static educational question slides and exports the final video.

## Links
- Live Tool: https://pw-automated-annotator.vercel.app
- Output Demo Video: https://drive.google.com/file/d/1rPy16BKQ1a1FIdc6yB3Yin4dP6lAh9bq/view?usp=sharing

## How It Works (Architecture)
1. Multimodal AI Planner: Uses Gemini API to analyze the static question slide and teacher's audio together, outputting a structured JSON timeline with percentage-based coordinates (`0–100%`) so layout stays accurate across all screen resolutions.
2. Anti-Overlap & Sync Logic: Maps printed question text/options first and places solution steps strictly in empty white space, synced to exact speech timestamps.
3. Natural Hand-Drawn Renderer: Uses HTML5 Canvas (`requestAnimationFrame` at 60 FPS) with clipping-mask text reveal, subtle hand-drawn stroke wobble, and a moving glowing pen tip.
4. Reliability & Human-in-the-Loop: Includes automatic retry with multi-model fallback for API traffic spikes, plus a live JSON Timeline Editor for quick manual fine-tuning.
5. 1-Click Video Export: Composites the background image, live canvas annotations, and audio track using the browser's `MediaRecorder` API to export a `.webm` video.

## How to Use
1. Open the live tool and click - Play Instant Demo to test immediately without an API key.
2. For custom slides, enter a Gemini API key, upload any question image + audio file, and click Generate AI Annotations.
3. Fine-tune any timestamp or coordinate in the **Timeline Editor** if needed, then click Export Video (.webm).
