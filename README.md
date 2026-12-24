# Blueprint Authority: setup data

A copy of the practice data of the live site, for setting the project up on your own computer: the database, the uploaded files, and ready-made local settings. The keys for the AI helpers and the AutoCAD drawing viewer are not here; the project owner sends them privately.

Snapshot taken: 24 December 2026.

| File | What it is |
|---|---|
| `database.sql.gz` | The live database. |
| `storage.tar.gz` | The uploaded files (drawings, PDFs, photos). |
| `api.env` | Ready-made settings for the API on your own computer. |
| `web.env.local` | Ready-made settings for the web app. Two values are pasted in step 7. |

## Steps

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

**10. Open http://localhost:3000/auth/v2/login** and sign in with an account from the live site. Ask the project owner which account and password to use.

**AI helpers and AutoCAD drawing viewer:** both are switched off, because their keys are not kept in this repository. Everything else works without them (PDFs and images still open). To switch them on, ask the project owner for the keys. You get six lines. In `apps/api/.env`, replace the lines with the same names by those six lines, save, then stop `php artisan serve` with `Ctrl + C` and start it again.

Emails are not sent from your computer; they are written to `apps/api/storage/logs/laravel.log`.

---

<div dir="rtl">

# بيانات التشغيل

نسخة من البيانات التجريبية للموقع الحي لتشغيل المشروع على جهازك: قاعدة البيانات والملفات المرفوعة وإعدادات محلية جاهزة. مفاتيح مساعدات الذكاء الاصطناعي وعارض لوحات AutoCAD غير موجودة هنا؛ مالك المشروع يرسلها بشكل خاص.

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
10. افتح http://localhost:3000/auth/v2/login وسجّل الدخول بحساب من الموقع الحي. اسأل مالك المشروع عن الحساب وكلمة المرور.
11. مساعدات الذكاء الاصطناعي وعارض AutoCAD مغلقان. لتشغيلهما اطلب المفاتيح من مالك المشروع (ستة أسطر)، واستبدل بها الأسطر التي تحمل نفس الأسماء في `apps/api/.env`، ثم أعد تشغيل `php artisan serve`.

</div>
