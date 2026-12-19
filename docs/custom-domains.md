# Custom Domain Setup Guide

DNS, SSL, and domain mapping for GitHub Pages, Cloudflare Pages, GitLab Pages, and Netlify.

---

## Table of Contents

1. [Understanding DNS Basics](#understanding-dns-basics)
2. [DNS Record Types](#dns-record-types)
3. [Provider-Specific Setup](#provider-specific-setup)
4. [Troubleshooting DNS](#troubleshooting-dns)
5. [SSL/TLS and HTTPS](#ssltls-and-https)
6. [Common Issues and Fixes](#common-issues-and-fixs)
7. [Quick Reference](#quick-reference)

---

## Understanding DNS Basics

**DNS (Domain Name System)** translates human-readable domain names (like `example.com`) into IP addresses that computers understand.

### How It Works

1. You type `example.com` in your browser
2. Browser asks DNS resolver (usually your ISP or Cloudflare 1.1.1.1)
3. Resolver asks root servers → TLD servers → authoritative servers
4. Authoritative server returns IP address (e.g., `185.199.108.153`)
5. Browser connects to that IP and loads your site

### DNS Propagation

When you update DNS, changes can take **5 minutes to 48 hours** to propagate worldwide.

**Check propagation:**

```bash
# macOS/Linux
dig example.com +short

# Windows
nslookup example.com

# Online tools
# - https://dnschecker.org
# - https://whatsmydns.net
```

---

## DNS Record Types

### A Record (IPv4 Address)

Maps a domain to an IPv4 address.

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |

### AAAA Record (IPv6 Address)

Maps a domain to an IPv6 address.

| Type | Name | Value |
|------|------|-------|
| AAAA | @ | 2606:50c0:8000::153 |

### CNAME Record (Canonical Name)

Maps a domain to another domain (alias).

| Type | Name | Value |
|------|------|-------|
| CNAME | www | your-username.github.io |

### MX Record (Mail Exchange)

Directs email to mail servers (not needed for web hosting).

### TXT Record (Text)

Used for verification and SPF records.

| Type | Name | Value |
|------|------|-------|
| TXT | _domainkey | v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3DQE... |

---

## Provider-Specific Setup

### GitHub Pages

#### For User/Organization Site (`your-username.github.io`)

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

**Or use CNAME for `www`:**

| Type | Name | Value |
|------|------|-------|
| CNAME | www | your-username.github.io |

#### For Project Site (`project-name`)

| Type | Name | Value |
|------|------|-------|
| CNAME | www | your-username.github.io |

**Add `CNAME` file to project root:**

```bash
echo "example.com" > CNAME
git add .
git commit -m "Add custom domain"
git push
```

---

### Cloudflare Pages

#### For User/Organization Site

| Type | Name | Value |
|------|------|-------|
| A | @ | 192.0.2.1 (placeholder) |
| AAAA | @ | 2001:db8::1 (placeholder) |

**Note:** Cloudflare shows placeholder IPs. Your actual IPs are assigned automatically.

#### For Project Site

| Type | Name | Value |
|------|------|-------|
| CNAME | www | your-site.pages.dev |

---

### GitLab Pages

#### For User/Organization Site

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

#### For Project Site

| Type | Name | Value |
|------|------|-------|
| CNAME | www | your-username.gitlab.io |

---

### Netlify

#### For User/Organization Site

| Type | Name | Value |
|------|------|-------|
| A | @ | 75.2.60.5 |
| CNAME | www | your-site.netlify.app |

---

## Troubleshooting DNS

### Common DNS Issues

#### Issue 1: Site Not Loading

**Symptoms:** "Server not found" or "DNS_PROBE_FINISHED_NXDOMAIN"

**Check:**

```bash
# macOS/Linux
dig example.com

# Windows
nslookup example.com
```

**Fix:**

- Verify DNS records are correct
- Wait for propagation (up to 48 hours)
- Check your DNS provider's status page

#### Issue 2: Wrong IP Address

**Symptoms:** Site loads but shows wrong content

**Check:**

```bash
dig example.com +short
```

**Fix:**

- Update DNS records with correct IPs
- Clear DNS cache: `sudo dscacheutil -flushcache` (Mac) or `ipconfig /flushdns` (Windows)

#### Issue 3: CNAME vs A Record

**Rule of thumb:**

- Use **A records** for root domain (`example.com`)
- Use **CNAME records** for subdomains (`www`, `blog`, `docs`)

**Exception:** Some providers (like GitHub Pages) require A records for root domain.

---

## SSL/TLS and HTTPS

### What Is SSL/TLS?

**SSL (Secure Sockets Layer)** and **TLS (Transport Layer Security)** encrypt data between your site and visitors.

**Why it matters:**

- ✅ Security: Protects user data
- ✅ SEO: Google ranks HTTPS sites higher
- ✅ Trust: Visitors see the padlock icon

### Free SSL Options

All providers use free SSL certificates:

| Provider | Certificate | Auto-Renew |
|----------|-------------|------------|
| GitHub Pages | Let's Encrypt | ✅ |
| Cloudflare Pages | Cloudflare | ✅ |
| GitLab Pages | Let's Encrypt | ✅ |
| Netlify | Cloudflare | ✅ |

### Manual SSL (Advanced)

If you need custom certificates:

1. Generate a certificate with [Let's Encrypt](https://letsencrypt.org)
2. Upload to your provider (if supported)
3. Configure your server to use the certificate

---

## Common Issues and Fixes

### Issue 1: HTTPS Not Working

**Symptoms:** Site loads over HTTP but not HTTPS

**Fix:**

1. Check your provider's SSL settings
2. Wait 5-10 minutes for SSL to provision
3. Hard refresh: `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Windows)

### Issue 2: Mixed Content Warning

**Symptoms:** Browser shows "Not secure" despite HTTPS

**Cause:** Site loads resources (images, scripts) over HTTP

**Fix:** Update all URLs to use HTTPS:

```html
<!-- Wrong -->
<img src="http://example.com/image.jpg">

<!-- Correct -->
<img src="https://example.com/image.jpg">

<!-- Better (protocol-relative) -->
<img src="//example.com/image.jpg">
```

### Issue 3: DNS Records Not Showing

**Cause:** DNS provider caching or propagation delay

**Fix:**

1. Wait 24-48 hours
2. Check DNS at [dnschecker.org](https://dnschecker.org)
3. Contact your DNS provider's support

---

## Quick Reference

### DNS Record Cheat Sheet

| Use Case | Record Type | Name | Value |
|----------|-------------|------|-------|
| Root domain (A) | A | @ | Provider IP |
| www subdomain (CNAME) | CNAME | www | provider.com |
| Custom subdomain | CNAME | blog | provider.com |
| Email | MX | @ | mail.provider.com |
| Verification | TXT | _verif | verification-string |

### Provider DNS Summary

| Provider | Root Domain | www Subdomain |
|----------|-------------|---------------|
| GitHub Pages | A @ → 185.199.108-111.153 | CNAME www → your-username.github.io |
| Cloudflare Pages | A @ → placeholder IPs | CNAME www → your-site.pages.dev |
| GitLab Pages | A @ → 185.199.108-111.153 | CNAME www → your-username.gitlab.io |
| Netlify | A @ → 75.2.60.5 | CNAME www → your-site.netlify.app |

### Testing DNS

```bash
# Check A records
dig example.com A +short

# Check CNAME records
dig www.example.com CNAME +short

# Check TTL (time-to-live)
dig example.com | grep TTL
```

---

## Next Steps

1. **Test your DNS:** Use [dnschecker.org](https://dnschecker.org)
2. **Verify SSL:** Use [SSL Labs](https://www.ssllabs.com/ssltest/)
3. **Monitor uptime:** Use [UptimeRobot](https://uptimerobot.com) or [Pingdom](https://pingdom.com)

**Ready for more?** See [comparison.md](./comparison.md) for provider comparison.