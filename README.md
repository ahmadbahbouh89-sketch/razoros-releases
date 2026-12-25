# RazorOS

**A free desktop operating system with its own kernel, made for Python developers and for everyday use, in English and Arabic.**

[**Download the newest version**](https://github.com/ahmadbahbouh89-sketch/razoros-releases/releases/latest) · [Report a problem](https://github.com/ahmadbahbouh89-sketch/razoros-releases/issues) · [العربية](#العربية)

![Four RazorOS screens: the themes page, Thunderbolt Web Browser, the start menu and Falcon Mail](images/razoros-2.9.jpg)

## What is inside

- **Python, ready offline:** Python 3.12 with NumPy, pandas and matplotlib, Forge Code Editor with a debugger, and Ember Python Notebooks
- **Developer tools:** Git and GitHub, SSH, a terminal, network tools, and a local server with Apache, PHP and MariaDB
- **Bazaar App Store:** 25 free languages and tools, such as C++, Java, Node.js, Go and Rust
- **Thunderbolt Web Browser:** tabs, bookmarks, private tabs and JavaScript
- **Office and mail:** Quill Documents, Lattice Tables and Stage Presentations work with Word, Excel and PowerPoint files, and Falcon Mail holds several accounts
- **Flint AI Assistant:** online with your own key, or with models that run on your computer
- **Rewind:** restore points and earlier versions of your files
- **Your look:** 16 themes, each light and dark, and moving wallpapers
- **Private:** no RazorOS account, no advertising and no tracking

## What you need

| Part | Needed |
| --- | --- |
| Processor | 64-bit Intel or AMD. Phones, Raspberry Pi and Macs with Apple chips do not work. |
| Memory | 2 GB or more. The offline AI models need more. |
| USB stick | 1 GB or more. It will be erased. |
| Internet | A cable with a common Intel or Realtek chip, a phone on its USB cable, or some USB Wi-Fi adapters |

You can also try it in a virtual machine such as VirtualBox. Choose the type **Other, 64-bit**, with 2048 MB of memory.

## Start from a USB stick

1. Download the `.iso` file and the PDF guide from the [newest release](https://github.com/ahmadbahbouh89-sketch/razoros-releases/releases/latest).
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
- Do not use the browser for banking or important passwords yet, because its engine does not have the newest security fixes.

## Updates

Open **Settings > System > Update**. Every version is signed, and the earlier one is kept to go back to.

## Help

Open Volt Terminal, type `check` and take a photo of the result. Then describe what happened under [Issues](https://github.com/ahmadbahbouh89-sketch/razoros-releases/issues). Everyone can read it, so leave out private details.

## Terms

RazorOS is free to use at home and at work, and you may share the unchanged file free of charge. The full terms and the privacy policy are in the PDF guide. Parts made by others keep their own licences, listed in **Settings > System > About this computer > Licences**.

---

<div dir="rtl">

## العربية

**‏RazorOS نظام تشغيل مجاني لسطح المكتب بنواة خاصة به، صُنع لمطوّري بايثون وللاستخدام اليومي، بالعربية والإنجليزية.**

### ماذا يحتوي

- **بايثون جاهز دون إنترنت:** ‏Python 3.12 مع NumPy وpandas وmatplotlib، ومحرر شيفرة مع مصحح أخطاء، ودفاتر
- **أدوات المطورين:** ‏Git وGitHub وSSH وطرفية وأدوات شبكة وخادم محلي
- **متجر Bazaar:** ‏25 لغة وأداة مجانية
- **متصفح Thunderbolt** وبريد Falcon وتطبيقات مكتبية تفتح ملفات Word وExcel وPowerPoint
- **المساعد الذكي Flint:** عبر الإنترنت بمفتاحك الخاص، أو بنماذج تعمل على حاسوبك
- **الخصوصية:** لا حساب لدى RazorOS، ولا إعلانات، ولا تتبع

### ما تحتاج إليه

- معالج Intel أو AMD بنظام 64 بت، وذاكرة 2 غيغابايت أو أكثر
- ذاكرة USB بسعة 1 غيغابايت أو أكثر، وسيُمحى كل ما عليها

### البدء

1. نزّل ملف ISO ودليل PDF العربي من [أحدث إصدار](https://github.com/ahmadbahbouh89-sketch/razoros-releases/releases/latest).
2. افتح Rufus في ويندوز، واختر ذاكرة USB وملف ISO، ثم اختر **DD image** عند السؤال.
3. احفظ مفتاح استرداد BitLocker إن كان مفعّلًا، ثم أوقف Secure Boot.
4. أعد التشغيل واختر ذاكرة USB من قائمة الإقلاع.

### قبل التثبيت

- اختُبر RazorOS غالبًا في أجهزة افتراضية، وقد لا يعرف بعض أجزاء حاسوبك بعد.
- **التثبيت يمحو كامل القرص الذي تختاره.** لا تختر أبدًا القرص الذي عليه ويندوز أو ملفاتك.
- لا تستخدم المتصفح للأعمال المصرفية أو لكلمات المرور المهمة بعد، لأن محركه لا يتضمن أحدث إصلاحات الأمان.

</div>
