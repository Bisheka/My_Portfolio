# Bisheka Weerathunga — Data Science Portfolio

A modern, premium portfolio website for **Bisheka Amindri Weerathunga**, a Data Science undergraduate at SLIIT and AI/ML developer. Built with React 19, TypeScript, Vite, and Tailwind CSS v4.

---

## ✨ Features

- **Interactive Node Background** — Canvas-based particle system with mouse repulsion
- **Scroll-Reveal Animations** — IntersectionObserver-driven staggered reveal
- **3 Dynamic Themes** — Quantum Abyss (Indigo), Emerald Matrix, Cyberpunk Neon
- **Custom Cursor** — Magnetic follower cursor (desktop only)
- **Skills Tracker** — Tabbed skill panels with animated progress bars
- **Project Modals** — Filterable project cards with detailed modal overlays
- **Dual Timeline** — Academic + Extra-curricular/Leadership timeline
- **GitHub Stats** — Visual contributions matrix and language breakdown
- **Blog Research Logs** — Research article showcase section
- **Advisory Testimonials** — Peer review quote cards
- **Live Contact Form** — `mailto:` powered — opens email client pre-filled
- **CV Download** — Direct PDF download from Hero & About sections
- **Fully Responsive** — Mobile-first, works on all screen sizes
- **SEO Optimized** — Meta tags, OG tags, semantic HTML

---

## 🚀 Quick Start (Development)

```bash
# Install dependencies
npm install

# Start development server
npm run dev
# → http://localhost:5173/

# Build for production
npm run build

# Preview production build locally
npm run preview
```

---

## 📦 Deploying

### 🔷 Option 1: Netlify (Recommended — Free)

1. Go to **[netlify.com](https://netlify.com)** → Sign up / Log in
2. Click **"Add new site"** → **"Import an existing project"**
3. Connect your **GitHub** repository
4. Netlify auto-detects the `netlify.toml` config:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click **Deploy site**
6. ✅ Done! Your site is live at `https://your-site-name.netlify.app`

> **Custom Domain:** Go to Site Settings → Domain Management → Add custom domain.

### 🔶 Option 2: Vercel (Also Free)

1. Go to **[vercel.com](https://vercel.com)** → Sign up / Log in with GitHub
2. Click **"New Project"**
3. Import your GitHub repository
4. Vercel auto-detects the `vercel.json` config
5. Click **Deploy**
6. ✅ Done! Your site is live at `https://your-project.vercel.app`

### 🔹 Option 3: GitHub Pages (Free)

1. Update `vite.config.ts` to add your repo base path:
   ```ts
   export default defineConfig({
     base: '/your-repo-name/', // add this line
     plugins: [react(), tailwindcss()],
   })
   ```
2. Install the deploy package:
   ```bash
   npm install --save-dev gh-pages
   ```
3. Add to `package.json` scripts:
   ```json
   "deploy": "npm run build && gh-pages -d dist"
   ```
4. Run `npm run deploy`

---

## 🗂️ Project Structure

```
My_Portfolio/
├── public/
│   ├── assets/
│   │   ├── avatar.jpg                        ← Profile photo
│   │   ├── Bisheka_Weerathunga_CV_Final.pdf  ← Downloadable Resume
│   │   ├── proj1.jpg – proj5.jpg             ← Project images
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── components/
│   │   ├── Background/     ← Particle canvas
│   │   ├── CustomCursor/   ← Magnetic cursor
│   │   ├── Loader/
│   │   └── Navigation/     ← Sticky nav + theme switcher
│   ├── context/
│   │   └── ThemeContext.tsx
│   ├── data/
│   │   └── portfolioData.ts  ← ⭐ All your content lives here
│   ├── sections/
│   │   ├── Hero/
│   │   ├── About/
│   │   ├── Skills/
│   │   ├── Projects/
│   │   ├── Journey/
│   │   ├── Certifications/
│   │   ├── GithubStats/
│   │   ├── Contact/
│   │   └── Footer/
│   ├── App.tsx   ← Blog & Testimonials sections also live here
│   ├── index.css
│   └── main.tsx
├── netlify.toml   ← Netlify deployment config
├── vercel.json    ← Vercel deployment config
└── vite.config.ts
```

---

## ✏️ Updating Your Content

All portfolio data (projects, skills, timeline, certifications, stats) is centralized in one file:

```
src/data/portfolioData.ts
```

Edit that file to update your personal info, add new projects, update certifications, etc.

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| React | 19 | UI Framework |
| TypeScript | 6 | Type Safety |
| Vite | 8 | Build Tool |
| Tailwind CSS | 4 | Styling |
| Lucide React | Latest | Icons |
| Framer Motion | 12 | (Available, not yet used) |

---

## 📬 Contact Form

The contact form uses the `mailto:` protocol — when submitted, it opens the user's default email client with the message pre-filled. No backend required.

To upgrade to a backend form service, replace the `handleSubmit` function in `src/sections/Contact/Contact.tsx` with a Formspree or EmailJS integration.

---

© 2026 Bisheka Amindri Weerathunga
