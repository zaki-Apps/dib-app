# تطبيق محمد الديب — خطوات التشغيل

## أولًا: رفع التطبيق على GitHub Pages
1. ادخل على github.com وسجّل دخول، واضغط **New repository**.
2. سمّه مثلًا `dib-app` واجعله **Public** (لازم عام علشان GitHub Pages المجاني يشتغل). ملفات التطبيق نفسها ما فيهاش أي بيانات.
3. اضغط **uploading an existing file** وارفع كل الملفات الموجودة جوه هذا المجلد: `index.html` و`manifest.webmanifest` و`sw.js` وملفات الصور `.png`.
4. اضغط **Commit changes**.
5. من **Settings ← Pages**: في Source اختر **Deploy from a branch**، والفرع **main**، والمجلد **/(root)**، ثم **Save**.
6. بعد دقيقة أو اثنتين يظهر لك لينك التطبيق: `https://اسم-حسابك.github.io/dib-app/`

## ثانيًا: مستودع البيانات (خاص)
1. أنشئ مستودعًا ثانيًا اسمه مثلًا `dib-data` واجعله **Private**، واختر **Add a README file** علشان يبقى فيه فرع main.
2. من صورتك فوق ← **Settings ← Developer settings ← Personal access tokens ← Fine-grained tokens ← Generate new token**.
3. اختر **Only select repositories** ثم `dib-data` فقط.
4. في **Permissions ← Repository permissions** اجعل **Contents** على **Read and write**.
5. انسخ المفتاح (يبدأ بـ `github_pat_`) واحفظه في مكان آمن، لأنه لا يظهر مرة ثانية.

## ثالثًا: التشغيل على الموبايل
1. افتح لينك التطبيق من Chrome أو Safari.
2. اضغط ⚙ واكتب: اسم حسابك، واسم مستودع البيانات `dib-data`، والمفتاح، ثم **حفظ واختبار**.
3. ثبّت التطبيق: Android من قائمة Chrome ← **Add to Home screen**. وآيفون من زر المشاركة ← **Add to Home Screen**.

## لو الموبايل ضاع
افتح اللينك من أي موبايل، واكتب نفس البيانات في ⚙ بنفس المفتاح، وهتلاقي كل بياناتك. لو ضاع المفتاح نفسه، أنشئ واحدًا جديدًا بنفس الخطوات، والبيانات في `dib-data` لم تتأثر. وفي حالة سرقة الموبايل، احذف المفتاح القديم من إعدادات GitHub.
