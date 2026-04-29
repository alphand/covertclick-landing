# Covert Click — Voice AI Agency Landing Page PRD

**Project:** covertclick.com  
**Date:** 2026-04-29  
**Author:** Niko + Margiyem  
**Status:** In Development  

---

## 1. Executive Summary

Covert Click is a voice AI agency providing AI phone agents to Australian plumbers. The landing site must convert visitors into booked discovery calls or demo requests, while also ranking on Google (SEO) and being surfaced by AI search engines (GEO).

**Primary Goal:** Convert qualified traffic into booked calls (MQLs).  
**Secondary Goal:** Organic traffic growth through SEO/GEO-optimised multi-page content.

---

## 2. Target Audience

| Attribute | Detail |
|-----------|--------|
| **Industry** | Plumbing businesses (sole traders to 5+ truck fleets) |
| **Location** | Australia (initially) |
| **Decision Maker** | Owner-operator or office manager |
| **Pain Points** | Missing calls while on jobs, losing leads after hours, spending time on qualification instead of plumbing, no consistent call handling |
| **Buying Motivation** | "If I just answered every call, I'd make $X more per month" |
| **Objections** | "Will it sound robotic?", "What if it gives wrong info?", "Is it worth the cost?", "Do I need to change my phone number?" |

---

## 3. Conversion Framework

Based on Alex Hormozi and Sabri Zuby principles:

1. **Hook** — Specific outcome headline ("Stop Losing Plumbing Jobs to Missed Calls")
2. **Agitate** — Quantify the problem in dollars ("Every missed call = $400 gone")
3. **Solve** — Clear offer explanation ("AI receptionist that never sleeps")
4. **Proof** — Industry statistics + future testimonial placeholders
5. **Features as Benefits** — Every feature stated as a customer outcome
6. **Objections** — FAQ + risk reversal baked throughout
7. **CTA Repeated** — "Book a Discovery Call" and "Hear the AI Agent" appear 5+ times per page
8. **Risk Reversal** — Guarantee: "If our AI doesn't book you 5 extra jobs in month 1, full refund"

---

## 4. Sitemap

| Page | URL | Purpose | Word Count Target |
|------|-----|---------|-------------------|
| Home | `/` | Main conversion funnel | 800-1000 |
| For Plumbers | `/for-plumbers` | Industry-specific SEO long-form | 1500+ |
| How It Works | `/how-it-works` | Process breakdown (trust) | 600-800 |
| Pricing | `/pricing` | Transparent pricing tiers | 600-800 |
| FAQ | `/faq` | Objection crusher + GEO fuel | 1000-1200 |
| About | `/about` | Trust & credibility | 500-700 |

---

## 5. Page Specifications

### 5.1 Home Page (`/`)

**Sections in order:**

1. **Hero**
   - H1: "Stop Losing Plumbing Jobs to Missed Calls"
   - Subhead: "Your AI receptionist answers every call, qualifies leads, and books jobs — 24/7. Never let another customer go to your competitor again."
   - CTAs: "Book a Discovery Call" (primary) + "Hear the AI Agent" (secondary)

2. **Problem Agitation**
   - H2: "Every Missed Call is a Missed $400 Job"
   - Stats grid (3 cards):
     - 27% of service calls go unanswered (industry data)
     - $350-$500 average plumber job value (trade reports)
     - 85% of callers won't leave voicemail (consumer survey)
   - Pain bullets: on a job, 2am emergency, wasting time on qualification

3. **Solution**
   - H2: "Meet Your New AI Receptionist"
   - Value prop paragraph
   - Audio demo placeholder (play button graphic)

4. **How It Works (Brief)**
   - 3-step: Connect → Customise → Jobs Flow In

5. **Features Grid (2×3)**
   - 24/7 Call Answering
   - Instant Lead Qualification
   - Smart Appointment Booking
   - Emergency Call Escalation
   - CRM Integration
   - Multi-Language Support

6. **Mid-Page CTA Banner**

7. **FAQ Accordion (6 items)**
   - Schema.org FAQPage JSON-LD

8. **Final CTA**
   - Guarantee statement
   - "Book a Discovery Call — It's Free"

### 5.2 For Plumbers (`/for-plumbers`)

**Target Keywords:** "AI phone answering for plumbers Australia", "voice AI for plumbing businesses", "AI receptionist for tradies"

- Introduction
- Real cost of missed calls (with calculations)
- Voice AI scenarios for plumbers (emergency, on-site, after-hours)
- Feature deep-dive
- Comparison: Voice AI vs Traditional Answering Services
- Getting started (link to how-it-works)
- CTA

### 5.3 How It Works (`/how-it-works`)

4-step process with visual cards:
1. 🔗 Connect Your Number (15 min)
2. ⚙️ Customise Your Agent (24h)
3. 🚀 Go Live (immediate)
4. 📈 Watch Calendar Fill Up (ongoing)

### 5.4 Pricing (`/pricing`)

| Feature | Starter $297/mo | Growth $497/mo ⭐ | Enterprise $997/mo |
|---------|-----------------|--------------------|--------------------|
| Calls | 200/mo | 500/mo | Unlimited |
| 24/7 AI Answering | ✅ | ✅ | ✅ |
| Appointment Booking | ✅ | ✅ | ✅ |
| Call Recordings | ✅ | ✅ | ✅ |
| Outbound Calls | ❌ | ✅ | ✅ |
| CRM Integration | ❌ | ✅ | ✅ |
| Lead Scoring | ❌ | ✅ | ✅ |
| Priority Support | ❌ | ✅ | ✅ |
| Multi-Location | ❌ | ❌ | ✅ |
| API Access | ❌ | ❌ | ✅ |
| Dedicated Manager | ❌ | ❌ | ✅ |
| SLA Guarantee | ❌ | ❌ | ✅ |

### 5.5 FAQ (`/faq`)

20 questions across 5 categories: General, How It Works, Pricing, Technical, Support.

### 5.6 About (`/about`)

Mission, "Why Plumbers?", values, team placeholder.

---

## 6. Design Specifications

| Element | Specification |
|---------|---------------|
| **Theme** | Dark (bg-slate-950) |
| **Card Background** | bg-slate-900 |
| **Accent** | cyan-400 (#22d3ee) |
| **Typography** | System font stack (Inter preferred) |
| **Buttons Primary** | bg-cyan-400 text-slate-950 font-semibold rounded-lg |
| **Buttons Secondary** | border-cyan-400 text-cyan-400 outline style |
| **Max Width** | max-w-6xl mx-auto |
| **Section Padding** | py-20 px-4 |
| **Card Radius** | rounded-2xl |
| **Mobile** | Mobile-first responsive, hamburger nav |

---

## 7. Technical Requirements

| Requirement | Detail |
|-------------|--------|
| **Framework** | Astro.js (static output) |
| **Styling** | Tailwind CSS |
| **Hosting** | Vercel / Netlify / Cloudflare Pages |
| **Performance** | 95+ Lighthouse (all categories) |
| **SEO** | Unique title + meta description per page, semantic HTML, clean URLs |
| **Structured Data** | JSON-LD: Organization, LocalBusiness, Service, FAQPage |
| **OG Tags** | Per page (title, description, image, url) |
| **Sitemap** | Auto-generated or manual sitemap.xml |
| **robots.txt** | Allow all, reference sitemap |
| **JS** | Minimal — Intersection Observer for scroll animations only |
| **Accessibility** | Proper heading hierarchy, alt text, ARIA labels, focus states |
| **Aussie English** | optimise, customise, categorise, etc. throughout |

---

## 8. SEO & GEO Strategy

### SEO
- Primary keywords: voice AI for plumbers, AI phone answering Australia, AI receptionist for trades
- Long-tail: emergency plumber call answering, AI appointment booking for plumbing businesses
- Internal linking mesh between all pages
- H1 unique per page, H2/H3 hierarchy

### GEO (Generative Engine Optimization)
- Clear entity definitions (who, what, where)
- Q&A format content (FAQ page, scenario-based content)
- Authoritative tone with cited statistics
- Structured data for direct answer eligibility
- Concise, quotable sentences in key sections

---

## 9. Social Proof Strategy

**Current state:** No testimonials yet.

**Planned approach:**
1. Launch with industry statistics (properly cited)
2. Placeholder testimonial cards with "Coming Soon" label
3. Collect testimonials from first 5-10 customers
4. Add case study page after 3+ months of data

**Industry statistics used (all from public sources):**
- 27% of service business calls go unanswered — various industry reports
- $350-$500 average plumber job value — IBISWorld, TradeFix, PBA data
- 85% of callers who reach voicemail don't leave a message — consumer telecom surveys
- <2s AI response time vs 90s average human answer time

---

## 10. CTA & Conversion Tracking

**Primary CTA:** "Book a Discovery Call"
- Links to Calendly/Cal.com (TBD)

**Secondary CTA:** "Hear the AI Agent"
- Links to audio demo / interactive demo (TBD)

**Tracking (to implement post-launch):**
- Google Analytics 4 events on CTA clicks
- Callrail or similar for call attribution
- Heatmap (Hotjar/PostHog) on homepage

---

## 11. Deployment

- DNS: Point covertclick.com to hosting provider
- SSL: Auto-provisioned by hosting platform
- CDN: Edge caching via hosting platform
- Monitoring: Uptime monitoring (TBD)

---

## 12. Post-Launch Checklist

- [ ] Verify Lighthouse scores (95+)
- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Analytics 4
- [ ] Connect CTA links to Calendly/Cal.com
- [ ] Add real audio demo
- [ ] Replace placeholder testimonials with real ones
- [ ] Set up email capture / lead form
- [ ] A/B test headline variants
- [ ] Create Google Business Profile
- [ ] Schema validation (Google Rich Results Test)

---

*This PRD is a living document. Update as requirements evolve.*
