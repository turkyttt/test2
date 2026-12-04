# الصندوق التعاوني: GitHub Pages + Supabase

نسخة أولية عربية مبنية بـ React + TypeScript + Vite، مع Supabase Auth/PostgreSQL/RLS/Storage.

## التشغيل المحلي
1. انسخ `.env.example` إلى `.env.local` وأدخل Project URL وPublishable Key.
2. نفذ: `npm install` ثم `npm run dev`.

## إعداد Supabase
1. أنشئ مشروعاً جديداً.
2. افتح SQL Editor وشغّل `supabase/schema.sql` كاملاً.
3. من Authentication > URL Configuration أضف رابط GitHub Pages مثل `https://USERNAME.github.io/family-fund/`.
4. أنشئ أول مستخدم من Authentication > Users.
5. بعد إنشائه غيّر دوره عبر SQL: `update public.profiles set role='admin', status='active', full_name='مدير النظام' where id='USER_UUID';`

## إعداد GitHub Pages
1. أنشئ مستودعاً باسم `family-fund` وارفع الملفات.
2. Settings > Secrets and variables > Actions: أضف `VITE_SUPABASE_URL` و`VITE_SUPABASE_PUBLISHABLE_KEY`.
3. Settings > Pages > Source اختر GitHub Actions.
4. إذا غيّرت اسم المستودع عدّل `base` في `vite.config.ts`.
5. ادفع إلى فرع `main`، وسيتم البناء والنشر تلقائياً.

## الأمان
- لا تستخدم Service Role Key في الواجهة أو GitHub Secrets الممررة إلى Vite.
- Publishable Key ظاهر للمستخدم وهذا طبيعي، والحماية الفعلية عبر RLS.
- bucket المستندات خاص.
- قبل الإنتاج، اختبر سياسات كل دور وأضف تدقيقاً كاملاً للعمليات المالية.

## ما تم إنجازه
- تسجيل دخول Supabase.
- لوحة عربية متجاوبة.
- أدوار member/supervisor/admin.
- جداول الأعضاء والقروض والدفعات والمستندات والتدقيق.
- RLS أولي.
- Storage خاص.
- GitHub Actions للنشر.
