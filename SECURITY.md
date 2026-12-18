# Security policy | سياسة الأمان

The current HR source is a development prototype. Do not deploy a public instance or process real employee, attendance, compensation, document or biometric data until a complete security review and integration testing are finished.

## Responsible disclosure

Use GitHub private vulnerability reporting if the owner has enabled it; otherwise contact the owner privately. Never include employee records, credentials, access tokens, server details, production paths, or exploit instructions in a public issue. Use a synthetic reproduction and redact logs.

## Operator checklist

- Require HTTPS, a dedicated least-privilege database identity and private deployment configuration.
- Enforce authentication, authorization, CSRF, prepared queries, input validation and session protection consistently.
- Store employee files outside public access, check MIME/type and size, and prevent execution of uploads.
- Restrict setup and import scripts and avoid real data in CI; verify backups and audit access.

هذا المشروع نسخة تطوير تحتاج تحصينًا واختبارًا قبل تشغيله. أبلغ عن الثغرات عبر قناة خاصة، ولا تنشر بيانات الموظفين أو المرتبات أو ملفات الدخول أو تفاصيل استغلال المشكلة. استخدم بيانات اختبار ووثّق الأثر بصورة آمنة.
