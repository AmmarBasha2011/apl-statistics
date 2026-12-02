# مكتبة statistics للغة APL

كلمات عربية إضافية للغة APL (statistics).

## التثبيت

```
عمار مكتبة تحميل statistics
```

أو من داخل مشروعك:

```apl
استورد statistics
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `متوسط` | `statistics.mean` | دالة |
| `وسيط` | `statistics.median` | دالة |
| `منوال` | `statistics.mode` | دالة |
| `متوسط_توافقي` | `statistics.harmonic_mean` | دالة |
| `متوسط_هندسي` | `statistics.geometric_mean` | دالة |
| `وسيط_منخفض` | `statistics.median_low` | دالة |
| `وسيط_مرتفع` | `statistics.median_high` | دالة |
| `وسيط_مجمع` | `statistics.median_grouped` | دالة |
| `تباين` | `statistics.variance` | دالة |
| `تباين_مجتمع` | `statistics.pvariance` | دالة |
| `انحراف_معياري` | `statistics.stdev` | دالة |
| `انحراف_معياري_مجتمع` | `statistics.pstdev` | دالة |
| `نطاق_إحصاء` | `range` | دالة |
| `ارتباط` | `statistics.correlation` | دالة |
| `ميل` | `statistics.linear_regression` | دالة |
| `متوسط_حسابي` | `statistics.mean` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `statistics_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
