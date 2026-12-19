# Local Development Guide

How to develop and preview static sites on your computer before deploying.

---

## Table of Contents

1. [Why Develop Locally?](#why-develop-locally)
2. [Prerequisites](#prerequisites)
3. [Basic HTML/CSS/JS Development](#basic-htmlcssjs-development)
4. [Using a Static Site Generator](#using-a-static-site-generator)
5. [Live Reload Tools](#live-reload-tools)
6. [Testing and Debugging](#testing-and-debugging)
7. [Next Steps](#next-steps)

---

## Why Develop Locally?

Developing locally offers:

- **Fast feedback** — See changes instantly without deploying
- **Offline work** — Develop without internet access
- **Better tooling** — Use your favorite editor and extensions
- **Cost savings** — No build minutes consumed during development

---

## Prerequisites

You'll need:

1. **A code editor** — VS Code, Sublime Text, or any text editor
2. **Git installed** — [Download Git](https://git-scm.com/downloads)
3. **A local web server** — Built into most tools or installed separately

---

## Basic HTML/CSS/JS Development

### Method 1: Simple HTTP Server (Python)

```bash
# Python 3
python3 -m http.server 8000

# Python 2 (deprecated)
python -m SimpleHTTPServer 8000
```

Open `http://localhost:8000` in your browser.

### Method 2: Node.js HTTP Server

```bash
# Install http-server globally
npm install -g http-server

# Run server
http-server -p 8000
```

Open `http://localhost:8000` in your browser.

### Method 3: VS Code Live Server

1. Install [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension
2. Right-click `index.html`
3. Select **Open with Live Server**

---

## Using a Static Site Generator

### Jekyll

```bash
# Install Jekyll
gem install jekyll bundler

# Create a new site
jekyll new my-site
cd my-site

# Run local server
bundle exec jekyll serve

# Server runs at http://localhost:4000
```

### Hugo

```bash
# Install Hugo (macOS with Homebrew)
brew install hugo

# Create a new site
hugo new site my-site
cd my-site

# Run local server
hugo server -D

# Server runs at http://localhost:1313
```

### 11ty (Eleventy)

```bash
# Install 11ty
npm install @11ty/eleventy --save-dev

# Create .eleventy.js config
echo 'module.exports = function(eleventyConfig) {
    return {
        dir: {
            input: "src",
            output: "_site"
        }
    };
};' > .eleventy.js

# Create src/index.html
mkdir -p src
echo '<h1>Hello 11ty</h1>' > src/index.html

# Run local server
npx @11ty/eleventy --serve

# Server runs at http://localhost:8080
```

### Astro

```bash
# Create a new Astro site
npm create astro@latest my-site
cd my-site

# Run local server
npm run dev

# Server runs at http://localhost:4321
```

---

## Live Reload Tools

### BrowserSync

BrowserSync reloads your browser automatically when files change.

```bash
# Install globally
npm install -g browser-sync

# Basic usage
browser-sync start --server --files "css/*.css, *.html"

# With specific ports
browser-sync start --server --files "css/*.css, *.html" --port 3000 --ui-port 3001
```

### Vite (for modern frameworks)

```bash
# Create React app with Vite
npm create vite@latest my-app
cd my-app
npm install
npm run dev

# Server runs at http://localhost:5173
```

### Parcel

```bash
# Install Parcel
npm install -g parcel-bundler

# Run with HTML file
parcel index.html

# Server runs at http://localhost:1234
```

---

## Testing and Debugging

### Browser Developer Tools

Use your browser's developer tools to debug:

- **Chrome/Edge:** `F12` or `Cmd+Option+I` (Mac)
- **Firefox:** `F12` or `Cmd+Option+K` (Mac)
- **Safari:** `Cmd+Option+I` (Mac), enable Develop menu in Preferences

### Common Issues

#### Issue 1: CSS Not Loading

**Symptoms:** Styles don't appear

**Check:**

- File paths are correct
- CSS file exists in the right directory
- No 404 errors in browser console

#### Issue 2: JavaScript Not Running

**Symptoms:** Interactive elements don't work

**Check:**

- JavaScript file is included in HTML
- No syntax errors in browser console
- Script loads after DOM (use `defer` or `DOMContentLoaded`)

#### Issue 3: Relative Paths Break

**Symptoms:** Links work locally but break on server

**Fix:** Use relative paths correctly:

```html
<!-- Wrong (breaks on subdirectories) -->
<link href="/css/style.css">

<!-- Correct -->
<link href="./css/style.css">
<!-- or -->
<link href="../css/style.css">
```

---

## Next Steps

1. **Set up a CI/CD workflow** — Deploy automatically when you push to Git
2. **Use version control** — Commit changes regularly
3. **Test on multiple devices** — Use responsive design modes in browser dev tools

**Ready for more?** See the provider tutorials for deployment guides.