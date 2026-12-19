# Netlify Tutorial

A step-by-step guide to deploying your first static site on Netlify—developer-friendly with excellent tooling.

---

## Table of Contents

1. [What Is Netlify?](#what-is-netlify)
2. [Prerequisites](#prerequisites)
3. [Deploy Your First Site](#deploy-your-first-site)
4. [Custom Domain Setup](#custom-domain-setup)
5. [Advanced Features](#advanced-features)
6. [Troubleshooting](#troubleshooting)
7. [Next Steps](#next-steps)

---

## What Is Netlify?

Netlify is a free static site hosting service with excellent developer experience. It:

- Serves your site from a global CDN
- Builds automatically when you push to Git
- Provides free SSL and form handling
- Offers edge functions (serverless functions)
- Supports instant rollbacks and preview deployments

**Perfect for:** Developers who want advanced features on the free tier.

---

## Prerequisites

You'll need:

1. **A Netlify account** — Sign up at [netlify.com](https://netlify.com)
2. **A Git provider** — GitHub, GitLab, or Bitbucket
3. **Git installed** — [Download Git](https://git.scm.com/downloads)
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
    <title>Netlify Demo</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 2rem;
            line-height: 1.6;
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
        }
        .container {
            background: rgba(255,255,255,0.2);
            padding: 2rem;
            border-radius: 1rem;
        }
        h1 { margin-top: 0; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Netlify Demo</h1>
        <p>This site is hosted on Netlify—for free.</p>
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

### Step 3: Deploy via Netlify Dashboard

1. Log in to Netlify
2. Click **New site from Git**
3. Select your Git provider (GitHub/GitLab/Bitbucket)
4. Select your repository (`my-site`)
5. Configure build settings:

| Setting | Value |
|---------|-------|
| **Branch to deploy** | main |
| **Build command** | (empty) |
| **Publish directory** | . |

**Note:** For simple HTML sites, use `.` as the publish directory.

6. Click **Deploy site**

### Step 4: Wait and Verify

1. Wait 1-2 minutes for Netlify to build
2. Visit `https://random-name.netlify.app` (your unique Netlify URL)
3. You should see your site!

**Congratulations! Your site is live.** 🎉

---

## Custom Domain Setup

Want to use your own domain (e.g., `example.com`)?

### Step 1: Add Domain to Netlify

1. Go to your site in Netlify
2. Click **Domain settings**
3. Click **Add domain**
4. Enter your domain (e.g., `example.com`)
5. Click **Save**

### Step 2: Update DNS Records

Netlify will show you the DNS records to add:

| Type | Name | Value |
|------|------|-------|
| A | @ | 75.2.60.5 |
| CNAME | www | your-site.netlify.app |

### Step 3: Wait for SSL

1. Wait 5-10 minutes for SSL certificate provisioning
2. Visit `https://example.com`—your site should be live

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
| **Branch to deploy** | main |
| **Build command** | `npm run build` |
| **Publish directory** | `build` |

### Environment Variables

1. Go to your site → **Deploy settings** → **Environment**
2. Click **Add environment variable**
3. Enter variable name and value
4. Click **Save**

Access in your code:

```javascript
const apiKey = process.env.API_KEY;
```

### Netlify Forms

Create a form in your HTML:

```html
<form name="contact" method="POST" data-netlify="true">
    <p>
        <label>Your Name: <input type="text" name="name" /></label>
    </p>
    <p>
        <label>Your Email: <input type="email" name="email" /></label>
    </p>
    <p>
        <label>Message: <textarea name="message"></textarea></label>
    </p>
    <p>
        <button type="submit">Send</button>
    </p>
</form>
```

**Important:** Add a hidden `form-name` field or use `data-netlify="true"`.

### Redirects

Create a `_redirects` file in your project root:

```
# Redirect old page to new page
/old-page  /new-page  301

# Catch-all for SPA
/*  /index.html  200
```

### Basic Authentication

1. Go to your site → **Access control** → **Basic auth**
2. Click **Enable basic auth**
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

### Site Not Updating

**Cause:** CDN caching or failed deployment

**Fix:**

1. Go to your site → **Deploys**
2. Click **Trigger deploy** → **Deploy latest commit**
3. Or push a small change to trigger a new build

### 404 on Custom Domain

**Cause:** Missing DNS records or incorrect configuration

**Fix:**

1. Verify DNS records in Netlify dashboard
2. Check domain settings in Netlify
3. Ensure HTTPS is enabled

---

## Next Steps

1. **Add more pages:** Create `about.html`, `contact.html`, etc.
2. **Use a framework:** Try [Astro](https://astro.build), [11ty](https://www.11ty.dev), or [Hugo](https://gohugo.io)
3. **Add analytics:** Use [Fathom](https://usefathom.com) or [Plausible](https://plausible.io)
4. **Optimize images:** Use [Squoosh](https://squoosh.app) or [ImageOptim](https://imageoptim.com)

**Need more?** See [comparison.md](./comparison.md) for feature comparison or [custom-domains.md](./custom-domains.md) for advanced DNS.