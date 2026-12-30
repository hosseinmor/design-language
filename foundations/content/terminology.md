---
id: content.terminology
collection: content
type: content-guideline
title: Product Terminology
summary: Defines the semantic terminology model, the shared base and per-product terminology files, the stable and variable layers, production alignment during transition, audience-aware label rules, and source boundaries for product content.
knowledge_state: unverified
document_maturity: draft
related:
  - content.content-guidelines
  - content.localization
  - content.naming
  - content.pattern.semantic-indicators
topics:
  - terminology
  - ux-writing
  - persian
  - job-post
  - application
  - resume
  - organization
  - ai-content
---

# واژه‌نامهٔ محتوای محصول

این سند قواعد استفاده از واژه‌نامه را برای انسان توضیح می‌دهد. منبع
machine-readable دو بخش دارد:

- [`terminology/shared.yml`](terminology/shared.yml): schema، مدل اختیار و
  قواعد مشترک همهٔ محصول‌ها، و فهرست فایل هر محصول (`products`).
- یک فایل برای هر محصول، مثل [`terminology/jobvision.yml`](terminology/jobvision.yml):
  مدخل‌ها، منابع، تصمیم‌ها و evalهای همان محصول.

محصولی که فایل ندارد لایهٔ واژه‌نامه ندارد و برچسب‌هایش فقط از Product
Knowledge خودش می‌آید. مدخل یک محصول برای محصول دیگر به کار نمی‌رود، حتی اگر
مفهوم هم‌نام باشد؛ copy brief و آدیت هر مورد را فقط با واژه‌نامهٔ محصول خودش
می‌سنجند. فایل Cando در [`terminology/cando.yml`](terminology/cando.yml) قرار
دارد.

## ثابت و متغیر

| لایه | محتوا | مالک | رفتار در طول توسعه |
|---|---|---|---|
| قواعد | قواعد نوشتن، نام‌گذاری ([NAM](naming.md))، policy مشترک | Design Language | ثابت؛ فقط با [فرایند تغییر](../../governance/change-process.md) |
| راهنمای استفاده | برچسب UI هر مخاطب، قاعدهٔ زمینه، واژهٔ ممنوع، تمایز مفهوم‌ها | Design Language، فایل هر محصول | تقریباً ثابت؛ فقط وقتی مفهومی با مفهوم موجود قاطی شود خطی اضافه می‌شود |
| واژگان | مفهوم، معنی، رفتار و برچسب فعلی | Product Knowledge | متغیر؛ با هر انتشار از کد استخراج می‌شود |

مفهوم محصولی تازه به واژه‌نامه اضافه نمی‌شود؛ از PRD و
[قواعد نام‌گذاری](naming.md) به کد و از آنجا به Product Knowledge می‌رسد.
validator این مرز را نگه می‌دارد: مدخل یا به منبع Product Knowledge وصل است
(`source_linked`)، یا مفهوم زبانی مال Design Language است (`not_applicable`).
`needs_product_knowledge_reference` فقط برای فهرست ثابت مدخل‌های قدیمی
(`UNRESOLVED_BASELINE` در validator) مجاز است و این فهرست فقط کوچک می‌شود.

## دورهٔ گذار و هم‌راستایی

هر مدخل `production_alignment` دارد:

| state | معنی | فیلدهای لازم |
|---|---|---|
| `unverified` | برچسب انتخاب‌شده هنوز با پروداکشن مقایسه نشده است | — |
| `differs` | پروداکشن برچسب دیگری نشان می‌دهد و برچسب این فایل هدف دورهٔ گذار است | `production_label` و `evidence` (ID یکی از `sources`) |
| `aligned` | پروداکشن، و در نتیجه Product Knowledge، همان برچسب را دارد | — |

`differs` موقت است: بعد از اصلاح پروداکشن، publish و استخراج Product
Knowledge، مدخل `aligned` می‌شود. بعد از دورهٔ گذار، تغییر برچسب یک تصمیم
محصولی است و مثل مفهوم تازه از PRD و Design Artifact می‌گذرد، نه از این فایل.

## مدل

واژه‌نامه یک فهرست synonym نیست. هر مدخل یا یک مفهوم محصولی است یا یک قرارداد
نام‌گذاری زمینه‌ای که صریحاً به همان مفهوم متصل می‌شود. مدل چهار لایه را از هم
جدا می‌کند:

```text
Product entity or concept reference
→ Meaning, behavior, and lifecycle owned by Product Knowledge
→ Contextual label by audience, surface, or lifecycle owned by Design Language
→ Allowed, avoid, and forbidden language
```

`canonical_internal` نام مرجع ثبت‌شده برای retrieval و تطبیق مفهوم است؛ وجود
آن در این فایل، این ریپو را مالک تعریف یا رفتار محصول نمی‌کند. `preferred`
برچسبی است که باید در یک تجربه یا برای یک مخاطب استفاده شود. این دو لازم نیست
همیشه یکسان باشند.

مثال:

```text
employer_organization
├── canonical_internal: سازمان
├── jobseeker: شرکت
├── employer: سازمان
└── ATS: سازمان
```

## مرجع‌ها و اختیار تصمیم

- Product Knowledge منبع حقیقت معنی، رفتار، lifecycle و نگاشت فنی مفهوم محصول
  است. واژه‌نامهٔ داخلی فقط یک reference به آن منبع است.
- تصمیم‌های Design Language، label مناسب مخاطب و سطح و رابطهٔ زبانی اصطلاحات را
  تعیین می‌کنند.
- نام کلاس، دیتابیس، enum یا سرویس به‌تنهایی مجوز ورود یک اصطلاح به UI نیست.
- تعارض حل‌نشده باید با `status: needs_decision` و یک مورد در `decision_queue`
  باقی بماند؛ AI نباید خودش آن را قطعی کند.
- تصمیم بسته‌شده باید از صف خارج و با تاریخ، نتیجه و دلیل در `decision_log`
  ثبت شود تا تغییر label بدون سابقه و منطق تصمیم باقی نماند.


## مدل اختیار و وضعیت مهاجرت

هر مدخل یک `authority` دارد:

- `meaning_owner: product_knowledge`: معنی و رفتار یک مفهوم محصولی خارج از این
  ریپو مالک دارد.
- `meaning_owner: design_language`: خود مفهوم یک taxonomy یا قرارداد ارتباطی
  است، نه entity یا رفتار محصول.
- `language_owner: design_language`: label، منع synonym و قواعد استفاده اینجا
  نگهداری می‌شوند.
- `product_source`: منبع Product Knowledge، یا `unresolved` / `not_applicable`.
- `migration_state: source_linked`: منبع محصولی معتبر به مدخل وصل است.
- `migration_state: needs_product_knowledge_reference`: مفهوم محصولی هنوز منبع
  دقیق ندارد و نباید مبنای ادعای تازه دربارهٔ رفتار محصول باشد.
- `migration_state: not_applicable`: مفهوم زبانی است و به Product Knowledge
  نیاز ندارد.

`definition.source` و `code_bindings` فعلی snapshot ارجاعی برای retrieval و
مهاجرت‌اند؛ canonical product truth نیستند. تا وقتی صفحه یا شناسهٔ دقیق منبع
محصولی ثبت نشده، این داده‌ها نباید برای ساختن lifecycle، permission، validation
یا رفتار جدید استفاده شوند.

در بازبینی 2026-10-22، ۶۷ مدخل به منبع محصولی وصل شدند، ۴ قرارداد ارتباطی
مالک Design Language تشخیص داده شدند و ۴ مفهوم محصولی unresolved ماندند:

- Design Language: `job_position`، `job_opportunity`، `ai_feature_family` و
  `ai_assistant`؛
- unresolved: `recruitment`، `hiring`، `ats_candidate` و
  `hiring_request`.

با تصمیم مالک محصول، `job_post` و `job_position` دو entity مستقل نیستند.
`job_position` قرارداد برچسب‌گذاری زمینه‌ای همان JobPost است. نتیجه و منطق
انتخاب برچسب‌ها در `DEC-007` ثبت شده است.

## شدت واژه‌ها

| سطح | معنی | نتیجه در ارزیابی |
|---|---|---|
| `preferred` | انتخاب اول در scope مشخص | بدون خطا |
| `allowed` | قابل استفاده ولی نه انتخاب اول | بدون خطا یا پیشنهاد بهبود |
| `avoid` | فقط با دلیل معتبر استفاده شود | non-blocking |
| `forbidden` | در scope مشخص استفاده نشود | blocking |

`forbidden` ممنوعیت مطلق یک عبارت نیست. هر مورد آن سه فیلد دارد:

| فیلد | مقدارها | معنی |
|---|---|---|
| `label` | متن | عبارتی که نباید برای این concept به کار رود |
| `scope` | `concept`، `entity_label`، `feature_name` | ممنوعیت فقط در همین نقش معتبر است؛ مثلاً «ارسال رزومه» به‌عنوان نام عمل مجاز است ولی نام موجودیت نیست |
| `source` | `design_language`، `product_knowledge_snapshot` | تصمیم Design Language است یا snapshot از Product Knowledge |

برای مثال «فرصت شغلی» واژه‌ای معتبر است، اما در اشاره به وضعیت انتشار یا
metadata یک JobPost جایگزین دقیق «آگهی شغلی» نیست.

مالک برچسب کاربرپسند Design Language است. اگر snapshot منبع محصولی برچسبی را
ممنوع کند که Design Language آن را در `preferred`، `contextual_labels` یا
`allowed` انتخاب کرده، انتخاب Design Language معتبر است. validator این تعارض‌ها
را گزارش می‌کند تا به‌عنوان درخواست اصلاح به مالک Product Knowledge برسند.
ممنوعیتی با `source: design_language` نمی‌تواند با برچسب انتخاب‌شدهٔ همان مدخل
تعارض داشته باشد.

### برچسب‌های قدیمی

`legacy_labels` برچسب‌هایی را نگه می‌دارد که هنوز در محصول دیده می‌شوند ولی جای
خود را به برچسب مصوب داده‌اند. هر مورد یک `label` و در صورت نیاز `note` دارد.
AI در محتوای تازه از آن‌ها استفاده نمی‌کند و در آدیت آن‌ها را به برچسب مصوب
نگاشت می‌کند. فهرست صفحه‌ها یا وضعیت مهاجرت در این فایل نگهداری نمی‌شود.

### ارجاع به مفهوم‌های بدون مدخل

هر هدف در `relations` باید یا مدخل داشته باشد یا در `unregistered_concepts`
ثبت شود. این فهرست مفهوم‌هایی را نشان می‌دهد که هنوز باید بررسی و در صورت نیاز
اضافه شوند.

### مفهوم تازه

مفهومی که نه در Product Knowledge هست و نه در این واژه‌نامه، این‌جا مدخل
نمی‌گیرد. نامش طبق [قواعد نام‌گذاری](naming.md) انتخاب و در PRD یا Design
Artifact ثبت می‌شود و بعد از publish از طریق استخراج Product Knowledge وارد آن
می‌شود.

### کلیدهای مجاز

مجموعهٔ کلیدهای هر مدخل، contextهای `preferred` و نوع relationها بسته است و در
`tooling/validators/check_content_terminology.py` تعریف می‌شود. کلید تازه فقط با
به‌روزکردن همین سند و validator اضافه شود. ترتیب اولویت قواعد در
`product-voice.yml` تعریف می‌شود و این فایل فقط به آن ارجاع می‌دهد.

## تصمیم‌های تثبیت‌شدهٔ اصلی جاب‌ویژن

### آگهی، موقعیت و فرصت

«آگهی شغلی» و «موقعیت شغلی» دو entity نیستند؛ دو برچسب برای یک JobPost هستند.
انتخاب واژه از زاویهٔ ارائه و مرحلهٔ lifecycle می‌آید:

- **آگهی شغلی / آگهی**: هنگام ثبت، ساخت، ویرایش، انتشار، توقف، انقضا، وضعیت،
  شناسه، تاریخ انتشار، سهمیه و metadata؛ «آگهی» صورت کوتاه در پنل کارفرما و
  ادمین است.
- **موقعیت شغلی**: وقتی همان موجودیت به‌عنوان نقش قابل بررسی ارائه می‌شود؛
  شرح مسئولیت‌ها و شرایط، تناسب، ارسال درخواست و تصمیم‌های جذب دربارهٔ نقش.
- **فرصت شغلی**: عبارت عمومی discovery، recommendation و marketing؛ نه نام
  دقیق entity برای وضعیت یا metadata.

پس «شرکت برای یک موقعیت شغلی آگهی ثبت می‌کند» درست است، اما این جمله دو
موجودیت محصولی مستقل نمی‌سازد. در UI باید نزدیک‌ترین برچسب به کار فعلی کاربر
انتخاب شود.

### جذب و استخدام

- **جذب**: فرایند پیدا کردن، بررسی و پیش‌بردن افراد.
- **استخدام**: تصمیم یا نتیجهٔ ورود فرد به رابطهٔ استخدامی.

این دو synonym نیستند. «فرایند استخدام» در زبان عمومی ممکن است درست باشد، اما
نام canonical چرخهٔ recruitment در سیستم «جذب» است.

### شرکت، سازمان و کارفرما

- **سازمان**: نام entity در محصولات کارفرمایی، ATS، دانش محصول و کد.
- **شرکت**: label ترجیحی همان entity در تجربهٔ روزمرهٔ کارجو.
- **کارفرما**: actor یا نقش انسانی؛ نه نام entity سازمان.

### کارجو و کاندیدا در ATS

«کارجو» برای کاربر ثبت‌نام‌شده یا فردی که در جاب‌ویژن به دنبال شغل است تثبیت
شده است. «کاندیدا» فردی است که در ATS برای یک یا چند موقعیت شغلی بررسی می‌شود؛
چه خودش درخواست شغلی فرستاده باشد و چه recruiter او را مستقیماً اضافه کرده
باشد. بنابراین «متقاضی» و «کارجو» جایگزین عمومی `ats_candidate` نیستند.

### اطلاعات رسمی سازمان

«اطلاعات رسمی سازمان» concept واحدی برای داده‌های هویت فاکتوری سازمان است.
در context پرداخت و فاکتور می‌توان برچسب کوتاه «اطلاعات رسمی» را به کار برد؛
این کوتاه‌سازی concept جداگانه‌ای ایجاد نمی‌کند.

### درخواست شغلی و درخواست جذب

- **درخواست شغلی**: ارتباط کارجو با یک آگهی مشخص.
- **ارسال رزومه**: نام action؛ نه نام entity.
- **درخواست جذب**: درخواست داخلی سازمان برای آغاز یا پیش‌برد جذب.
- «درخواست» به‌تنهایی فقط در سطحی مجاز است که context آن را کاملاً روشن کند.

### رزومه و نسخه‌های زبانی

- **رزومه**: مفهوم واحد اطلاعات حرفه‌ای کارجو.
- **رزومهٔ فارسی / رزومهٔ انگلیسی**: نسخه‌های زبانی همان رزومه؛ نه دو رزومهٔ
  مستقل در مدل محتوایی.
- **رزومهٔ شخصی**: فایل جداگانه‌ای که کارجو بارگذاری می‌کند؛ نه نسخهٔ زبانی
  رزومهٔ ساختاریافته.
- **اسنپشات رزومه**: بازنمایی منجمدشده هنگام ارسال درخواست شغلی؛ نه رزومهٔ
  قابل ویرایش فعلی.

این قاعده دربارهٔ نام‌گذاری و مدل محتوایی است و دربارهٔ تعداد رکوردهای دیتابیس
یا پیاده‌سازی فنی ادعا نمی‌کند. درصد تکمیل برای نسخهٔ فارسی و انگلیسی می‌تواند
جدا محاسبه شود، بدون اینکه تعداد رزومه‌های کارجو دو در نظر گرفته شود.

### هوش مصنوعی و دستیارها

- **هوش مصنوعی**: فناوری.
- **قابلیت‌های هوشمند**: خانوادهٔ قابلیت‌های تقویت‌شده با AI.
- **دستیار هوشمند**: persona یا تجربه‌ای با تعامل مستقل و رفتار دستیارگونه.
- **دستیار هوشمند رزومه**: نمونهٔ محصولی تأییدشده برای ارزیابی و بهبود رزومه.
- **دستیار کارفرما**: automation مشخص یادآوری و رد خودکار درخواست‌ها؛ نام آن
  به‌تنهایی اثبات نمی‌کند که از هوش مصنوعی استفاده می‌کند.
- **ابزار غربالگری بیرونی**: integration داخلی با نام و وضعیت نامطمئن؛ نباید
  به‌عنوان نام محصول یا دستیار کاربر-facing نمایش داده شود.

هر قابلیت مبتنی بر AI «دستیار» نیست. محاسبه امتیاز، پیشنهاد، matching یا اجرای
خودکار فقط وقتی باید با واژهٔ «دستیار هوشمند» معرفی شود که تجربه هویت و رفتار
دستیارگونه داشته باشد.

## اصطلاحات داخلی

مدخل‌هایی با visibility برابر `code_only` یا `internal` نباید مستقیماً وارد UI
عمومی شوند. نمونه‌ها:

- `gateway`
- پایپ‌لاین
- راند فعال‌سازی
- سطح قیمت‌گذاری
- رابط سیستمی
- صف رد غیرفعال
- نام adapterها، enumها، دیتابیس‌ها و فیلدها

اگر توضیح این مفهوم برای کاربر لازم است، از `user_facing_explanation` یا یک
عبارت outcome-based استفاده شود.

## وضعیت‌ها

- `stable`: تصمیم زبانی و label در Design Language تثبیت شده است؛ این وضعیت
  اعتبار مستقل product truth را نشان نمی‌دهد.
- `draft`: تصمیم زبانی هنوز مرور محتوایی کامل نشده است.
- `needs_decision`: یک تصمیم انسانی دربارهٔ زبان یا یک product source لازم است.

فهرست تصمیم‌های باز در `decision_queue` فایل machine-readable نگهداری می‌شود.

## استفاده توسط AI

برای تولید یا بررسی محتوا:

1. concept موردنظر را پیدا کن؛ از تطبیق صرف رشته استفاده نکن.
2. `authority.meaning_owner` و `migration_state` را بررسی کن؛ اگر مفهوم محصولی
   source حل‌شده ندارد از definition برای ادعای رفتار محصول استفاده نکن.
3. `visibility` و دامنهٔ surface را بررسی کن.
4. اگر `contextual_labels` یا `relations.same_entity_as` وجود دارد، مرحلهٔ
   lifecycle و زاویهٔ ارائه را تعیین کن؛ سپس label را انتخاب کن.
5. در نبود قاعدهٔ زمینه‌ای، label همان مخاطب را از `preferred` انتخاب کن.

وقتی label یک وضعیت، ویژگی یا سیگنال محاسبه‌شده را نشان می‌دهد، پیش از انتخاب
آن از [قرارداد نشانگرهای معنایی](patterns/semantic-indicators.md) استفاده کن.
ظاهر Tag یا Badge مفهوم را تعیین نمی‌کند؛ Concept ID و Product Knowledge باید
پیش از بازنویسی معنایی resolve شده باشند.
6. `relations.distinct_from` و `forbidden` را با توجه به `scope` بررسی کن؛ از
   `legacy_labels` در محتوای تازه استفاده نکن.
7. در وضعیت `needs_decision` ادعای قطعی نساز.
8. بعد از terminology، قواعد pattern و component مرتبط را اعمال کن.

## اعتبارسنجی

```bash
python tooling/validators/check_content_terminology.py
```

این بررسی ساختار فایل، یکتایی شناسه‌ها، statusها، ارجاع‌های evidence،
`decision_queue`، سازگاری `authority` هر مدخل با نقش منبع Product Knowledge،
کلیدهای مجاز، شکل `forbidden` و `legacy_labels`، اهداف `relations` و ثبت هر
مدخل `needs_decision` در `decision_queue` را کنترل می‌کند.
