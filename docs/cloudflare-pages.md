# Cloudflare Pages Tutorial

A step-by-step guide to deploying your first static site on Cloudflare Pages—fast, free, and globally distributed.

---

## Table of Contents

1. [What Is Cloudflare Pages?](#what-is-cloudflare-pages)
2. [Prerequisites](#prerequisites)
3. [Deploy Your First Site](#deploy-your-first-site)
4. [Custom Domain Setup](#custom-domain-setup)
5. [Advanced Features](#advanced-features)
6. [Troubleshooting](#troubleshooting)
7. [Next Steps](#next-steps)

---

## What Is Cloudflare Pages?

Cloudflare Pages is a free static site hosting service by Cloudflare. It:

- Serves your site from 200+ locations worldwide
- Builds automatically when you push to Git
- Provides free SSL and DDoS protection
- Supports modern frameworks (React, Vue, Svelte, Astro, etc.)

**Perfect for:** Speed-critical sites, global audiences, and performance-focused developers.

---

## Prerequisites

You'll need:

1. **A Cloudflare account** — Sign up at [cloudflare.com](https://cloudflare.com)
2. **A Git provider** — GitHub, GitLab, or Bitbucket
3. **Git installed** — [Download Git](https://git-scm.com/downloads)
4. **A code editor** — VS Code, Sublime Text, or any text editor

**Verify Git is installed:**

```bash
git --version
```

Expected output: `git version 2.x.x`

---

## Deploy Your First Site

### Step 1: Create a Simple Site Locally

```bash
# Create a new directory
mkdir my-site && cd my-site

# Create index.html
echo '<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cloudflare Pages Demo</title>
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
        }
        h1 { margin-top: 0; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 Cloudflare Pages</h1>
        <p>This site is hosted on Cloudflare Pages—for free.</p>
        <p><em>Deployed on:'$(date)</em></p>
    </div>
</body>
</html>' > index.html

# Initialize Git
git init
git add .
git commit -m "Initial commit"
```

### Step 2: Create a GitHub/GitLab/Bitbucket Repository

**For GitHub:**

```bash
# Create repo at github.com/new (do this in browser)
# Name: my-site
# Public
# Uncheck "Initialize with README"

# Add remote and push
git remote add origin https://github.com/your-username/my-site.git
git branch -m main
git push -u origin main
```

**For GitLab:**

```bash
# Create repo at gitlab.com/-/projects (do this in browser)
# Name: my-site
# Public
# Uncheck "Initialize repository with a readme"

# Add remote and push
git remote add origin https://gitlab.com/your-username/my-site.git
git branch -m main
git push -u origin main
```

### Step 3: Connect to Cloudflare Pages

1. Log in to Cloudflare Dashboard
2. Click **Workers & Pages** in the left sidebar
3. Click **Create application**
4. Select **Pages**
5. Click **Connect to Git**

### Step 4: Configure Build Settings

1. Select your Git provider (GitHub/GitLab/Bitbucket)
2. Select your repository (`my-site`)
3. Configure build settings:

| Setting | Value |
|---------|-------|
| **Production branch** | main |
| **Build command** | (empty) |
| **Build output directory** | public |

**Note:** For simple HTML sites, leave Build command empty and set Build output to `public`.

4. Click **Save and Deploy**

### Step 5: Deploy Your Site

1. Make a small change to `index.html`:

```html
<!-- Add this after the h1 -->
<p><strong>Welcome to Cloudflare Pages!</strong></p>
```

2. Commit and push:

```bash
git add .
git commit -m "Update site"
git push
```

3. Wait 1-2 minutes for Cloudflare to build
4. Visit `https://*.pages.dev` (your unique Cloudflare subdomain)

**Congratulations! Your site is live on Cloudflare's global network.** 🎉

---

## Custom Domain Setup

Want to use your own domain (e.g., `example.com`)?

### Step 1: Add Domain to Cloudflare

1. In Cloudflare Dashboard, click **Pages**
2. Click your site (`my-site`)
3. Click **Custom domains**
4. Click **Set up a custom domain**
5. Enter your domain (e.g., `example.com`)
6. Click **Continue**

### Step 2: Update DNS Records

Cloudflare will show you the DNS records to add:

| Type | Name | Content | Proxy status |
|------|------|---------|--------------|
| A | @ | 192.0.2.1 | Proxied |
| AAAA | @ | 2001:db8::1 | Proxied |

**Important:** Cloudflare may show placeholder IPs like `192.0.2.1`. These are examples—your actual IPs will be assigned automatically.

**Alternative CNAME record:**

| Type | Name | Content | Proxy status |
|------|------|---------|--------------|
| CNAME | www | your-site.pages.dev | Proxied |

### Step 3: Verify DNS

```bash
# macOS/Linux
nslookup example.com

# Windows
nslookup example.com
```

### Step 4: Wait for SSL

1. Click **Continue** in Cloudflare
2. Wait 5-10 minutes for SSL certificate provisioning
3. Visit `https://example.com`—your site should be live

**Note:** If SSL doesn't provision, check DNS settings and wait up to 24 hours.

---

## Advanced Features

### Framework Projects

For React, Vue, or other modern frameworks:

#### Create a React App

```bash
# Create a new React app
npx create-react-app my-site
cd my-site

# Start dev server (optional)
npm start

# Build for production
npm run build

# Commit and push
git add .
git commit -m "Initial React app"
git push
```

#### Build Settings for React

| Setting | Value |
|---------|-------|
| **Build command** | `npm run build` |
| **Build output directory** | `build` |

### Environment Variables

1. Go to Pages settings → **Environment variables**
2. Click **Add variable**
3. Enter variable name and value
4. Click **Save**

Access in your code:

```javascript
const apiKey = process.env.API_KEY;
```

### Redirects and Rewrites

Create a `_redirects` file in your project root:

```
# Redirect old page to new page
/old-page  /new-page  301

# Catch-all for SPA
/*  /index.html  200
```

### Basic Authentication

1. Go to Pages settings → **Basic auth**
2. Click **Add protection**
3. Enter username and password
4. Click **Save**

---

## Troubleshooting

### Build Failed

**Cause:** Incorrect build command or missing files

**Fix:**

```bash
# Check your build output
ls -la build/  # or dist/, public/, etc.

# Ensure index.html exists in the build output directory
# or your framework's output directory
```

### Custom Domain Not Working

**Cause:** DNS propagation delay

**Check DNS:**

```bash
nslookup your-domain.com
```

**Verify Cloudflare proxy:**

```bash
# Check if domain is proxied through Cloudflare
dig your-domain.com
```

### Site Not Updating

**Cause:** CDN caching

**Fix:**

1. Go to Pages settings → **Build and deployment**
2. Click **Clear cache**
3. Trigger a new deployment

### 404 on Custom Domain

**Cause:** Missing DNS records or incorrect configuration

**Fix:**

1. Verify DNS records in Cloudflare dashboard
2. Check custom domain settings in Pages
3. Ensure HTTPS is enabled

---

## Next Steps

1. **Add more pages:** Create `about.html`, `contact.html`, etc.
2. **Use a framework:** Try [Astro](https://astro.build), [11ty](https://www.11ty.dev), or [Hugo](https://gohugo.io)
3. **Add analytics:** Use [Fathom](https://usefathom.com) or [Plausible](https://plausible.io)
4. **Optimize images:** Use [Squoosh](https://squoosh.app) or [ImageOptim](https://imageoptim.com)

**Need more?** See [comparison.md](./comparison.md) for feature comparison or [custom-domains.md](./custom-domains.md) for advanced DNS.