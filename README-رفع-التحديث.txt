تحديث برنامج مبيعاتي - Prostfree

ارفع الملفين التاليين إلى نفس مجلد الموقع الذي يحتوي على manifest.webmanifest و icon.svg:
1) index.html
2) sw.js

اختر Replace/استبدال عند رفع الملفين إلى GitHub، ثم اعمل Commit changes.

بعد النشر افتح رابط الموقع وأضف ?v=3 في نهاية الرابط مرة واحدة لتجاوز النسخة القديمة المخزنة مؤقتاً، مثال:
https://safealraead-sys.github.io/Prostfree/?v=3

لا تحذف بيانات المتصفح ولا تمسح localStorage؛ اسم قاعدة البيانات محفوظ كما هو: mabiaati_prosto_v2.

ملاحظة: هذه الحزمة تحتوي ملفات التحديث فقط. اترك manifest.webmanifest و icon.svg و README.txt الموجودين في المستودع كما هم.
