# SITE 1101 Personal Portfolio

Turan Shahvaladov's SITE 1101 portfolio brings together an introduction, personal background, and career interests. The About page includes a mini-game where visitors clear shadow sprites to unlock six milestones, and the Projects page features work on logic gates, an Hour of Code visit, and robotics.

## Project structure

```text
.
├── index.html      # Home page and introduction
├── about.html      # Background, qualifications, activities, and quest tracker
├── projects.html   # Project descriptions and screenshots
├── career.html     # Education, technical skills, volunteering, and career activity
├── style.css       # Shared layout, typography, and responsive styles
├── .vscode/
│   └── settings.json
├── docs/
│   ├── README.md   # Project documentation
│   └── Chat.md     # Project notes
└── media/
    ├── turan-profile.png
    ├── Turan Picture.png
    ├── certificate.jpg
    ├── Project 1.jpg
    ├── Project 2.jpg
    ├── Project 3.jpg
    └── ada.image.jpg
```

## Features

- Responsive layout with consistent navigation and footer across pages.
- About page with a mini-game that unlocks six personal milestones.
- Three project cards with descriptions and screenshots.
- Shared CSS for a consistent visual style.

## Run locally

1. Open this project folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already installed.
3. In the Explorer, right-click `index.html` and choose **Open with Live Server**.
4. The site opens in your browser. Use the navigation links to visit the About, Projects, and Career pages.

## Publish with GitHub Pages

1. Push the project files to a GitHub repository. Make sure `index.html` is in the repository's published folder.
2. Open the repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select your default branch (commonly `main`) and the `/(root)` folder, then click **Save**.
5. After GitHub Pages finishes deploying, use the URL shown in the Pages settings. It is usually `https://<username>.github.io/<repository>/`.

If you update the site later, push the changes to the selected branch and allow GitHub Pages a few minutes to redeploy.