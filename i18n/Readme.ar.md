[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: عارض GeoTIFF في المتصفح للصور التقويمية وDOM والفسيفساء التقويمية والخرائط النقطية

**OrthoViewer** هو عارض GeoTIFF يعمل بمنهجية local-first لفتح الصور النقطية الجغرافية الكبيرة واستعراضها ووضع التعليقات والقياسات عليها وتقديمها من داخل المتصفح، دون الحاجة إلى تشغيل نظام GIS مكتبي ثقيل.

المنصة: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

إذا كنت تعمل مع مخرجات خرائط الطائرات بدون طيار، أو UAV orthomosaic، أو الصور الجوية، أو مشاهد الأقمار الصناعية، أو tiled GeoTIFF، أو BigTIFF، أو أرشيفات orthophoto محلية، فإن OrthoViewer يساعدك على إبقاء الملف على جهازك واستكشافه مباشرة في المتصفح.

## فيديو التعريف

يعرض الفيديو سير العمل الأساسي في OrthoViewer: فتح ملف raster كبير، التنقل داخل الخريطة، إضافة سياق وتعليقات، وتحويل الصورة إلى مادة أسهل للمراجعة والمشاركة.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

رابط الفيديو: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## لماذا OrthoViewer؟

أدوات GIS كثيرة وقوية، لكنها قد تكون ثقيلة عندما يكون المطلوب مجرد فحص سريع لملف raster. يساعد OrthoViewer في الإجابة عن أسئلة عملية:

- هل يمكن فتح GeoTIFF أو BigTIFF كبير بسرعة؟
- هل صورة DOM أو orthomosaic مكتملة وواضحة ومحاذاة جيداً؟
- هل يمكن رسم نقاط وخطوط ومضلعات وقياس المسافة أو المساحة؟
- هل يمكن تصدير التعليقات كملف GeoJSON vector؟
- هل يمكن إنشاء map tour أو فيديو قصير للعميل أو الفريق؟

OrthoViewer مناسب كـ online GeoTIFF viewer وorthophoto viewer وDOM annotation and measurement tool وraster map viewer ومساحة Web GIS خفيفة.

## المبادئ الأساسية

**الملفات المحلية أولاً.** تفتح ملف `.tif` أو `.tiff` محلياً من المتصفح. سير العمل لا يعتمد على رفع الملف إلى الخادم أولاً.

**تنقل سلس في rasters كبيرة.** يستخدم OrthoViewer tiled rendering ومعالجة GeoTIFF داخل Worker وcache warming وMapLibre pan/zoom لتصفح الصور الكبيرة كما لو كانت خريطة.

**من المشاهدة إلى الناتج.** يركز OrthoViewer على تعليقات وقياسات النقاط والخطوط والمضلعات فوق DOM، وتصدير GeoJSON vector، والجولات الموجهة، وتصدير الفيديو محلياً.

## الميزات الرئيسية

### فتح ملفات GeoTIFF وorthophoto كبيرة في المتصفح

اسحب ملف GeoTIFF أو اختر ملفاً محلياً. يقرأ OrthoViewer فهرس TIFF، ويكتشف مستويات الصورة، ويعرض raster في مساحة عمل تشبه الخريطة.

### تنقل tiled raster

بعد الفتح، يعرض OrthoViewer الصورة كخريطة raster تفاعلية. يستخدم بروتوكول `geotiff://` وMapLibre وأولوية تحميل viewport المرئي وذاكرة تخزين مؤقت في الخلفية وWebP tiles مولدة داخل المتصفح.

### التعليق والقياس على DOM

في الإنتاج الجغرافي، يشير DOM غالباً إلى **Digital Orthophoto Map**. يسمح OrthoViewer برسم هندسة vector مباشرة فوق DOM أو orthophoto أو orthomosaic.

- **النقاط**: عيوب، أهداف فحص، نقاط تحكم، ملاحظات ميدانية.
- **الخطوط**: طرق، حدود، مسارات، ممرات، قياس مسافة.
- **المضلعات**: قطع أرض، مناطق عمل، أسطح، حقول، قياس مساحة.

سير العمل سريع: اختر أداة، انقر فوق raster DOM، أضف تسمية، ثم واصل الرسم. يمكن إظهار التعليقات أو إخفاؤها أو قياسها أو تنظيمها أو حذفها أو تصديرها.

### تصدير ملفات vector

يمكن تصدير النتائج كملف GeoJSON لاستخدامه في GIS أو التقارير أو الأتمتة أو تتبع المشكلات. يعتمد التموضع الصحيح والتصدير على وجود model transform ومعلومات coordinate reference داخل GeoTIFF.

### جولات الخرائط وتصدير الفيديو

يحفظ محرر map tour عروض الخريطة كـ keyframes. يمكنك تسمية التوقفات، ضبط المدد، إضافة نصوص، استخدام callouts نقطة/خط/مضلع، اختيار 16:9 أو 9:16، ضبط intro/outro branding، واستيراد أو تصدير Tour JSON.

عندما يدعم المتصفح إعدادات الترميز المحددة، يستطيع OrthoViewer عرض إطارات الجولة محلياً وتصدير فيديو. هذا مفيد لتحديثات العملاء، تقارير drone mapping، شرح مواقع العمل، والعروض التقديمية.

## سيناريوهات شائعة

1. **مراجعة GeoTIFF سريعة**: افتح tiled GeoTIFF أو BigTIFF، تنقل وكبر/صغر، ثم استخدم أدوات التعليق أو الجولة عند الحاجة.
2. **مراجعة DOM / orthomosaic**: تحقق من الفواصل، الفجوات، الضبابية، الحدود، الأسطح، الحقول والتغطية؛ أضف نقاطاً وخطوطاً ومضلعات؛ صدّر GeoJSON.
3. **مقارنة GeoJSON overlay**: استورد حدود المشروع أو المعالم المعروفة، قارنها مع raster، وصدّر تعليقات جديدة.
4. **فيديو جولة للعميل**: احفظ keyframes، أضف شرحاً وهندسة، راجع التشغيل، ثم صدّر الفيديو.

## مفاهيم raster المدعومة

صُمم OrthoViewer لسير عمل tiled GeoTIFF محلي: Classic TIFF وBigTIFF indexing، مستويات IFD/subIFD، وصول إلى tiled TIFF blocks، مستويات pyramid موجودة، parsing/decoding داخل Worker، إدارة cache في المتصفح، وأنواع ضغط TIFF التي يدعمها المتصفح.

ملاحظة مهمة: يستهدف OrthoViewer حالياً **tiled GeoTIFF**. لا يدعم stripped TIFF storage، ويجب تحويله إلى tiled GeoTIFF قبل الفتح.

## الوثائق والتعليقات والطلبات

يُستخدم هذا المستودع للتوثيق، وتعليقات المنتج، وجمع متطلبات OrthoViewer. نرحب بفتح issue للمشكلات، تحسينات سير العمل، سيناريوهات GeoTIFF أو DOM محددة، أو أفكار annotation measurement وGeoJSON وvideo tour.

المستودع العام: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

يتضمن issue المفيد المتصفح ونظام التشغيل، ونوع raster، وسير العمل المطلوب، ولقطات شاشة أو ملفات عينة قابلة للمشاركة، والسلوك المتوقع في annotation measurement أو vector export أو tour editing أو video export.

## جرّب المنصة

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

أحضر ملف tiled GeoTIFF أو BigTIFF أو orthophoto أو orthomosaic واستكشفه مباشرة في المتصفح.

## الكلمات المفتاحية

عارض GeoTIFF، عارض GeoTIFF عبر الإنترنت، عارض GeoTIFF في المتصفح، عارض TIF، عارض orthophoto، عارض orthomosaic، عارض DOM، تعليق DOM، قياس DOM، عارض raster جغرافي، عارض خريطة raster، QA خرائط drone، فحص orthophoto UAV، تعليق نقطة، تعليق خط، تعليق مضلع، قياس المسافة، قياس المساحة، تصدير GeoJSON vector، تعليق Web GIS، جولة خريطة موجهة، تصدير فيديو من المتصفح، GIS محلي أولاً.
