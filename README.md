# Deepfake Detection Frontend

A lightweight, single-page web interface for detecting AI-generated images. Upload a picture and see whether it is likely **real** or **fake**, with results from two neural networks (Xception and ResNet50) and their ensemble.

This is the frontend. The prediction work is done by the backend API in [thesis-app](https://github.com/dsatev/thesis-app).

<!-- Add a screenshot or GIF here, for example: -->
<!-- ![Screenshot](docs/screenshot.png) -->

## Features

- Upload an image and get a prediction in seconds
- Per-model results (Xception, ResNet50) plus a combined ensemble verdict
- Shows the probability of the image being real or fake
- No build step, no dependencies: the whole app is one `index.html`

## Quick start

No installation is needed.

**Option 1: open the file directly**

Download or clone the repository and open `index.html` in your browser.

```bash
git clone https://github.com/dsatev/thesis-front.git
cd thesis-front
```

**Option 2: serve it locally**

Some browsers restrict network requests from `file://` pages, so a local server is more reliable:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Connecting to the backend

The frontend sends images to the backend's `POST /predict` endpoint. Make sure the API URL inside `index.html` points to your running backend:

- **Local backend:** `http://localhost:7860`
- **Deployed backend:** the URL of your hosted API (for example, your Hugging Face Space)

To run the backend yourself, follow the instructions in the [thesis-app README](https://github.com/dsatev/thesis-app#readme).

> **CORS:** if the browser blocks requests to the API, make sure the backend allows requests from the origin where this page is served.

## How it works

1. You choose an image (JPEG, PNG or WEBP, up to 10 MB).
2. The page sends it to the backend as `multipart/form-data`.
3. The backend returns a label and probabilities for each model and for the ensemble.
4. The page displays the results.

Example response from the API:

```json
{
  "filename": "photo.jpg",
  "models": {
    "xception": { "label": "FAKE", "confidence": 94.3, "fake_prob": 94.3, "real_prob": 5.7 },
    "resnet50": { "label": "FAKE", "confidence": 88.1, "fake_prob": 88.1, "real_prob": 11.9 }
  },
  "ensemble": { "label": "FAKE", "confidence": 91.2, "fake_prob": 91.2, "real_prob": 8.8 }
}
```

## Deployment

Because this is a static page, it can be hosted anywhere that serves static files, such as GitHub Pages, Netlify, Vercel or a Hugging Face static Space. Just make sure the API URL in `index.html` points to your deployed backend.

**GitHub Pages:** go to *Settings → Pages*, choose the `main` branch and the root folder, and save.

## Project structure

```
thesis-front/
├── index.html   # The entire frontend (markup, styles and script)
├── LICENSE
└── README.md
```

## Limitations

The underlying models were trained on the CIFAKE dataset, so results on high-resolution photos or images from newer generators may be less reliable. Treat the output as an estimate, not proof.

## Related

- [thesis-app](https://github.com/dsatev/thesis-app): FastAPI backend and models

## License

Released under the [MIT License](LICENSE).
