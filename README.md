# CineBox Desktop — برنامج بيئة السيرفر المحلية (ARM/Windows)

هذا مشروع مستقل جديد يحوّل موقع CineBox (المشروع في `../cinebox-ts`) إلى **برنامج Windows محلي**:
واجهة زجاجية حديثة + تشغيل الموقع جوّاته + إدارة موارد الجهاز + أجهزة الواي فاي + رسائل وصيانة + تحديثات موقّعة.

> **المستودع عام** لذلك حزم تحديث الموقع (payload) مشفّرة AES-256-GCM وموقّعة Ed25519، وكل ما يُنشر للمستخدمين يخرج من مجلد `publish/` فقط.

## هيكل واضح للملفات
```
CineBoxDesktop/
├── app/                        ← تطبيق سطح المكتب (Tauri 2 + Rust + WebView2)
│   ├── package.json            ← أوامر tauri dev / build
│   ├── src/                    ← الواجهة الزجاجية (HTML/CSS/JS عربي RTL)
│   │   ├── index.html
│   │   ├── styles.css
│   │   └── app.js
│   └── src-tauri/              ← قلب البرنامج (Rust)
│       ├── Cargo.toml
│       ├── tauri.conf.json
│       ├── capabilities/default.json
│       ├── icons/icon.ico
│       └── src/main.rs         ← فحص الجهاز، الإعدادات، تشغيل/إيقاف الخدمة، المسارات
├── publish/                    ← كل ما يُنشر للمستخدمين (واضح ومفصول)
│   ├── exe/                    ← ملفات CineBox.exe / المثبّتات (نادرة التحديث)
│   ├── payload/                ← حزم تحديث ملفات الموقع المشفّرة + manifest + sig
│   ├── json/                   ← announcements.json · maintenance.json · latest.json
│   └── releases/              ← نسخ جاهزة للرفع إلى GitHub Releases
├── scripts/
│   ├── build-payload.mjs       ← بناء + تشفير AES-256-GCM + توقيع manifest
│   └── README.md
└── README.md
```

## ما تنجز في المرحلة 1 (الحالية)
- هيكل Tauri 2 (Rust + WebView2) + أيقونة البرنامج.
- واجهة زجاجية عربية عصرية: الرئيسية · الإعدادات · الأجهزة والأمان · الرسائل والصيانة · التحديثات.
- فحص تلقائي لمواصفات الجهاز (CPU/Cores/RAM/Disk/OS) + إعدادات موصى بها إلزامية أول مرة قابلة للتعديل.
- حفظ الإعدادات دائمياً في `%LOCALAPPDATA%\CineBox\settings.json` + مسارات التخزين الدائمة.
- تشغيل/إيقاف الباك اند المحلي (Node) على `127.0.0.1:8300` مع تمرير حدود الموارد (RAM/threads) ومجلد بيانات محلي `CINEBOX_DATA_DIR`.
- بيانات ومنافذ المستخدم محلية بالكامل: **بدون Supabase / Postgres**.
- مجلد `publish/` منظم (exe / payload / json / releases) + قوالب JSON للرسائل والصيانة + سكربت تشفير الـpayload.

## المراحل القادمة
- **المرحلة 2:** وضع الواي فاي (mDNS `cinebox.local` + IP + QR + firewall تلقائي) · دخول بالاسم · عدّاد أجهزة ذكي (مواصفات + سرعة إنترنت) · قائمة المتصلين · وضع التنل (cloudflared).
- **المرحلة 3:** Update Manager (payload مشفّر وموقّع + rollback) · قراءة JSON الرسائل والصيانة · GitHub Actions.
- **المرحلة 4:** تضمين الموقع داخل WebView + المشغّل الداخلي · تشفير/obfuscation · توقيع EXE · اختبار على Windows نظيف.

## تشغيل التطوير
```powershell
cd CineBoxDesktop\app
& 'C:\Program Files\nodejs\npm.cmd' install
& 'C:\Program Files\nodejs\npm.cmd' run tauri dev
```
> في وضع التطوير يمكن تمرير `CINEBOX_DEV_TS_DIR=C:\Users\M_M\Documents\vscode\cinebox-ts` مؤقتاً لتشغيل الباك اند من مجلد التطوير بدل نسخة الـpayload.

## بناء نسخة EXE
```powershell
cd CineBoxDesktop\app
& 'C:\Program Files\nodejs\npm.cmd' run tauri build
```
المخرجات في `app\src-tauri\target\release\bundle\nsis\` ثم تُنسخ إلى `publish\exe\`.

## CineBox Desktop كمشروع مستقل + علاقته بـPayload
- **CineBoxDesktop مشروع مستقل** (تطبيق سطح مكتب/لانشر) لكنه **يستهلك أكواد الموقع الرئيسي `cinebox-ts`** (السكرابرز، محركات البحث، الإصلاحات) عبر حزم الـPayload الموقّعة.
- **الـPayload هو نسخة الموقع المخصّصة للـEXE** وتأخذ أوامرها/إعداداتها من الـEXE:
  - `CINEBOX_DESKTOP=1` → بدون شاشة تسجيل دخول (جلسة محلية تلقائية).
  - `CINEBOX_DATA_DIR` → تخزين/كاش/قاعدة بيانات JSON داخل `%LOCALAPPDATA%\CineBox\data`.
  - حدود الموارد (RAM/CPU/threads) + إدارة `cinebox-browser` + الأجهزة تُمرَّر من الـEXE.
- أي تحديث في `cinebox-ts` (مزوّدين/بحث/إصلاحات) ينتقل للـPayload عبر إعادة بناء الحزمة (`scripts/build-payload.mjs` / GitHub Actions) مع الحفاظ على فروقات نسخة الـEXE.

## النشر (Release)
1. بناء الـEXE + المثبّت:
   ```powershell
   powershell -File scripts\build-exe.ps1
   powershell -File scripts\build-installer.ps1
   ```
   → `publish\exe\CineBox_0.1.0_x64-setup.exe` (Inno Setup: يفتح TCP 8300 للشبكة المحلية، والـUninstall يحذف البرنامج + قاعدة الجدار الناري + Auto-start + كل بيانات `%LOCALAPPDATA%\CineBox`).
2. رفع `publish\exe\` و`publish\json\` للمستودع العام.
3. نسخ `github-actions\release-payload.yml` إلى `.github\workflows\` وإضافة الأسرار:
   - `CINEBOX_PAYLOAD_KEY` (64 hex)
   - `CINEBOX_SIGNING_KEY_PEM` (Ed25519 خاص)
   ثم تشغيل الـworkflow بإصدار جديد → ينشر payload مشفّر + manifest + sig على GitHub Releases.
4. **لا ترفع `.dev-keys/` أبداً** (موجودة في `.gitignore`) — مفاتيح التطوير للاختبار المحلي فقط.

## تشغيل الخدمة المحلية بدون Supabase
الباك اند يدعم التخزين المحلي أصلاً:
- `CINEBOX_DATA_DIR` → مجلد البيانات الدائم (`%LOCALAPPDATA%\CineBox\data`) · بدون `DATABASE_URL`.
- الإعدادات/الأسرار المحلية: `auth-users.json` · `auth-sessions.json` · `auth-secrets.json` · `cinebox.json` (المكتبة والسجل والتقدّم).
