# FinSoft IT Consulting (Finsoftindo) — Landing Page Context

## 1. Brand & Positioning
- **Brand Name:** FinSoft IT Consulting (Finsoftindo)
- **Tagline:** *Ideas. Systems. Real Impact.*
- **Positioning:** Independent IT consulting & custom software engineering studio, as well as the parent studio for proprietary SaaS products.
- **Primary Goals:**
  1. Establish high-trust personal & corporate credibility during B2B outreach (e.g., prospects from Sasana outreach who may need custom software/consulting).
  2. Showcase verified engineering track record and live/pre-launch SaaS products.
  3. Convert visitors into direct WhatsApp consultations.
- **Language:** Bahasa Indonesia (UI & copywriting).

## 2. Founder & Verified Credentials
- **Founder:** Muhammad Rizky Arifin
- **Role / Highlight:** ~10 years of IT experience across diverse backgrounds; currently Senior Android Engineer at **Audiospace** (Swiss company).
- **Verified External Links:**
  - LinkedIn: `https://www.linkedin.com/in/muhammad-rizky-arifin-409326161/`
  - Upwork: `https://www.upwork.com/freelancers/~01cb4c5a1c38f72ca2`

## 3. Product Portfolio (Parent Umbrella)
1. **HitungUntung** (`https://hitunguntung.online/`) — Live F&B UMKM business management application.
2. **Sasana** — White-label operational PWA for boxing, Muay Thai, martial arts, and fitness gyms (Pre-Launch; link to be updated once Sasana Vercel URL is live).
3. **Finsoftindo Labs** — Ongoing experimental SaaS & digital product explorations.

## 4. Visual Identity & Design Rules
- **Aesthetic:** Swiss editorial engineering studio — clean, high contrast, structured hairline grid, factual copy. **Strictly avoid "AI slop"** (no decorative blobs, neon glows, generic stock illustrations, or buzzword fluff).
- **Color Palette (from official FinSoft logo):**
  - Deep Navy: `#0F203D`
  - Electric Royal Blue: `#0B63CE` to `#1993F0`
  - Millimeter Grid / Neutral Surface: `#F4F7FB`
- **Brand Assets:**
  - **Logo:** Geometric gradient "F" icon + two-tone wordmark (`Fin` in Deep Navy, `Soft` in Royal Blue) + `IT CONSULTING` (already implemented as inline SVG in the HTML).
  - **Founder Portrait:** `./founder-cutout.png` — transparent PNG cutout of Muhammad Rizky Arifin wearing batik, placed in the hero millimeter-grid frame with caption `"Muhammad Rizky Arifin — Founder & Principal Engineer"`.

## 5. Current File & Page Structure
- **Source File:** `finsoftindo_landing.html` (single-file responsive HTML + Tailwind CSS + vanilla JS).
- **Sections Included:**
  - **Navbar:** `Layanan`, `Cara Kerja`, `Produk`, `Ulasan`, `Profil` + Consultation CTA.
  - **Hero:** Asymmetric layout with headline, CTAs, 4-column credential strip (10+ Years IT, Audiospace Swiss, LinkedIn, Upwork), and `./founder-cutout.png` frame.
  - **Layanan (`#layanan`):** 3-column monospace numbered grid (`01` Custom Software, `02` Mobile App Development, `03` IT Consulting).
  - **Cara Kerja (`#cara-kerja`):** 4-step transparent engineering workflow.
  - **Produk (`#produk`):** Portfolio rows for HitungUntung, Sasana, and Finsoftindo Labs.
  - **Ulasan Klien (`#ulasan`):** Verified Upwork reviews section rendered from the `UPWORK_REVIEWS` JS array + direct link to Upwork profile.
  - **Profil Pendiri (`#profil`):** Founder bio