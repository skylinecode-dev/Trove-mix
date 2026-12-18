<div align="center">

# Trove Mix

**Download, translate and manage your videos, all in one native Android app.**

[English](#-overview) · [العربية](#-بالعربي)

</div>

---

## 📖 Overview

Trove Mix is a native Android app written in Kotlin. You paste a link from a supported platform, choose the quality and format you want, and the app downloads the file to your device. It can also download subtitles, translate them, and burn them into the video. Every download is kept in a manager where you can search, sort, reorder, and delete items.

The app uses **yt-dlp** to read media information and download files, and **FFmpeg** to process them (merging streams, converting formats, and burning subtitles into the video).

## ✨ Features

### 🎬 Downloading
- Paste a link into the home screen, or share a link to Trove Mix from any other app.
- The app analyzes the link first, then shows the available options: video quality, audio only, and format.
- **Auto-download on share:** when you share a link, the app can start the download right away, or open the options first, depending on your settings.
- **Playlists:** playlist links are detected and handled separately from single videos.
- **Preview before download:** an optional step that shows the video details before you download.
- Some content, especially on Instagram, may need login cookies. If they expire, the app asks you to update them.

### 💬 Subtitles and translation
- Download the subtitles that come with the video, when they are available.
- Translate the subtitles to another language before using them.
- **Burn-in:** merge the subtitles directly into the video, so they show on every player. This is done locally with FFmpeg.

### 📂 Downloads manager
- See all your finished downloads in one list.
- **Search** by title.
- **Sort** the list by the options you choose.
- **Multi-select** several items and delete them at once.
- **Reorder** items by dragging them.
- Delete single items with a confirmation step.
- **Refresh** to reload the list from storage.

### ⏱️ Live operations
- A separate screen shows what is downloading right now, with progress for each item.
- **Pause** or **cancel** a running download.
- Errors show up on the item, so you can see what went wrong.

### 🕘 History
- Keeps a list of links you analyzed recently.
- Tap a link to fill it back into the input box.

### ▶️ Built-in player
- Play any downloaded video inside the app.

### 🎨 Appearance
- **Font size:** adjust the text size from 80% to 135%.
- **Compact mode** and other layout options.
- **Sounds:** a set of sounds for taps, toggles, refresh, search, delete, errors, and update found. Each sound can be turned on or off, and the overall volume can be adjusted with a slider.

### ⚙️ Settings
- **General:** the main app options.
- **Downloads:** download behavior and the storage folder.
- **Subtitles:** subtitle language and burn-in options.
- **Cache:** see the cache size, clear it manually, or enable automatic clearing when the app opens.
- **Advanced:** performance and other advanced options.
- **Logs:** a built-in log viewer that shows errors from downloads and processing, useful when something fails.
- **About:** app version, stats, and update check.

### 🧹 Storage and cache
- Choose where downloads are saved.
- Temporary files are kept in the app cache. You can clear them from Settings.
- **Important:** do not clear the cache while a download or burn-in is running. The temporary video file may be deleted, and the job will fail.

## 🚀 How it works

1. Paste a link or share it to Trove Mix.
2. The app reads the link and lists the available options.
3. Pick a quality and format, then press download.
4. Watch the progress in the Operations screen, or leave the app and let it run in the background.
5. When it finishes, find the file in Downloads and play it, or burn subtitles into it.

## 🛡️ Privacy

- Downloads, history, and settings are stored on your device.
- Trove Mix does not send your downloads to any server of its own.
- Network requests go only to the platform you download from, and to the translation service when you use translation.

## ⚠️ Disclaimer

Trove Mix is meant for downloading content you have the right to save, such as your own uploads, content under a permissive license, or material you are allowed to keep. You are responsible for following the terms of service of each platform and the copyright laws in your country.

## 📄 License

Not specified yet.

---

<div dir="rtl">

## 🇪🇬 بالعربي

**Trove Mix** تطبيق أندرويد أصلي مكتوب بلغة Kotlin. بتلصق رابط من منصة مدعومة، وتختار الجودة والصيغة اللي تعجبك، والتطبيق بينزّل الملف على جهازك. كمان يقدر ينزّل الترجمات ويترجمها ويدمجها في الفيديو. كل تحميل بيتحفظ في مدير التحميلات، تقدر تبحث فيه وترتبه وتحذف منه.

التطبيق بيستخدم **yt-dlp** لقراءة معلومات الفيديو وتنزيله، و**FFmpeg** لمعالجة الملفات (دمج المقاطع، تحويل الصيغ، ودمج الترجمة في الفيديو).

### ✨ المميزات

**🎬 التنزيل**
- لصق الرابط في الشاشة الرئيسية، أو مشاركة الرابط للتطبيق من أي تطبيق تاني.
- التطبيق بيحلّل الرابط الأول، وبعدين بيعرض الخيارات المتاحة: جودة الفيديو، أو صوت بس، أو الصيغة.
- **التنزيل التلقائي عند المشاركة:** ممكن يبدأ التنزيل على طول، أو يفتح الخيارات الأول، حسب الإعدادات.
- **القوائم (Playlists):** روابط القوائم بتتعرف وبتتعامل بشكل منفصل عن الفيديو الواحد.
- **المعاينة قبل التنزيل:** خطوة اختيارية بتعرض تفاصيل الفيديو قبل ما تنزله.
- بعض المحتوى، خصوصاً من إنستجرام، ممكن يحتاج كوكيز تسجيل دخول. لو انتهت صلاحيتها، التطبيق بيطلب منك تحدّثها.

**💬 الترجمة**
- تنزيل الترجمات الموجودة مع الفيديو لو متاحة.
- ترجمة الترجمة للغة تانية قبل استخدامها.
- **الدمج في الفيديو:** الترجمة بتتدمج في الفيديو نفسه، فتظهر في أي مشغل. الدمج بيتم على جهازك بـ FFmpeg.

**📂 مدير التحميلات**
- كل التحميلات المكتملة في قائمة واحدة.
- **بحث** بالعنوان.
- **ترتيب** القائمة بالطريقة اللي تختارها.
- **تحديد متعدد** وحذف أكتر من عنصر مرة واحدة.
- **إعادة ترتيب** العناصر بالسحب.
- حذف عنصر واحد مع رسالة تأكيد.
- **تحديث** القائمة من التخزين.

**⏱️ العمليات الحالية**
- شاشة منفصلة بتعرض اللي بينزّل دلوقتي، مع نسبة التقدم لكل عنصر.
- **إيقاف مؤقت** أو **إلغاء** تحميل شغال.
- الأخطاء بتظهر على العنصر نفسه، عشان تعرف إيه اللي حصل.

**🕘 السجل**
- قائمة بالروابط اللي حللتها قبل كده.
- لو ضغطت على رابط بيرجع يتكتب في خانة الإدخال.

**▶️ المشغل المدمج**
- تشغيل أي فيديو متحمل من جوه التطبيق.

**🎨 المظهر**
- **حجم الخط:** من 80% لـ 135%.
- **الوضع المضغوط** وخيارات تانية للشكل.
- **الأصوات:** مجموعة أصوات للنقر والتبديل والتحديث والبحث والحذف والأخطاء ووجود تحديث. كل صوت تقدر تشغله أو توقفه، ومستوى الصوت بشريط منفصل.

**⚙️ الإعدادات**
- **عام:** الإعدادات الأساسية للتطبيق.
- **التنزيلات:** طريقة التنزيل ومكان الحفظ.
- **الترجمة:** لغة الترجمة وخيارات الدمج.
- **الكاش:** عرض حجمه، ومسحه يدوياً، أو مسحه تلقائياً عند فتح التطبيق.
- **متقدم:** خيارات الأداء وإعدادات تانية.
- **السجلات:** عارض سجلات مدمج بيعرض أخطاء التنزيل والمعالجة، مفيد لما حاجة تفشل.
- **حول:** نسخة التطبيق، وإحصائيات، وفحص التحديثات.

**🧹 التخزين والكاش**
- تقدر تختار المكان اللي التحميلات بتتحفظ فيه.
- الملفات المؤقتة بتتحفظ في كاش التطبيق، وتقدر تمسحها من الإعدادات.
- **مهم:** متمسحش الكاش وفيه تنزيل أو دمج ترجمة شغال. الملف المؤقت ممكن يتمسح، والعملية تفشل.

### 🚀 طريقة الاستخدام
1. الصق الرابط أو شاركه مع Trove Mix.
2. التطبيق بيقرأ الرابط ويعرض الخيارات.
3. اختار الجودة والصيغة، واضغط تنزيل.
4. تابع التقدم من شاشة العمليات، أو سيب التطبيق يشتغل في الخلفية.
5. لما يخلص، دور على الملف في التحميلات وشغله، أو ادمج فيه الترجمة.

### 🛡️ الخصوصية
- التحميلات والسجل والإعدادات بتتحفظ على جهازك.
- Trove Mix ما بيبعتش تحميلاتك لأي سيرفر تبعه.
- طلبات الشبكة بتروح للمنصة اللي بتنزل منها، وخدمة الترجمة لما تستخدم الترجمة.

### ⚠️ تنويه
Trove Mix مخصص لتنزيل المحتوى اللي ليك حق تحفظه، زي فيديوهاتك أنت، أو محتوى برخصة تسمح بده، أو مواد مسموح لك تحتفظ بيها. إنت مسؤول عن الالتزام بشروط كل منصة وقوانين حقوق النشر في بلدك.

</div>
