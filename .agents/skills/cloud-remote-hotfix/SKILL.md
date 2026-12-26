---
name: cloud-remote-hotfix
description: נוהל תיקון, בדיקה ופריסה מרחוק בענן עבור אליה שירותי מחשוב (elia-computing) בזמן שהמחשב המקומי של אליה מכובה.
---
# נוהל תיקון מרחוק בענן — `elia-computing`

1. **סנכרון והתקנה:**
   - `git fetch origin && git status -sb`
   - `npm ci`
2. **אימות חובה לפני דחיפה:**
   ```bash
   npm run lint
   npm test
   npm run build
   ```
   (בדוק מצב כהה בטפסים ובתצוגת מסמך להדפסה אם נגעת ב־CSS, והשתמש במסמכי בדיקה סינתטיים בלבד).
3. **דחיפה ואימות פריסת Vercel:**
   - דחוף לענף משימה + PR או ל־`main` בתיקון חי מאושר.
   - אמת ש־CI ב־GitHub Actions עבר בירוק ושפריסת Vercel בפרויקט `elia-computing` הגיעה למצב `READY` בכתובת `https://elia-computing.vercel.app`.
