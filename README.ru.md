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
    🏔️ Одностраничный сайт для путеводителя по пешим маршрутам MNTN с анимациями при прокрутке и многослойным параллаксом.
    <br />
    <br />
    <img src="docs/assets/00__repo_cover.png" alt="Обложка репозитория" width="100%" />
    <hr />
    <b><a href="https://aleethey.github.io/MNTN-Landing-Page/">Демо</a></b>
    &middot;
    <b><a href="https://github.com/aLeeTheY/MNTN-Landing-Page/issues/new?labels=bug">Сообщить об ошибке</a></b>
    <hr />
  </p>
</div>

<!-- ! --- TABLE OF CONTENTS --->
<!-- ! --------------------- --->

<details>
  <summary>📦 Содержание</summary>
  <ol>
    <li>
      <a href="#about-the-project">ℹ️ О проекте</a>
      <ul>
        <li><a href="#design">🎨 Дизайн</a></li>
        <li>
          <a href="#showcase">🎬 Демонстрация работы</a>
          <ul>
            <li><a href="#website-walkthrough">🖥️📱 Обзор лендинга (Desktop + Mobile)</a></li>
            <li><a href="#fluid-design-demo">💧 Демонстрация fluid-адаптива (DevTools Stretch Test)</a></li>
            <li><a href="#scroll-driven-anim-demo">🖱️ Демонстрация scroll-driven анимации</a></li>
          </ul>
        </li>
        <li><a href="#key-features">✨ Ключевые особенности</a></li>
        <li><a href="#built-with">🧰 Используемые технологии</a></li>
        <li><a href="#project-structure">📂 Структура проекта</a></li>
        <li><a href="#supported-browsers">🌐 Поддерживаемые браузеры</a></li>
      </ul>
    </li>
    <li>
      <a href="#quick-start">🚀 Начало работы</a>
      <ul>
        <li><a href="#prerequisites">📋 Предварительные требования</a></li>
        <li><a href="#installation">📥 Установка зависимостей</a></li>
        <li><a href="#build-launch">⚙️ Сборка и запуск</a></li>
      </ul>
    </li>
    <li><a href="#usage">💡 Использование</a></li>
    <li><a href="#development-challenges">🧠 Сложности при разработке</a></li>
    <li><a href="#key-skills">📈 Полученные навыки</a></li>
    <li><a href="#roadmap">🗺️ Дорожная карта</a></li>
    <li><a href="#license">📄 Лицензия</a></li>
    <li><a href="#contact">🤝 Контакты</a></li>
    <li><a href="#acknowledgments">💖 Благодарности</a></li>
  </ol>
</details>

<!-- ! --- ABOUT THE PROJECT --->
<!-- ! --------------------- --->

## ℹ️ О проекте <span id="about-the-project"></span>

Цель проекта — разработка одностраничного адаптивного сайта о горных путешествиях. Основной акцент сделан на оттачивании навыков вёрстки (в том числе, на оттачивании навыков создания адаптивности по принципам fluid-design), изучении навигации с отслеживанием прокрутки (scrollspy), анимаций, управляемых прокруткой (scroll-driven animations), и создания многослойного параллакса (multi-layer parallax) на первом экране.

> [!NOTE]
> Фронтенд построен на базе авторской Gulp-сборки. Её документация доступна в репозитории:
>
> [**Wishbone-plus-Partners**](https://github.com/aLeeTheY/Wishbone-plus-Partners)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- DESIGN --->
<!-- ! ---------- --->

### 🎨 Дизайн <a id="design"></a>

Визуальная часть базируется на макете [**MNTN**](https://www.figma.com/community/file/788675347108478517/mntn-landing-page) от дизайнера [**Kryston Schwarze**](https://www.figma.com/@kryston).

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- DEMO / SHOWCASE --->
<!-- ! ------------------- --->

### 🎬 Демонстрация работы <span id="showcase"></span>

Видеодемонстрация проекта представлена ниже _(нажмите на любое изображение для перехода к live-демо)_:

<div align="center">

#### 🖥️📱 Обзор лендинга (Desktop + Mobile) <span id="website-walkthrough"></span>

[![Обзор лендинга][01-website-walkthrough]](https://aleethey.github.io/MNTN-Landing-Page/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### 💧 Демонстрация fluid-адаптива (DevTools Stretch Test) <span id="fluid-design-demo"></span>

[![Демонстрация fluid-адаптива][02-fluid-design-demo]](https://aleethey.github.io/MNTN-Landing-Page/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### 🖱️ Демонстрация scroll-driven анимации <span id="scroll-driven-anim-demo"></span>

[![Демонстрация scroll-driven анимации][03-scroll-driven-anim-demo]](https://aleethey.github.io/MNTN-Landing-Page/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

</div>

<!-- ! --- KEY FEATURES --->
<!-- ! ---------------- --->

### ✨ Ключевые особенности <span id="key-features"></span>

- 🧩 **Tailwind CSS:** современный подход к стилизации сайтов, с помощью утилитарных классов.
- ⚡ **Высокая скорость загрузки:** критический CSS (стили для первого экрана) встраивается напрямую в <code encoded-by-transform-md="true">&lt;head&gt;</code>, растровые изображения конвертируются в современные форматы AVIF/WebP с указанием дескрипторов ширины, иконки объединяются в SVG-спрайт, HTML, CSS и JS сжимаются на этапе сборки. Шрифты и критически важные изображения предзагружаются (preload).
- 💧 **Fluid Design:** гибкая вёрстка с плавным изменением размеров шрифтов и отступов на основе 4-х контрольных точек (реализация через функцию <code encoded-by-transform-md="true">clamp()</code>): смартфон → планшет → ноутбук → компьютер.
- 🖱️ **Scroll-Driven Animations:** свойства нескольких компонентов привязаны к единому коэффициенту прогресса (от 0.00 до 1.00), который пересчитывается при прокрутке страницы.
- 📍 **Навигация с отслеживанием прокрутки (Scrollspy):** логика компонента написана на TypeScript с использованием <code encoded-by-transform-md="true">IntersectionObserver</code>. Скрипт присваивает класс <code encoded-by-transform-md="true">active</code> номеру секции, которая находится в области видимости, а визуальное перемещение индикатора реализовано через CSS-свойство <code encoded-by-transform-md="true">translate</code>.
- 🥞 **Многослойный параллакс:** первый экран собран из нескольких отдельных изображений, наложенных друг на друга. Эффект глубины достигается за счет анимаций <code encoded-by-transform-md="true">@keyframes</code> с разной скоростью движения для каждого слоя.
- ❄️ **Снегопад:** библиотека <code encoded-by-transform-md="true">pure&#8209;snow.js</code> генерирует падающие снежинки в Hero-секции, усиливая атмосферу высокогорья.
- 🖼️ **Адаптивные изображения (w-дескрипторы):** все теги <code encoded-by-transform-md="true">&lt;picture&gt;</code> и <code encoded-by-transform-md="true">&lt;source&gt;</code> генерируются с использованием дескрипторов ширины (<code encoded-by-transform-md="true">w</code>). Это позволяет браузеру выбирать наиболее подходящий размер и формат изображений в зависимости от плотности пикселей (DPR) и ширины экрана пользователя.
- 🎬 **Animate on Scroll Library (AOS):** библиотека для создания простых анимаций появления элементов (fade, flip, zoom и т.д.) в момент, когда они попадают в область видимости (viewport) при прокрутке страницы.

#### ⚡ Google Lighthouse Benchmark <a id="google-lighthouse-benchmark"></a>

Ниже представлены результаты тестирования в бенчмарке **Google Lighthouse** для десктопной и мобильной версий:

<div align="center">

|                                 🖥️ Desktop Version                                  |                                 📱 Mobile Version                                 |
| :---------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------: |
| ![Lighthouse Desktop: 93/100/96/100](docs/assets/benchmark/lighthouse__desktop.png) | ![Lighthouse Mobile: 84/100/96/100](docs/assets/benchmark/lighthouse__mobile.png) |

</div>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- BUILT WITH --->
<!-- ! -------------- --->

### 🧰 Используемые технологии <span id="built-with"></span>

_Для удобства вся информация разбита по категориям._

<!-- <details>
<summary>🧩 Архитектура и паттерны</summary>

- [![MVVM][MVVM-logo]][MVVM-url] <sup>— архитектурный шаблон для разделения интерфейса и логики (Model-View-ViewModel)</sup>
- [![MVVM Command Pattern][MVVMCommandPattern-logo]][MVVMCommandPattern-url] <sup>— поведенческий паттерн для инкапсуляции действий приложения в команды</sup>

</details> -->

<details>
<summary>🎨 Фронтенд</summary>

- [![Nunjucks][Nunjucks-logo]][Nunjucks-url] <sup>— шаблонизатор для сборки HTML-страниц из переиспользуемых компонентов</sup>
- [![Tailwind CSS][TailwindCSS-logo]][TailwindCSS-url] <sup>— CSS-фреймворк для стилизации интерфейса</sup>
- [![TypeScript][TypeScript-logo]][TypeScript-url] <sup>— строготипизированный язык для разработки клиентской логики</sup>

</details>

<!-- <details>
<summary>⚙️ Backend (бизнес-логика)</summary>

- [![C#][C#-logo]][C#-url] <sup>— основной язык разработки приложения</sup>
- [![.NET Framework 4.8][DNF48-logo]][DNF48-url] <sup>— платформа выполнения приложения</sup>
- [![Entity Framework][EntityFramework-logo]][EntityFramework-url] <sup>— ORM для работы с базой данных через объекты C#</sup>
- [![NLog][NLog-logo]][NLog-url] <sup>— библиотека для логирования событий приложения</sup>

</details>

<details>
<summary>💾 База данных</summary>

- [![SQLite][SQLite-logo]][SQLite-url] <sup>— легковесная встраиваемая реляционная база данных</sup>

</details> -->

<details>
<summary>📦 Сборка</summary>

- [![Node.js][NodeJS-logo]][NodeJS-url] <sup>— программная среда для выполнения JavaScript-кода</sup>
  - [![npm][npm-logo]][npm-url] <sup>— менеджер пакетов и управления зависимостями</sup>
- [![Gulp 5][Gulp-logo]][Gulp-url] <sup>— инструмент для автоматизации задач сборки</sup>
  - **Пакеты, интегрированные в Gulp:**
    - [![PostHTML][PostHTML-logo]][PostHTML-url] <sup>— постобработка и оптимизация HTML-файлов</sup>
    - [![PostCSS][PostCSS-logo]][PostCSS-url] <sup>— постобработка и оптимизация CSS-стилей</sup>
    - [![SVGO][SVGO-logo]][SVGO-url] <sup>— обработка векторных изображений и создание SVG-спрайтов</sup>
    - [![eleventy-img][eleventy-img-logo]][eleventy-img-url] <sup>— пакет от 11ty для генерации тегов <code encoded-by-transform-md="true">&lt;picture&gt;</code>/<code encoded-by-transform-md="true">&lt;source&gt;</code> с дескрипторами ширины и резервными форматами (avif -> webp -> png)</sup>
    - [![Sharp][sharp-logo]][sharp-url] <sup>— обработка и сжатие растровых изображений, генерация форматов AVIF и WebP (работает под капотом <code encoded-by-transform-md="true">@11ty/eleventy&#8209;img</code>)</sup>
  - **Внешние CLI-инструменты (автоматический вызов через Gulp):**
    - [![FFmpeg][ffmpeg-logo]][ffmpeg-url] <sup>— обработка аудио- и видеофайлов, генерация формата WebM в процессе сборки</sup>
    - [![Foundry Tools CLI][FoundryToolsCLI-logo]][FoundryToolsCLI-url] <sup>— конвертация исходных шрифтов OTF/TTF в форматы WOFF и WOFF2</sup>

</details>

<details>
<summary>🧪 Тестирование</summary>

- [![Playwright][Playwright-logo]][Playwright-url] <sup>— ручное тестирование верстки в браузерных движках: <code encoded-by-transform-md="true">Chromium</code> (Google Chrome), <code encoded-by-transform-md="true">Gecko</code> (Mozilla Firefox) и <code encoded-by-transform-md="true">WebKit</code> (Safari)</sup>

</details>

<details>
<summary>📝 Стиль кода и форматирование</summary>

- [![Husky][Husky-logo]][Husky-url] <sup>— управление автоматическими Git-хуками (скриптами, срабатывающими перед коммитом)</sup>
  - [![lint-staged][LintStaged-logo]][LintStaged-url] <sup>— запуск линтинга и форматирования файлов перед коммитом (<code encoded-by-transform-md="true">pre&#8209;commit</code>)</sup>
  - [![Commitlint][CommitLint-logo]][CommitLint-url] <sup>— проверка сообщений Git-коммитов на соответствие стандартам (Conventional Commits)</sup>
- [![Browserslist][Browserslist-logo]][Browserslist-url] <sup>— список целевых браузеров и их минимальных версий</sup>
- [![EditorConfig][EditorConfig-logo]][EditorConfig-url] <sup>— единый стиль кода для различных редакторов</sup>
- [![ESLint][ESLint-logo]][ESLint-url] <sup>— линтер для поиска ошибок в TypeScript и JavaScript коде</sup>
- [![Stylelint][Stylelint-logo]][Stylelint-url] <sup>— линтер для поиска ошибок в CSS и SCSS коде</sup>
- [![Prettier][Prettier-logo]][Prettier-url] <sup>— автоматическое форматирование кода</sup>

</details>

<details>
<summary>🌿 Контроль версий и хостинг репозитория</summary>

- [![Git][Git-logo]][Git-url] <sup>— система контроля версий</sup>
- [![GitHub][GitHub-logo]][GitHub-url] <sup>— платформа для хранения кода и публикации релизов</sup>
- [![GitHub Pages][GithubPages-logo]][GithubPages-url] <sup>— статический хостинг для демонстрационной версии сайта</sup>

</details>

<details>
<summary>🖥️ Инструменты разработки</summary>

- [![Figma][Figma-logo]][Figma-url] <sup>— инструмент для работы с дизайн-макетами</sup>
- [![Visual Studio Code][VSCode-logo]][VSCode-url] <sup>— редактор кода</sup>

</details>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- PROJECT STRUCTURE --->
<!-- ! --------------------- --->

### 📂 Структура проекта <span id="project-structure"></span>

Основные каталоги и файлы проекта:

```text
MNTN-Landing-Page/
│
├── .husky/                                       # Git-хуки
├── .vscode/
│
├── docs/                                         # Документация к проекту
│   ├── assets/
│   └── utils/
│
├── gulp/                                         # Исходный код авторской Gulp-сборки
│   ├── config/                                   # Конфигурационные файлы
│   │   ├── build.js
│   │   ├── env.js
│   │   ├── ftp.js
│   │   └── path.js
│   │
│   ├── helpers/                                  # Кастомные утилиты, используемые в разных тасках
│   │   ├── asset-exists.js
│   │   ├── django-domain.js
│   │   ├── error-handler.js
│   │   ├── inline-assets.js
│   │   └── path-resolver.js
│   │
│   ├── plugins/                                  # Прочие плагины (для PostHTML, PostCSS и т.д.)
│   │   └── posthtml-eleventy-img.js
│   │
│   └── tasks/                                    # Модули Gulp-тасков
│       ├── assets/                               # Обработка статики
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
│       ├── core/                                 # Dev-модули: пайплайн, dev-сервер и вотчеры
│       │   ├── dev/
│       │   │   ├── server.js
│       │   │   └── watch.js
│       │   │
│       │   ├── clean.js
│       │   └── main-tasks.js
│       │
│       ├── html/                                 # Обработка HTML/Nunjucks
│       │   ├── nunjucks/
│       │   │   └── clean-file-system-nunjucks-loader.js
│       │   │
│       │   ├── djangoize-html.js
│       │   └── html.js
│       │
│       ├── meta/                                 # Обработка мета-файлов
│       │   └── meta.js
│       │
│       ├── scripts/                              # Обработка JS/TS
│       │   ├── libs.js
│       │   └── scripts.js
│       │
│       ├── styles/                               # Обработка CSS/SCSS + генерация Critical CSS
│       │   ├── critical-css.js
│       │   ├── obfuscate-selectors.js
│       │   └── styles.js
│       │
│       └── utils/                                # Прочие утилиты
│           ├── ftp.js
│           ├── revision.js
│           └── zip.js
│
├── src/
│   ├── assets/                                   # Статические ресурсы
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
│   ├── css/                                      # Исходники стилей Tailwind CSS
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
│   ├── html/                                     # Шаблоны Nunjucks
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
│   ├── i18n/                                     # Локализация (не используется в проекте)
│   │   ├── languages.json
│   │   └── ru_RU.json
│   │
│   ├── libs/                                     # Сторонние JS-библиотеки
│   │   └── .gitkeep
│   │
│   ├── meta/                                     # SEO и мета-файлы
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
│   ├── ts/                                       # Исходники скриптов TypeScript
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
│   └── site.config.json                          # Базовые домены и префиксы путей URL для разных сценариев сборки
│
├── tests/
│   └── playwright/                               # Ручное тестирование вёрстки через Playwright
│       ├── example.spec.ts
│       └── start_manual_website_test_in_playwright_browsers.ts
│
├── .browserslistrc                               # Список поддерживаемых браузеров
├── .editorconfig
├── .editorconfig-checker.json
├── .gitattributes
├── .gitignore
├── .lintstagedrc.yml
├── .npmrc
├── .prettierignore
├── .stylelintignore
├── commitlint.config.ts
├── eslint.config.ts                              # Конфигурация ESLint
├── gulpfile.js                                   # Главный файл Gulp-сборки
├── LICENSE
├── package-lock.json
├── package.json
├── playwright.config.ts
├── postcss.config.js                             # Конфигурация PostCSS
├── posthtml.config.js                            # Конфигурация PostHTML
├── prettier.config.mts
├── README.md
├── README.ru.md
├── stylelint.config.ts                           # Конфигурация Stylelint
├── svgo.config.mjs                               # Конфигурация SVGO
└── tsconfig.json
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- SUPPORTED BROWSERS --->
<!-- ! ---------------------- --->

### 🌐 Поддерживаемые браузеры <a id="supported-browsers"></a>

Сайт проверен на корректность отображения в следующих браузерах:

- [![Google Chrome][GoogleChrome-logo]][GoogleChrome-url]
- [![Microsoft Edge][MicrosoftEdge-logo]][MicrosoftEdge-url]
- [![Yandex][Yandex-logo]][Yandex-url]
- [![Firefox][Firefox-logo]][Firefox-url]
- [![Opera][Opera-logo]][Opera-url]

> [!IMPORTANT]
> Проверено в последних стабильных версиях указанных выше браузеров на момент релиза **[2.0.0](https://github.com/aLeeTheY/MNTN-Landing-Page/releases/tag/2.0.0)**.
>
> **Дата последней проверки: 4 декабря 2026**

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- QUICK START --->
<!-- ! --------------- --->

## 🚀 Начало работы <span id="quick-start"></span>

_Следуйте приведённым ниже инструкциям для сборки и запуска проекта на локальном сервере._

### 📋 Предварительные требования <a id="prerequisites"></a>

1. Установите [Node.js][NodeJS-url], [FFmpeg][FFmpeg-url], [Python][Python-url] и [FoundryTools-CLI][FoundryToolsCLI-url].

2. Скачайте данный репозиторий в виде ZIP-архива или клонируйте его с помощью [Git][Git-url] и перейдите в каталог проекта:

```powershell
git clone https://github.com/aLeeTheY/MNTN-Landing-Page
cd MNTN-Landing-Page/
```

### 📥 Установка зависимостей <a id="installation"></a>

Находясь в каталоге проекта установите все необходимые зависимости:

```sh
npm install
```

### ⚙️ Сборка и запуск <a id="build-launch"></a>

Вы можете собрать проект, выполнив одну из следующих команд:

```sh
# сборка в development окружении с запуском локального сервера
npm run dev

# сборка в production окружении с запуском локального сервера
npm run prod

# сборка в production окружении для вашего домена (без запуска локального сервера)
npm run build

# сборка в production окружении для GitHub Pages (без запуска локального сервера)
npm run gh-pages
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- USAGE --->
<!-- ! --------- --->

## 💡 Использование <span id="usage"></span>

После завершения этапа "[**Начало работы**](#quick-start)" сайт будет доступен по URL <code encoded-by-transform-md="true">http://localhost:3000/</code>, а готовые файлы будут располагаться в директории <code encoded-by-transform-md="true">dist/</code>.

> [!NOTE]
> Проект можно использовать как шаблон (boilerplate) для ваших собственных лендингов.
> Для понимания устройства Gulp-пайплайна, его флагов и сценариев сборки рекомендуется изучить документацию проекта:
>
> [**Wishbone-plus-Partners**](https://github.com/aLeeTheY/Wishbone-plus-Partners)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- DEVELOPMENT CHALLENGES --->
<!-- ! -------------------------- --->

## 🧠 Сложности при разработке <span id="development-challenges"></span>

- **Создание многослойного параллакса:** на разных устройствах при различной ширине экрана изображения смещаются, иногда наезжают на текст, а иногда становятся вовсе не видны. Поэтому был настроен сложный механизм компенсации для каждой контрольной точки с математическими формулами <code encoded-by-transform-md="true">clamp()</code> и ограничителями смещения через <code encoded-by-transform-md="true">min()</code>. Это позволило добиться корректного отображения первого экрана на большинстве разрешений от 425 до 1920 пикселей и более.
- **Интеграция библиотеки <code encoded-by-transform-md="true">@11ty/eleventy&#8209;img</code>:** так как готовые решения уже существуют и протестированы, было принято решение использовать библиотеку <code encoded-by-transform-md="true">@11ty/eleventy&#8209;img</code> и отказаться от собственного трансформера <code encoded-by-transform-md="true">html&#8209;img2picture&#8209;transformer.js</code> и файла обработки изображений <code encoded-by-transform-md="true">images.js</code>. Таким образом, был разработан плагин для PostHTML, использующий библиотеку eleventy-img для преобразования тегов <code encoded-by-transform-md="true">&lt;img&gt;</code> в теги <code encoded-by-transform-md="true">&lt;picture&gt;</code>/<code encoded-by-transform-md="true">&lt;source&gt;</code> с настроенными дескрипторами ширины. Библиотека (eleventy-img) также дополнительно генерирует изображения в форматах avif, webp и png для этих дескрипторов и резервных вариантов через встроенный модуль Sharp.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- KEY SKILLS --->
<!-- ! -------------- --->

## 📈 Полученные навыки <span id="key-skills"></span>

- **Tailwind CSS:** улучшены навыки вёрстки на базе Tailwind CSS. Улучшены навыки работы с aria-атрибутами в связке с Tailwind CSS. В частности, получено понимание того, что aria-атрибуты (в том числе класс <code encoded-by-transform-md="true">.sr&#8209;only</code>) не работают внутри контейнеров с атрибутом <code encoded-by-transform-md="true">aria&#8209;hidden="true"</code>.
- **Scroll-Driven Animations:** изучен способ создания анимаций при прокрутке страницы с привязкой свойств нескольких компонентов к единой базовой переменной, которая меняется при прокрутке от 0.00 до 1.00 (коэффициент прогресса).
- **Навигация с отслеживанием прокрутки (Scrollspy):** получены навыки по созданию логики компонента scrollspy через <code encoded-by-transform-md="true">IntersectionObserver</code> с использованием TypeScript. Скрипт присваивает класс <code encoded-by-transform-md="true">active</code> тому номеру секции, который сейчас находится на экране, а движение индикатора осуществляется полностью через CSS-свойство <code encoded-by-transform-md="true">translate</code> с использованием GPU (<code encoded-by-transform-md="true">will&#8209;change</code>).
- **Многослойный параллакс:** получены навыки создания нескольких слоев параллакса для создания эффекта глубины при прокрутке страницы. Эффект создаётся из нескольких отдельных изображений, наложенных друг на друга, с применением анимаций через <code encoded-by-transform-md="true">@keyframes</code>.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- ROADMAP --->
<!-- ! ----------- --->

## 🗺️ Дорожная карта <span id="roadmap"></span>

- [x] Разработка первичной структуры DOM и базовой адаптивности под разные устройства по принципам Fluid Design.
- [x] Интеграция библиотеки <code encoded-by-transform-md="true">@11ty/eleventy&#8209;img</code> в Gulp пайплайн для генерации картинок и тегов <code encoded-by-transform-md="true">&lt;picture&gt;</code>/<code encoded-by-transform-md="true">&lt;source&gt;</code>, которые реагируют на изменения DPR устройства и его ширины экрана (такой подход загружает изображения более экономично).
- [x] Настройка многослойного параллакса в секции <code encoded-by-transform-md="true">#hero</code>.
- [x] Реализация эффекта снегопада (<code encoded-by-transform-md="true">#snow</code>) в секции <code encoded-by-transform-md="true">#hero</code>.
- [x] Написание логики мобильного меню и навигации с отслеживанием прокрутки (scrollspy) на TypeScript.
- [x] Разработка и создание анимаций при прокрутке в секции <code encoded-by-transform-md="true">#steps</code>.
- [x] Добавление AOS-эффектов, настройка корректности отображения layout.
- [x] Сборка проекта и его деплой на GitHub Pages.
- [x] Подготовка технической документации (<code encoded-by-transform-md="true">README.md</code>)

Полный список планируемых функций и известных проблем доступен в разделе [Issues][issues-url].

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- LICENSE --->
<!-- ! ----------- --->

## 📄 Лицензия <span id="license"></span>

Copyright © 2025–2026 [aLeeTheY](https://github.com/aLeeTheY)

Проект распространяется по лицензии [**MIT**](https://mit-license.org/).<br />Смотрите файл [<code encoded-by-transform-md="true">LICENSE</code>][license-url] для получения подробной информации.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- CONTACT --->
<!-- ! ----------- --->

## 🤝 Контакты <span id="contact"></span>

<!-- [![GitHub][GitHub-logo]](https://github.com/aLeeTheY)
[![Telegram][Telegram-logo]](https://t.me/aLeeTheY)
[![Gmail][Gmail-logo]](mailto:aleethey@gmail.com) -->

GitHub: [aLeeTheY](https://github.com/aLeeTheY) <br/> Telegram: [@aLeeTheY](https://t.me/aLeeTheY) <br/> Email: [aleethey@gmail.com](mailto:aleethey@gmail.com)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- ACKNOWLEDGMENTS --->
<!-- ! ------------------- --->

## 💖 Благодарности <span id="acknowledgments"></span>

[aLeeTheY](https://github.com/aLeeTheY) выражает благодарность разработчикам и сообществам следующих проектов:

- [Kryston Schwarze](https://www.figma.com/@kryston) (за дизайн-макет **[MNTN](https://www.figma.com/community/file/788675347108478517/mntn-landing-page)**)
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
- [AOS](https://github.com/michalsnik/aos) (библиотека для анимации при прокрутке)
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

Без этих инструментов разработка данного проекта была бы **невозможна**.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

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

<!-- * architecture & patterns --->

<!-- [MVVM-logo]: https://custom-icon-badges.demolab.com/badge/MVVM-1f1f1f?&style=for-the-badge&logoColor=white
[MVVM-url]: https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm
[MVVMCommandPattern-logo]: https://custom-icon-badges.demolab.com/badge/MVVM%20Command%20Pattern-1f1f1f?&style=for-the-badge&logoColor=white
[MVVMCommandPattern-url]: https://learn.microsoft.com/en-us/archive/msdn-magazine/2013/may/mvvm-commands-relaycommands-and-eventtocommand -->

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

<!-- [esbuild-logo]: https://img.shields.io/badge/esbuild-%23FFCF00.svg?style=for-the-badge&logo=esbuild&logoColor=black
[esbuild-url]: https://esbuild.github.io/ -->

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
