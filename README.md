# Reaction Cam

A lightweight, browser-based reaction camera that detects facial expressions and hand gestures in real time and overlays meme images over your face. Built as a static web app for GitHub Pages so it works on both Android browsers and Windows (with OBS Virtual Camera for Zoom, Google Meet, and Teams).

## Project Structure

```text
reaction-cam/
├── index.html
├── README.md
└── assets/
    ├── shrek.jpg
    ├── chloe.jpg
    ├── disappointed.jpg
    ├── smirk.jpg
    ├── shocked.jpg
    ├── baby.jpg
    ├── finger_teeth.jpg
    ├── pray.jpg
    ├── punisher.jpg
    ├── hands_head.jpg
    └── boom_shocked.jpg
```

## Meme Triggers

| File | Trigger |
| :--- | :--- |
| `shrek.jpg` | Big smile |
| `chloe.jpg` | Looking sideways or turning head |
| `disappointed.jpg` | Frowning or furrowed eyebrows |
| `smirk.jpg` | Slight one-sided smirk |
| `shocked.jpg` | Mouth open while rolling eyes upward |
| `punisher.jpg` | Mouth wide open with wide/panicked eyes |
| `baby.jpg` | Hand covering mouth |
| `finger_teeth.jpg` | Index finger held near teeth |
| `pray.jpg` | Both hands clasped together near mouth/chin |
| `hands_head.jpg` | Both hands on/behind head |
| `boom_shocked.jpg` | Both hands on/behind head with mouth wide open |

## Deploy on GitHub Pages

1. Push `index.html`, `README.md`, and the `assets/` folder to a GitHub repository.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your main branch, and click **Save**.
4. Open the generated `https://<username>.github.io/<repo>/` URL and grant camera permission.

## Usage

### Android
Open your GitHub Pages link in Chrome (or your default browser) and allow camera access.

### Windows (Zoom / Google Meet / Teams)
1. Install and open **OBS Studio**.
2. Add a **Browser** source pointing to your GitHub Pages URL (or open it in a browser and add a **Window Capture** source).
3. Click **Start Virtual Camera** in OBS.
4. Select **OBS Virtual Camera** as your camera inside Zoom, Google Meet, or Microsoft Teams.
