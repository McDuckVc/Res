# SculptCV — Resume App Name Research

## Final Decision: **SculptCV.com** ✓

Domain `sculptcv.com` verified available. Selected May 7, 2026.

---

## Product

SculptCV is a resume-tailoring SaaS targeting the Indian job market.

**Core flow:**
1. Instagram reel targets a specific job post → viewer comments for link → ManyChat DM delivers URL
2. User lands on SculptCV.com → uploads resume → selects or pastes job description
3. AI pipeline: extract structure → ATS gap analysis → optimized resume generation
4. Download free (watermarked) or pay ₹30 to remove watermark

**Stack:** Next.js 16 (App Router) · React 19 · TailwindCSS v4 · Supabase · OpenAI GPT-4o · Razorpay

---

## Domain Name Research

### Methodology

Domains were checked for `.com` availability using SOA DNS queries (raw UDP socket, NXDOMAIN = unregistered). A-record lookups were explicitly avoided after early false positives on taken domains like `craftmyresume.com` and `sparkresume.com`.

### Naming Criteria

- Memorable, pronounceable in English and Hindi
- Signals AI / resume / job-fit
- `.com` verified available
- Mix of Western and Indian-inspired names (target: ~8/30 Indian-inspired)

### Verified Available Domains (Selected List)

| Domain | Style | Notes |
|---|---|---|
| **sculptcv.com** ✓ | Western | **SELECTED** — action verb + CV, implies shaping/crafting |
| fitresume.ai / fitresume.com | Western | Strong fit signal |
| resumecraft.ai | Western | Clear, descriptive |
| resumeforge.com | Western | Blacksmith metaphor — strong |
| cvtailor.com | Western | Exact job description |
| tailormycv.com | Western | Conversational |
| cvmatch.io | Western | ATS alignment angle |
| hirescore.io | Western | Outcome-focused |
| jobresumeai.com | Western | Descriptive |
| careerfit.ai | Western | Broad but strong |
| naukricv.com | Indian | naukri = "job" in Hindi |
| rozgarcv.com | Indian | rozgar = "employment" |
| cvwala.com | Indian | -wala suffix, colloquial |
| resumebabu.com | Indian | Playful/memorable |
| kundlicv.com | Indian | kundli = horoscope chart, metaphorical |
| cvguru.com | Indian | guru = expert |
| jobsaathi.com | Indian | saathi = "companion/partner" |
| resumepandit.com | Indian | pandit = expert/scholar |

> Full list of 109+ verified domains available on request.

### Names Ruled Out

| Domain | Reason |
|---|---|
| craftmyresume.com | Taken (false positive from A-record check) |
| sparkresume.com | Taken (false positive from A-record check) |
| resumeai.com | Taken |
| cvai.com | Taken |
| resumegenius.com | Taken |

---

## Why SculptCV

- **Verb-forward:** "Sculpt" implies active transformation — you shape the resume to the job
- **Short:** 8 characters, easy to type and remember
- **CV universally understood** in the Indian professional context
- **No trademark conflicts** found at time of research
- **Works visually:** lends itself to a logo (chisel/sculpture motif)
- **Pronounceable:** "sculpt-see-vee" works in English and transliterated Hindi

---

## Brand Constants

```
SITE_NAME=SculptCV
SITE_DOMAIN=sculptcv.com
SITE_URL=https://sculptcv.com
SUPPORT_EMAIL=hello@sculptcv.com
```

---

## Launch Timeline

| Date | Milestone |
|---|---|
| May 7 | Domain name finalized, Razorpay KYC submitted |
| May 7–11 | Build hardening sprint, Vercel deploy, Instagram account setup |
| May 12–13 | Launch spike — first reel batch live |
| May 23 | Target: 7,000 organic signups |

**Revenue target (May 12–13 spike):** ₹10,000  
**Infrastructure budget:** ₹2,000 (Vercel free · Supabase free · OpenAI pay-per-use)  
**Conversion assumption:** 5% of signups → paid (₹30 each)
