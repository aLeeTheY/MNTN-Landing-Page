<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->

<span id="readme-top"></span>

<!-- ! --- REPO SHIELDS --->
<!-- ! ---------------- --->

<div align="center">

[![Contributors][contributors-shield]][contributors-url] [![Forks][forks-shield]][forks-url] [![Stargazers][stars-shield]][stars-url] [![Issues][issues-shield]][issues-url] [![License][license-shield]][license-url]

![GitHub Last Commit][last-commit-shield] ![GitHub Repo Size][repo-size-shield]

[![English](https://img.shields.io/badge/English-indigo?style=for-the-badge)](README.md) [![Русский](https://img.shields.io/badge/Русский-purple?style=for-the-badge)](README.ru.md)

</div>

<!-- ! --- REPO HEADER --->
<!-- ! --------------- --->

<br />
<div align="center">
  <h1 align="center">MNTN Landing Page</h1>

  <p align="center">
    🏔️ A single-page website for the MNTN hiking guide with scroll-driven animations and multi-layer parallax.
    <br />
    <br />
    <img src="docs/assets/00__repo_cover.png" alt="Repository Cover" width="100%" />
    <hr />
    <b><a href="https://aleethey.github.io/MNTN-Landing-Page/">Live Demo</a></b>
    &middot;
    <b><a href="https://github.com/aLeeTheY/MNTN-Landing-Page/issues/new?labels=bug">Report Bug</a></b>
    <hr />
  </p>
</div>

<!-- ! --- TABLE OF CONTENTS --->
<!-- ! --------------------- --->

<details>
  <summary>📦 Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">ℹ️ About the Project</a>
      <ul>
        <li><a href="#design">🎨 Design</a></li>
        <li>
          <a href="#showcase">🎬 Showcase</a>
          <ul>
            <li><a href="#website-walkthrough">🖥️📱 Website Walkthrough (Desktop + Mobile)</a></li>
            <li><a href="#fluid-design-demo">💧 Fluid Design Demo (DevTools Stretch Test)</a></li>
            <li><a href="#scroll-driven-anim-demo">🖱️ Scroll-Driven Animation Demo</a></li>
          </ul>
        </li>
        <li><a href="#key-features">✨ Key Features</a></li>
        <li><a href="#built-with">🧰 Built With</a></li>
        <li><a href="#project-structure">📂 Project Structure</a></li>
        <li><a href="#supported-browsers">🌐 Supported Browsers</a></li>
      </ul>
    </li>
    <li>
      <a href="#quick-start">🚀 Quick Start</a>
      <ul>
        <li><a href="#prerequisites">📋 Prerequisites</a></li>
        <li><a href="#installation">📥 Installation</a></li>
        <li><a href="#build-launch">⚙️ Build & Launch</a></li>
      </ul>
    </li>
    <li><a href="#usage">💡 Usage</a></li>
    <li><a href="#development-challenges">🧠 Development Challenges</a></li>
    <li><a href="#key-skills">📈 Key Skills</a></li>
    <li><a href="#roadmap">🗺️ Roadmap</a></li>
    <li><a href="#license">📄 License</a></li>
    <li><a href="#contact">🤝 Contact</a></li>
    <li><a href="#acknowledgments">💖 Acknowledgments</a></li>
  </ol>
</details>

<!-- ! --- ABOUT THE PROJECT --->
<!-- ! --------------------- --->

## ℹ️ About the Project <span id="about-the-project"></span>

The goal of this project is to develop a single-page responsive website about mountain travel. The main focus is on honing layout skills (including building responsiveness based on fluid-design principles), learning scrollspy navigation, scroll-driven animations, and creating a multi-layer parallax on the first screen.

> [!NOTE]
> The frontend is built on a custom Gulp setup. Its documentation is available in the repository:
>
> [**Wishbone-plus-Partners**](https://github.com/aLeeTheY/Wishbone-plus-Partners)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- DESIGN --->
<!-- ! ---------- --->

### 🎨 Design <a id="design"></a>

The visual part is based on the [**MNTN**](https://www.figma.com/community/file/788675347108478517/mntn-landing-page) layout by designer [**Kryston Schwarze**](https://www.figma.com/@kryston).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- DEMO / SHOWCASE --->
<!-- ! ------------------- --->

### 🎬 Showcase <span id="showcase"></span>

A video demonstration of the project is presented below _(click any image to open the live demo)_:

<div align="center">

#### 🖥️📱 Website Walkthrough (Desktop + Mobile) <span id="website-walkthrough"></span>

[![Website Walkthrough][01-website-walkthrough]](https://aleethey.github.io/MNTN-Landing-Page/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### 💧 Fluid Design Demo (DevTools Stretch Test) <span id="fluid-design-demo"></span>

[![Fluid Design Demo][02-fluid-design-demo]](https://aleethey.github.io/MNTN-Landing-Page/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### 🖱️ Scroll-Driven Animation Demo <span id="scroll-driven-anim-demo"></span>

[![Scroll-Driven Animation Demo][03-scroll-driven-anim-demo]](https://aleethey.github.io/MNTN-Landing-Page/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

</div>

<!-- ! --- KEY FEATURES --->
<!-- ! ---------------- --->

### ✨ Key Features <span id="key-features"></span>

- 🧩 **Tailwind CSS:** a modern approach to website styling using utility classes.
- ⚡ **High Loading Speed:** critical CSS (first screen styles) is inlined directly into <code encoded-by-transform-md="true">&lt;head&gt;</code>, raster images are converted to modern AVIF/WebP formats with width descriptors, icons are compiled into an SVG sprite, and HTML, CSS, and JS are minified during the build. Fonts and critical images are preloaded.
- 💧 **Fluid Design:** fluid layout with smooth typography and spacing based on 4 breakpoints (implemented via <code encoded-by-transform-md="true">clamp()</code>): mobile → tablet → laptop → desktop.
- 🖱️ **Scroll-Driven Animations:** properties of several components are tied to a single progress factor (from 0.00 to 1.00), which is recalculated as the page scrolls.
- 📍 **Scrollspy Navigation:** the component's logic is written in TypeScript using <code encoded-by-transform-md="true">IntersectionObserver</code>. The script assigns an <code encoded-by-transform-md="true">active</code> class to the section currently in view, and the visual movement of the indicator is implemented via the CSS <code encoded-by-transform-md="true">translate</code> property.
- 🥞 **Multi-layer Parallax:** the first screen is composed of several separate images layered on top of each other. The depth effect is achieved through <code encoded-by-transform-md="true">@keyframes</code> animations with different movement speeds for each layer.
- ❄️ **Snowfall:** the <code encoded-by-transform-md="true">pure&#8209;snow.js</code> library generates falling snowflakes in the Hero section, enhancing the high-altitude atmosphere.
- 🖼️ **Responsive Images (w-descriptors):** all <code encoded-by-transform-md="true">&lt;picture&gt;</code> and <code encoded-by-transform-md="true">&lt;source&gt;</code> tags are generated using width descriptors (<code encoded-by-transform-md="true">w</code>). This allows the browser to choose the most appropriate image size and format based on device pixel ratio (DPR) and screen width.
- 🎬 **Animate on Scroll Library (AOS):** a library for creating simple appearance animations (fade, flip, zoom, etc.) when elements enter the viewport during page scrolling.

#### ⚡ Google Lighthouse Benchmark <a id="google-lighthouse-benchmark"></a>

Below are the **Google Lighthouse** benchmark results for the desktop and mobile versions:

<div align="center">

|                                 🖥️ Desktop Version                                  |                                 📱 Mobile Version                                 |
| :---------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------: |
| ![Lighthouse Desktop: 93/100/96/100](docs/assets/benchmark/lighthouse__desktop.png) | ![Lighthouse Mobile: 84/100/96/100](docs/assets/benchmark/lighthouse__mobile.png) |

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- BUILT WITH --->
<!-- ! -------------- --->

### 🧰 Built With <span id="built-with"></span>

_For convenience, all information is divided into categories._

<details>
<summary>🎨 Frontend</summary>

- [![Nunjucks][Nunjucks-logo]][Nunjucks-url] <sup>— component-based templating engine for modular HTML page assembly</sup>
- [![Tailwind CSS][TailwindCSS-logo]][TailwindCSS-url] <sup>— CSS framework for interface styling</sup>
- [![TypeScript][TypeScript-logo]][TypeScript-url] <sup>— strictly typed language for client-side logic development</sup>

</details>

<details>
<summary>📦 Build</summary>

- [![Node.js][NodeJS-logo]][NodeJS-url] <sup>— runtime environment for JavaScript</sup>
  - [![npm][npm-logo]][npm-url] <sup>— JavaScript package manager and dependency management</sup>
- [![Gulp 5][Gulp-logo]][Gulp-url] <sup>— task runner and build pipeline orchestrator</sup>
  - **Packages integrated into Gulp:**
    - [![PostHTML][PostHTML-logo]][PostHTML-url] <sup>— HTML post-processing and optimization</sup>
    - [![PostCSS][PostCSS-logo]][PostCSS-url] <sup>— CSS post-processing and optimization</sup>
    - [![SVGO][SVGO-logo]][SVGO-url] <sup>— vector image processing and SVG sprite generation</sup>
    - [![eleventy-img][eleventy-img-logo]][eleventy-img-url] <sup>— 11ty package for generating <code encoded-by-transform-md="true">&lt;picture&gt;</code>/<code encoded-by-transform-md="true">&lt;source&gt;</code> tags with width descriptors and fallback formats (avif -> webp -> png)</sup>
    - [![Sharp][sharp-logo]][sharp-url] <sup>— raster image processing and compression, AVIF and WebP format generation (works under the hood of <code encoded-by-transform-md="true">@11ty/eleventy&#8209;img</code>)</sup>
  - **External CLI tools (automatically invoked via Gulp):**
    - [![FFmpeg][ffmpeg-logo]][ffmpeg-url] <sup>— audio and video asset processing, WebM format generation during the build</sup>
    - [![Foundry Tools CLI][FoundryToolsCLI-logo]][FoundryToolsCLI-url] <sup>— conversion of source OTF/TTF fonts to WOFF and WOFF2 formats</sup>

</details>

<details>
<summary>🧪 Testing</summary>

- [![Playwright][Playwright-logo]][Playwright-url] <sup>— manual layout testing across browser engines: <code encoded-by-transform-md="true">Chromium</code> (Google Chrome), <code encoded-by-transform-md="true">Gecko</code> (Mozilla Firefox), and <code encoded-by-transform-md="true">WebKit</code> (Safari)</sup>

</details>

<details>
<summary>📝 Code Style & Formatting</summary>

- [![Husky][Husky-logo]][Husky-url] <sup>— client-side automatic Git hooks management (scripts triggered before commit)</sup>
  - [![lint-staged][LintStaged-logo]][LintStaged-url] <sup>— running linters and formatters on files before committing (<code encoded-by-transform-md="true">pre&#8209;commit</code>)</sup>
  - [![Commitlint][CommitLint-logo]][CommitLint-url] <sup>— validation of Git messages according to the Conventional Commits specification</sup>
- [![Browserslist][Browserslist-logo]][Browserslist-url] <sup>— declaring the list of target browsers and their minimum versions</sup>
- [![EditorConfig][EditorConfig-logo]][EditorConfig-url] <sup>— code style applied to the IDE by default</sup>
- [![ESLint][ESLint-logo]][ESLint-url] <sup>— linter for TypeScript and JavaScript sources</sup>
- [![Stylelint][Stylelint-logo]][Stylelint-url] <sup>— linter for CSS and SCSS sources</sup>
- [![Prettier][Prettier-logo]][Prettier-url] <sup>— automatic code formatting</sup>

</details>

<details>
<summary>🌿 Version Control & Repository Hosting</summary>

- [![Git][Git-logo]][Git-url] <sup>— distributed version control system</sup>
- [![GitHub][GitHub-logo]][GitHub-url] <sup>— platform for hosting source code and publishing releases</sup>
- [![GitHub Pages][GithubPages-logo]][GithubPages-url] <sup>— static hosting for the live demo version of the website</sup>

</details>

<details>
<summary>🖥️ Development Tools</summary>

- [![Figma][Figma-logo]][Figma-url] <sup>— UI/UX layout design tool</sup>
- [![Visual Studio Code][VSCode-logo]][VSCode-url] <sup>— code editor</sup>

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- PROJECT STRUCTURE --->
<!-- ! --------------------- --->

### 📂 Project Structure <span id="project-structure"></span>

Main directories and project files:

```text
MNTN-Landing-Page/
│
├── .husky/                                       # Git hooks
├── .vscode/
│
├── docs/                                         # Project documentation
│   ├── assets/
│   └── utils/
│
├── gulp/                                         # Source code of the custom Gulp build
│   ├── config/                                   # Configuration files
│   │   ├── build.js
│   │   ├── env.js
│   │   ├── ftp.js
│   │   └── path.js
│   │
│   ├── helpers/                                  # Custom utilities used across various tasks
│   │   ├── asset-exists.js
│   │   ├── django-domain.js
│   │   ├── error-handler.js
│   │   ├── inline-assets.js
│   │   └── path-resolver.js
│   │
│   ├── plugins/                                  # Miscellaneous plugins (for PostHTML, PostCSS, etc.)
│   │   └── posthtml-eleventy-img.js
│   │
│   └── tasks/                                    # Gulp task modules
│       ├── assets/                               # Static assets processing
│       │   ├── fonts/
│       │   │   └── fonts.js
│       │   │
│       │   ├── media/
│       │   │   ├── audio.js
│       │   │   └── videos.js
│       │   │
│       │   ├── pictures/
│       │   │   └── icons.js
│       │   │
│       │   └── misc.js
│       │
│       ├── core/                                 # Dev modules: pipeline, dev server, and watchers
│       │   ├── dev/
│       │   │   ├── server.js
│       │   │   └── watch.js
│       │   │
│       │   ├── clean.js
│       │   └── main-tasks.js
│       │
│       ├── html/                                 # HTML/Nunjucks processing
│       │   ├── nunjucks/
│       │   │   └── clean-file-system-nunjucks-loader.js
│       │   │
│       │   ├── djangoize-html.js
│       │   └── html.js
│       │
│       ├── meta/                                 # Meta files processing
│       │   └── meta.js
│       │
│       ├── scripts/                              # JS/TS processing
│       │   ├── libs.js
│       │   └── scripts.js
│       │
│       ├── styles/                               # CSS/SCSS processing + Critical CSS generation
│       │   ├── critical-css.js
│       │   ├── obfuscate-selectors.js
│       │   └── styles.js
│       │
│       └── utils/                                # Miscellaneous utilities
│           ├── ftp.js
│           ├── revision.js
│           └── zip.js
│
├── src/
│   ├── assets/                                   # Static resources
│   │   ├── audio/
│   │   │   └── .gitkeep
│   │   │
│   │   ├── fonts/
│   │   │   ├── Chronicle_Display/
│   │   │   └── gilroy/
│   │   │
│   │   ├── icons/
│   │   │   ├── menu/
│   │   │   │   ├── close.svg
│   │   │   │   └── hamburger.svg
│   │   │   │
│   │   │   ├── navigation/
│   │   │   │   └── account.svg
│   │   │   │
│   │   │   ├── other/
│   │   │   │   └── arrow.svg
│   │   │   │
│   │   │   └── social/
│   │   │       ├── behance.svg
│   │   │       └── twitter.svg
│   │   │
│   │   ├── images/
│   │   │   ├── hero/
│   │   │   │   ├── bg__layer_back.png
│   │   │   │   ├── bg__layer_front.png
│   │   │   │   └── bg__layer_middle.png
│   │   │   │
│   │   │   ├── 01.png
│   │   │   ├── 02.png
│   │   │   └── 03.png
│   │   │
│   │   ├── misc/
│   │   │   └── .gitkeep
│   │   │
│   │   └── videos/
│   │       └── .gitkeep
│   │
│   ├── css/                                      # Tailwind CSS source files
│   │   ├── layers/
│   │   │   ├── base/
│   │   │   │   ├── fonts.css
│   │   │   │   └── index.css
│   │   │   │
│   │   │   ├── components.css
│   │   │   ├── theme.css
│   │   │   ├── utilities.css
│   │   │   └── vendor.css
│   │   │
│   │   └── main.css
│   │
│   ├── html/                                     # Nunjucks templates
│   │   ├── base/
│   │   │   └── base.njk
│   │   │
│   │   ├── common/
│   │   │   ├── footer.njk
│   │   │   └── header.njk
│   │   │
│   │   ├── components/
│   │   │   └── cookie_consent.njk
│   │   │
│   │   ├── macros/
│   │   │   ├── macro__current_page__get_full_url.njk
│   │   │   ├── macro__hreflang_meta_tags.njk
│   │   │   ├── macro__i18n_button__2_langs.njk
│   │   │   └── macro__inline_script.njk
│   │   │
│   │   ├── service/
│   │   │   ├── head.njk
│   │   │   ├── scripts__postload.njk
│   │   │   └── scripts__preload.njk
│   │   │
│   │   └── index.njk
│   │
│   ├── i18n/                                     # Localization (not used in the project)
│   │   ├── languages.json
│   │   └── ru_RU.json
│   │
│   ├── libs/                                     # Third-party JS libraries
│   │   └── .gitkeep
│   │
│   ├── meta/                                     # SEO and meta files
│   │   ├── favicon/
│   │   │   ├── apple-touch-icon.png
│   │   │   ├── favicon-96x96.png
│   │   │   ├── favicon.ico
│   │   │   ├── favicon.svg
│   │   │   ├── site.webmanifest
│   │   │   ├── web-app-manifest-192x192.png
│   │   │   └── web-app-manifest-512x512.png
│   │   │
│   │   ├── humans.txt
│   │   ├── robots.txt
│   │   └── sitemap.xml
│   │
│   ├── ts/                                       # TypeScript source files
│   │   ├── modules/
│   │   │   ├── postload/
│   │   │   │   ├── mobile_menu__manager.ts
│   │   │   │   └── scrollspy__manager.ts
│   │   │   │
│   │   │   ├── preload/
│   │   │   │   └── .gitkeep
│   │   │   │
│   │   │   └── types/
│   │   │       └── vendor.d.ts
│   │   │
│   │   ├── postload.ts
│   │   └── preload.ts
│   │
│   └── site.config.json                          # Base domains and URL path prefixes for different build scenarios
│
├── tests/
│   └── playwright/                               # Manual layout testing via Playwright
│       ├── example.spec.ts
│       └── start_manual_website_test_in_playwright_browsers.ts
│
├── .browserslistrc                               # List of supported browsers
├── .editorconfig
├── .editorconfig-checker.json
├── .gitattributes
├── .gitignore
├── .lintstagedrc.yml
├── .npmrc
├── .prettierignore
├── .stylelintignore
├── commitlint.config.ts
├── eslint.config.ts                              # ESLint configuration
├── gulpfile.js                                   # Main Gulp build file
├── LICENSE
├── package-lock.json
├── package.json
├── playwright.config.ts
├── postcss.config.js                             # PostCSS configuration
├── posthtml.config.js                            # PostHTML configuration
├── prettier.config.mts
├── README.md
├── README.ru.md
├── stylelint.config.ts                           # Stylelint configuration
├── svgo.config.mjs                               # SVGO configuration
└── tsconfig.json
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- SUPPORTED BROWSERS --->
<!-- ! ---------------------- --->

### 🌐 Supported Browsers <a id="supported-browsers"></a>

The website has been tested for correct rendering in the following browsers:

- [![Google Chrome][GoogleChrome-logo]][GoogleChrome-url]
- [![Microsoft Edge][MicrosoftEdge-logo]][MicrosoftEdge-url]
- [![Yandex][Yandex-logo]][Yandex-url]
- [![Firefox][Firefox-logo]][Firefox-url]
- [![Opera][Opera-logo]][Opera-url]

> [!IMPORTANT]
> Verified in the latest stable versions of the browsers listed above at the time of release **[2.0.0](https://github.com/aLeeTheY/MNTN-Landing-Page/releases/tag/2.0.0)**.
>
> **Last verified: December 4, 2026**

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- QUICK START --->
<!-- ! --------------- --->

## 🚀 Quick Start <span id="quick-start"></span>

_Follow the instructions below to build and run the project on a local server._

### 📋 Prerequisites <a id="prerequisites"></a>

1. Install [Node.js][NodeJS-url], [FFmpeg][FFmpeg-url], [Python][Python-url], and [FoundryTools-CLI][FoundryToolsCLI-url].

2. Download this repository as a ZIP archive or clone it using [Git][Git-url] and navigate to the project directory:

```powershell
git clone https://github.com/aLeeTheY/MNTN-Landing-Page
cd MNTN-Landing-Page/
```

### 📥 Installation <a id="installation"></a>

While in the project directory, install all the necessary dependencies:

```sh
npm install
```

### ⚙️ Build & Launch <a id="build-launch"></a>

You can build the project by running one of the following commands:

```sh
# build in development environment with a local server launch
npm run dev

# build in production environment with a local server launch
npm run prod

# build in production environment for your domain (without a local server launch)
npm run build

# build in production environment for GitHub Pages (without a local server launch)
npm run gh-pages
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- USAGE --->
<!-- ! --------- --->

## 💡 Usage <span id="usage"></span>

After completing the "[**Quick Start**](#quick-start)" step, the website will be available at <code encoded-by-transform-md="true">http://localhost:3000/</code>, and the built files will be located in the <code encoded-by-transform-md="true">dist/</code> directory.

> [!NOTE]
> The project can be used as a boilerplate for your own landing pages.
> To understand the architecture of the Gulp pipeline, its flags, and build scenarios, it is recommended to study the project documentation:
>
> [**Wishbone-plus-Partners**](https://github.com/aLeeTheY/Wishbone-plus-Partners)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- DEVELOPMENT CHALLENGES --->
<!-- ! -------------------------- --->

## 🧠 Development Challenges <span id="development-challenges"></span>

- **Multi-layer parallax creation:** on different devices with varying screen widths, images shift, sometimes overlapping text, and sometimes becoming completely invisible. Therefore, a complex compensation mechanism was configured for each breakpoint using <code encoded-by-transform-md="true">clamp()</code> formulas and offset constraints via <code encoded-by-transform-md="true">min()</code>. This allowed achieving correct display of the first screen across most resolutions from 425 to 1920 pixels and beyond.
- **Integrating the <code encoded-by-transform-md="true">@11ty/eleventy&#8209;img</code> library:** since ready-made solutions already exist and are tested, it was decided to use the <code encoded-by-transform-md="true">@11ty/eleventy&#8209;img</code> library and abandon the custom <code encoded-by-transform-md="true">html&#8209;img2picture&#8209;transformer.js</code> transformer and <code encoded-by-transform-md="true">images.js</code> processing file. Thus, a PostHTML plugin was developed using the eleventy-img library to convert <code encoded-by-transform-md="true">&lt;img&gt;</code> tags into <code encoded-by-transform-md="true">&lt;picture&gt;</code>/<code encoded-by-transform-md="true">&lt;source&gt;</code> tags with configured width descriptors. The library (eleventy-img) also additionally generates images in avif, webp, and png formats for these descriptors and fallbacks via the built-in Sharp module.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- KEY SKILLS --->
<!-- ! -------------- --->

## 📈 Key Skills <span id="key-skills"></span>

- **Tailwind CSS:** improved layout skills based on Tailwind CSS. Improved skills in working with aria attributes in conjunction with Tailwind CSS. In particular, understood that aria attributes (including the <code encoded-by-transform-md="true">.sr&#8209;only</code> class) do not work inside containers with the <code encoded-by-transform-md="true">aria&#8209;hidden="true"</code> attribute.
- **Scroll-Driven Animations:** learned how to create scroll animations by tying properties of several components to a single base variable that changes from 0.00 to 1.00 on scroll (progress factor).
- **Scrollspy Navigation:** gained skills in creating scrollspy component logic via <code encoded-by-transform-md="true">IntersectionObserver</code> using TypeScript. The script assigns the <code encoded-by-transform-md="true">active</code> class to the section currently on screen, and the indicator movement is done entirely via the CSS <code encoded-by-transform-md="true">translate</code> property using the GPU (<code encoded-by-transform-md="true">will&#8209;change</code>).
- **Multi-layer Parallax:** gained skills in creating multiple parallax layers to create a depth effect when scrolling the page. The effect is created from several separate images layered on top of each other, with animations applied via <code encoded-by-transform-md="true">@keyframes</code>.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- ROADMAP --->
<!-- ! ----------- --->

## 🗺️ Roadmap <span id="roadmap"></span>

- [x] Initial DOM structure development and basic responsiveness for different devices based on Fluid Design principles.
- [x] Integration of the <code encoded-by-transform-md="true">@11ty/eleventy&#8209;img</code> library into the Gulp pipeline to generate images and <code encoded-by-transform-md="true">&lt;picture&gt;</code>/<code encoded-by-transform-md="true">&lt;source&gt;</code> tags that respond to device DPR changes and screen width (this approach loads images more economically).
- [x] Multi-layer parallax setup in the <code encoded-by-transform-md="true">#hero</code> section.
- [x] Implementation of the snowfall effect (<code encoded-by-transform-md="true">#snow</code>) in the <code encoded-by-transform-md="true">#hero</code> section.
- [x] Writing the logic for the mobile menu and scrollspy navigation in TypeScript.
- [x] Development and creation of scroll-driven animations in the <code encoded-by-transform-md="true">#steps</code> section.
- [x] Adding AOS effects, adjusting layout rendering correctness.
- [x] Project build and deployment to GitHub Pages.
- [x] Preparation of technical documentation (<code encoded-by-transform-md="true">README.md</code>)

A full list of planned features and known issues is available in the [Issues][issues-url] section.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- LICENSE --->
<!-- ! ----------- --->

## 📄 License <span id="license"></span>

Copyright © 2025–2026 [aLeeTheY](https://github.com/aLeeTheY)

The project is distributed under the [**MIT**](https://mit-license.org/) license.<br />See the [<code encoded-by-transform-md="true">LICENSE</code>][license-url] file for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- CONTACT --->
<!-- ! ----------- --->

## 🤝 Contact <span id="contact"></span>

<!-- [![GitHub][GitHub-logo]](https://github.com/aLeeTheY)
[![Telegram][Telegram-logo]](https://t.me/aLeeTheY)
[![Gmail][Gmail-logo]](mailto:aleethey@gmail.com) -->

GitHub: [aLeeTheY](https://github.com/aLeeTheY) <br/> Telegram: [@aLeeTheY](https://t.me/aLeeTheY) <br/> Email: [aleethey@gmail.com](mailto:aleethey@gmail.com)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- ACKNOWLEDGMENTS --->
<!-- ! ------------------- --->

## 💖 Acknowledgments <span id="acknowledgments"></span>

[aLeeTheY](https://github.com/aLeeTheY) thanks the developers and communities behind the following projects:

- [Kryston Schwarze](https://www.figma.com/@kryston) (for the **[MNTN](https://www.figma.com/community/file/788675347108478517/mntn-landing-page)** design layout)
- [Figma](https://www.figma.com/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Nunjucks](https://mozilla.github.io/nunjucks/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [Gulp](https://gulpjs.com/)
- [Sharp](https://sharp.pixelplumbing.com/)
- [eleventy-img](https://www.npmjs.com/package/@11ty/eleventy-img)
- [SVGO](https://github.com/svg/svgo)
- [PostHTML](https://github.com/posthtml/posthtml)
- [PostCSS](https://postcss.org/)
- [Beasties](https://github.com/danielroe/beasties)
- [AOS](https://github.com/michalsnik/aos) (animate on scroll library)
- [pure-snow.js](https://github.com/hyperstown/pure-snow.js)
- [EditorConfig](https://editorconfig.org/)
- [Browserslist](https://github.com/browserslist/browserslist)
- [ESLint](https://eslint.org/)
- [Stylelint](https://stylelint.io/)
- [Prettier](https://prettier.io/)
- [Husky](https://typicode.github.io/husky/)
- [lint-staged](https://github.com/lint-staged/lint-staged)
- [Commitlint](https://commitlint.js.org/)
- [Playwright](https://playwright.dev/)
- [Git](https://git-scm.com/)
- [GitHub](https://github.com/)
- [Shields.io](https://shields.io/)
- [Custom Icon Badges](https://github.com/DenverCoder1/custom-icon-badges)
- [Chocolatey](https://chocolatey.org/)
- [FFmpeg](https://www.ffmpeg.org/)
- [gifsicle](https://github.com/kohler/gifsicle)
- [ezgif.com](https://ezgif.com/)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)

Without these tools, the development of this project would have been **impossible**.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- MARKDOWN LINKS --->
<!-- ! ------------------ --->

<!-- * shields --->

[contributors-shield]: https://img.shields.io/github/contributors/aLeeTheY/MNTN-Landing-Page.svg?style=for-the-badge
[contributors-url]: https://github.com/aLeeTheY/MNTN-Landing-Page/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/aLeeTheY/MNTN-Landing-Page.svg?style=for-the-badge
[forks-url]: https://github.com/aLeeTheY/MNTN-Landing-Page/network/members
[stars-shield]: https://img.shields.io/github/stars/aLeeTheY/MNTN-Landing-Page.svg?style=for-the-badge
[stars-url]: https://github.com/aLeeTheY/MNTN-Landing-Page/stargazers
[issues-shield]: https://img.shields.io/github/issues/aLeeTheY/MNTN-Landing-Page.svg?style=for-the-badge
[issues-url]: https://github.com/aLeeTheY/MNTN-Landing-Page/issues
[last-commit-shield]: https://img.shields.io/github/last-commit/aLeeTheY/MNTN-Landing-Page?style=for-the-badge
[repo-size-shield]: https://img.shields.io/github/repo-size/aLeeTheY/MNTN-Landing-Page?style=for-the-badge
[license-shield]: https://img.shields.io/github/license/aLeeTheY/MNTN-Landing-Page.svg?style=for-the-badge
[license-url]: https://github.com/aLeeTheY/MNTN-Landing-Page/blob/master/LICENSE

<!-- * technologies | main --->

[Nunjucks-logo]: https://custom-icon-badges.demolab.com/badge/Nunjucks-3d8137?logo=nunjucks&style=for-the-badge
[Nunjucks-url]: https://mozilla.github.io/nunjucks/
[TailwindCSS-logo]: https://img.shields.io/badge/tailwindcss-38B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white
[TailwindCSS-url]: https://tailwindcss.com/
[TypeScript-logo]: https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff&style=for-the-badge
[TypeScript-url]: https://www.typescriptlang.org/

<!-- * technologies | build --->

[NodeJS-logo]: https://img.shields.io/badge/Node.js-6DA55F?logo=node.js&logoColor=white&style=for-the-badge
[NodeJS-url]: https://nodejs.org/
[npm-logo]: https://img.shields.io/badge/npm-CB3837?logo=npm&logoColor=fff&style=for-the-badge
[npm-url]: https://www.npmjs.com/
[Gulp-logo]: https://img.shields.io/badge/GULP-%23CF4647.svg?style=for-the-badge&logo=gulp&logoColor=white
[Gulp-url]: https://gulpjs.com/
[PostCSS-logo]: https://img.shields.io/badge/PostCSS-%23DD3A0A.svg?style=for-the-badge&logo=postcss&logoColor=white
[PostCSS-url]: https://postcss.org/
[PostHTML-logo]: https://custom-icon-badges.demolab.com/badge/PostHTML-ffffff?logo=posthtml&style=for-the-badge
[PostHTML-url]: https://github.com/posthtml/posthtml
[SVGO-logo]: https://custom-icon-badges.demolab.com/badge/SVGO-12222b?logo=svgo&style=for-the-badge
[SVGO-url]: https://svgo.dev/
[Browserslist-logo]: https://custom-icon-badges.demolab.com/badge/browserslist-1d1d1d?logo=browserslist&style=for-the-badge
[Browserslist-url]: https://github.com/browserslist/browserslist
[Sharp-logo]: https://custom-icon-badges.demolab.com/badge/Sharp-1f2a1c?logo=sharp&style=for-the-badge
[Sharp-url]: https://sharp.pixelplumbing.com/
[eleventy-img-logo]: https://custom-icon-badges.demolab.com/badge/Eleventy%20Img-0c0c0c?logo=11ty&style=for-the-badge
[eleventy-img-url]: https://www.npmjs.com/package/@11ty/eleventy-img

<!-- * technologies | url only --->

[Python-url]: https://www.python.org/

<!-- * linters & code format --->

[EditorConfig-logo]: https://custom-icon-badges.demolab.com/badge/EditorConfig-010101?logo=editorconfig&style=for-the-badge
[EditorConfig-url]: https://editorconfig.org/
[ESLint-logo]: https://img.shields.io/badge/ESLint-4B3263?style=for-the-badge&logo=eslint&logoColor=white
[ESLint-url]: https://eslint.org/
[Stylelint-logo]: https://custom-icon-badges.demolab.com/badge/Stylelint-1b1b1d?logo=stylelint&style=for-the-badge
[Stylelint-url]: https://stylelint.io/
[Prettier-logo]: https://img.shields.io/badge/prettier-F7B93E.svg?style=for-the-badge&logo=prettier&logoColor=black
[Prettier-url]: https://prettier.io/
[Commitlint-logo]: https://custom-icon-badges.demolab.com/badge/Commitlint-1b1b1f?logo=commitlint&style=for-the-badge
[Commitlint-url]: https://commitlint.js.org/
[LintStaged-logo]: https://custom-icon-badges.demolab.com/badge/Lint--Staged-ffffff?logo=lintstaged&style=for-the-badge
[LintStaged-url]: https://github.com/lint-staged/lint-staged
[Husky-logo]: https://custom-icon-badges.demolab.com/badge/Husky-607d8b?logo=husky-vscode&style=for-the-badge
[Husky-url]: https://typicode.github.io/husky/
[Playwright-logo]: https://custom-icon-badges.demolab.com/badge/Playwright-242526?logo=playwright&style=for-the-badge
[Playwright-url]: https://playwright.dev/

<!-- * cli tools --->

[ffmpeg-logo]: https://shields.io/badge/FFmpeg-%23171717.svg?logo=ffmpeg&style=for-the-badge&labelColor=171717&logoColor=5cb85c
[ffmpeg-url]: https://ffmpeg.org/
[FoundryToolsCLI-logo]: https://custom-icon-badges.demolab.com/badge/Foundry%20Tools%20CLI-000000?logo=foundry-tools-cli&style=for-the-badge
[FoundryToolsCLI-url]: https://github.com/ftCLI/FoundryTools-CLI

<!-- * ide & workspace --->

[VSCode-logo]: https://custom-icon-badges.demolab.com/badge/Visual%20Studio%20Code-0d1014?logo=vscode&logoColor=white&style=for-the-badge
[VSCode-url]: https://code.visualstudio.com/
[Figma-logo]: https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white
[Figma-url]: https://www.figma.com/

<!-- * version control --->

[Git-logo]: https://img.shields.io/badge/git-F05033?style=for-the-badge&logo=git&logoColor=white
[Git-url]: https://git-scm.com/
[GitHub-logo]: https://img.shields.io/badge/github-121011?style=for-the-badge&logo=github&logoColor=white
[GitHub-url]: https://github.com/
[GithubPages-logo]: https://img.shields.io/badge/github%20pages-121013?style=for-the-badge&logo=github&logoColor=white
[GithubPages-url]: https://pages.github.com/

<!-- * browsers --->

[Opera-logo]: https://img.shields.io/badge/Opera-FF1B2D?logo=Opera&logoColor=white&style=for-the-badge
[Opera-url]: https://www.opera.com/
[GoogleChrome-logo]: https://img.shields.io/badge/Google%20Chrome-4285F4?logo=GoogleChrome&logoColor=white&style=for-the-badge
[GoogleChrome-url]: https://www.google.com/chrome/
[MicrosoftEdge-logo]: https://custom-icon-badges.demolab.com/badge/Microsoft%20Edge-2771D8?logo=edge-white&logoColor=white&style=for-the-badge
[MicrosoftEdge-url]: https://www.microsoft.com/en-us/edge/
[Firefox-logo]: https://img.shields.io/badge/Firefox-FF7139?logo=firefoxbrowser&logoColor=white&style=for-the-badge
[Firefox-url]: https://www.firefox.com/
[Yandex-logo]: https://custom-icon-badges.demolab.com/badge/Yandex%20Browser-F03911?logo=yandex-browser&style=for-the-badge
[Yandex-url]: https://browser.yandex.com/

<!-- * contacts --->

<!-- [GitHub-logo]: https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white
[Telegram-logo]: https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white
[Gmail-logo]: https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white -->

<!-- ! --- MARKDOWN ASSETS --->
<!-- ! ------------------- --->

[01-website-walkthrough]: docs/assets/01__website_walkthrough.gif
[02-fluid-design-demo]: docs/assets/02__fluid_design_demo.gif
[03-scroll-driven-anim-demo]: docs/assets/03__scroll-driven-anim-demo.gif
