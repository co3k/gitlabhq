# Next.js Props Injection Audit Report

**Date:** 2026-02-14
**Scope:** gitlabhq repository — `getServerSideProps` / `getInitialProps` props contamination

---

## Executive Summary

**Result: No vulnerabilities found.**

This repository (gitlabhq) is a Ruby on Rails + Vue.js application. It does **not** contain any Next.js application code that runs as part of GitLab itself. The only Next.js-related artifact is a bundled project template for end users.

---

## Detailed Findings

### 1. Search for `getServerSideProps` / `getInitialProps`

| Pattern | Files Found |
|---|---|
| `getServerSideProps` | 0 |
| `getInitialProps` | 0 |
| `getStaticProps` | 0 |
| `_app.tsx` / `_app.jsx` / `_app.js` | 0 |
| `pages/` directory (Next.js routing) | 0 |
| `next.config.js` / `next.config.mjs` (in source) | 0 |

**No Next.js Pages Router patterns exist anywhere in the codebase.**

### 2. Next.js Project Template (`vendor/project_templates/nextjs.tar.gz`)

GitLab ships a Next.js starter template that users can select when creating a new project. This template was extracted and analyzed:

- **Next.js version:** 15.3.0
- **Router:** App Router (`app/` directory), **not** Pages Router (`pages/`)
- **Rendering mode:** `output: 'export'` (fully static HTML export — no SSR at all)
- **Key files:**
  - `app/page.tsx` — Static React component, no data fetching
  - `app/layout.tsx` — Standard layout with typed `children: React.ReactNode` prop
  - `next.config.mjs` — Static export only

Since this template uses the **App Router** with **static export**:

- There is no `getServerSideProps`, `getInitialProps`, or `getStaticProps`
- There is no `_app.tsx` and no `pageProps` spread pattern
- There is no server-side rendering, so `context.query` is never accessible
- There is no mechanism for URL parameter injection into component props

### 3. Injection Vector Analysis

The specific attack pattern requires:

```
1. getServerSideProps reads context.query (attacker-controlled)
     ↓
2. Returns unsanitized query params as props: { props: { ...context.query } }
     ↓
3. _app.tsx spreads pageProps: <Component {...pageProps} />
     ↓
4. Attacker injects dangerouslySetInnerHTML, className, style, etc.
```

**None of these steps are possible in this codebase:**

- Step 1: No `getServerSideProps` exists → `context.query` is never read
- Step 2: No props are returned from server-side data fetching
- Step 3: No `_app.tsx` exists; the App Router uses `layout.tsx` with typed `children` prop
- Step 4: No injection vector exists

### 4. Additional Checks

| Check | Result |
|---|---|
| `dangerouslySetInnerHTML` in template | Not used |
| Spread of unknown props (`{...props}`) | Not present |
| External API data passed as props | Not present |
| Dynamic route parameters in props | Not present |

---

## Scope Limitations

- This audit covers only the code within the `gitlabhq` repository itself
- The external template repository at `https://gitlab.com/pages/nextjs` was **not** audited (out of scope)
- User-created projects based on this template may introduce vulnerabilities — this is outside GitLab's control

---

## Conclusion

The gitlabhq repository has **zero exposure** to Next.js props injection attacks. The bundled Next.js project template uses the App Router with static export, which architecturally eliminates the entire class of `getServerSideProps` / `getInitialProps` props contamination vulnerabilities.
