# Project Architecture WordPress Theme

WordPress theme with organized file structure.

## Structure

- `sass/` - SASS source files
- `css/` - Compiled CSS
- `js/` - JavaScript files
- `template-parts/` - Reusable template parts

## Installation

1. Install dependencies: `npm install`
2. Compile SASS: `npm run sass`
3. Watch SASS changes: `npm run sass:watch`

## Project Structure

```
project/
├─ sass/
│  ├─ main.scss
│  ├─ base/
│  │  ├─ _variables.scss
│  │  ├─ _reset.scss
│  │  ├─ _typography.scss
│  │  └─ _helpers.scss
│  ├─ layout/
│  │  ├─ _grid.scss
│  │  ├─ _header.scss
│  │  ├─ _footer.scss
│  │  └─ _sidebar.scss
│  ├─ components/
│  │  ├─ _button.scss
│  │  ├─ _nav.scss
│  │  ├─ _card.scss
│  │  ├─ _forms.scss
│  │  ├─ _badge.scss
│  │  ├─ _modal.scss
│  │  └─ _pagination.scss
│  └─ sections/
│     ├─ _hero.scss
│     ├─ _about.scss
│     ├─ _team.scss
│     ├─ _features.scss
│     ├─ _testimonials.scss
│     └─ _cta.scss
│
├─ css/
│  └─ main.css
│
├─ js/
│  ├─ main.js
│  └─ modules/
│     ├─ menu.js
│     ├─ modal.js
│     └─ smooth-scroll.js
│
├─ template-parts/
│  ├─ sections/
│  │  ├─ hero.php
│  │  ├─ about.php
│  │  ├─ team.php
│  │  ├─ features.php
│  │  ├─ testimonials.php
│  │  └─ cta.php
│  ├─ content/
│  │  ├─ content.php
│  │  ├─ content-page.php
│  │  └─ content-none.php
│  └─ components/
│     ├─ button.php
│     └─ card.php
│
├─ functions.php
├─ style.css
├─ header.php
├─ footer.php
├─ index.php
├─ front-page.php
├─ page.php
├─ single.php
├─ archive.php
├─ search.php
├─ 404.php
├─ package.json
├─ .gitignore
└─ README.md
```
