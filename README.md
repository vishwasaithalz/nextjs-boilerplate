<!-- VISHWAS.EXE UNIFIED THEME START -->
<p align="center"><a href="https://github.com/vishwasaithalz/nextjs-boilerplate"><img src="https://raw.githubusercontent.com/vishwasaithalz/vishwasaithalz/main/assets/brand/vishwas-exe-nextjs-boilerplate.svg" width="100%" alt="VISHWAS.EXE uniform retro GitHub interface for Next.js Boilerplate, created by Vishwas Aithal" /></a></p>
<p align="center"><strong>VISHWAS.EXE / Next.js Boilerplate</strong><br/>Modern web starter and technical foundation<br/><sub>Designed and built by <strong>Vishwas Aithal</strong> · Same computer universe, its own personality</sub></p>
<p align="center"><a href="#-stack"><strong>🧱 STACK</strong></a> &nbsp;·&nbsp; <a href="#-setup"><strong>⚡ SETUP</strong></a> &nbsp;·&nbsp; <a href="https://github.com/vishwasaithalz/nextjs-boilerplate"><strong>📁 SOURCE</strong></a></p>

<details>
<summary><strong>🎞 Open legacy project visuals and original navigation</strong></summary>

<p align="center"><img src="assets/nextjs-hero.svg" alt="Next.js Starter custom project artwork" width="100%" /></p>

</details>

<p align="center">
  <a href="https://github.com/vishwasaithalz/nextjs-boilerplate/actions/workflows/tests.yml"><img src="https://github.com/vishwasaithalz/nextjs-boilerplate/actions/workflows/tests.yml/badge.svg" alt="Next.js starter checks" /></a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=111827" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
</p>

<p align="center"><strong>A deliberately minimal foundation for the next web application.</strong></p>

<p align="center"><a href="#-stack">Stack</a> · <a href="#-setup">Setup</a> · <a href="#-quality-checks">Quality checks</a> · <a href="#-before-production">Production checklist</a></p>

## 🧱 Stack

- Next.js 16 with the App Router.
- React 19.
- TypeScript.
- Tailwind CSS 4.
- ESLint 9.

## ⚡ Setup

**Requirements:** Node.js 20.9 or newer and npm.

```powershell
git clone https://github.com/vishwasaithalz/nextjs-boilerplate.git
cd nextjs-boilerplate
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## 🧪 Quality checks

```powershell
npm run lint
npm run build
```

## 🗂️ Project structure

```text
app/
  globals.css   Global styles and Tailwind import
  layout.tsx    Root layout and metadata
  page.tsx      Starter landing page
public/         Static assets
```

## 🔐 Before production

- Replace starter content and metadata with product-specific information.
- Validate server-side environment variables.
- Never expose secrets through `NEXT_PUBLIC_*` variables.
- Keep `.env.local` out of version control.
- Add authentication, authorisation, and tests when the application requires them.
- Review security headers, accessibility, performance, and deployment settings.

## 🗺️ Roadmap

- [ ] Add a small accessible component example.
- [ ] Document environment configuration.
- [ ] Add a minimal page and API test strategy.
- [ ] Keep the starter lean; add dependencies only when needed.

## 📚 References

- [Next.js documentation](https://nextjs.org/docs)
- [TypeScript documentation](https://www.typescriptlang.org/docs/)
- [Tailwind CSS documentation](https://tailwindcss.com/docs)

<p align="center"><sub>Start clean. Add only what the product needs.</sub></p>
