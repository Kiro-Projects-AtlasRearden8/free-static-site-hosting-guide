# Glossary

Common terms you'll encounter when deploying static sites.

---

## A

### A Record

A DNS record that maps a domain to an IPv4 address.

**Example:** `example.com → 185.199.108.153`

---

### CDN (Content Delivery Network)

A network of servers that distribute your site's content globally for faster loading.

**Providers:** Cloudflare, Akamai, Amazon CloudFront

---

### CI/CD (Continuous Integration/Continuous Deployment)

Automated process of building and deploying code when you push changes.

**Tools:** GitHub Actions, GitLab CI, CircleCI

---

## C

### CNAME Record

A DNS record that maps a domain to another domain (alias).

**Example:** `www.example.com → example.github.io`

---

### Commit

A saved change in Git. Each commit has a message describing the change.

**Command:** `git commit -m "Add new page"`

---

### Custom Domain

Your own domain name (e.g., `example.com`) instead of a provider's subdomain (e.g., `example.pages.dev`).

---

## D

### DNS (Domain Name System)

The system that translates domain names to IP addresses.

**Function:** `example.com → 185.199.108.153`

---

### Domain

A website's address (e.g., `example.com`).

---

## E

### Edge Functions

Serverless functions that run at the edge of the CDN, closer to users.

**Providers:** Cloudflare Workers, Netlify Functions

---

## G

### Git

A version control system for tracking changes in code.

**Providers:** GitHub, GitLab, Bitbucket

---

### GitHub Pages

A free static site hosting service by GitHub.

**URL:** `username.github.io`

---

### GitLab Pages

A free static site hosting service by GitLab.

**URL:** `username.gitlab.io/project-name`

---

### Giscus

A comments system powered by GitHub Discussions.

**Website:** [giscus.app](https://giscus.app)

---

## H

### HTTPS

Secure version of HTTP. The "S" stands for "Secure" (encrypted).

**Indicator:** Padlock icon in browser address bar

---

## I

### index.html

The default file that loads when someone visits your site's root.

**Example:** `https://example.com/` loads `index.html`

---

## J

### Jekyll

A static site generator written in Ruby.

**Website:** [jekyllrb.com](https://jekyllrb.com)

---

## L

### Let's Encrypt

A free, automated certificate authority that provides SSL certificates.

**Website:** [letsencrypt.org](https://letsencrypt.org)

---

### Live Reload

Automatic browser refresh when you save changes to files.

**Tools:** BrowserSync, Vite, Parcel

---

## M

### MX Record

A DNS record that directs email to mail servers.

**Not needed for web hosting**

---

## N

### Netlify

A static site hosting service with developer-friendly features.

**Website:** [netlify.com](https://netlify.com)

---

## P

### Pages

A static site hosting service. Common providers:

- GitHub Pages
- Cloudflare Pages
- GitLab Pages
- Netlify

---

## R

### Repository (Repo)

A Git repository stores your project's files and history.

**Example:** `https://github.com/username/project-name`

---

## S

### SSG (Static Site Generator)

A tool that creates HTML files from templates and content.

**Examples:** Jekyll, Hugo, 11ty, Astro

---

### SSL (Secure Sockets Layer)

Encryption technology for secure web communication.

**Note:** Now mostly replaced by TLS (Transport Layer Security)

---

### Subdomain

A domain that's part of another domain.

**Examples:** `www.example.com`, `blog.example.com`

---

## T

### TTL (Time To Live)

How long DNS records are cached (in seconds).

**Typical values:** 300 (5 minutes), 3600 (1 hour)

---

### TXT Record

A DNS record for storing text-based information.

**Uses:** Domain verification, SPF records

---

## U

### User Site

A site hosted at `username.provider.io` (e.g., `username.github.io`).

---

## W

### WWW

A common subdomain for websites (e.g., `www.example.com`).

**Note:** Technically optional; many sites use root domain only.

---

## Next Steps

- **Ready to deploy?** See the [comparison](./comparison.md) to choose a provider
- **Need help?** Check the [troubleshooting guide](./troubleshooting.md)