<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->


## הנחיות קבועות וסביבת ענן — אליה שירותי מחשוב (`elia-computing`)

- **שפה וסגנון מול אליה נאמן:** עברית טבעית, פשוטה, קצרה וישירה. הפרד בין **ממצא שאומת עכשיו**, **מידע היסטורי** ו**המלצה**. לפני שינוי עיצוב/UI הצג תצוגה מקדימה לאישור אליה.
- **אבטחה:** אין להדפיס או לשמור מפתחות API/סודות בקוד או בצ'אט. השירותים Cloudflare, Sentry ו־Stripe אינם בשימוש. אין לשלוח הודעות דוא"ל אמיתיות לצורך בדיקת חיבור.
- **יעדי ענן:**
  - **GitHub:** מאגר `elia448811-coder/elia-computing`, ענף ייצור `main`.
  - **Vercel:** צוות `elia448811-coders-projects` (`team_YRFHKCccR8971mxwT6TKBSY6`), פרויקט `elia-computing` (`prj_Q7Xhp5pdDngaHxrK5zMGSWVDpVQH`), דומיין חי `https://elia-computing.vercel.app`.
  - **Firebase:** פרויקט `elia-computing-2026` (אימות, MFA, לקוחות, הצעות מחיר, מסמכים וחתימות).
  - **Resend:** שליחת פניות בטופס קשר (`src/app/api/contact/route.ts`) ופעולות דשבורד.
- **מסלול הקוד:**
  - אתר ציבורי ותוכן: `src/app/page.tsx`, `src/data/brand.ts`, `site.ts`, `services.ts`, `projects.ts`.
  - הצעות מחיר, מסמכים וחתימות: `src/app/quote`, `src/app/dashboard`, `src/lib/quotes.ts`, `src/lib/documents.ts`, `src/lib/document-html.ts`, `src/app/api/sign/`.
  - אימות ו־MFA: `src/lib/auth.ts`, `src/lib/firebase-auth-admin.ts`, `src/app/api/auth/`.
- **שער אימות בענן לפני דחיפה ל־`main`:**
  ```bash
  npm run lint
  npm test
  npm run build
  ```
