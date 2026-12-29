[README.md](https://github.com/user-attachments/files/36961017/README.md)
# تطبيق مدرسة تاڤگە (نسخة تجريبية)
Tavga International Standard School. صممت من قبل Mohammed Serwan Zangana.

## النشر على GitHub Pages
1. سوي حساب على github.com واضغط **New repository**، سمّه `tavga-school` وخليه **Public**.
2. اضغط **uploading an existing file** وارفع `index.html` و `README.md`، ثم **Commit changes**.
3. ادخل **Settings** ثم **Pages**. في Source اختر **Deploy from a branch**، والفرع **main** والمجلد **/(root)**، ثم **Save**.
4. بعد دقائق يظهر الرابط: `https://اسم-حسابك.github.io/tavga-school/`

## تنبيه
- هذه نسخة تجريبية: الدخول بدون كلمة مرور، والبيانات تبقى في متصفح كل جهاز فقط.
- الرابط مفتوح لأي شخص، وبه جدول الحصص برموز المعلمين. لا تضع معلومات تلاميذ أو معلمين حقيقية.

## المطلوب للنسخة الحقيقية
- حسابات وكلمات مرور (مثلاً Supabase Auth أو Firebase Auth).
- قاعدة بيانات مشتركة، بصلاحيات تُفرض على السيرفر لكل دور.
- تخزين خاص ومشفر للصور ومعلومات التلاميذ والمعلمين.
- نسخ احتياطي، وتجربة على صف واحد قبل التعميم.
