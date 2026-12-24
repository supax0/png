<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# بي إن جي

**تقرأ صور PNG وتكتبها**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تحول الحزمة ملف PNG في الذاكرة إلى بكسلات، والبكسلات إلى ملف. وتفحص كل قطعة من الملف، فترفض التالف منه وتذكر السبب.

## الميزات

- كل أنواع الألوان وأعماقها: رمادي وملون ولوحة ألوان وشفافية، من بت إلى 16 بتا
- الصور المتشابكة
- التحقق من مجموع كل قطعة ومن مجموع البيانات
- الكتابة بثماني بتات للعينة، مع الشفافية حين تلزم وحدها
- حد للأبعاد يمنع ملفا صغيرا من حجز ذاكرة كبيرة

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add png
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `بي_إن_جي.مفكك` | `png.decoder` | من ملف إلى بكسلات |
| `بي_إن_جي.مرمز` | `png.encoder` | من بكسلات إلى ملف |
| `بي_إن_جي.صورة_بي_إن_جي` | `png.png_image` | الصورة وأخطاء الملف |

## ملاحظات

- البكسلات بترتيب `0xAARRGGBB` وشفافية غير مضروبة، من الصف الأعلى.
- العينة ذات 16 بتا تقرأ ببايتها الأعلى.
- لا تحول الحزمة بين فضاءات الألوان.
- لا تقرأ الصور المتحركة إلا أول إطار فيها.

## الاعتماديات

تثبت تلقائيا: [checksum](https://github.com/supax0/checksum)، [compression](https://github.com/supax0/compression)

## الترخيص

[MIT](LICENSE)

</div>
