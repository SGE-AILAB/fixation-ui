# F1X8 · Creative Engagement Analyzer

F1X8 scores images and videos for how well they are likely to capture attention and drive engagement. Upload a creative (or paste a link) and get a verdict, a score and a KPI breakdown with the reasoning behind each number.

**Live demo:** https://fixation-ui.vercel.app

## How it works

1. **Measured KPIs (computer vision).** A GPU pipeline on Modal analyses the asset:
   - *Images:* visual hierarchy, composition, white space, colour contrast, visual complexity, text balance.
   - *Videos:* first fixation, hook, pattern interrupt, cognitive load, switching cost, anchor stability, using keyframes, saliency, audio and speech (Whisper).
2. **Judgment KPIs (vision LLM).** A vision model reads the asset and rates emotional pull, brand strength, distinctiveness, persuasive power and trust, and classifies the funnel stage.
3. **Funnel-aware scoring.** Measured and judged signals are blended into five KPIs that change with the funnel stage, plus one overall Engagement Potential score.

## Stack

- **Frontend:** Next.js 14, React, TypeScript, Tailwind CSS, Three.js
- **Backend:** Python on Modal (GPU), FastAPI, PyTorch, Transformers, Qwen-VL, OpenCV, librosa, Whisper, yt-dlp
- **LLM:** Anthropic Claude (vision)
- **Testing:** Playwright

## Run locally

```bash
npm install
cp .env.example .env.local   # add your keys
npm run dev                  # http://localhost:3000
```

The analysis backend is deployed separately with `modal deploy modal_app.py`.
