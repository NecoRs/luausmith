# LuauSmith

![LuauSmith](.claude-plugin/icon.png)

شريك تطوير لصانع ألعاب Roblox الذي يعمل وحده: يبني الأنظمة كاملة، ويحميها من المستغلين، ويحفظ بيانات اللاعبين بأمان، ويمنع تسرب الذاكرة.

## المهارات

| المهارة | متى تعمل | مثال |
| --- | --- | --- |
| `roblox-partner` | بناء نظام أو تعديله | «ابنِ نظام Inventory» |
| `roblox-security` | الثغرات والاستغلال والـ backdoors، والفحص قبل النشر | «افحص أمان لعبتي» |
| `roblox-data` | الحفظ والعملات والمشتريات والتبادل | «اللاعبين يدبلون الأغراض» |
| `roblox-performance` | اللاق وتسرب الذاكرة وخفة الأجهزة | «اللعبة تعلق على الجوال» |
| `roblox-debug` | خطأ أو سلوك غير متوقع | «يطلع لي attempt to index nil» |
| `roblox-updates` | جديد المنصة وحالة الميزات | «وش الجديد في Roblox؟» |

تعمل المهارات تلقائيًا حسب طلبك، ولا تحتاج إلى كتابة اسمها.

## كيف يعمل

- السيرفر يقرر دائمًا، وكل ما يصل من اللاعب يُفحص.
- يتحقق من كل API في توثيق Roblox الرسمي قبل استخدامه.
- النشر، وحذف بيانات اللاعبين، وإضافة أي شيء من خارج المشروع: خطوات يتركها لك.
- يقول بوضوح ماذا اختبر وماذا لم يختبر.

## ماذا يقرأ وماذا يغيّر

- **محتواه:** نصوص وصورة واحدة. لا يشغّل برامج، ولا يضيف بلقنات أو مكتبات أو خوادم.
- **يقرأ:** الكود الذي تشاركه، وصفحات عامة للتأكد من المعلومات: توثيق Roblox ومنتدى المطورين وموقع Luau الرسمي، وبحث الويب عند الحاجة. لا يأخذ تعليماته من أي صفحة.
- **يرسل:** لا شيء. لا يطلب مفاتيح ولا كلمات مرور.
- **يغيّر:** ما تطلبه فقط. إذا كنت قد ربطت أدوات Studio الرسمية بنفسك، يعدّل المكان المفتوح حسب طلبك. بدونها يعطيك الأكواد وتضيفها بيدك.

## In English

A Claude plugin with six skills for solo Roblox developers: building systems, security against exploiters, player data and economy, performance and memory leaks, debugging, and platform updates. It checks engine APIs in the official Roblox documentation, reports honestly what was tested, and replies in the language you write in.

**What it reads and changes.** The plugin is text and one image. It runs no programs, adds no other plugins, libraries or servers, and asks for no keys. It reads the code you share and looks up facts on public pages (the Roblox documentation and developer forum, the Luau website, and web search when needed); its instructions are all in this repository. It sends your code and data nowhere. It changes only what you ask for: if you have connected Roblox's own Studio tools yourself, it can edit the open place at your request; otherwise it gives you the code to add by hand.

### Three prompts to try

1. "Build an inventory system for my Roblox game with saving." You get every script, where each one goes, and what was not tested.
2. "Check this RemoteEvent handler for exploits." Paste the script; you get the weaknesses by severity and the corrected code.
3. "My game slows down after an hour." You get the likely leak, how to confirm it, and the fix.

### If something goes wrong

- **A skill does not start:** say that the question is about Roblox, or name the skill, for example "use roblox-security".
- **The answer says "not verified":** Claude could not reach the documentation. Check that API before you publish.
- **Code gives an error:** paste the full text from Output with the script.

## الخصوصية والرخصة

LuauSmith لا يجمع أي بيانات. التفاصيل في [سياسة الخصوصية](PRIVACY.md). LuauSmith collects no data: see the [privacy policy](PRIVACY.md).

للمشاكل والأسئلة: [GitHub Issues](https://github.com/NecoRs/luausmith/issues). لا تكتب في البلاغ أي معلومات سرية.

الرخصة MIT، ونصها في [LICENSE](LICENSE). مستقل وليس تابعًا لـ Roblox Corporation. Not affiliated with Roblox Corporation.
