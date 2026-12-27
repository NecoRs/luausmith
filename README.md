# LuauSmith

![LuauSmith](.claude-plugin/icon.png)

شريك تطوير لصانع ألعاب Roblox الذي يعمل وحده: يبني الأنظمة كاملة، ويحميها من المستغلين، ويحفظ بيانات اللاعبين بأمان، ويمنع تسرب الذاكرة، ويشتغل داخل Studio إذا كان متصلًا.

## المهارات

| المهارة | متى تعمل | مثال |
| --- | --- | --- |
| `roblox-partner` | بناء نظام أو تعديله أو اختيار مكتبة | «ابنِ نظام Inventory» |
| `roblox-security` | الثغرات والاستغلال والـ backdoors، والفحص قبل النشر | «افحص أمان لعبتي» |
| `roblox-data` | الحفظ والعملات والمشتريات والتبادل | «اللاعبين يدبلون الأغراض» |
| `roblox-performance` | اللاق وتسرب الذاكرة وخفة الأجهزة | «اللعبة تعلق على الجوال» |
| `roblox-debug` | خطأ أو سلوك غير متوقع | «يطلع لي attempt to index nil» |
| `roblox-updates` | جديد المنصة وحالة الميزات | «وش الجديد في Roblox؟» |

تعمل المهارات تلقائيًا حسب طلبك، ولا تحتاج إلى كتابة اسمها.

## كيف يعمل

- السيرفر يقرر دائمًا، وكل ما يصل من اللاعب يُفحص.
- يتحقق من كل API في توثيق Roblox الرسمي قبل استخدامه.
- يسألك قبل النشر، أو حذف البيانات، أو إضافة شيء من خارج المشروع.
- يقول بوضوح ماذا اختبر وماذا لم يختبر.

## الربط مع Roblox Studio

خادم MCP مدمج في Roblox Studio ويعمل على جهازك فقط، لذلك يحتاج Claude Desktop أو Claude Code على الجهاز نفسه. التفعيل من Studio: **Assistant** ثم **…** ثم **Manage MCP Servers** ثم **Enable Studio as MCP server**، وبعدها **Quick connect**.

بدون الربط يعمل البلقن بشكل طبيعي، ويعطيك Claude الأكواد وخطوات إضافتها بيدك.

## In English

A Claude plugin with six skills for solo Roblox developers: building systems, security against exploiters, player data and economy, performance and memory leaks, debugging, and platform updates. It checks engine APIs in the official Roblox documentation, reports honestly what was tested, and replies in the language you write in.

It contains only text and one image, runs no programs of its own, and needs no account.

## الخصوصية والرخصة

LuauSmith لا يجمع أي بيانات. التفاصيل في [سياسة الخصوصية](PRIVACY.md). LuauSmith collects no data: see the [privacy policy](PRIVACY.md).

للمشاكل والأسئلة: [GitHub Issues](https://github.com/NecoRs/luausmith/issues). لا تكتب في البلاغ أي معلومات سرية.

الرخصة MIT، ونصها في [LICENSE](LICENSE). مستقل وليس تابعًا لـ Roblox Corporation. Not affiliated with Roblox Corporation.
