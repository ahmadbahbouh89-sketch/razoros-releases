# RazorOS

**A free desktop operating system with its own kernel, made for Python developers and for everyday use, in 22 languages.**

[**Download the newest version**](https://github.com/ahmadbahbouh89-sketch/razoros-releases/releases/latest) · [PDF guide](guides/RazorOS-Guide.pdf) · [Report a problem](https://github.com/ahmadbahbouh89-sketch/razoros-releases/issues) · [العربية](#العربية)

![Four RazorOS 4.0 screens: the desktop, the Start menu, Reel Video Player and Almanac Calendar & Contacts](images/razoros-4.0.jpg)

## What is inside

- **Python, ready offline:** Python 3.12 with NumPy, pandas and matplotlib, Forge Code Editor with a debugger, and Ember Python Notebooks. New projects start in one click: a website, data, a game or a window app
- **Developer tools:** Git and GitHub, SSH, a terminal, network tools, and a local server with Apache, PHP and MariaDB
- **Bazaar App Store:** 25 free languages and tools, such as C++, Java, Node.js, Go and Rust
- **Thunderbolt Web Browser:** tabs, bookmarks, private tabs and JavaScript
- **Office and mail:** Quill Documents, Lattice Tables and Stage Presentations work with Word, Excel and PowerPoint files, and Falcon Mail holds several accounts
- **Wizard Converter:** pictures, documents, video and sound into other formats. Video and sound need the free FFmpeg from Bazaar
- **Reel Video Player and Cue Screen Recorder:** films with subtitles in two languages at once, and recordings of your screen with sound. Most video files need FFmpeg too
- **Almanac Calendar & Contacts:** events, reminders and birthdays, and your Google or Outlook calendar for reading
- **Beam Phone Link:** scan a QR code to send files and photos between your phone and computer, on your own network
- **Periscope Remote Desktop:** see and control another computer that runs a VNC server. VNC is not encrypted
- **Autopilot Automatic Tasks:** backups, cleaning, scripts and reminders on a schedule
- **Shield Firewall and Guest mode:** choose which programs may use the internet, and lend your computer: what a guest did disappears at sign-out
- **Flint AI Assistant:** online with your own key, or with models that run on your computer
- **Rewind:** restore points and earlier versions of your files
- **22 languages, with their keyboards:** English, Arabic, French, Spanish, German, Portuguese, Italian, Turkish, Russian, Ukrainian, Polish, Dutch, Indonesian, Swedish, Danish, Norwegian, Czech, Slovak, Hungarian, Chinese (simplified), Japanese and Korean. Most translations were made by AI; the policy, terms and guide are in English and Arabic
- **Your look:** 16 themes, each light and dark, 12 new wallpapers, and 12 fonts or your own
- **Private:** no RazorOS account, no advertising and no tracking

## What you need

| Part | Needed |
| --- | --- |
| Processor | 64-bit Intel or AMD. Phones, Raspberry Pi and Macs with Apple chips do not work. |
| Memory | 2 GB or more. The offline AI models need more. |
| USB stick | 1 GB or more. It will be erased. |
| Internet | A cable with a common Intel or Realtek chip, a phone on its USB cable, or some USB Wi-Fi adapters |

You can also try it in a virtual machine such as VirtualBox. Choose the type **Other/Unknown (64-bit)**, with 4096 MB of memory and a virtual disk of 20 GB. From 4.0 on, you can press **Install** in **Settings > System > Storage**, then shut down and take the ISO out. For Beam Phone Link, set the network to **Bridged Adapter**.

## Start from a USB stick

1. Download the `.iso` file from the [newest release](https://github.com/ahmadbahbouh89-sketch/razoros-releases/releases/latest), and read the [PDF guide](guides/RazorOS-Guide.pdf).
2. Copy everything you need from the USB stick, because it will be erased.
3. In Windows, open Rufus, choose the stick and the ISO, and press **Start**. When Rufus asks how to write it, choose **DD image**.
4. If Windows encrypts your disk with BitLocker, save the recovery key first. Then turn **Secure Boot** off in the firmware settings.
5. Restart, open the boot menu, and choose the USB stick, the entry with **UEFI**.

RazorOS runs from the stick, so nothing on your disks changes unless you set up or install it there.

## Before you install

- RazorOS was tested mostly in virtual machines. Your computer may have parts that it does not know yet.
- **Setting up or installing on a disk erases that whole disk.** Never choose the disk that has Windows or your files.
- RazorOS does not run Windows or Linux desktop programs.
- Built-in Wi-Fi, 3D graphics, cameras and printers on a USB cable do not work yet.
- Do not use the browser for banking or important passwords yet. Its engine gets security fixes only with a new version of RazorOS, so it can be behind other browsers.

## Updates

Open **Settings > System > Update**. From version 3.5 on, only the parts that changed are downloaded; from 2.9 it is a full download. Every version is signed, and the earlier one is kept to go back to. Back up your files first.

If your virtual machine starts from the ISO file, attach the new ISO in place of the old one. Your files stay on the virtual disk. Do not set up, install on or format that disk again, because that erases it.

## Help

Open Volt Terminal, type `check` and take a photo of the result. Then describe what happened under [Issues](https://github.com/ahmadbahbouh89-sketch/razoros-releases/issues). Everyone can read it, so leave out private details.

## Support RazorOS

RazorOS is free. If you like it, you can help it grow. A donation is a gift: it buys nothing and cannot be taken back.

- **TON wallet**, such as Tonkeeper. Send only TON, or USDT on the TON network; anything else is lost:

  ```
  UQDNZawPdX4SOpyJ29Hn2ecYPHKFqnR43Mw9zrsrKKqWHnlg
  ```
- **Western Union:** the details are in RazorOS, under **Donate** on the desktop

## Terms

RazorOS is free to use at home and at work, and you may share the unchanged file free of charge. The full terms and the privacy policy are in the PDF guide. Parts made by others keep their own licences, listed in **Settings > System > About this computer > Licences**.

---

<div dir="rtl">

## العربية

**‏RazorOS نظام تشغيل مجاني لسطح المكتب بنواة خاصة به، صُنع لمطوّري بايثون وللاستخدام اليومي، بـ22 لغة منها العربية.**

### ماذا يحتوي

- **بايثون جاهز دون إنترنت:** ‏Python 3.12 مع NumPy وpandas وmatplotlib، ومحرر شيفرة مع مصحح أخطاء، ودفاتر
- **أدوات المطورين:** ‏Git وGitHub وSSH وطرفية وأدوات شبكة وخادم محلي
- **متجر Bazaar:** ‏25 لغة وأداة مجانية
- **متصفح Thunderbolt** وبريد Falcon وتطبيقات مكتبية تفتح ملفات Word وExcel وPowerPoint
- **‏Wizard Converter:** يحوّل الصور والمستندات والفيديو والصوت إلى صيغ أخرى. يحتاج الفيديو والصوت إلى FFmpeg المجاني من Bazaar
- **مشغّل الفيديو Reel ومسجّل الشاشة Cue:** أفلام بترجمتين معًا، وتسجيل الشاشة مع الصوت. تحتاج معظم ملفات الفيديو إلى FFmpeg أيضًا
- **التقويم وجهات الاتصال Almanac:** مواعيد وتذكيرات وأعياد ميلاد، وتقويم Google أو Outlook للقراءة
- **ربط الهاتف Beam:** امسح رمز QR وانقل الملفات والصور بين الهاتف والكمبيوتر داخل شبكتك
- **سطح المكتب البعيد Periscope:** شاهد كمبيوترًا آخر عليه خادم VNC وتحكّم به. اتصال VNC غير مشفّر
- **المهام التلقائية Autopilot:** نسخ احتياطي وتنظيف وبرامج وتذكيرات في مواعيدها
- **الجدار الناري Shield ووضع الضيف:** اختر البرامج التي يُسمح لها بالإنترنت، وأعِر حاسوبك ويختفي ما فعله الضيف عند خروجه
- **المساعد الذكي Flint:** عبر الإنترنت بمفتاحك الخاص، أو بنماذج تعمل على حاسوبك
- **‏22 لغة مع لوحات مفاتيحها:** معظم الترجمات بالذكاء الاصطناعي، والسياسة والشروط والدليل بالعربية والإنجليزية
- **المظهر:** ‏16 سمة فاتحة وداكنة، و12 خلفية جديدة، و12 خطًا أو خطك الخاص
- **الخصوصية:** لا حساب لدى RazorOS، ولا إعلانات، ولا تتبع

### ما تحتاج إليه

- معالج Intel أو AMD بنظام 64 بت، وذاكرة 2 غيغابايت أو أكثر
- ذاكرة USB بسعة 1 غيغابايت أو أكثر، وسيُمحى كل ما عليها

### البدء

1. نزّل ملف ISO من [أحدث إصدار](https://github.com/ahmadbahbouh89-sketch/razoros-releases/releases/latest)، واقرأ [دليل PDF العربي](guides/RazorOS-Guide-Arabic.pdf).
2. افتح Rufus في ويندوز، واختر ذاكرة USB وملف ISO، ثم اختر **DD image** عند السؤال.
3. احفظ مفتاح استرداد BitLocker إن كان مفعّلًا، ثم أوقف Secure Boot.
4. أعد التشغيل واختر ذاكرة USB من قائمة الإقلاع.

### قبل التثبيت

- اختُبر RazorOS غالبًا في أجهزة افتراضية، وقد لا يعرف بعض أجزاء حاسوبك بعد.
- **التثبيت يمحو كامل القرص الذي تختاره.** لا تختر أبدًا القرص الذي عليه ويندوز أو ملفاتك.
- لا تستخدم المتصفح للأعمال المصرفية أو لكلمات المرور المهمة بعد، فمحركه لا يحصل على إصلاحات الأمان إلا مع إصدار جديد من RazorOS، وقد يتأخر عن المتصفحات الأخرى.

### التحديث

افتح **الإعدادات > النظام > التحديث**. ابتداءً من الإصدار 3.5 تُنزَّل الأجزاء التي تغيّرت فقط، أما من 2.9 فالتنزيل كامل. انسخ ملفاتك احتياطيًا أولًا.

إذا كان جهازك الافتراضي يبدأ من ملف ISO، فضع ملف ISO الجديد مكان القديم. تبقى ملفاتك على القرص الافتراضي. لا تُعِد إعداد ذلك القرص أو التثبيت عليه أو تهيئته، لأن ذلك يمحوه.

### ادعم RazorOS

‏RazorOS مجاني، ويمكنك مساعدته على النمو. التبرع هدية: لا يشتري شيئًا ولا يُسترد.

- **محفظة TON** مثل Tonkeeper. أرسل TON أو USDT على شبكة TON فقط، وأي شيء آخر يضيع. العنوان موجود أعلاه في قسم [Support RazorOS](#support-razoros).
- **‏Western Union:** التفاصيل داخل RazorOS عند الضغط على **تبرّع** على سطح المكتب

</div>
