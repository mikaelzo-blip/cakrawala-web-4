<!-- BEGIN:nextjs-agent-rules -->
# Next.js & AI Agent Guidelines for CV Cakrawala Buana Lestari (CBL)

This file contains critical documentation, architectural patterns, and guidelines for AI agents working on this repository (`web-cakrawala-3`).

---

## 🏢 Corporate Brand & Design System

- **Company Name**: **CV Cakrawala Buana Lestari (CBL)** - Jasa Teknik Terpadu & Otomasi Fasilitas Industri.
- **Primary Brand Color**: **CBL Orange (`#F97316`)**
  - Used for: All primary WhatsApp buttons, CTA buttons, status indicator pulses, and corporate highlights.
- **Secondary Brand Colors**:
  - **CBL Navy (`#0F2942`)**: Main headings, dark containers, footer background.
  - **Engineering Blue (`#0E6BA8` / `#15426B`)**: Secondary links, outlines, badge backgrounds (`#F0F7FD`).
- **Official Logo**: `/logo/cbl-logo.png` & `/logo/cbl-logo.webp` (Transparent high-res orange circle CBL logo).

---

## 📞 Official Corporate Contact Details

Centralized in `src/data/company.ts`:
- **WhatsApp Fast Response**: `0851-8454-9522` / `+62 851-8454-9522` (URL: `https://wa.me/6285184549522`).
- **Office Telephone**: `(021) 2606-3396` (URL: `tel:02126063396`).
- **Office Address**: Jl. Papanggo II C No. 27, Papanggo, Tanjung Priok, Jakarta Utara, DKI Jakarta 14340.
- **Service Hours**: Senin–Jumat, pukul 07.00–15.00 WIB.

---

## 🛠️ Key Components & Implementation Patterns

1. **Header & Navigation (`src/components/layout/Header.tsx` & `MobileMenu.tsx`)**:
   - Uses **ScrollSpy** (`activeSection`) to dynamically highlight active nav tabs (`bg-[#F0F7FD] text-[#0E6BA8]`) as the user scrolls through homepage sections (`#layanan`, `#keahlian`, `#cara-kerja`, `#mengapa-cbl`, `#kontak`).
   - Uses `window.history.pushState` on hash clicks to prevent double-hash URL bugs.

2. **Hero Background (`src/components/sections/HeroSection.tsx`)**:
   - Menggunakan dokumentasi proyek lokal melalui `next/image`, bukan video stok autoplay.
   - Overlay menjaga kontras teks dan aset ditandai sebagai dekoratif.

3. **Running Marquee Logo Section (`src/components/sections/BrandSection.tsx`)**:
   - Renders 13 authentic industry brand logos (`public/logo/brands/`):
     - `Allen-Bradley`, `Schneider Electric`, `SEW Eurodrive`, `Rexnord`, `SKF`, `Timken`, `Fenner`, `Renold`, `Grundfos`, `Sta-Rite`, `in-Lite`, `Orphek`, `Philips`.
   - Uses two identical tracks for a seamless loop at 28 seconds on desktop and 22 seconds on mobile. The marquee remains continuous and slows to 72 seconds when the user enables reduced motion.

4. **Floating Action Controls**:
   - `FloatingWhatsapp.tsx`: Positioned at `fixed bottom-6 right-6 z-40` (`#F97316` orange).
   - `BackToTop.tsx`: Positioned at `fixed bottom-20 right-6 z-40` (Stacked vertically 80px above WhatsApp button to prevent overlap).

---

## 📋 Verification & Build Checklist for AI Agents

Before declaring any task complete or committing code:
1. **Typecheck**: `npx tsc --noEmit` must pass cleanly with 0 errors.
2. **Linting**: `npm run lint` must pass cleanly with 0 errors.
3. **Build**: `npm run build` must complete successfully.
4. **Git**: Commit with descriptive conventional commit messages (`feat`, `fix`, `perf`, `chore`, `style`).

<!-- END:nextjs-agent-rules -->

## CBL Redesign Workflow

### Source of Truth

- The Git remote `source` points to the previous production repository: `mikaelzo-blip/cakrawala-web-3-refine-2`.
- `source/main` is the factual content and asset reference; `cakrawala-web-4` is the redesign target. Never merge `source/main` into the current branch. Consult it selectively for factual or asset verification.
- Preserve factual company, legal, project, and contact information, authentic logos, and authentic project photography. Do not invent projects, clients, certifications, legal details, statistics, contact details, or capabilities.
- Primary factual files: `src/data/company.ts`, `src/data/legal.ts`, `src/data/projects.ts`, and `src/types/`.
- Primary authentic assets: `public/logo/`, `public/images/projects/`, and `public/images/hero-conveyor-maintenance.jpg`.

### Design Goal

Redesign CBL as a premium Indonesian industrial engineering, automation, procurement, mechanical, electrical, HVAC, and contractor website. It should feel custom, credible, technically competent, modern, and premium, never like a generic SaaS landing page or obvious AI-generated website. Content may be reorganized, condensed, or presented more effectively, but its factual meaning must remain accurate.

### Design Tooling

- Use `design-taste-frontend` for visual direction and anti-generic design, `impeccable` for critique, audit, hierarchy, typography, responsive quality, accessibility, and polish, and `emil-design-eng` for animation and interaction decisions.
- Motion is installed; import meaningful React animation from `motion/react`. Prefer CSS transitions for simple hover/focus effects. Keep motion purposeful and restrained, and respect `prefers-reduced-motion`.

### Visual Rules

- Preserve CBL identity and established brand colors unless a strong design reason is documented. Prefer authentic project and engineering imagery.
- Avoid excessive gradients, generic purple/blue AI gradients, glassmorphism, rounded cards, card-inside-card layouts, oversized generic SaaS hero typography, glowing effects, animation, and scroll-triggered effects. Prioritize typography, spacing, hierarchy, technical credibility, and real project imagery.

### Workflow

For substantial UI work: inspect the implementation and relevant `source/main` reference first; preserve functionality and factual content; shape the design direction before coding; use relevant installed design skills; implement incrementally; review desktop, tablet, and mobile behavior; and run the repository verification commands before completion. Do not commit or push unless explicitly requested.
