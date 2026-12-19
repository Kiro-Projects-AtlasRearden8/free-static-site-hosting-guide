# Migration Guide

Move your static site from one hosting provider to another without downtime.

---

## Table of Contents

1. [Why Migrate?](#why-migrate)
2. [Pre-Migration Checklist](#pre-migration-checklist)
3. [Migration Methods](#migration-methods)
4. [Provider-Specific Migration](#provider-specific-migration)
5. [DNS Migration](#dns-migration)
6. [Testing](#testing)
7. [Post-Migration Checklist](#post-migration-checklist)

---

## Why Migrate?

Reasons to migrate:

- **Better performance** — Switch to a faster CDN
- **Cost** — Find a more affordable or free option
- **Features** — Need specific features (edge functions, forms)
- **Provider lock-in** — Want to avoid vendor lock-in
- **Better support** — Need better documentation or support

---

## Pre-Migration Checklist

1. **Backup your site** — Ensure you have a complete copy
2. **Document your setup** — Note custom domains, redirects, environment variables
3. **Test locally** — Verify your site builds locally
4. **Schedule migration** — Choose off-peak hours for minimal impact

---

## Migration Methods

### Method 1: Git Repository Move (Recommended)

If your site is in a Git repository, this is the easiest method.

```bash
# 1. Push all changes to your Git provider
git push origin main

# 2. Connect the same repo to your new host
#    (Follow the new host's integration steps)

# 3. Test the new deployment
#    (Use the staging URL provided by the new host)

# 4. Update DNS to point to the new host
#    (Follow the DNS migration section below)

# 5. Delete the old deployment (optional)
```

### Method 2: Export and Rebuild

If your site isn't in Git, export and rebuild.

```bash
# 1. Export your site (if using an SSG)
#    Jekyll: jekyll build
#    Hugo: hugo
#    11ty: npx @11ty/eleventy

# 2. Upload the build output to your new host
#    (Most hosts accept ZIP uploads)

# 3. Configure custom domains and settings
#    (Follow the new host's setup steps)

# 4. Test and deploy
```

### Method 3: Manual Copy

Copy files manually (not recommended, but sometimes necessary).

```bash
# 1. Download your site from the old host
#    (GitHub: git clone, Netlify: download artifact, etc.)

# 2. Upload to the new host
#    (Use the new host's upload interface)

# 3. Reconfigure everything
#    (Custom domains, redirects, environment variables)

# 4. Test and deploy
```

---

## Provider-Specific Migration

### GitHub Pages → Cloudflare Pages

```bash
# 1. Ensure your site is in a GitHub repository
git remote -v

# 2. Connect GitHub to Cloudflare Pages
#    - Go to Cloudflare Pages
#    - Connect to Git → Select GitHub
#    - Select your repository

# 3. Copy settings from GitHub Pages
#    - Custom domain (if any)
#    - redirects file (if any)
#    - Environment variables (if any)

# 4. Test and deploy
```

### Cloudflare Pages → Netlify

```bash
# 1. Export from Cloudflare Pages
#    - Go to Pages settings → Download site
#    - Or clone the Git repository

# 2. Import to Netlify
#    - Go to New site from Git
#    - Select your Git provider
#    - Select repository

# 3. Reconfigure settings
#    - Build command (if any)
#    - Publish directory
#    - Environment variables

# 4. Test and deploy
```

### GitLab Pages → GitHub Pages

```bash
# 1. Clone your GitLab repository
git clone https://gitlab.com/your-username/your-repo.git
cd your-repo

# 2. Add GitHub as a remote
git remote add github https://github.com/your-username/your-repo.git

# 3. Push to GitHub
git push github main

# 4. Configure GitHub Pages
#    - Go to repository Settings → Pages
#    - Select main branch

# 5. Test and deploy
```

---

## DNS Migration

### Step 1: Prepare DNS Changes

1. Note your current DNS records
2. Prepare new DNS records for the target provider
3. Reduce TTL (time-to-live) to 300 seconds (5 minutes) 24-48 hours before migration

### Step 2: Make DNS Changes

1. Log in to your DNS provider
2. Update DNS records to point to the new host
3. Wait for propagation (use [dnschecker.org](https://dnschecker.org))

### Step 3: Verify

```bash
# Check DNS propagation
dig example.com +short

# Verify SSL
curl -I https://example.com
```

---

## Testing

### Pre-Migration Testing

1. **Local testing** — Ensure site builds and runs locally
2. **Staging testing** — Use the new host's staging URL

### Post-Migration Testing

1. **Check all pages** — Navigate through the entire site
2. **Verify custom domain** — Ensure DNS resolves correctly
3. **Test SSL** — Visit `https://example.com`
4. **Check redirects** — Verify all redirects work
5. **Test forms** — Submit test forms if applicable

### Tools for Testing

- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) — Performance audit
- [WebPageTest](https://www.webpagetest.org/) — Performance testing
- [SSL Labs](https://www.ssllabs.com/ssltest/) — SSL verification
- [Redirect Checker](https://redirectchecker.com/) — Verify redirects

---

## Post-Migration Checklist

- [ ] All pages load correctly
- [ ] Custom domain resolves to new host
- [ ] SSL certificate is valid
- [ ] All redirects work
- [ ] Forms (if any) work
- [ ] Analytics (if any) track correctly
- [ ] Old deployment is deleted or disabled
- [ ] DNS TTL is restored to normal (3600+ seconds)

---

## Minimizing Downtime

### Blue-Green Deployment

1. Deploy to new host first
2. Test with a custom domain (e.g., `new.example.com`)
3. Once verified, update main domain DNS
4. Delete old deployment

### Rollback Plan

1. Keep the old deployment active
2. Document the old DNS records
3. If issues arise, revert DNS to old provider

---

## Next Steps

1. **Monitor performance** — Use analytics to track load times
2. **Optimize** — Implement caching, image optimization, etc.
3. **Set up alerts** — Notify you if the site goes down

**Ready for more?** See [comparison.md](./comparison.md) for provider comparison.