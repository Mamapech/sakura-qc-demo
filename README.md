# Sakura QC — Quality Inspection Demo

**AI Bootcamp ameicc2026 · Problem 02 "Inspection and Quality" · Group 2**

A clickable prototype for checking every metal side-mirror bracket before it ships.
A camera checks each part in the factory. SAKURA AI explains every reject. The QC expert makes the final call, and the defect is traced back to the machine so it can be fixed.

**▶ Live demo:** `https://<your-github-user>.github.io/<repo-name>/` *(see "Publish on GitHub Pages" below)*

> Demo only: fictional company, example data, simulated AI results. No camera, model or API is called.

---

## How the real system works

| Step | Where | What happens |
|---|---|---|
| 1. Photo | Factory | 2 cameras photograph the top and bottom of every bracket |
| 2. AI check | Factory | OpenCV checks shape and size, YOLOX finds known defects, Anomalib catches new ones (under 0.1 s) |
| 3. Explain | SAKURA AI | Only rejected parts: Qwen3-VL explains what, where and why; RAG finds similar past cases |
| 4. Decide | Web app | The QC expert confirms or corrects; the reason is saved with line, machine and lot |
| 5. Fix | Web app | Heat map shows which machine makes defects; the engineer records the fix |

Your data stays in the factory: only photos of rejected parts go to SAKURA, which does not use them to train AI.

## Screens

| # | Screen | File |
|---|---|---|
| 1 | Sign in (pick a role) | `sign-in/SignIn.html` |
| 2 | Home | `home/Home.html` |
| 3 | Live inspection | `intake/Intake.html` |
| 4 | QC queue | `review-queue/ReviewQueue.html` |
| 5 | Inspection review (AI explanation + QC decision) | `inspection-review/InspectionReview.html` |
| 6 | Engineering feedback | `production-feedback/ProductionFeedback.html` |
| 7 | Heat map | `heatmap/HeatMap.html` |
| 8 | Dashboard | `dashboard/Dashboard.html` |
| 9 | Defect history | `defect-history/DefectHistory.html` |
| 10 | Trend forecast | `trend-forecast/TrendForecast.html` |
| 11 | Standards and RAG | `standards-library/StandardsLibrary.html` |
| 12 | Log a defect (manual) | `log-a-defect/LogADefect.html` |

`index.html` is the start page with the demo flow. The design rules are in [`docs/design-system.md`](docs/design-system.md).

## Run it on your computer

Open `index.html` in a browser, or run a small local server from this folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

An internet connection is needed for the styles (Tailwind CDN) and fonts (Google Fonts).

## Publish on GitHub Pages

1. Create a new public repository and upload all files in this folder (keep the folder structure).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute the site is live at `https://<your-github-user>.github.io/<repo-name>/`. Put that link at the top of this README and on the demo slide.

## Built with

- HTML + [Tailwind CSS](https://tailwindcss.com) (CDN) + a little JavaScript
- UI designed with Google Stitch
- Demo state is saved in the browser's `localStorage` (no server, no database)

## Team

Group 2 · AI Bootcamp ameicc2026
