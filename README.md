<div align="center">

# Phan Ngoc Trieu — Personal Portfolio

**Embedded / C++ Software Engineer · Web Developer** · Da Nang, Vietnam

A fully responsive personal portfolio website built with plain HTML, CSS and JavaScript.

![Repo size](https://img.shields.io/github/repo-size/PhanNgocTrieu/PhanNgocTrieu)
![Last commit](https://img.shields.io/github/last-commit/PhanNgocTrieu/PhanNgocTrieu)
![License](https://img.shields.io/badge/license-MIT-blue)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

[Live Demo](https://phanngoctrieu.github.io/PhanNgocTrieu/) · [Report an Issue](https://github.com/PhanNgocTrieu/PhanNgocTrieu/issues)

</div>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Screenshots](#screenshots)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Customization](#customization)
- [Deployment](#deployment)
- [Credits](#credits)
- [Contact](#contact)
- [License](#license)

## About

This repository contains my personal portfolio — a single-page vCard-style website that presents my background, experience, skills and selected projects. It works smoothly on desktop, tablet and mobile, and needs no build step or framework.

## Features

- Fully responsive layout for desktop, tablet and mobile
- Sections for About, Resume (experience & education), Portfolio and Contact
- Filterable project gallery
- Contact form with client-side validation
- Lightweight: no frameworks, no build tools, fast to load

## Tech Stack

| Layer    | Technology                     |
| -------- | ------------------------------ |
| Markup   | HTML5                          |
| Styling  | CSS3 (Flexbox, Grid, media queries) |
| Scripts  | Vanilla JavaScript (ES6)       |
| Icons    | [Ionicons](https://ionic.io/ionicons) |
| Hosting  | GitHub Pages                   |

## Screenshots

| Desktop | Mobile |
| ------- | ------ |
| ![Desktop demo](./website-demo-image/desktop.png) | ![Mobile demo](./website-demo-image/mobile.png) |

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/downloads)
- Any modern web browser
- *(Optional)* [VS Code](https://code.visualstudio.com/) with the **Live Server** extension

### Installation

```bash
# Clone the repository
git clone https://github.com/PhanNgocTrieu/PhanNgocTrieu.git

# Move into the project folder
cd PhanNgocTrieu
```

### Run locally

Open `index.html` directly in your browser, or serve the folder with a local server:

```bash
# Python 3
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Project Structure

```text
.
├── assets/
│   ├── css/        # Stylesheets
│   ├── js/         # Scripts
│   └── images/     # Avatar, project thumbnails, icons
├── website-demo-image/  # Screenshots used in this README
├── index.html      # Main page
├── LICENSE
└── README.md
```

## Customization

1. Update personal details (name, title, contact info, social links) in `index.html`.
2. Replace the avatar and project images in `assets/images/`.
3. Adjust colors and fonts via the CSS variables at the top of `assets/css/style.css`.

## Deployment

The site is deployed with **GitHub Pages**:

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then click **Save**.

The site will be available at `https://phanngoctrieu.github.io/PhanNgocTrieu/`.

## Credits

This project is based on the open-source [vCard Personal Portfolio](https://github.com/codewithsadee/vcard-personal-portfolio) template by [codewithsadee](https://github.com/codewithsadee), released under the MIT License. Content, styling tweaks and personal data have been adapted by Phan Ngoc Trieu.

## Contact

**Phan Ngoc Trieu**

- GitHub: [@PhanNgocTrieu](https://github.com/PhanNgocTrieu)
- LinkedIn: [linkedin.com/in/your-profile](https://www.linkedin.com/in/your-profile)
- Email: [your.email@example.com](mailto:your.email@example.com)

## License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.
