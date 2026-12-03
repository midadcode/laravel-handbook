# laravel-handbook

A production checklist for Laravel, in English and Arabic. Every rule has a stable ID (`MD-001`) and a short page: what is wrong, why it matters, how to fix it, and when the check can be wrong.

The same IDs are checked by [midad-doctor](https://github.com/midadcode/midad-doctor), a command-line scanner for Laravel projects. You can read the handbook without it.

[العربية أدناه](#بالعربية)

## Rules

| ID | Severity | Rule |
| --- | --- | --- |
| [MD-001](rules/en/MD-001.md) | High | APP_DEBUG is enabled in a production configuration |
| [MD-002](rules/en/MD-002.md) | High | .env is committed or not ignored by git |
| [MD-003](rules/en/MD-003.md) | Medium | APP_KEY is committed to the repository |
| [MD-004](rules/en/MD-004.md) | High | phpMyAdmin is published on all network interfaces |
| [MD-005](rules/en/MD-005.md) | High | Redis is published on all interfaces or has no password |
| [MD-006](rules/en/MD-006.md) | Medium | The database root and application passwords are the same or empty |
| [MD-007](rules/en/MD-007.md) | Medium (High with credentials) | CORS allows every origin |
| [MD-008](rules/en/MD-008.md) | High | CSRF protection is switched off for every route |
| [MD-009](rules/en/MD-009.md) | Medium | A required package is pinned to a development branch |
| [MD-010](rules/en/MD-010.md) | Low | No composer audit step found in CI |

Every page is in [`rules/en`](rules/en) and [`rules/ar`](rules/ar). IDs never change and are never reused. A retired rule keeps its page with a note.

## How rules are written

- One problem per rule, with a clear fix.
- Claims about Laravel, Docker or other tools link to or follow their official documentation.
- Each page says what the check can miss and when it can raise a false alarm.
- English and Arabic pages carry the same meaning. Code and technical names stay in English.

## Contributing

Corrections, new rules and better Arabic wording are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Open a pull request, since `main` does not take direct pushes.

## License

[MIT](LICENSE)

---

## بالعربية

قائمة فحص لتجهيز تطبيقات Laravel للإنتاج، بالعربية والإنجليزية. لكل قاعدة رقم ثابت مثل `MD-001` وصفحة قصيرة تشرح المشكلة ولماذا تهم وكيف تُعالج ومتى قد يكون الفحص خاطئاً.

الأرقام نفسها يفحصها [midad-doctor](https://github.com/midadcode/midad-doctor)، وهو أداة سطر أوامر لفحص مشاريع Laravel. ويمكنك قراءة الدليل دون استخدام الأداة.

| الرقم | الخطورة | القاعدة |
| --- | --- | --- |
| [MD-001](rules/ar/MD-001.md) | مرتفعة | تفعيل APP_DEBUG في إعدادات الإنتاج |
| [MD-002](rules/ar/MD-002.md) | مرتفعة | ملف .env مُضاف إلى git أو غير مُتجاهَل |
| [MD-003](rules/ar/MD-003.md) | متوسطة | مفتاح APP_KEY مُضاف إلى المستودع |
| [MD-004](rules/ar/MD-004.md) | مرتفعة | نشر phpMyAdmin على كل واجهات الشبكة |
| [MD-005](rules/ar/MD-005.md) | مرتفعة | نشر Redis على كل الواجهات أو بلا كلمة مرور |
| [MD-006](rules/ar/MD-006.md) | متوسطة | كلمة مرور root وكلمة مرور التطبيق متطابقتان أو فارغة |
| [MD-007](rules/ar/MD-007.md) | متوسطة (مرتفعة مع الاعتماد) | CORS يسمح بكل الأصول |
| [MD-008](rules/ar/MD-008.md) | مرتفعة | إيقاف حماية CSRF لكل المسارات |
| [MD-009](rules/ar/MD-009.md) | متوسطة | حزمة مطلوبة مثبّتة على فرع تطوير |
| [MD-010](rules/ar/MD-010.md) | منخفضة | لا توجد خطوة composer audit في CI |

الأرقام لا تتغير ولا يُعاد استخدامها. والقاعدة التي تُلغى تبقى صفحتها مع ملاحظة.

المساهمات مرحّب بها: تصحيحات وقواعد جديدة وصياغة عربية أفضل. اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) أولاً، وافتح pull request لأن الفرع `main` لا يقبل الدفع المباشر.
