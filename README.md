# The Free Static Site Hosting Guide

**A beginner-friendly manual comparing GitHub Pages, Cloudflare Pages, GitLab Pages, and Netlify**

*By Dylan Asdale | Founder, ASDALE DYNAMICS, LLC*

---

## Copyright

Copyright (c) 2026 Asdale Dynamics, LLC

This work is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## About This Guide

This guide helps beginners and intermediate users choose and deploy free static site hosting. Whether you're publishing a personal blog, open-source project, portfolio, or small business site, this guide walks through the major free options—no prior web development experience required.

**What you'll learn:**

- What "static site hosting" means and why it's free
- Comparison of GitHub Pages, Cloudflare Pages, GitLab Pages, and Netlify
- Step-by-step deployment tutorials with real commands
- Custom domain setup (with DNS troubleshooting)
- Local development workflows
- Migration checklists and cost comparisons

**Who this is for:**

- Content creators, bloggers, and authors
- Open-source maintainers
- Small business owners launching simple sites
- Hobbyists building portfolios or resumes
- Developers new to web hosting

**What's not covered:**

- Dynamic/server-side rendering (WordPress, PHP, Python Flask)
- E-commerce platforms (Shopify, WooCommerce)
- Managed CMS hosting (WordPress.com, Squarespace)

---

## Usage

### Quick Start (GitHub Pages)

```bash
# 1. Create a new directory for your site
mkdir my-site && cd my-site

# 2. Initialize a Git repo
git init
echo "<h1>Hello, Free Hosting!</h1>" > index.html

# 3. Create a GitHub repo (do this in your browser first)
#    Name it: your-username.github.io

# 4. Push your code
git add .
git commit -m "Initial site"
git branch -m main
git remote add origin https://github.com/your-username/your-username.github.io.git
git push -u origin main

# 5. Wait 2 minutes—your site is live at:
#    https://your-username.github.io
```

### Quick Start (Cloudflare Pages)

```bash
# 1. Create a site directory
mkdir my-site && cd my-site
echo "<h1>Cloudflare Pages Demo</h1>" > index.html

# 2. Initialize Git (works with GitHub, GitLab, or Bitbucket)
git init
git add .
git commit -m "Initial commit"

# 3. Connect via Cloudflare Dashboard
#    - Go to Cloudflare Dashboard → Workers & Pages → Pages → Create project
#    - Connect to Git → Select your repo
#    - Build settings: Framework = "None", Build output = "public"
#    - Deploy

# 4. Wait 1-2 minutes—your site is live at:
#    https://*.pages.dev
```

### Running Tests (No automated tests—manual verification below)

This guide is a documentation project. Verify the instructions work by following the tutorials:

1. Try each quick-start above in a fresh directory
2. Confirm the site is publicly accessible
3. Verify your custom domain (if applicable) resolves correctly

See [docs/guide-verification.md](docs/guide-verification.md) for verification checklists.

---

## Quick Comparison

| Feature | GitHub Pages | Cloudflare Pages | GitLab Pages | Netlify |
|---------|-------------|------------------|--------------|---------|
| **Free Tier** | Unlimited public repos | Unlimited | Unlimited | Unlimited |
| **Custom Domain** | Yes (free SSL) | Yes (free SSL) | Yes (free SSL) | Yes (free SSL) |
| **Build Time** | 1-3 min | 1-2 min | 2-4 min | 1-2 min |
| **SSL/TLS** | Free Let's Encrypt | Free (Cloudflare) | Free Let's Encrypt | Free (Cloudflare) |
| **CI/CD** | GitHub Actions | Auto (Git-triggered) | GitLab CI | Auto (Git-triggered) |
| **Best For** | GitHub users, OSS | Performance-critical sites | GitLab users | DevOps workflows |

See [docs/comparison.md](docs/comparison.md) for detailed comparison.

---

## Getting Started

1. **Read [docs/what-is-static-hosting.md](docs/what-is-static-hosting.md)** — Understand what static sites are and why they're free
2. **Read [docs/comparison.md](docs/comparison.md)** — Compare hosting providers side-by-side
3. **Pick a provider** — Choose based on your Git platform and needs
4. **Follow the provider guide** — GitHub, Cloudflare, GitLab, or Netlify tutorials in [docs/](docs/)

---

## Documentation Structure

- **[docs/what-is-static-hosting.md](docs/what-is-static-hosting.md)** — Definitions, pros/cons, and when to use static hosting
- **[docs/comparison.md](docs/comparison.md)** — Detailed feature comparison and decision tree
- **[docs/github-pages.md](docs/github-pages.md)** — GitHub Pages tutorial (beginner-friendly)
- **[docs/cloudflare-pages.md](docs/cloudflare-pages.md)** — Cloudflare Pages tutorial
- **[docs/glab-pages.md](docs/glab-pages.md)** — GitLab Pages tutorial
- **[docs/netlify.md](docs/netlify.md)** — Netlify tutorial
- **[docs/custom-domains.md](docs/custom-domains.md)** — DNS, SSL, and domain mapping guide
- **[docs/local-dev.md](docs/local-dev.md)** — Local development workflows with live reload
- **[docs/migration.md](docs/migration.md)** — Move from one host to another
- **[docs/troubleshooting.md](docs/troubleshooting.md)** — Common errors and fixes
- **[docs/glossary.md](docs/glossary.md)** — Terms you'll encounter

---

## Contributing

This is a reference guide. For corrections or suggestions:

1. Open an issue in your fork
2. Provide the page URL and suggested change
3. Include your environment (OS, browser, Git host)

Pull requests are welcome for factual corrections and new examples.

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

## About the Author

**Dylan Asdale** is a registered nurse turned AI author and founder of ASDALE DYNAMICS, LLC (Indiana, formed Oct 2026).

His book **_The Massive AI Manual_** and hub site [dylanasdale.github.io](https://dylanasdale.github.io) explain AI "like a friend would": plain English, step by step, never condescending.

**LLC focus:**

- Beginner-friendly AI education, books and guides
- Practical tools that the LLC can publish or sell
- Accessible life-admin helpers (ADHD-friendly)
- Healthcare-worker AI aids (education only, never medical advice)

**Projects you might like:**

- [dylanasdale.github.io](https://dylanasdale.github.io) — Main hub site
- [The Massive AI Manual](https://github.com/dylanasdale/massive-ai-manual) — Comprehensive AI guide
- Free static site hosting guides (this repo)

---

**Happy publishing! 🚀**