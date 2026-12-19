# GitLab Pages Tutorial

A step-by-step guide to deploying your first static site on GitLab Pages—native integration with GitLab.

---

## Table of Contents

1. [What Is GitLab Pages?](#what-is-gitlab-pages)
2. [Prerequisites](#prerequisites)
3. [Deploy Your First Site](#deploy-your-first-site)
4. [Custom Domain Setup](#custom-domain-setup)
5. [Troubleshooting](#troubleshooting)
6. [Next Steps](#next-steps)

---

## What Is GitLab Pages?

GitLab Pages is a free static site hosting service by GitLab. It:

- Serves your site from GitLab's CDN (Cloudflare-powered)
- Builds automatically using GitLab CI/CD
- Provides free SSL with Let's Encrypt
- Integrates natively with GitLab repositories

**Perfect for:** GitLab users, teams already using GitLab CI/CD, and open-source projects.

---

## Prerequisites

You'll need:

1. **A GitLab account** — Sign up at [gitlab.com](https://gitlab.com)
2. **Git installed** — [Download Git](https://git-scm.com/downloads)
3. **A code editor** — VS Code, Sublime Text, or any text editor

**Verify Git is installed:**

```bash
git --version
```

Expected output: `git version 2.x.x`

---

## Deploy Your First Site

### Step 1: Create a GitLab Repository

1. Go to [gitlab.com/-/projects/new](https://gitlab.com/-/projects/new)
2. Project name: `my-site`
3. Visibility: Public (free tier requires public for Pages)
4. Check **"Initialize repository with a README"**
5. Click **Create project**

### Step 2: Clone the Repository Locally

```bash
git clone https://gitlab.com/your-username/my-site.git
cd my-site
```

### Step 3: Create Your Site Files

```bash
# Create an index.html file
echo '<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GitLab Pages Demo</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 2rem;
            line-height: 1.6;
        }
        h1 { color: #654594; }
    </style>
</head>
<body>
    <h1>GitLab Pages Demo</h1>
    <p>This site is hosted on GitLab Pages—for free.</p>
</body>
</html>' > index.html

# Create .gitlab-ci.yml
cat > .gitlab-ci.yml << 'EOF'
image: alpine:latest

pages:
  stage: deploy
  script:
    - echo 'Deploying to GitLab Pages...'
  artifacts:
    paths:
      - public
  only:
    - main
EOF

# Commit and push
git add .
git commit -m "Add site and CI/CD config"
git push -u origin main
```

**Note:** GitLab Pages requires a `.gitlab-ci.yml` file and outputs to a `public` directory.

### Step 4: Configure Pages Settings

1. Go to your project on GitLab
2. Click **Settings** → **Pages**
3. Under **Domain**, you'll see your Pages URL: `https://your-username.gitlab.io/my-site/`

### Step 5: Wait and Verify

1. Go to **CI/CD** → **Pipelines**
2. Wait for the pipeline to complete (2-4 minutes)
3. Visit `https://your-username.gitlab.io/my-site/`

**Congratulations! Your site is live.** 🎉

---

## Custom Domain Setup

Want to use your own domain (e.g., `example.com`)?

### Step 1: Add Custom Domain

1. Go to your project on GitLab
2. Click **Settings** → **Pages**
3. Under **Custom domains**, click **New domain**
4. Enter your domain (e.g., `example.com`)
5. Click **Create domain**

### Step 2: Configure DNS

Add the following DNS records:

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

**For `www` subdomain:**

| Type | Name | Value |
|------|------|-------|
| CNAME | www | your-username.gitlab.io |

### Step 3: Verify DNS and SSL

1. Wait 5-10 minutes for Let's Encrypt to provision SSL
2. Visit `https://example.com`—your site should be live

**Note:** If HTTPS doesn't provision, check DNS settings and wait up to 24 hours.

---

## Advanced: Using a Static Site Generator

### Example: Jekyll

1. **Create a Jekyll site:**

```bash
# Install Jekyll (if not already installed)
gem install jekyll bundler

# Create a new Jekyll site
jekyll new my-site
cd my-site

# Initialize Git
git init
git remote add origin https://gitlab.com/your-username/my-site.git
git branch -m main

# Update .gitlab-ci.yml
cat > .gitlab-ci.yml << 'EOF'
image: ruby:latest

pages:
  stage: deploy
  script:
    - bundle install
    - bundle exec jekyll build -d public
  artifacts:
    paths:
      - public
  only:
    - main
EOF

# Commit and push
git add .
git commit -m "Add Jekyll site"
git push -u origin main
```

### Example: Hugo

1. **Create a Hugo site:**

```bash
# Create a new Hugo site
hugo new site my-site
cd my-site

# Initialize Git
git init
git remote add origin https://gitlab.com/your-username/my-site.git
git branch -m main

# Update .gitlab-ci.yml
cat > .gitlab-ci.yml << 'EOF'
image: crazymax/hugo:latest

pages:
  stage: deploy
  script:
    - hugo --minify
  artifacts:
    paths:
      - public
  only:
    - main
EOF

# Commit and push
git add .
git commit -m "Add Hugo site"
git push -u origin main
```

---

## Troubleshooting

### Pipeline Fails

**Cause:** Incorrect `.gitlab-ci.yml` configuration

**Fix:**

```bash
# Check for syntax errors in .gitlab-ci.yml
# Common issues:
# - Incorrect indentation (must use spaces, not tabs)
# - Wrong branch name (use 'main' not 'master')
# - Missing 'public' in artifacts.paths

# Verify the file exists and is correct
cat .gitlab-ci.yml
```

### Site Not Found (404)

**Cause:** Wrong URL or missing `public` directory

**Fix:**

```bash
# Ensure your build outputs to the 'public' directory
# For simple HTML sites, move files to public
mkdir -p public
mv index.html public/

# Update .gitlab-ci.yml if needed
cat > .gitlab-ci.yml << 'EOF'
image: alpine:latest

pages:
  stage: deploy
  script:
    - echo 'Deploying...'
  artifacts:
    paths:
      - public
  only:
    - main
EOF

git add .
git commit -m "Fix public directory"
git push
```

### SSL Certificate Not Provisioning

**Cause:** DNS propagation delay or incorrect DNS

**Check DNS:**

```bash
nslookup example.com
```

**Common issues:**

- Missing `@` records for user sites
- Typo in A records
- DNS provider not updating

### Custom Domain Not Working

**Cause:** Domain not added in GitLab settings

**Fix:**

1. Go to **Settings** → **Pages**
2. Under **Custom domains**, verify your domain is listed
3. Check DNS records in your DNS provider
4. Wait up to 24 hours for SSL provisioning

---

## Next Steps

1. **Add more pages:** Create `about/`, `contact/`, etc.
2. **Use a static site generator:** Try Jekyll, Hugo, or 11ty
3. **Add analytics:** Use [Fathom](https://usefathom.com) or [Plausible](https://plausible.io)
4. **Customize the domain:** Get a free subdomain from [Freenom](https://www.freenom.com)

**Ready for more?** See [custom-domains.md](./custom-domains.md) for advanced DNS configuration.