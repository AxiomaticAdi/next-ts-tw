# new-project-template

Scaffold a new Next.js project. Prompt for project name first, then follow these steps.

---

## 1. Scaffold

Create a new Next.js project with: App Router, Turbopack, TypeScript, Tailwind CSS, ESLint.

## 2. Prettier

Add prettier for formatting, set up a blank config file so defaults are used

## 3. shadcn/ui

Install shadcn, use defaults or your judgement. Then add the `button` component.

## 4. `.gitignore`

Add or replace with:

```
# dependencies
/node_modules

# next.js
/.next/
/out/

# production
/build

# misc
.DS_Store
*.pem

# debug
npm-debug.log*

# env files
.env*

# vercel
.vercel

# typescript
*.tsbuildinfo
next-env.d.ts
```

## 5. `package.json` scripts

Add or overwrite:

```json
"lint":    "eslint . --fix",
"format":  "prettier . --write",
"fix-all": "eslint . --fix && prettier . --write"
```

## 6. Verify

Run `npm run build`, `npm run fix-all` — all must exit clean. Fix any errors before finishing.
