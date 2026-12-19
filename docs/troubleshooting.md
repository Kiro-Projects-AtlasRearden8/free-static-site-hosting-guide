# Troubleshooting Guide

Solutions to common issues when deploying and managing static sites.

---

## Table of Contents

1. [Deployment Issues](#deployment-issues)
2. [Custom Domain Issues](#custom-domain-issues)
3. [SSL/TLS Issues](#ssltls-issues)
4. [Performance Issues](#performance-issues)
5. [Build Errors](#build-errors)
6. [Debugging Tips](#debugging-tips)

---

## Deployment Issues

### Issue 1: Site Not Updating

**Symptoms:** You push changes but the site doesn't update.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| CDN caching | Clear cache in provider dashboard |
| Build not triggered | Push a small change to trigger build |
| Wrong branch | Ensure you're on the production branch |

**Quick fix:**

```bash
# Trigger a rebuild
git commit --allow-empty -m "Trigger rebuild"
git push
```

---

### Issue 2: Build Failed

**Symptoms:** Deployment shows "Build failed" or "Error".

**Common causes:**

| Cause | Solution |
|-------|----------|
| Missing `index.html` | Ensure `index.html` exists in root or build output |
| Incorrect build command | Check provider's build settings |
| Unsupported files | Remove or configure ignored files |

**Debug steps:**

1. Check build logs in provider dashboard
2. Verify file structure locally
3. Test build locally before deploying

---

## Custom Domain Issues

### Issue 1: Domain Not Resolving

**Symptoms:** "Server not found" or "DNS_PROBE_FINISHED_NXDOMAIN"

**Checklist:**

1. Verify DNS records are correct
2. Wait 24-48 hours for propagation
3. Check DNS with `dig your-domain.com`

**Fix:**

```bash
# macOS/Linux
dig your-domain.com

# Windows
nslookup your-domain.com
```

---

### Issue 2:www Subdomain Not Working

**Symptoms:** `example.com` works but `www.example.com` doesn't

**Solution:**

| Use Case | Record |
|----------|--------|
| GitHub Pages | CNAME `www` → `your-username.github.io` |
| Cloudflare Pages | CNAME `www` → `your-site.pages.dev` |
| Netlify | CNAME `www` → `your-site.netlify.app` |

**Verify:**

```bash
dig www.example.com CNAME +short
```

---

## SSL/TLS Issues

### Issue 1: HTTPS Not Working

**Symptoms:** Site loads over HTTP but not HTTPS

**Causes:**

| Cause | Solution |
|-------|----------|
| SSL not provisioned | Wait 5-10 minutes, then check provider dashboard |
| DNS not verified | Ensure DNS records are correct |
| Provider issue | Check provider status page |

**Check:**

```bash
# Test HTTPS
curl -I https://your-domain.com

# Verify certificate
openssl s_client -connect your-domain.com:443
```

---

### Issue 2: Mixed Content Warning

**Symptoms:** Browser shows "Not secure" despite HTTPS

**Cause:** Site loads resources over HTTP

**Fix:**

```html
<!-- Wrong -->
<img src="http://example.com/image.jpg">

<!-- Correct -->
<img src="https://example.com/image.jpg">

<!-- Better (protocol-relative) -->
<img src="//example.com/image.jpg">
```

---

## Performance Issues

### Issue 1: Slow Load Times

**Symptoms:** Site takes more than 2 seconds to load

**Optimization checklist:**

| Area | Action |
|------|--------|
| Images | Compress with [Squoosh](https://squoosh.app) |
| CSS/JS | Minify and bundle |
| Fonts | Use `font-display: swap` |
| Caching | Set proper cache headers |

**Test:**

- [Google PageSpeed Insights](https://pagespeed.web.dev/)
- [WebPageTest](https://www.webpagetest.org/)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/)

---

### Issue 2: High Bounce Rate

**Symptoms:** Visitors leave quickly

**Causes:**

| Cause | Solution |
|-------|----------|
| Slow load time | Optimize images and code |
| Poor mobile experience | Test responsive design |
| Broken links | Fix 404 errors |

---

## Build Errors

### Error: "No such file or directory"

**Cause:** File path is incorrect

**Fix:**

```bash
# Verify file exists
ls -la path/to/file

# Check for typos in paths
```

---

### Error: "Permission denied"

**Cause:** Insufficient permissions

**Fix:**

```bash
# macOS/Linux
chmod +x script.sh

# Windows (run as administrator)
```

---

### Error: "Out of memory"

**Cause:** Build process requires more memory than available

**Fix:**

- Simplify your build process
- Use a more powerful machine
- Contact provider support for more resources

---

## Debugging Tips

### 1. Use Browser Developer Tools

Open dev tools (`F12`) to:

- Check console for errors
- Monitor network requests
- Inspect elements

### 2. Check Provider Logs

Most providers show detailed build logs:

- GitHub Pages: Repository → Settings → Pages
- Cloudflare Pages: Dashboard → Pages → Build logs
- Netlify: Site → Deploys → Build logs

### 3. Test Locally

Before deploying, test locally:

```bash
# Python HTTP server
python3 -m http.server 8000

# Node HTTP server
npx http-server -p 8000

# BrowserSync
browser-sync start --server --files "css/*.css, *.html"
```

---

## Quick Reference: Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| 404 | File not found | Check file paths |
| 403 | Permission denied | Check file permissions |
| 500 | Server error | Check provider logs |
| SSL_ERROR | Certificate issue | Wait for SSL provisioning |
| DNS_PROBE_FINISHED_NXDOMAIN | DNS not resolved | Check DNS records |

---

## Getting Help

### Provider Support

- **GitHub Pages:** [GitHub Community](https://github.community/)
- **Cloudflare Pages:** [Cloudflare Community](https://community.cloudflare.com/)
- **GitLab Pages:** [GitLab Forum](https://forum.gitlab.com/)
- **Netlify:** [Netlify Forum](https://answers.netlify.com/)

### Community Resources

- [Stack Overflow](https://stackoverflow.com/)
- [Dev.to](https://dev.to/)
- [Reddit r/webdev](https://www.reddit.com/r/webdev/)

---

## Next Steps

1. **Set up monitoring** — Use uptime checkers to catch issues early
2. **Document your setup** — Keep notes for future troubleshooting
3. **Test regularly** — Verify site functionality weekly

**Ready for more?** See the provider tutorials for deployment guides.