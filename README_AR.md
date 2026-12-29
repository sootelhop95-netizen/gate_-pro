# نظام إدارة بوابة العمالة الخارجية - الإصدار 2 (v2)

يشمل هذا الإصدار جميع الميزات المطلوبة:
1. **تصوير البطاقة / الكارنيه بالكاميرا** (`image_picker`) وحفظ مسار الصورة مع كل سجل دخول.
2. **تنبيه تأخر الخروج تلقائياً**: يظهر تنبيه باللون الأحمر في لوحة التحكم وفي سجل العمالة لأي عامل مضى على دخوله أكثر من **8 ساعات** (يمكن تعديل المدة) ولم يُسجّل خروجاً.
3. **جاهزية الربط السحابي (Firebase / Firestore)**: تم تجهيز `lib/services/firebase_sync_service.dart` لمزامنة السجلات لحظياً بين أكثر من جهاز عند تفعيل Firebase.

## تفعيل Firebase (اختياري)
التطبيق يعمل **محلياً بالكامل بدون إنترنت** افتراضياً. إذا أردت مزامنة السجلات بين أكثر من موبايل:
1. أنشئ مشروعاً مجانياً على [Firebase Console](https://console.firebase.google.com/).
2. أضف تطبيق Android وضع ملف `google-services.json` داخل مجلد `android/app/`.
3. في `lib/main.dart` قم بإلغاء التعليق عن `await Firebase.initializeApp();`.
4. في `lib/services/firebase_sync_service.dart` غيّر `enableCloudSync = true;`.

## رمز الدخول الافتراضي (PIN)
- الرمز الافتراضي: `1234` (من `lib/screens/pin_lock_screen.dart`).
