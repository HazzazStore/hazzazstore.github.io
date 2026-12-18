# Hazzaz Store PS4 Multi-Firmware Host

واجهة Hazzaz Store العربية لتشغيل GoldHEN مع اختيار المحرك المناسب تلقائيًا ودعم التخزين دون اتصال.

## الإصدارات المدعومة

- 7.00–8.52
- 9.00–9.60
- 10.00–11.02
- 11.50–12.02
- 12.50–13.00
- 13.02–13.52
- 14.00 عبر Afterglow Web
- 14.02 عبر WebKitty / Afterglow مع GoldHEN v2.4b18.14

## المصدر

تعتمد ملفات التشغيل متعددة الإصدارات على مجلد `g2all` من مستودع `gamerhack/gamerhack.github.io` عند المراجعة:

`066f5b456f2fb9da47bfb7f6b9ddc8e599cee30f`

يسجّل تحديث 6 أكتوبر 2026 إصدار GoldHEN `v2.4b18.12`، ويسجّل تحديث 14 نوفمبر 2026 إصدار `v2.4b18.14`.

التعديلات الخاصة بـHazzaz Store محصورة في الواجهة، التوجيه حسب الإصدار، رسائل الحالة، الصور، وملفات التخزين. ملفات المحرك الأصلية محفوظة مع إشعارات ترخيصها.

## Afterglow Web — 2026-11-03

أُضيف المصدر الكامل من [well0nez/afterglow-web](https://github.com/well0nez/afterglow-web) عند المراجعة `acf25a831725f0d44fcb64725d4ce35acbba8f9d` داخل مجلد `afterglow/`، مع ملفات GoldHEN وps4-hen وملفات patchset الأصلية. يوجّه الموقع إصدار 14.00 إلى هذا المجلد؛ وتستمر الإصدارات 7.00–13.52 على المحركات والملفات الثنائية السابقة دون تغيير.

يحتفظ المجلد بترخيص AGPL-3.0-or-later وإشعارات MIT في `LICENSE-raw13g`، مع توثيق المصدر في `README.md` و`TECHNICAL.md`. تعديلات الدمج محصورة في هوية Hazzaz Store، لغة الواجهة، منع التشغيل من أجهزة أو إصدارات غير مدعومة، وملف الكاش. صفحة التشغيل تحتفظ بتحميلها الأصلي دون إضافة صور أو ملفات خارجية أثناء الاستغلال.

Afterglow تجريبي ويدعم 13.52 و14.00 فقط؛ الدعم التلقائي في الصفحة الرئيسية مضاف لإصدار 14.00. لم يُختبر الاستغلال على جهاز PS4 في بيئة التطوير.

## التشغيل التلقائي — 2026-11-14

افتح رابط المتجر من متصفح PS4. يكتشف الموقع الإصدار، ويحفظ ملفاته في الزيارة الأولى، ثم يشغّل GoldHEN تلقائيًا. لا يتطلب المسار الطبيعي الضغط على تثبيت الملفات أو تشغيل GoldHEN أو العودة من صفحة الحفظ. تبقى إعادة المحاولة متاحة عند وجود خطأ.

تنتظر جميع المسارات اكتمال فحص الكاش أو تحديثه. تُحفظ علامة مستقلة لكل مجموعة إصدارات؛ لا يُعتمد على علامة التخزين المشتركة القديمة. عند عدم توفر التخزين المحلي، تُستخدم علامة انتقال في الرابط لمنع تكرار صفحة الحفظ. لا يبدأ التشغيل أثناء تنزيل الملفات، ولا تُعتبر أخطاء الحفظ نجاحًا. عند غياب Application Cache، يُتاح التشغيل المتصل دون ادعاء حفظ الملفات للاستخدام دون اتصال.

مسار 14.02 منفصل داخل `webkitty/`؛ مصدر المحرك عند المراجعة `8c8ee71bc7622dcb80713889029d6a16c8a269ab` من ArabPixel/WebKitty. ملفات المحرك الستة وGoldHEN v2.4b18.14 مطابقة للمصدر. راجع `webkitty/UPSTREAM.json` و`webkitty/README.md` للتوثيق والترخيص وحدود التحقق. ملفات المحركات والحمولات للإصدارات السابقة محفوظة دون تعديل.

التحقق المحلي: `node tools/verify-host.mjs` (دون تشغيل الثغرة أثناء الاختبارات).

## Offline resume correction — 2026-11-14

A failed online manifest check now resumes the existing complete cache when Application Cache returns to IDLE or has an update ready. UNCACHED, incomplete and OBSOLETE states still stop instead of reporting a successful save. Existing firmware cache markers are retained; a failed update does not advance their revision. The exact 14.00 execution URL, including its query string, is explicitly cached so offline navigation does not depend on a previous online execution having saved it as an implicit master entry. Regression checks cover these offline states; physical PS4 offline execution remains unverified here.

## PS4 14.04 — المسار المحمي ذو 8 مراحل — 2026-12-18

رُقّي المسار `1404/` إلى مصدر [azmoe/1404hen-fix](https://github.com/azmoe/1404hen-fix) عند المراجعة `7814c4cd3b0e8d079bf1ba55fb5472fbc1e86faa`. يبدأ بفحص Preflight للقراءة فقط ثم يتابع سبع بوابات تنفيذ، ويعرض تقرير تشخيص عند التوقف. GoldHEN v2.4b19 هو الحمولة الوحيدة في الواجهة.

التعديلات الخاصة بـHazzaz Store محصورة في التصميم الأسود/الأحمر الخفيف للصفحات الثلاث وإعادة توليد ملفي الكاش. ملفات المحرك والمراحل والحمولات مطابقة للمصدر وبصماتها موثقة في `1404/UPSTREAM.json`. النسخة السابقة المبنية على GamerReady محفوظة كاملة في `1404-gamerready/`.

تمت اختبارات توافق الموديلات ومحاكاة Preflight وبنية الكاش محليًا. أكمل GoldHEN v2.4b19 المسار الأساسي على جهاز 14.04 بحسب توثيق المصدر، لكن تحسينات التخطيط الأحدث وميزة Pro DMEM التجريبية لا تُعد ضمانًا لكل جهاز؛ يلزم اختبار جهاز فعلي لكل موديل وإقلاعة.
