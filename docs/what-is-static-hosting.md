# What Is Static Site Hosting?

A practical introduction for beginners—no coding background required.

---

## The Short Answer

**Static site hosting** stores and delivers websites that are "finished products"—HTML, CSS, JavaScript, and images—that don't change when someone visits them. Think of it like a digital brochure: once printed, every visitor sees the same thing.

Contrast this with **dynamic sites** (WordPress, Shopify, custom web apps) that generate pages on the fly—showing different content to different people, processing payments, or storing data.

---

## Why "Static"?

The word "static" means unchanging. A static site:

- Serves the same HTML file to every visitor
- Doesn't run server-side code (PHP, Python, Ruby)
- Doesn't connect to a database
- Can't process login forms or store user accounts

**But don't let "static" scare you.** Modern static sites use JavaScript to create rich, interactive experiences—just without a backend server.

### Understanding "Static" vs "Dynamic"

Let's explore this concept more deeply with concrete examples.

#### Static Site = Pre-Built Files

Imagine you have a restaurant menu printed on paper. Every customer gets the same menu. If the chef wants to change the menu, they print new copies and replace the old ones.

**How this applies to websites:**

1. You write your HTML, CSS, and JavaScript files
2. These files are "baked" or "built" into static HTML
3. When someone visits your site, the server sends these pre-built files
4. No calculations happen when the request comes in

**Example flow:**

```
User request → CDN (serves pre-built HTML) → User sees page
```

#### Dynamic Site = Real-Time Generation

Now imagine a restaurant where the waiter takes your order and sends it to the kitchen. The chef cooks your dish specifically for you—adding your preferred spices, checking for allergies, etc.

**How this applies to websites:**

1. You visit the website URL
2. The server receives your request
3. The server runs code (PHP, Python, Node.js)
4. Code queries the database for your data
5. Server generates the HTML on the fly
6. Server sends the generated HTML to your browser

**Example flow:**

```
User request → Server code → Database → Generate HTML → Send to user
```

### Real-World Static Site Examples

Let's examine what makes these sites "static":

#### 1. Personal Portfolio

```
Files: index.html, about.html, contact.html, styles.css, script.js
Content: Fixed text, images, links
Changes: Made by you, then re-uploaded
Concurrency: Same for everyone
```

**Why static works:** Your portfolio doesn't change based on who visits. Everyone sees the same projects, experience, and contact info.

#### 2. Blog

```
Files: posts/*.html, index.html, styles.css
Content: Text, images, maybe comments
Changes: You write new posts occasionally
Concurrency: All readers see the same content
```

**Why static works:** Blog posts are written once and read many times. Comments are handled by third-party services (Giscus, Disqus).

#### 3. Product Landing Page

```
Files: index.html, styles.css, script.js
Content: Product description, images, pricing, CTA
Changes: Made by marketing team, then re-deployed
Concurrency: Everyone sees the same offer
```

**Why static works:** Marketing campaigns don't change per visitor. Everyone sees the same promotion.

### When Static Sites Don't Work

Some things simply can't be done with static sites:

#### 1. E-Commerce (Without Workarounds)

```
Problem: Product inventory changes constantly
Solution: Use third-party services (Stripe, Shop Pay)
Limitation: No product customization per customer
```

**Workaround:** Use Stripe for payments, but product listings still need to be static.

#### 2. Social Media

```
Problem: Content changes per user (your timeline, your friends)
Solution: Requires server-side logic and databases
Limitation: Static sites can't show personalized content
```

**Workaround:** Use third-party APIs, but with limited functionality.

#### 3. Online Banking

```
Problem: User-specific data (account balances, transactions)
Solution: Requires authentication and databases
Limitation: Static sites can't show user-specific data
```

**Workaround:** Not feasible for real banking.

### The JavaScript Revolution

Modern static sites use JavaScript to add interactivity:

#### Example: Interactive Form

**Without JavaScript (Static Only):**
- User fills form
- Form submits to server
- Server processes (requires backend)
- User waits for response

**With JavaScript (Static Site + API):**
- User fills form
- JavaScript captures data
- JavaScript sends to third-party API (Formspree)
- API processes data
- JavaScript shows confirmation

**Result:** Same user experience, but no server needed.

#### Example: Live Search

**Without JavaScript:**
- Each page has search form
- Search submits to server
- Server runs database query
- Server generates results page

**With JavaScript:**
- Page loads with all content
- JavaScript indexes content on the client
- Search happens instantly in the browser

**Result:** Instant search, no server needed.

### Static Sites Today vs. 10 Years Ago

| Aspect | 2014 | 2024 |
|--------|------|------|
| **Build Tools** | Manual HTML editing | Hugo, Jekyll, 11ty |
| **Deployment** | FTP upload | Git push → automatic deploy |
| **Styling** | Vanilla CSS | Sass, Tailwind, CSS Modules |
| **Interactivity** | Minimal JavaScript | React, Vue, Svelte |
| **Performance** | Basic optimization | Critical Path, lazy loading |
| **Cost** | $10-50/month hosting | $0 free tiers available |

---

## Why Free?

Hosting is free because:

1. **Infrastructure is cheap** — Cloud storage and bandwidth are commodity services
2. **No server costs** — Your site doesn't need a dedicated computer running 24/7
3. **Scale = profit for providers** — Free tiers attract users who may upgrade later
4. **Developer convenience** — Platforms want you using their ecosystem (GitHub, Cloudflare, etc.)

**There's always a catch, but it's usually reasonable:**

| Catch | Impact | Mitigation |
|-------|--------|------------|
| Limited compute time | Affects build minutes, not hosting | Use simple builds; most sites don't hit limits |
| No server-side logic | Can't run PHP/Python/Node backends | Use third-party APIs (Formspree, Stripe, etc.) |
| Public repo required (some) | Your code is visible | Use private repos with paid plans if needed |

### Deep Dive: Free Tier Limitations

Let's examine what "free tier" really means for each provider, broken down by use case.

#### GitHub Pages Deep Dive

**What's Free:**

1. **Unlimited public repositories** — Perfect for open-source projects
   - Each repo can be a separate site
   - No monthly charges
   - No usage limits

2. **Bandwidth** — 100GB/month (effective unlimited for static sites)
   - A typical portfolio site uses 1-5GB/month
   - Even a 100-page documentation site uses <20GB

3. **Custom domains** — Free SSL with Let's Encrypt
   - No additional cost for HTTPS
   - Automatic certificate renewal

**What Requires Payment:**

1. **Private repositories** — $4/month (GitHub Pro)
   - Required if your code is private
   - Most static sites don't need this

2. **GitHub Actions minutes** — 2000 free minutes/month
   - Only relevant if using custom workflows
   - Simple deployments don't use Actions

**Who Should Choose GitHub Pages:**

- Open-source maintainers (they already use GitHub)
- Students and learners (free tier covers all needs)
- Solo developers with simple portfolios
- Teams contributing to public projects

#### Cloudflare Pages Deep Dive

**What's Free:**

1. **Unlimited sites** — Build as many as you want
   - Create multiple projects without paying
   - Perfect for agencies managing multiple clients

2. **500 build minutes/month** — More than enough for most sites
   - A simple HTML site: ~2 minutes/build
   - A React/Vue site: ~5 minutes/build
   - 500 minutes = 100+ simple sites or 50+ React sites

3. **1GB storage per site** — Ample for HTML, CSS, images
   - A typical portfolio: 10-50MB
   - Even large documentation sites: <500MB

4. **Performance** — Free Cloudflare CDN worldwide
   - 200+ locations globally
   - Automatic caching and optimization

**What Requires Payment:**

1. **Priority build queue** — $20/month (Pro plan)
   - Free tier: shared queue
   - Pro: faster builds during peak times

2. **Additional compute time** — $20/month (Pro plan)
   - Builds exceeding 500 minutes

**Who Should Choose Cloudflare Pages:**

- Performance-critical sites (fast load times matter)
- Marketing teams (global audience)
- Agencies managing multiple client sites
- Developers who already use Cloudflare

#### GitLab Pages Deep Dive

**What's Free:**

1. **Unlimited public repositories** — Same as GitHub Pages
   - Free hosting for public projects
   - Native integration with GitLab CI/CD

2. **Shared CI/CD minutes** — Free but limited
   - Uses GitLab's shared infrastructure
   - Slower than dedicated CI/CD

3. **10GB storage per repository** — More than enough
   - Most static sites use <100MB

**What Requires Payment:**

1. **Private repositories** — $4/month (SaaS plan)
   - Required for private sites
   - Also unlocks more CI/CD minutes

2. **Dedicated CI/CD minutes** — $4/month (SaaS plan)
   - Faster builds, guaranteed resources

**Who Should Choose GitLab Pages:**

- GitLab users (seamless integration)
- Open-source teams already on GitLab
- DevOps engineers who value CI/CD
- Organizations preferring open-source tools

#### Netlify Deep Dive

**What's Free:**

1. **Unlimited sites** — Build as many as you want
   - Perfect for developers with multiple projects

2. **300 build minutes/month** — Good for most sites
   - Simple sites: ~50-100 builds/month
   - Complex sites: ~20-50 builds/month

3. **100GB bandwidth/month** — More than enough
   - A typical site: 5-20GB/month
   - Even large sites: <100GB

4. **Built-in form handling** — No extra cost
   - Formspree integration
   - No backend needed

5. **Edge functions** — Serverless functions
   - Free tier includes basic functions
   - Custom logic without servers

**What Requires Payment:**

1. **Additional build minutes** — $19/month (Pro plan)
   - 1200 minutes/month (4x more)

2. **Team collaboration** — $19/month (Pro plan)
   - Multiple users, role-based access
   - Perfect for agencies

3. **Private sites** — $19/month (Pro plan)
   - Password protection, private deployment

**Who Should Choose Netlify:**

- Developers wanting advanced features
- Teams needing collaboration
- Sites needing form handling
- Agencies managing multiple clients

### Cost Comparison by Use Case

| Use Case | Provider | Free Fit | Notes |
|----------|----------|----------|-------|
| **Personal portfolio** | GitHub Pages | ⭐⭐⭐⭐⭐ | Free, integrates with GitHub |
| **Personal portfolio** | Cloudflare Pages | ⭐⭐⭐⭐⭐ | Free, faster performance |
| **Team documentation** | GitHub Pages | ⭐⭐⭐⭐⭐ | Free, perfect for OSS |
| **Team documentation** | GitLab Pages | ⭐⭐⭐⭐⭐ | Free, native CI/CD |
| **Marketing site** | Cloudflare Pages | ⭐⭐⭐⭐⭐ | Free, global performance |
| **Marketing site** | Netlify | ⭐⭐⭐⭐⭐ | Free, form handling included |
| **Multiple client sites** | Cloudflare Pages | ⭐⭐⭐⭐⭐ | Free, unlimited sites |
| **Multiple client sites** | Netlify | ⭐⭐⭐⭐⭐ | Free, team features |
| **Agency work** | Netlify | ⭐⭐⭐⭐⭐ | Free, collaboration features |

### The "Free" Trade-Offs

While the hosting is free, understand these trade-offs:

| Trade-Off | Impact | Is It Worth It? |
|-----------|--------|-----------------|
| No server-side code | Can't run custom backends | ✅ Yes (use third-party APIs) |
| Public repos (some) | Code visible to all | ✅ Yes (most sites don't need privacy) |
| Build time limits | Limited rebuild frequency | ✅ Yes (most sites rebuild <50x/month) |
| No custom server config | Limited server options | ✅ Yes (CDN handles most needs) |

**The Bottom Line:** For 95% of personal and small business sites, the free tier is not just sufficient—it's optimal. The limitations are designed to encourage growth, not restrict users.

---

## When Should You Use Static Hosting?

✅ **Great fits:**

- Personal or professional portfolios
- Project documentation (especially open-source)
- Marketing landing pages and brochures
- Blogs and newsletters (no comments needed)
- Resumes and CVs
- Open-source project sites
- Small business "about us" and services pages

❌ **Not suitable for:**

- E-commerce (shop with product listings, carts, checkout)
- Social media or forums (user accounts, comments)
- Online banking or payment processing
- Applications requiring user databases
- WordPress-style sites with frequent updates

---

## How Static Sites Work Today

### The Old Way (Pre-2010s)

1. Write HTML, CSS, JavaScript files
2. Upload via FTP to a server
3. Server stores files and sends them to visitors
4. If you need forms or comments, write PHP/Python/Node backend

### The Modern Way (Today)

1. Write HTML, CSS, JavaScript (often using a framework like Hugo, Jekyll, or 11ty)
2. Commit to Git (GitHub, GitLab, etc.)
3. Host platform automatically builds and deploys on push
4. For interactivity: use third-party APIs (Formspree for forms, Stripe for payments, etc.)

### Why Git?

Git (GitHub, GitLab) became the standard because:

- **Version control** — Every change is tracked; roll back easily
- **Collaboration** — Team members review and suggest changes
- **Automation** — Deployments trigger automatically on push
- **Free hosting** — Platforms leverage Git workflows for deployment

---

## Performance Advantages

Static sites are incredibly fast because:

1. **No server processing** — Files are served directly from CDN (Content Delivery Network)
2. **Cached everywhere** — Your site lives on servers worldwide, not just one data center
3. **Smaller files** — No database queries or server overhead
4. **No database queries** — Users fetch pre-built HTML files

**Result:** Site load times of 100-500ms vs. 1-3 seconds for dynamic sites.

---

## Security Advantages

Static sites are inherently more secure:

- **No server-side code to exploit** — No PHP/Python/Node bugs
- **No database to hack** — No SQL injection or credential leaks
- **Minimal attack surface** — Just HTTP serving files
- **CDN protection** — Cloudflare and similar offer DDoS protection

**Note:** If you add third-party APIs (forms, comments), those become new attack surfaces.

---

## The Static Site Ecosystem

### Static Site Generators (SSGs)

Tools that create HTML from templates and content:

| Generator | Language | Best For |
|-----------|----------|----------|
| **Hugo** | Go | Speed, large sites |
| **Jekyll** | Ruby | GitHub Pages, blogs |
| **11ty** | JavaScript | Flexibility, any content |
| **Astro** | JavaScript | Hybrid (static + dynamic parts) |
| **Hexo** | JavaScript | Blogs |

**You don't need an SSG!** You can host plain HTML/CSS/JS directly.

### Third-Party Services

For features static sites can't provide natively:

| Need | Service | How It Works |
|------|---------|--------------|
| Contact forms | [Formspree](https://formspree.io) | Form submits to email |
| Comments | [Giscus](https://giscus.app) | GitHub discussions |
| Search | [Algolia](https://www.algolia.com) / [Lunr](https://lunrjs.com) | Index your content |
| Payments | [Stripe](https://stripe.com) | Embedded checkout |
| Email marketing | [Mailchimp](https://mailchimp.com) | Embed sign-up form |

---

## Cost Breakdown

| Provider | Free Tier | Paid Tier (examples) |
|----------|-----------|---------------------|
| **GitHub Pages** | Unlimited public repos | $4/mo for private repos |
| **Cloudflare Pages** | Unlimited builds, 500 build min/mo | $20/mo for more compute |
| **GitLab Pages** | Unlimited | $4/mo for GitLab SaaS |
| **Netlify** | Unlimited sites, 300 build min/mo | $19/mo for more compute |

**Reality:** For personal projects and small business sites, the free tier is almost always sufficient. The key is understanding your needs and choosing the right provider.

### Free Tier Calculator

Let's calculate your free tier usage:

#### Example 1: Personal Portfolio

- Site size: 5MB
- Monthly visitors: 5000
- Bandwidth used: 5MB × 5000 = 25GB/month
- Rebuilds: 10/month (new content)
- **Free tier fit:** ⭐⭐⭐⭐⭐ (well within limits)

#### Example 2: Marketing Agency (10 client sites)

- Each site: 10MB
- Each site: 1000 visitors/month
- Total bandwidth: 10 sites × 10MB × 1000 = 100GB/month
- Rebuilds: 50/month (client updates)
- **Free tier fit:** ⭐⭐⭐⭐ (Netlify or Cloudflare Pages)

#### Example 3: Documentation Site (1000 pages)

- Site size: 50MB
- Monthly visitors: 10,000
- Bandwidth used: 50MB × 10,000 = 500GB/month
- Rebuilds: 20/month (documentation updates)
- **Free tier fit:** ⭐⭐⭐ (Netlify or Cloudflare Pages with Pro plan)

### Cost-Saving Strategies

**1. Combine Free Services**

- Host static site for free on GitHub Pages
- Use free analytics (Fathom, Plausible)
- Use free forms (Formspree)
- Use free comments (Giscus)
- **Total cost:** $0 (just domain name)

**2. Stagger Build Times**

- Build during off-peak hours
- Use fewer rebuilds (batch changes)
- Use incremental builds (some SSGs support this)

**3. Optimize for Bandwidth**

- Compress images (Squoosh, ImageOptim)
- Minify CSS/JS
- Use modern image formats (WebP, AVIF)
- Enable CDN caching

**4. Use Free CDN Alternatives**

- Cloudflare Pages (free, unlimited bandwidth)
- Netlify (free, 100GB bandwidth)
- GitHub Pages (free, high bandwidth)

### Hidden Costs (and How to Avoid Them)

| Hidden Cost | How It Happens | How to Avoid |
|-------------|---------------|--------------|
| Domain transfer fees | Moving domains between registrars | Keep domain at registrar, just update DNS |
| SSL certificate renewal | Some providers charge for custom SSL | Use free Let's Encrypt or Cloudflare SSL |
| Third-party service limits | Free tier of analytics, forms | Choose services with generous free tiers |
| Premium themes | Purchasing paid templates | Use free themes or build your own |

**Pro Tip:** For $0 monthly cost, combine:
1. GitHub Pages (free hosting)
2. Fathom (free analytics)
3. Formspree (free forms)
4. Giscus (free comments)
5. Domain name ($10-15/year)

---

## When Should You Use Static Hosting?

✅ **Great fits:**

- Personal or professional portfolios
- Project documentation (especially open-source)
- Marketing landing pages and brochures
- Blogs and newsletters (no comments needed)
- Resumes and CVs
- Open-source project sites
- Small business "about us" and services pages

❌ **Not suitable for:**

- E-commerce (shop with product listings, carts, checkout)
- Social media or forums (user accounts, comments)
- Online banking or payment processing
- Applications requiring user databases
- WordPress-style sites with frequent updates

### Detailed Fit Analysis

#### Perfect Fits (10/10)

**1. Personal Portfolios**

```
Why static works:
- Content rarely changes
- No user-specific data
- Fast loading matters for first impressions
- Easy to update (git push)

Best providers: GitHub Pages, Cloudflare Pages
```

**Real-World Example:**

A developer portfolio with:
- Home page (bio, contact)
- Projects page (screenshots, links)
- Blog (10-50 posts)
- Contact form (via Formspree)

**Result:** Loads in <200ms, costs $0/month, easy to update.

**2. Project Documentation**

```
Why static works:
- Content is mostly text
- No user accounts needed
- Search via third-party (Algolia, Lunr)
- Version control with Git

Best providers: GitHub Pages, GitLab Pages
```

**Real-World Example:**

Open-source documentation with:
- 100+ pages of documentation
- API references
- Tutorials
- Installation guides

**Result:** Searchable, fast, free, hosted alongside code.

**3. Marketing Landing Pages**

```
Why static works:
- One goal: conversion
- Content is marketing copy
- No user-specific content
- A/B testing via third-party

Best providers: Cloudflare Pages, Netlify
```

**Real-World Example:**

Product launch landing page with:
- Product description
- Pricing table
- Email capture form
- Testimonials

**Result:** Fast loading (better conversions), easy to update, free.

#### Good Fits (7/10)

**4. Blogs**

```
Why static works:
- Content is text-based
- Comments via third-party
- No database needed
- Easy to manage with SSG

Best providers: GitHub Pages, Cloudflare Pages
```

**Caveats:**
- Comments require third-party (Giscus, Disqus)
- User accounts not possible
- Admin panel requires third-party

**Workaround:** Use Netlify Forms for comment moderation.

**5. Small Business Informational Sites**

```
Why static works:
- "About us" pages don't change often
- No user accounts needed
- Contact forms via third-party
- Fast loading matters

Best providers: Cloudflare Pages, Netlify
```

**Caveats:**
- No online booking
- No customer portals
- Product listings require manual updates

**Workaround:** Use third-party for booking, forms for inquiries.

#### Possible Fits (4/10)

**6. E-Commerce (Limited)**

```
Why partially works:
- Product listings are static
- Checkout via Stripe (embedded)
- Inventory management tricky

Best providers: Netlify, Cloudflare Pages
```

**Limitations:**
- No dynamic inventory
- No user-specific pricing
- No cart persistence across sessions

**Workaround:** Use Stripe for payments, but keep product listings static.

#### Not Suitable (1/10)

**7. Social Media Platforms**

```
Why static doesn't work:
- Content changes per user
- Requires user accounts
- Real-time updates needed
- Database required

Best solution: Dynamic hosting (VPS, PaaS)
```

**Alternative:** Use a headless CMS (Contentful, Strapi) with static front-end.

**8. Online Banking/Finance**

```
Why static doesn't work:
- User-specific data
- Real-time updates
- Compliance requirements
- Secure transactions

Best solution: Dynamic hosting with security compliance
```

---

## How Static Sites Work Today

---

## Choosing the Right Provider

Use this decision tree:

1. **Are you already using GitHub?**
   - Yes → **GitHub Pages** (easiest integration)
   - No → Go to 2

2. **Do you prioritize speed and global CDN?**
   - Yes → **Cloudflare Pages** (best performance)
   - No → Go to 3

3. **Are you using GitLab?**
   - Yes → **GitLab Pages** (native integration)
   - No → Go to 4

4. **Do you need advanced CI/CD features?**
   - Yes → **Netlify** (developer-focused)
   - No → **Cloudflare Pages** or **GitHub Pages**

### Provider Decision Matrix

| Factor | GitHub Pages | Cloudflare Pages | GitLab Pages | Netlify |
|--------|-------------|------------------|--------------|---------|
| **Ease of use** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Performance** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Features** | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Price** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Community** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

### Who Should Choose What?

#### GitHub Pages Users

**Choose GitHub Pages if:**

- You're already using GitHub for code
- You want the simplest possible setup
- You're contributing to open-source projects
- You don't need advanced features

**Example users:**

- Open-source maintainers
- GitHub beginners
- Students and learners
- Solo developers

**Real-World Example:** A developer contributing to the React open-source project uses GitHub Pages for their personal portfolio and project documentation because:
1. No additional account or setup needed
2. Seamless integration with existing GitHub workflows
3. Free hosting for their personal brand
4. Easy to share code and documentation together

#### Cloudflare Pages Users

**Choose Cloudflare Pages if:**

- You prioritize speed and global performance
- You want the easiest custom domain setup
- You like the Cloudflare ecosystem
- You want zero-config deployments

**Example users:**

- Performance-conscious developers
- Global audiences
- Marketing teams
- Speed-focused sites

**Real-World Example:** A marketing agency creating 10+ campaign landing pages per month uses Cloudflare Pages because:
1. Pages load instantly worldwide (critical for ads)
2. Custom domains are easy to set up
3. Zero-config means no debugging CI/CD
4. Free tier covers all 10+ sites easily

#### GitLab Pages Users

**Choose GitLab Pages if:**

- You're already using GitLab
- You want native CI/CD integration
- You're part of the GitLab ecosystem
- You value open-source tools

**Example users:**

- GitLab users
- Open-source teams
- DevOps engineers
- GitLab enthusiasts

**Real-World Example:** A small open-source team already using GitLab for code hosting chooses GitLab Pages because:
1. No additional account needed
2. CI/CD pipeline automatically builds and deploys
3. Same authentication as code repository
4. Free hosting for their project documentation

#### Netlify Users

**Choose Netlify if:**

- You want advanced developer features
- You need form handling built-in
- You want instant rollbacks
- You want edge functions

**Example users:**

- Front-end developers
- Teams needing collaboration
- Developers wanting edge functions
- Agencies

**Real-World Example:** A web agency building client sites chooses Netlify because:
1. Form handling saves hours of backend setup
2. Instant rollbacks protect clients from mistakes
3. Edge functions enable custom logic without servers
4. Team collaboration features keep projects organized

---

---

## Summary

- **Static hosting = serving pre-built HTML files**
- **Free because infrastructure is cheap and scale drives profit**
- **Best for:** portfolios, docs, blogs, landing pages
- **Not for:** e-commerce, social apps, databases
- **Modern approach:** Git + SSG + CDN = fast, secure, free

### Quick Reference

| Need | Recommendation |
|------|----------------|
| Simple portfolio | GitHub Pages |
| Fast global site | Cloudflare Pages |
| GitLab integration | GitLab Pages |
| Advanced features | Netlify |

### Real-World Use Cases

| Scenario | Recommended Provider | Why |
|----------|---------------------|-----|
| Personal blog with GitHub | GitHub Pages | Free, integrated, easy |
| Marketing site with custom domain | Cloudflare Pages | Speed, free SSL |
| Team using GitLab | GitLab Pages | Native integration |
| Site with contact forms | Netlify | Built-in form handling |
| Large documentation site | Cloudflare Pages or Netlify | Performance, features |

---

## Next Steps

1. **Try a quick deploy** — Follow the quick-start in the README
2. **Test performance** — Use PageSpeed Insights to measure
3. **Compare features** — Read the comparison guide
4. **Choose your provider** — Pick based on your needs