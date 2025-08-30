# Biome Venture Studio Website

This is the organized version of the Biome Venture Studio website with a proper folder structure.

## Project Structure

```
biome-web/
├── index.html              # Home page
├── studio.html             # Studio page (from original project)
├── team.html               # Team page (from original project)
├── founder-resources.html  # Resources page (from original project)
├── build-with-us.html      # Build With Us page (from original project)
├── assets/
│   ├── css/                # Stylesheets
│   │   └── biome-backend.webflow.shared.4df1f9649.css
│   ├── js/                 # JavaScript files
│   │   ├── jquery-3.5.1.min.dc5e7f18c8.js
│   │   ├── webflow.79d2fff3.32d9aa6d4de16231.js
│   │   ├── webflow.schunk.36b8fb49256177c8.js
│   │   ├── webflow.schunk.82f44582d86d1ea9.js
│   │   ├── webflow.schunk.9f2fd12e29304f0b.js
│   │   ├── webflow.schunk.c2a7b271fa83a70d.js
│   │   └── webflow.schunk.dc2cb6388414c317.js
│   └── images/             # Images and media files
│       ├── cookie.png
│       ├── *.jpg           # Various image files
│       ├── *.png           # Various PNG files
│       ├── *.svg           # SVG files
│       ├── *.otf           # Font files
│       ├── *.gif           # Animation files
│       └── *.mp4           # Video files
└── README.md               # This file
```

## Changes Made

1. **Organized Assets**: Moved all external resources into a proper `assets/` directory structure
2. **Updated Links**: Modified all HTML references to point to local assets instead of CDN links
3. **Clean Structure**: Removed all external CDN directories and organized files by type
4. **Maintained Functionality**: All original functionality is preserved with local assets

## How to Use

Simply open `index.html` in a web browser to view the website. All assets are now served locally from the `assets/` directory.

## Original Source

This website was originally created with Webflow and has been reorganized for better maintainability and local hosting.
