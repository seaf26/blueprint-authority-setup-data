# Blueprint Authority: setup data

A copy of the practice data of the live site, for setting the project up on your own computer: the database, the uploaded files, and ready-made local settings. The keys for the AI helpers and the AutoCAD drawing viewer are not here; Saif sent them in a file on WhatsApp to the number 01551183965 (see the end of the steps).

**This is a fresh copy of the live (production) database and uploaded files, taken on 24 December 2026 at 1:10 PM Cairo time.** Anything changed on the live site after that is not in it.

| File | What it is |
|---|---|
| `database.sql.gz` | The live database. |
| `storage.tar.gz` | The uploaded files (drawings, PDFs, photos). |
| `api.env` | Ready-made settings for the API on your own computer. |
| `web.env.local` | Ready-made settings for the web app. Two values are pasted in step 7. |
| `test-plan.html` | The test plan (in Arabic): the practice accounts with their passwords, and step-by-step tests to follow. Open it in a browser. |
| `5-minute-scenario.html` | A ready scenario to follow on the live site, scene by scene. |
| `scenario-files/` | The practice files the scenario asks you to upload: the tender specifications and conditions, Sahm's six company papers and technical proposal, and a wall photo. |

## The easy way: try it on the live site (no setup)

If you only want to see the system working, you do not need to install anything. It is easier to open the live (production) project:

1. Open **https://srv1821736.hstgr.cloud**. This server is used for development and testing, and everything on it is practice data, so you can try anything.
2. Sign in with one of the practice accounts. The accounts and their passwords are in [`test-plan.html`](test-plan.html) in this repository. Download the file and open it in a browser.
3. If you want a ready scenario to follow, use [`5-minute-scenario.html`](5-minute-scenario.html) from this repository. It walks through one tender from start to finish, scene by scene, with what to click in each one.

**The scenario, only if you want to test it.** Open one browser window (a separate browser profile) for each account:

| Scene | Window | Side | Sign in as | What happens |
|---|---|---|---|---|
| 1 | 1 | Public | nobody (not signed in) | The public website and its 3D building. |
| 2 | 2 | Owner | Sanabel company admin, `admin@sanabel.example.test`<br>Password: `Bp-1Q8rjNJsE1UTZhPr` | Gives roles and names the tender committee (chair and member). |
| 3 | 3 | Owner | Sherif Ashour, `procurement@sanabel.example.test`<br>Password: `Bp-BXc4Kc5HPv91tbv2` | Builds the BOQ from the library, creates and publishes an invite-only tender, saves the committee. |
| 4 | 4 | Contractor | Tarek Shalaby Jr, `director@sahm.example.test`<br>Password: `Bp-GNS2tI4Ub81114R1` | Uploads the six company documents and sends them for review. |
| 5 | 5 | Contractor | Mahmoud Eid, `estimator@sahm.example.test`<br>Password: `Bp-4jM571IYlJqbmpZv` | Prices the BOQ from his company's library, seals and submits the bid. |
| 6 | 6 | Owner | Laila Saad, `chair@sanabel.example.test`<br>Password: `Bp-8pOO3TGyHl2weut0` | Opens an earlier tender: prices side by side and the AI price review. |
| 7 | 7 | Contractor | Omar Zaki, `siteeng@sahm.example.test`<br>Password: `Bp-v263RCX4U33Uvg0a` | Sends an inspection request from site. |

The scenario says the files to upload are "in the Blueprint Authority folder on the Desktop". For you they are in the `scenario-files` folder of this repository.

Good to know: the scenario was written as a script for a 5-minute recording, so it also has lines to read aloud; you can ignore them. The tender in it has real deadlines minutes apart, so scenes 3 to 5 must be done in order and without long breaks. Scenes 1, 6 and 7 can be tried on their own at any time.

---

## Steps (to run it on your own computer)

First do **Steps 1, 2 and 3** in the main project's README (install the programs, download the project, start the database). Then:

**1. Download this repository next to the project folder.** From the folder that contains `blueprint-authority-platform`:

```
git clone https://github.com/seaf26/blueprint-authority-setup-data.git
```

**2. Load the database.** From inside `blueprint-authority-platform`:

```
docker compose -p blueprint-foundation -f docker-compose.foundation.yml cp ../blueprint-authority-setup-data/database.sql.gz mysql:/tmp/database.sql.gz
```
```
docker compose -p blueprint-foundation -f docker-compose.foundation.yml exec mysql mysql -uroot -e "CREATE DATABASE IF NOT EXISTS blueprint_authority CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
```
```
docker compose -p blueprint-foundation -f docker-compose.foundation.yml exec mysql sh -c "gunzip -c /tmp/database.sql.gz | mysql -uroot --default-character-set=utf8mb4 blueprint_authority"
```

**3. Put the API settings in place.** Copy `api.env` from this repository into `blueprint-authority-platform/apps/api` and rename the copy to `.env`.

**4. Prepare the API.** From `blueprint-authority-platform/apps/api`:

```
composer install
```
```
php artisan migrate
```
```
php artisan passport:keys
```

**5. Unpack the uploaded files.** Still in `apps/api`:

```
tar -xzf ../../../blueprint-authority-setup-data/storage.tar.gz -C storage
```

**6. Create the web app's sign-in client.** Copy the Client ID and Client Secret it prints:

```
php artisan passport:client --password --name="Blueprint web app"
```

**7. Put the web settings in place.** Copy `web.env.local` into `blueprint-authority-platform/apps/web`, rename the copy to `.env.local`, open it, and replace `PASTE_CLIENT_ID_HERE` and `PASTE_CLIENT_SECRET_HERE` with the two values from step 6.

**8. Start the API** (leave this window open):

```
php artisan serve
```

**9. Start the web app.** In a second terminal, from `blueprint-authority-platform/apps/web`:

```
npm ci
```
```
npm run dev
```

**10. Open http://localhost:3000/auth/v2/login** and sign in with one of the practice accounts. The accounts and their passwords are listed in `test-plan.html` in this repository.

**AI helpers and AutoCAD drawing viewer:** both are switched off, because their keys are not kept in this repository. Everything else works without them (PDFs and images still open). To switch them on: Saif sent a file on WhatsApp to the number 01551183965. It holds all the secret keys and is a copy of the live site's `.env` file. Do not use it as your whole `.env`, because it is set for the live server. Copy from it only the values you need into `apps/api/.env`: `ANTHROPIC_API_KEY`, `AUTODESK_CLIENT_ID`, `AUTODESK_CLIENT_SECRET` and `AUTODESK_BUCKET`, then set `SITE_ASSISTANT_ENABLED=true` and `AUTODESK_VIEWER_ENABLED=true`, save, and restart `php artisan serve`. Keep that file private and never put it in GitHub.

Emails are not sent from your computer; they are written to `apps/api/storage/logs/laravel.log`.

---

<div dir="rtl">

# بيانات التشغيل

نسخة من البيانات التجريبية للموقع الحي لتشغيل المشروع على جهازك: قاعدة البيانات والملفات المرفوعة وإعدادات محلية جاهزة. مفاتيح مساعدات الذكاء الاصطناعي وعارض لوحات AutoCAD غير موجودة هنا؛ أرسلها سيف في ملف على واتساب إلى الرقم 01551183965.

**هذه نسخة حديثة من قاعدة بيانات الموقع الحي والملفات المرفوعة، أُخذت يوم 24 ديسمبر 2026 الساعة 1:10 ظهرًا بتوقيت القاهرة.** أي تغيير على الموقع الحي بعد ذلك غير موجود فيها.

## الطريقة الأسهل: جرّبه على الموقع الحي (بدون تثبيت)

إذا كنت تريد فقط أن ترى النظام وهو يعمل، فلا تحتاج أن تثبّت شيئًا. الأسهل أن تفتح المشروع الحي (production):

1. افتح **https://srv1821736.hstgr.cloud**. هذا الخادم مخصص للتطوير والاختبار، وكل ما عليه بيانات تجريبية، فجرّب ما تشاء.
2. سجّل الدخول بأحد الحسابات التجريبية. الحسابات وكلمات مرورها في ملف [`test-plan.html`](test-plan.html) في هذا المستودع. نزّل الملف وافتحه في المتصفح.
3. إذا أردت سيناريو جاهزًا تتبعه، استخدم ملف [`5-minute-scenario.html`](5-minute-scenario.html) من هذا المستودع (بالإنجليزية). يمرّ على مناقصة واحدة من البداية للنهاية، مشهدًا بعد مشهد، ومعه ما تضغط عليه في كل مشهد.

**السيناريو، فقط إذا أردت أن تختبره.** افتح نافذة متصفح (ملف متصفح مستقل) لكل حساب:

| المشهد | النافذة | الطرف | سجّل الدخول باسم | ماذا يحدث |
|---|---|---|---|---|
| 1 | 1 | عام | بدون حساب | الموقع العام ومجسّم المبنى ثلاثي الأبعاد. |
| 2 | 2 | المالك | مدير شركة Sanabel، `admin@sanabel.example.test`<br>كلمة المرور: `Bp-1Q8rjNJsE1UTZhPr` | يعطي الأدوار ويسمّي لجنة المناقصة (رئيس وعضو). |
| 3 | 3 | المالك | Sherif Ashour، `procurement@sanabel.example.test`<br>كلمة المرور: `Bp-BXc4Kc5HPv91tbv2` | يبني المقايسة من المكتبة، ينشئ مناقصة بالدعوة فقط وينشرها، ويحفظ اللجنة. |
| 4 | 4 | المقاول | Tarek Shalaby Jr، `director@sahm.example.test`<br>كلمة المرور: `Bp-GNS2tI4Ub81114R1` | يرفع أوراق الشركة الست ويرسلها للمراجعة. |
| 5 | 5 | المقاول | Mahmoud Eid، `estimator@sahm.example.test`<br>كلمة المرور: `Bp-4jM571IYlJqbmpZv` | يسعّر المقايسة من مكتبة شركته، يختم العطاء ويقدّمه. |
| 6 | 6 | المالك | Laila Saad، `chair@sanabel.example.test`<br>كلمة المرور: `Bp-8pOO3TGyHl2weut0` | تفتح مناقصة سابقة: الأسعار جنبًا إلى جنب ومراجعة الذكاء الاصطناعي للأسعار. |
| 7 | 7 | المقاول | Omar Zaki، `siteeng@sahm.example.test`<br>كلمة المرور: `Bp-v263RCX4U33Uvg0a` | يرسل طلب فحص من الموقع. |

السيناريو يقول إن الملفات التي تُرفع موجودة في مجلد Blueprint Authority على سطح المكتب. بالنسبة لك هي في مجلد `scenario-files` في هذا المستودع.

معلومة مفيدة: السيناريو كُتب كنص لتسجيل فيديو مدته 5 دقائق، ففيه أيضًا جمل تُقرأ بصوت عالٍ ويمكنك تجاهلها. المناقصة فيه لها مواعيد حقيقية بينها دقائق، فالمشاهد من 3 إلى 5 تُنفَّذ بالترتيب وبدون توقف طويل. المشاهد 1 و6 و7 يمكن تجربتها وحدها في أي وقت.

## التشغيل على جهازك

الخطوات هي نفسها المكتوبة بالأعلى بالإنجليزية، والأوامر تُنسخ كما هي:

1. نفّذ الخطوات 1 و2 و3 من ملف README العربي في المشروع الرئيسي (تثبيت البرامج، تنزيل المشروع، تشغيل قاعدة البيانات).
2. نزّل هذا المستودع بجانب مجلد المشروع (الخطوة 1 بالأعلى).
3. حمّل قاعدة البيانات بالأوامر الثلاثة (الخطوة 2).
4. انسخ `api.env` إلى `apps/api` وغيّر اسمه إلى `.env` (الخطوة 3).
5. نفّذ `composer install` ثم `php artisan migrate` ثم `php artisan passport:keys` (الخطوة 4).
6. فُكّ الملفات المرفوعة (الخطوة 5).
7. أنشئ عميل تسجيل الدخول وانسخ Client ID و Client Secret (الخطوة 6).
8. انسخ `web.env.local` إلى `apps/web` وغيّر اسمه إلى `.env.local` والصق القيمتين (الخطوة 7).
9. شغّل الـ API ثم تطبيق الويب (الخطوتان 8 و9).
10. افتح http://localhost:3000/auth/v2/login وسجّل الدخول بحساب من الموقع الحي. الحسابات التجريبية وكلمات مرورها موجودة في ملف `test-plan.html` في هذا المستودع (خطة الاختبار بالعربية، افتحه في المتصفح).
11. مساعدات الذكاء الاصطناعي وعارض AutoCAD مغلقان. أرسل سيف ملفًا على واتساب إلى الرقم 01551183965. الملف فيه كل المفاتيح السرية وهو نسخة من ملف `.env` الخاص بالموقع الحي. لا تستخدمه كملف `.env` كامل عندك لأنه مضبوط على الخادم الحي. انسخ منه فقط القيم التي تحتاجها إلى `apps/api/.env`: `ANTHROPIC_API_KEY` و `AUTODESK_CLIENT_ID` و `AUTODESK_CLIENT_SECRET` و `AUTODESK_BUCKET`، ثم اجعل `SITE_ASSISTANT_ENABLED=true` و `AUTODESK_VIEWER_ENABLED=true`، واحفظ، وأعد تشغيل `php artisan serve`. أبقِ هذا الملف خاصًا ولا تضعه أبدًا في GitHub.

</div>
