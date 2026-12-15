# الإدارة الآمنة — 2.2

صفحة العرض الحالية والباركود وملف data.json لا تتغير. انشر هذا المجلد كـ Cloudflare Worker.

- Workers & Pages > Create application > GitHub > exam-progress-qr
- Worker name: exam-progress-qr-admin
- Production branch: main
- Root directory: secure-worker
- Deploy command: npx wrangler deploy
- Build command: اتركه فارغًا (لا توجد خطوة بناء منفصلة).
- إذا توفرت Build watch paths، اختر secure-worker/** فقط حتى لا يعاد نشر الخادم عند كل تحديث للجدول.
- بعد النشر، Settings > Variables and Secrets: أضف GITHUB_TOKEN و ADMIN_PIN من النوع Secret (متغيرات التشغيل، لا متغيرات البناء).
- GITHUB_TOKEN: رمز Fine-grained مخصص لهذا المستودع فقط بصلاحية Contents Read and write. لا تضعه في المستودع أو المحادثة.
- ADMIN_PIN: رقم جديد من 6 إلى 12 رقمًا، يفضل 8 أو أكثر؛ لا تستخدم 123456 لأنه كان ظاهرًا في النسخة العامة السابقة.
- افتح عنوان workers.dev الناتج واختبر تسجيل الدخول وحفظ تعديل. بعد نجاحه يمكن توجيه زر الإدارة القديم إلى الرابط الجديد. لا يتغير الباركود.

بديل من الكمبيوتر: داخل هذا المجلد نفذ npm install ثم npx wrangler login ثم npx wrangler deploy. نفذ npx wrangler secret put GITHUB_TOKEN ثم npx wrangler secret put ADMIN_PIN وأدخل القيم في الطرفية عند الطلب.

الملفات مهيأة للنشر ولم تختبر على حساب Cloudflare حي بعد.
