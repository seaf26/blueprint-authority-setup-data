# Blueprint Authority: setup data

A copy of the practice data of the live site, for setting the project up on your own computer: the database, the uploaded files, and ready-made local settings. The keys for the AI helpers and the AutoCAD drawing viewer are not here; Saif Jamil sent you a file called `production.env` on WhatsApp with them (see "The secret keys" below).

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
| 8 | 8 | Owner | Adel Kamel (CEO), `ceo@sanabel.example.test`<br>Password: `Bp-70QccaZlt70qf6NW` | Opens the project's Design page and views the drawing `ZH-A-101` (Ground floor plan). An extra scene, not in the 5-minute recording. |

The scenario says the files to upload are "in the Blueprint Authority folder on the Desktop". For you they are in the `scenario-files` folder of this repository.

Good to know: the scenario was written as a script for a 5-minute recording, so it also has lines to read aloud; you can ignore them. The tender in it has real deadlines minutes apart, so scenes 3 to 5 must be done in order and without long breaks. Scenes 1, 6, 7 and 8 can be tried on their own at any time.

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

**AI helpers and AutoCAD drawing viewer:** both are switched off, because their keys are not kept in this repository. Everything else works without them (PDFs and images still open). To switch them on, see the next section.

### The secret keys (the `production.env` file)

Saif Jamil sent you a file called `production.env` on WhatsApp, to the number 01551183965. It is a copy of the live server's `.env` file and holds all the secret keys. The keys for the AI helpers and the AutoCAD drawing viewer are not kept in GitHub, so this file is where you get them.

**Do not use it as your whole `.env`.** It is written for the live server, and several of its lines are wrong on your own computer:

- **Database:** it points to the live server's database address and password. Yours is at a different address with no password, so nothing would load.
- **Redis:** it tells the app to use Redis for sessions, cache and background jobs. You do not have Redis running, so the app would stop with errors.
- **Website address:** it says the site is at `https://srv1821736.hstgr.cloud`, so links and sign-in would send you to the live site instead of `localhost`.
- **Sign-in:** it only allows sign-in over HTTPS. Your copy runs on plain `http://localhost`, so you would not stay signed in.
- **Real emails:** it has the real mailbox switched on, so any invitation or notification you trigger while testing would go out as a real email.

**What to do with it:**

1. Use the ready-made `api.env` from this repository as your `apps/api/.env` (it is already set for your computer).
2. Open `production.env` in Notepad or Visual Studio Code and find these four lines: `ANTHROPIC_API_KEY`, `AUTODESK_CLIENT_ID`, `AUTODESK_CLIENT_SECRET` and `AUTODESK_BUCKET`.
3. In `apps/api/.env`, replace the four lines with the same names by those four lines.
4. In `apps/api/.env`, also set `SITE_ASSISTANT_ENABLED=true` and `AUTODESK_VIEWER_ENABLED=true`.
5. Save, then stop `php artisan serve` with `Ctrl + C` and start it again.

Keep `production.env` private: do not forward it, and never put it in GitHub.

Emails are not sent from your computer; they are written to `apps/api/storage/logs/laravel.log`.

---

<div dir="rtl">

# بيانات التشغيل

نسخة من البيانات التجريبية للموقع الحي لتشغيل المشروع على جهازك: قاعدة البيانات والملفات المرفوعة وإعدادات محلية جاهزة. مفاتيح مساعدات الذكاء الاصطناعي وعارض لوحات AutoCAD غير موجودة هنا؛ أرسل لك سيف جميل ملفًا اسمه `production.env` على واتساب وفيه هذه المفاتيح (انظر «المفاتيح السرية» بالأسفل).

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
| 8 | 8 | المالك | Adel Kamel (الرئيس التنفيذي)، `ceo@sanabel.example.test`<br>كلمة المرور: `Bp-70QccaZlt70qf6NW` | يفتح صفحة التصميم في المشروع ويعرض اللوحة `ZH-A-101` (مسقط الدور الأرضي). مشهد إضافي غير موجود في تسجيل الخمس دقائق. |

السيناريو يقول إن الملفات التي تُرفع موجودة في مجلد Blueprint Authority على سطح المكتب. بالنسبة لك هي في مجلد `scenario-files` في هذا المستودع.

معلومة مفيدة: السيناريو كُتب كنص لتسجيل فيديو مدته 5 دقائق، ففيه أيضًا جمل تُقرأ بصوت عالٍ ويمكنك تجاهلها. المناقصة فيه لها مواعيد حقيقية بينها دقائق، فالمشاهد من 3 إلى 5 تُنفَّذ بالترتيب وبدون توقف طويل. المشاهد 1 و6 و7 و8 يمكن تجربتها وحدها في أي وقت.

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
11. مساعدات الذكاء الاصطناعي وعارض AutoCAD مغلقان حتى تضع مفاتيحهما (انظر القسم التالي).

### المفاتيح السرية (ملف `production.env`)

أرسل لك سيف جميل ملفًا اسمه `production.env` على واتساب، إلى الرقم 01551183965. الملف نسخة من ملف `.env` الخاص بالخادم الحي وفيه كل المفاتيح السرية. مفاتيح مساعدات الذكاء الاصطناعي وعارض لوحات AutoCAD غير محفوظة في GitHub، فهذا الملف هو المكان الذي تأخذها منه.

**لا تستخدمه كملف `.env` كامل عندك.** هو مكتوب للخادم الحي، وعدة أسطر فيه لا تصلح على جهازك:

- **قاعدة البيانات:** يشير إلى عنوان قاعدة بيانات الخادم الحي وكلمة مرورها. قاعدة بياناتك في عنوان آخر وبدون كلمة مرور، فلن يُحمَّل شيء.
- **Redis:** يطلب من التطبيق استخدام Redis للجلسات والتخزين المؤقت والمهام الخلفية. Redis غير مشغَّل عندك، فسيتوقف التطبيق بأخطاء.
- **عنوان الموقع:** يقول إن الموقع على `https://srv1821736.hstgr.cloud`، فالروابط وتسجيل الدخول سترسلك إلى الموقع الحي بدل `localhost`.
- **تسجيل الدخول:** يسمح بتسجيل الدخول عبر HTTPS فقط. نسختك تعمل على `http://localhost`، فلن تبقى مسجّل الدخول.
- **بريد حقيقي:** صندوق البريد الحقيقي مفعّل فيه، فأي دعوة أو إشعار تطلقه أثناء الاختبار سيخرج كبريد حقيقي.

**ماذا تفعل به:**

1. استخدم ملف `api.env` الجاهز من هذا المستودع كملف `apps/api/.env` عندك (هو مضبوط لجهازك).
2. افتح `production.env` في Notepad أو Visual Studio Code وابحث عن هذه الأسطر الأربعة: `ANTHROPIC_API_KEY` و `AUTODESK_CLIENT_ID` و `AUTODESK_CLIENT_SECRET` و `AUTODESK_BUCKET`.
3. في `apps/api/.env` استبدل بهذه الأسطر الأربعة الأسطر التي تحمل نفس الأسماء.
4. في `apps/api/.env` اجعل أيضًا `SITE_ASSISTANT_ENABLED=true` و `AUTODESK_VIEWER_ENABLED=true`.
5. احفظ، ثم أوقف `php artisan serve` بـ `Ctrl + C` وشغّله من جديد.

أبقِ `production.env` خاصًا: لا تُعِد إرساله، ولا تضعه أبدًا في GitHub.

</div>
