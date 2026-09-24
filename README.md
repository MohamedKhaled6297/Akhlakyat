# 🌿 مشروع أخلاقيات

منظومة إلكترونية متكاملة لإدارة **مشروع أخلاقيات**، بداية من تسجيل المتطوعين والدخول بحساب Google، مرورًا بتسجيل مشاركات المتسابقين وحفلات التكريم، وحتى متابعة النتائج والنقاط والتقييمات من خلال تقارير تفاعلية وDashboard عامة.

تم تطوير النظام باستخدام **Google Apps Script + Google Sheets + Google Drive + GitHub Pages** مع الاهتمام بالأداء، حماية البيانات، سهولة الاستخدام، ودعم كامل للغة العربية والموبايل.

---

## 🎯 أهداف المشروع

يهدف النظام إلى:

- توحيد عملية تسجيل المتطوعين.
- تسجيل وتوثيق مشاركات المتسابقين.
- تسجيل حفلات التكريم والمرفقات الخاصة بها.
- متابعة نقاط ونتائج المتسابقين.
- عرض تقييمات الفرق والتكريمات.
- توفير Dashboard عامة لمتابعة إنجازات المشروع.
- تقليل الإدخال اليدوي والأخطاء.
- الحفاظ على خصوصية الصور والفيديوهات والبيانات الشخصية.
- توفير أدوات مساعدة للإدارة والمتطوعين.
- دعم الإشعارات والرسائل الخاصة بأعياد الميلاد.

---

# 🏗️ مكونات النظام

يتكون مشروع أخلاقيات حاليًا من عدة أجزاء مترابطة:

```mermaid
flowchart TD

    A[المستخدم] --> B[GitHub Pages Dashboard]
    A --> C[Google Apps Script Web App]

    C --> D[Google OAuth]
    C --> E[Google Sheets]
    C --> F[Google Drive]

    E --> G[REGISTER]
    E --> H[TRANSACTION]
    E --> I[HONORING]
    E --> J[SYSTEM_SETTINGS]

    C --> K[تقارير المسابقة والتقييمات]
    K --> L[Cache & Sync]

    M[Source Sheet onEdit] --> L

    N[Birthday Automation] --> G
    N --> O[Email Notifications]

    C --> P[Public Dashboard API]
    P --> B
```

---

# ✨ أهم خصائص النظام

## 🔐 1. تسجيل الدخول وإدارة المستخدمين

يستخدم النظام **Google OAuth 2.0** لتسجيل الدخول والتحقق من هوية المستخدم.

يدعم النظام:

- تسجيل الدخول باستخدام حساب Google.
- قراءة الاسم والبريد والصورة من Google.
- تسجيل المستخدم لأول مرة داخل `REGISTER`.
- إنشاء `User ID` متسلسل مثل:

```text
USR000001
USR000002
USR000003
```

- منع تكرار رقم الهاتف.
- التحقق من صحة البيانات قبل التسجيل.
- دعم حالة الحساب:

```text
ACTIVE
INACTIVE
```

- تسجيل:

```text
Last Login
Login Status
```

ويتم استخدام `Login Status` لمتابعة حالة وجود المستخدم داخل النظام:

```text
ACTIVE
CLOSED
```

مع Heartbeat دوري من المتصفح لتحديث حالة الجلسة.

---

## 👤 2. تسجيل المتطوعين

عند أول دخول يستطيع المتطوع تسجيل بياناته، مثل:

- الاسم.
- رقم الهاتف.
- تاريخ الميلاد.
- نوع الفريق.
- الفرع.
- النشاط.
- صورة المستخدم.

ويتم ربط البيانات تلقائيًا بحساب Google المستخدم أثناء تسجيل الدخول.

---

# 📝 3. تسجيل المشاركات

يمكن للمتطوع تسجيل مشاركة متسابق من داخل النظام.

تشمل البيانات:

- هل المسابقة ضمن مجموعة أم فردية.
- اسم المتسابق.
- رقم الهاتف.
- تفاصيل المشاركة.
- Screenshot إلزامي لتوثيق المشاركة.
- صورة أو فيديو إضافي اختياري.

يتم إنشاء رقم مسلسل لكل مشاركة:

```text
TRX000001
TRX000002
TRX000003
```

ويتم حفظ الملفات داخل Google Drive في Folder منظم خاص بالمستخدم والمشاركة.

مثال:

```text
Transactions
└── USR000001 - اسم المستخدم
    └── TRX000001
        ├── Screenshot
        └── Optional Media
```

---

# 🏆 4. تسجيل حفلات التكريم

يدعم النظام تسجيل حفلات التكريم من خلال نموذج منفصل.

من أهم البيانات:

- تاريخ الحفلة.
- عدد الأفراد المكرمين.
- الصورة الجماعية.
- تفاصيل الهدايا والتكريم.
- فيديو الحفلة.
- فيديو إضافي للإنجازات أو الأفكار المميزة.

يتم إنشاء رقم مسلسل لكل عملية تكريم:

```text
HON000001
HON000002
HON000003
```

مع تنظيم الملفات داخل Google Drive.

---

# ⏱️ 5. التحكم في مواعيد التسجيل

يمكن فتح أو إغلاق تسجيل:

- المشاركات.
- التكريمات.

بدون تعديل الكود، وذلك من خلال Sheet:

```text
SYSTEM_SETTINGS
```

بالهيكل التالي:

| TYPE | ENABLED | OPEN_FROM | CLOSE_AT | CLOSED_MESSAGE |
|---|---:|---|---|---|
| PARTICIPATION | 1 | تاريخ البداية | تاريخ النهاية | رسالة الإغلاق |
| HONORING | 1 | تاريخ البداية | تاريخ النهاية | رسالة الإغلاق |

القيم المدعومة في `TYPE` هي:

```text
PARTICIPATION
HONORING
```

ويتم التحقق من حالة التسجيل في الواجهة **وفي الـ Backend أيضًا** لمنع تجاوز موعد التسجيل من خلال المتصفح.

---

# 📋 6. مشاركات المتسابقين

يستطيع المستخدم عرض المشاركات التابعة لنطاقه حسب:

- الشهر.
- السنة.
- النشاط.
- الفرع.

وتظهر بيانات مثل:

- تاريخ ووقت المشاركة.
- اسم المتسابق.
- رقم الهاتف.
- تفاصيل المشاركة.
- النقاط.
- البونص.
- حالة التقييم.
- سبب الرفض.
- Screenshot المشاركة.
- ملفات التوثيق.

---

# 🏅 7. إجمالي نقاط المتسابقين

يوفر النظام تقريرًا لتجميع نتائج كل متسابق خلال:

- الثلث.
- السنة.

ويعرض:

- عدد المشاركات.
- المشاركات المقبولة.
- المشاركات غير المقبولة.
- النقاط.
- إجمالي النقاط لكل متسابق.

مع إمكانية **تصدير النتائج إلى Excel**.

---

# 🎊 8. نتيجة تقييم التكريمات

يوجد تقرير مخصص لعرض نتائج تقييم حفلات التكريم، ويشمل:

- بيانات الحفلة.
- الصور.
- الفيديوهات.
- عدد المكرمين.
- البونص.
- نتائج التقييم.
- الملاحظات.

ويتم تحميل الصور والفيديوهات الخاصة عند الحاجة فقط لتحسين سرعة الصفحة.

---

# ⭐ 9. ملاحظات المقيمين

يمكن لكل فريق الاطلاع على تقييم المقيمين الخاص به.

ويشمل:

- متوسط التقييم.
- Rate من 5.
- نقاط القوة.
- نقاط الضعف.
- مقترحات التطوير.
- تفاصيل التقييمات المسجلة.

---

# 🏆 10. نتيجتي

قسم **نتيجتي** يعرض النسبة النهائية الخاصة بالفريق خلال الثلث المختار.

ويتم تحديد النتيجة حسب نطاق المستخدم المسجل سواء:

```text
القاهرة والإسكندرية
```

أو:

```text
المحافظات
```

مع عرض النسبة بصورة واضحة داخل واجهة مخصصة.

---

# 📊 Dashboard أخلاقيات

يوجد Dashboard عامة مستضافة على **GitHub Pages** لعرض أهم إحصائيات المشروع.

يمكن اختيار:

```text
الثلث الأول  : يناير - أبريل
الثلث الثاني : مايو - أغسطس
الثلث الثالث : سبتمبر - ديسمبر
```

بالإضافة إلى السنة.

### تشمل الـ Dashboard:

- 👥 إجمالي المتسابقين.
- 📋 إجمالي المشاركات.
- ✅ المشاركات المقبولة.
- ❌ المشاركات غير المقبولة.
- ⏳ المشاركات التي لم يتم تقييمها.
- ⭐ إجمالي النقاط.
- 🎊 عدد حفلات التكريم.
- 🏅 عدد المكرمين.
- 🎁 إجمالي البونص.
- 📊 المشاركات حسب الشهر.
- 🎯 نسبة قبول المشاركات.
- 🏆 أوائل الفرق والمحافظات.
- ⭐ متوسط تقييم المقيمين.
- 🔗 الروابط المهمة.
- 🎥 الفيديوهات التوضيحية.

يوجد أيضًا زر:

```text
تحديث البيانات
```

للحصول على أحدث البيانات مباشرة عند الحاجة.

---

# 🔒 خصوصية الـ Public Dashboard

الـ Dashboard العامة مصممة لعرض **إحصائيات مجمعة فقط**.

الـ API العامة لا تقوم بإرجاع بيانات حساسة مثل:

- أسماء المتسابقين.
- أرقام الهواتف.
- البريد الإلكتروني للمتطوعين.
- Google Drive File IDs.
- Private Media Tokens.

وبذلك يمكن نشر Dashboard على GitHub Pages بدون كشف بيانات المستخدمين.

---

# 🔐 الحماية والأمان

تم تطبيق عدة مستويات من الحماية داخل النظام.

### Google OAuth

بيانات OAuth الحساسة لا يتم وضعها داخل الـ Frontend.

يتم تخزين القيم التالية داخل **Apps Script → Script Properties**:

```text
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
WEB_APP_URL
```

> ⚠️ لا يجب رفع `GOOGLE_CLIENT_SECRET` إلى GitHub تحت أي ظرف.

---

### OAuth State Validation

يتم استخدام OAuth `state` والتحقق منه لمنع طلبات تسجيل الدخول غير الصالحة أو المعاد استخدامها.

---

### Session Validation

كل العمليات الحساسة تعتمد على Session صالحة، ويتم التحقق منها في الـ Backend قبل تنفيذ العملية.

---

### التحكم في حالة الحساب

عمود:

```text
Status
```

مسؤول عن السماح للحساب بالعمل:

```text
ACTIVE / INACTIVE
```

بينما:

```text
Login Status
```

يستخدم فقط لمتابعة حالة وجود المستخدم داخل التطبيق:

```text
ACTIVE / CLOSED
```

---

# 🔍 حماية الملفات من التكرار

يستخدم النظام **SHA-256** للتحقق من محتوى الملفات المرفوعة.

إذا تم رفع نفس الملف مرة أخرى بنفس المحتوى:

```text
Same Bytes
        ↓
Same SHA-256
        ↓
Rejected
```

وبالتالي تغيير اسم الملف فقط لا يسمح بتجاوز الحماية.

يتم الاحتفاظ بفهرس داخلي مخفي:

```text
_FILE_HASH_INDEX
```

يشمل معلومات الملف وHash الخاص به.

---

# 🖼️ حماية الصور والفيديوهات الخاصة

ملفات المسابقة الخاصة لا يتم تحويل صلاحيتها إلى Public.

عند عرض Media خاصة:

1. يتم التأكد من Session المستخدم.
2. يتم التحقق من Signed Token.
3. الـ Token مرتبط بنفس Session.
4. الـ Token له مدة صلاحية محدودة.
5. يتم تحميل الملف عند الحاجة فقط.
6. صلاحيات Google Drive الأصلية لا يتم تغييرها.

وهذا يسمح بعرض الملفات داخل النظام بدون جعلها Public على Drive.

---

# ⚡ الأداء والـ Caching

بسبب زيادة حجم البيانات، يحتوي النظام على أكثر من مستوى لتحسين الأداء.

منها:

- Cache للنتائج المتكررة.
- Persistent Cache داخل Google Sheets.
- Background Refresh.
- Query Registry للبحث المستخدم فعليًا.
- Smart Cache Validation.
- Source change detection.
- Lazy loading للصور والفيديوهات.

يتم تحديث بعض الـ Caches في الخلفية بصورة دورية بدلًا من قراءة آلاف الصفوف مع كل ضغطة.

---

# 🔄 Source Sheet Sync

يوجد Apps Script منفصل مربوط مباشرة بالـ Google Sheet المصدر.

وظيفته متابعة التعديلات المهمة داخل Sheet المسابقة.

عند تعديل أعمدة تؤثر على النتائج مثل:

- Timestamp.
- Activity.
- Branch.
- Contestant Name.
- Phone.
- Evaluation.
- Points.

يتم تحديث Version داخل Sheet مخفية:

```text
_AKHLAQIAT_SYNC
```

وبذلك يستطيع النظام معرفة أن البيانات الأصلية تغيرت وإعادة بناء النتائج المطلوبة.

> مهم: `Sheet_OnEdit.gs` يتم وضعه داخل Apps Script المرتبط بالـ Source Spreadsheet، وليس داخل مشروع أخلاقيات الـ Standalone.

---

# 🎂 نظام أعياد الميلاد

يتضمن المشروع نظامًا منفصلًا لإرسال رسائل أعياد الميلاد.

مصدر البيانات:

```text
REGISTER
```

ويتم التعامل فقط مع المستخدمين:

```text
Status = ACTIVE
```

### النظام يدعم:

- 📅 رسالة شهرية بأعياد ميلاد الشهر.
- 🎉 رسالة شخصية يومية لصاحب عيد الميلاد.
- 🖼️ عرض صورة المستخدم داخل الرسالة.
- ⬇️ إمكانية تنزيل الصورة.
- 📎 إرفاق الصورة في الرسالة الشخصية.
- 📱 تصميم Responsive للموبايل.
- 🛡️ حماية من إرسال نفس رسالة عيد الميلاد لنفس الشخص أكثر من مرة في اليوم.

نظام Birthday يقوم بقراءة بيانات `REGISTER` فقط ولا يقوم بتعديل البيانات الأصلية.

---

# 🧩 الملفات الرئيسية

يفضل الاحتفاظ بأسماء ثابتة للملفات داخل GitHub واستخدام Git Tags / Releases لإدارة الإصدارات بدل إضافة رقم الإصدار إلى اسم كل ملف.

الهيكل المقترح:

```text
Akhlaqiat/
│
├── index.html
│   └── Public GitHub Pages Dashboard
│
├── apps-script/
│   ├── Code.gs
│   │   └── Backend الرئيسي
│   │
│   ├── Index.html
│   │   └── واجهة Web App الرئيسية
│   │
│   ├── Code2.gs
│   │   └── Test Functions
│   │
│   └── Birthday.gs
│       └── Birthday Email Automation
│
├── source-sheet-script/
│   └── Sheet_OnEdit.gs
│       └── Source Sheet Sync
│
└── README.md
```

---

# 🧪 الاختبارات

يوجد ملف منفصل للاختبارات يحتوي على مجموعة من Test Functions للتحقق من أجزاء النظام المختلفة.

أمثلة:

```javascript
testConnection()
testRegistrationStatusV34()
testParticipationRegistrationGuardV34()
testHonoringRegistrationGuardV34()

testDuplicateFileProtectionV41()
testFileHashIndexV41()

testContestantParticipationSource()
testContestantPointTotalsSource()
testHonoringEvaluationSource()
testEvaluatorRatingSource()

testPublicDashboardV32()
testPublicDashboardForceRefreshV33()

testSetupRegisterLoginTrackingV42()
testRegisterLoginTrackingHeadersV42()
```

كما يمكن اختبار Source Sync باستخدام:

```javascript
showAkhlaqiatSyncStatusV39()
```

---

# ⚙️ إعداد Google Apps Script

## 1. إنشاء المشروع

أنشئ Google Apps Script Standalone Project وأضف:

```text
Code.gs
Index.html
Code2.gs
```

ثم أضف نظام Birthday في المشروع المخصص له حسب هيكل المشروع الحالي.

---

## 2. إعداد CONFIG

يجب مراجعة إعدادات `CONFIG` داخل `Code.gs` وتحديد:

```text
Main Spreadsheet
Competition Spreadsheet
Evaluation Spreadsheet
Result Spreadsheet

Users Folder
Transactions Folder
Honoring Folder
```

لا يفضل كتابة بيانات سرية داخل `CONFIG`.

---

## 3. إعداد Script Properties

من:

```text
Project Settings
→ Script Properties
```

أضف:

```text
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
WEB_APP_URL
```

---

## 4. إعداد Google OAuth

من Google Cloud Console:

1. أنشئ OAuth Client.
2. أضف Web Application.
3. استخدم رابط الـ Apps Script Web App كـ Redirect URI.
4. ضع `Client ID` و`Client Secret` في Script Properties.

---

## 5. إعداد SYSTEM_SETTINGS

أنشئ Tab باسم:

```text
SYSTEM_SETTINGS
```

بالعناوين:

```text
TYPE
ENABLED
OPEN_FROM
CLOSE_AT
CLOSED_MESSAGE
```

ثم أضف:

```text
PARTICIPATION
HONORING
```

---

# 🛠️ Initial Setup Functions

بعد تجهيز المشروع، يتم تشغيل وظائف الإعداد المطلوبة مرة واحدة حسب الحاجة.

### Login Tracking

```javascript
setupRegisterLoginTrackingV42()
```

### Duplicate File Protection

```javascript
setupFileDuplicateProtectionV41()
```

وفي حالة وجود ملفات قديمة قبل تفعيل الحماية، يتم تشغيل Migration حتى تنتهي فهرسة الملفات القديمة:

```javascript
migrateExistingUploadHashesV41()
```

### Honoring Module

```javascript
setupHonoringModule()
```

### Contestant Cache

```javascript
setupContestantTotalsFastCache()
```

### Source Sheet Sync

من Apps Script المرتبط بشيت المسابقة:

```javascript
setupAkhlaqiatSheetSyncV39()
```

يتم تشغيلها مرة واحدة فقط لإنشاء:

```text
_AKHLAQIAT_SYNC
```

بعد ذلك يعمل `onEdit` تلقائيًا.

---

# 🌐 GitHub Pages

GitHub Pages يستخدم حاليًا لعرض **Public Dashboard فقط**.

الصفحة تتصل بـ Google Apps Script من خلال Public Dashboard API وتستخدم JSONP لتجنب مشاكل CORS بين GitHub Pages وApps Script.

## إعداد Dashboard

داخل:

```javascript
DASHBOARD_CONFIG
```

يتم تحديد:

```javascript
apiUrl
systemUrl
displayLogoFileId
downloadLogoFileId
links
videos
```

> النسخة الحالية لم تعد تعتمد على `config.js` و`app.js` المنفصلين كما كان موضحًا في الـ README القديم؛ إعدادات Dashboard والـ JavaScript موجودة داخل صفحة Dashboard الحالية.

---

## نشر GitHub Pages

ارفع:

```text
index.html
README.md
```

إلى Repository ثم:

```text
GitHub Repository
→ Settings
→ Pages
→ Build and deployment
→ Deploy from a branch
→ Branch: main
→ Folder: /(root)
→ Save
```

بعد اكتمال النشر يصبح الـ Dashboard متاحًا من رابط GitHub Pages الخاص بالمستودع.

---

# 🔄 تحديث النسخة

عند إجراء تعديل:

```bash
git status
git add .
git commit -m "Update Akhlaqiat system"
git push origin main
```

ويفضل كتابة Commit Message توضح التغيير، مثل:

```text
Add login tracking
Improve contestant reports
Add duplicate upload protection
Improve public dashboard
Update birthday email design
```

---

# 🔑 إدارة البيانات الحساسة

يجب عدم رفع أي من البيانات التالية إلى Public Repository:

```text
Google Client Secret
Access Tokens
Private API Keys
Passwords
Private Credentials
```

ويفضل تخزينها داخل:

```text
Google Apps Script Script Properties
```

مع مراجعة أي Spreadsheet أو Drive Folder IDs قبل جعل Repository عامًا والتأكد من أن صلاحيات الملفات نفسها مناسبة.

---

# 🗃️ إدارة الإصدارات

بدلًا من إنشاء ملفات مثل:

```text
Code_V41.gs
Code_V42.gs
Code_V43.gs
```

يفضل الاحتفاظ بالاسم:

```text
Code.gs
```

واستخدام Git لحفظ تاريخ التعديلات:

```text
Commits
Branches
Tags
Releases
```

مثال Tags:

```text
v1.0.0
v1.1.0
v1.2.0
```

وذلك يجعل Repository أكثر تنظيمًا واحترافية.

---

# 🛠️ التقنيات المستخدمة

- Google Apps Script
- JavaScript
- HTML5
- CSS3
- Google OAuth 2.0
- Google Sheets
- Google Drive
- Gmail / MailApp
- Git
- GitHub
- GitHub Pages
- JSON / JSONP
- SHA-256

---

# 📱 Responsive Design

تم تصميم الواجهات للعمل على:

- Desktop.
- Laptop.
- Tablet.
- Mobile.

مع دعم:

```html
lang="ar"
dir="rtl"
```

لتوفير تجربة عربية كاملة.

---

# 🚀 حالة المشروع

المشروع في مرحلة تطوير وتحسين مستمرة، وتم تحويله من مجموعة نماذج وSheets منفصلة إلى منظومة مترابطة تشمل:

**التسجيل → المشاركات → التكريمات → التقييم → النتائج → الإحصائيات → التقارير → الإشعارات**

---

## 🌿 أخلاقيات

> منظومة رقمية تساعد على تنظيم ومتابعة وتطوير مشروع أخلاقيات بصورة أسهل، أسرع وأكثر دقة.
