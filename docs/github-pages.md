# GitHub Pages Tutorial

A step-by-step guide to deploying your first static site on GitHub Pages—no prior experience required.

---

## Table of Contents

1. [What Is GitHub Pages?](#what-is-github-pages)
2. [Prerequisites](#prerequisites)
3. [Option A: User/Organization Site (Recommended for Beginners)](#option-a-userorganization-site-recommended-for-beginners)
4. [Option B: Project Site](#option-b-project-site)
5. [Custom Domain Setup](#custom-domain-setup)
6. [Advanced Features](#advanced-features)
7. [Troubleshooting](#troubleshooting)
8. [Next Steps](#next-steps)

---

## What Is GitHub Pages?

GitHub Pages is a free static site hosting service by GitHub. It:

- Serves your HTML, CSS, and JavaScript files directly
- Automatically builds your site when you push changes
- Provides free SSL and a custom domain
- Integrates with GitHub Actions for advanced workflows

**Perfect for:** Portfolios, blogs, documentation, and small business sites.

### Understanding GitHub Pages Architecture

GitHub Pages works by:

1. **You commit changes** to a Git repository
2. **GitHub detects the push** and triggers a build
3. **The site is built** using Jekyll (or as static HTML)
4. **GitHub Pages serves** the site from their CDN

This architecture means:
- No server management required
- Automatic scaling
- Free SSL with Let's Encrypt
- Built-in version control

### GitHub Pages Use Cases

| Use Case | Example | Why GitHub Pages |
|----------|---------|------------------|
| **Portfolio** | Personal developer portfolio | Free, integrates with GitHub |
| **Documentation** | Open-source project docs | Free, version-controlled |
| **Blog** | Technical blog | Simple, Jekyll support |
| **Landing Page** | Product launch page | Fast, reliable |
| **Resume** | Online CV | Professional, fast |

---

## Prerequisites

You'll need:

1. **A GitHub account** — Sign up at [github.com](https://github.com)
2. **Git installed** — [Download Git](https://git-scm.com/downloads)
3. **A code editor** — VS Code, Sublime Text, or any text editor
4. **A domain name (optional)** — $10-15/year for custom domain

**Verify Git is installed:**

```bash
git --version
```

Expected output: `git version 2.x.x`

### Setting Up Your Development Environment

Before deploying, ensure your environment is ready:

**1. Install Git**

**macOS (with Homebrew):**
```bash
brew install git
```

**Ubuntu/Debian:**
```bash
sudo apt-get install git
```

**Windows:**
Download from [git-scm.com](https://git-scm.com/downloads)

**2. Configure Git**

Set your name and email:
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Verify configuration:
```bash
git config --list
```

**3. Choose a Code Editor**

| Editor | Free | Features |
|--------|------|----------|
| VS Code | ✅ | Extensions, debugging, terminal |
| Sublime Text | ✅ | Lightweight, fast |
| Atom | ✅ | GitHub integration |
| Vim/Nano | ✅ | Terminal-based, minimal |

---

## Option A: User/Organization Site (Recommended for Beginners)

This creates a site at `your-username.github.io`.

### Why User/Organization Sites Are Recommended

User/Organization sites are ideal for beginners because:

1. **Simple URL** — `your-username.github.io` is easy to remember
2. **One-time setup** — Only one repository needed
3. **Multiple projects** — You can host multiple sites via project sites later
4. **Professional appearance** — Looks more professional than a subdomain

### Step-by-Step Guide

#### Step 1: Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Repository name: `your-username.github.io` (replace `your-username` with your GitHub username)
3. Public (free)
4. Check **"Initialize this repository with a README"**
5. Click **Create repository**

**What This Does:**

- Creates a repository named `your-username.github.io`
- Initializes with a README.md file
- Makes the repo public (required for GitHub Pages)
- Sets up the root repository for your user site

#### Step 2: Clone the Repository Locally

```bash
# Replace 'your-username' with your actual GitHub username
git clone https://github.com/your-username/your-username.github.io.git
cd your-username.github.io

# Verify you're in the right directory
ls -la

# You should see: README.md
```

**What This Does:**

- Downloads the repository to your local machine
- Creates a `your-username.github.io` folder
- Sets up Git tracking to the remote repository

#### Step 3: Create Your First Page

```bash
# Create an index.html file with a basic template
cat > index.html << 'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome to My Site</title>
    <meta name="description" content="My personal website hosted on GitHub Pages">
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 2rem;
            line-height: 1.6;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        .container {
            background: rgba(255,255,255,0.1);
            padding: 2rem;
            border-radius: 1rem;
            backdrop-filter: blur(10px);
        }
        h1 { color: #fff; margin-top: 0; }
        p { color: #f0f0f0; }
        .timestamp { font-size: 0.8rem; opacity: 0.8; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Welcome to My Free Site!</h1>
        <p>This page is hosted on GitHub Pages—for free.</p>
        <p>You don't need to pay for hosting to get a professional online presence.</p>
        <p class="timestamp"><em>Deployed on: $(date)</em></p>
    </div>
</body>
</html>
EOF
```

**What This Does:**

- Creates a professional-looking HTML page
- Includes basic CSS styling
- Uses a gradient background for visual appeal
- Adds meta tags for SEO

#### Step 4: Commit and Push

```bash
# Check what files changed
git status

# Add all changes
git add .

# Commit with a descriptive message
git commit -m "Initial site with welcome page"

# Push to GitHub
git push -u origin main
```

**What This Does:**

- Stages all changes for commit
- Saves a snapshot of your site
- Uploads to GitHub's servers
- Triggers GitHub Pages build

#### Step 5: Wait and Verify

1. Wait 1-2 minutes for GitHub Pages to build
2. Visit `https://your-username.github.io`
3. You should see your site with the welcome message

**What's Happening Behind the Scenes:**

```
You push → GitHub detects → Builds site → Deploys to CDN → URL live
```

### Understanding the Build Process

GitHub Pages uses Jekyll (a static site generator) by default:

1. **Source files** → HTML, Markdown, CSS, JavaScript
2. **Jekyll processes** → Converts Markdown to HTML, merges layouts
3. **Output** → Static HTML files in `_site/` folder
4. **Deployment** → Files served from GitHub's CDN

### Verifying Your Deployment

**Check site is live:**
```bash
curl -I https://your-username.github.io
```

Expected response: `HTTP/2 200`

**Check SSL is working:**
```bash
curl -I https://your-username.github.io 2>&1 | grep -i ssl
```

---

## Option B: Project Site

This creates a site at `your-username.github.io/project-name`.

### When to Use Project Sites

Project sites are ideal when:

1. You have a specific project to showcase
2. You want to host multiple sites under your username
3. You want project-specific customization
4. You're contributing to open-source documentation

### Step-by-Step Guide

---

## Custom Domain Setup

Want to use your own domain (e.g., `example.com`)?

### Step 1: Purchase a Domain

Buy a domain from any registrar (Namecheap, Google Domains, Cloudflare, etc.)

### Step 2: Configure DNS

#### For User/Organization Site (`your-username.github.io`)

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

#### For Project Site (`project-name`)

| Type | Name | Value |
|------|------|-------|
| CNAME | www | your-username.github.io |

### Step 3: Add Custom Domain to GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under **Custom domain**, enter your domain (e.g., `example.com`)
4. Check **Enforce HTTPS**
5. Click **Save**

### Step 4: Wait for HTTPS

- Wait 5-10 minutes for GitHub to provision SSL
- Visit `https://example.com`—your site should be live

**Note:** If HTTPS doesn't provision, check your DNS settings and wait up to 24 hours.

---

## Troubleshooting

### Site Not Found (404)

**Cause:** Wrong URL or missing `index.html`

**Fix:**

```bash
# Ensure you have an index.html file
ls -la

# If not, create one
echo '<h1>Hello World</h1>' > index.html
git add .
git commit -m "Add index.html"
git push
```

### Custom Domain Not Working

**Cause:** DNS propagation delay (can take up to 48 hours)

**Check DNS:**

```bash
# macOS/Linux
nslookup your-domain.com

# Windows
nslookup your-domain.com
```

**Common DNS Issues:**

- Missing `@` records for user sites
- Using `www` instead of `@` for user sites
- Typo in CNAME for project sites

### Build Failed

**Cause:** Incorrect file structure or unsupported configuration

**Fix:**

- Ensure `index.html` is in the root directory
- Remove `.nojekyll` file if not using Jekyll
- Check GitHub Actions logs if using custom workflows

### Slow Load Times

**Cause:** CDN caching or network issues

**Fix:**

- Hard refresh: `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Windows)
- Wait 10-15 minutes for CDN to clear
- Check [Cloudflare Dashboard](https://www.cloudflare.com/status/) for outages

---

## Next Steps

1. **Add more pages:** Create `about.html`, `contact.html`, etc.
2. **Use a theme:** Add a CSS framework like [Bulma](https://bulma.io) or [Tailwind CSS](https://tailwindcss.com)
3. **Customize the domain:** Get a free subdomain from [Freenom](https://www.freenom.com) or use a paid domain
4. **Add analytics:** Use [Fathom](https://usefathom.com) or [Plausible](https://plausible.io) for privacy-focused analytics

**Ready for more?** See [custom-domains.md](./custom-domains.md) for advanced DNS configuration.