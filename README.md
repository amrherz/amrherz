# amrherz

نسخة مجمّعة من 7 مستودعات رسمية من [Anthropic](https://github.com/anthropics)، كل واحد في مجلد خاص جوه `anthropics/`.
الملفات منسوخة كما هي (بدون تاريخ الـ commits)، وكل مستودع محتفظ برخصته الأصلية (Apache-2.0 أو MIT).

| # | المجلد | المصدر | الفكرة | النسخة (commit) |
|---|--------|--------|--------|-----------------|
| 01 | [claude-code-playground](anthropics/claude-code-playground) | [anthropics/claude-code-playground](https://github.com/anthropics/claude-code-playground) | إعدادات وأمثلة Claude Code من فريق DevRel | `569c528` |
| 02 | [skills](anthropics/skills) | [anthropics/skills](https://github.com/anthropics/skills) | Skills: تعليمات وسكربتات جاهزة لمهام متخصصة | `c82f95b` |
| 03 | [claude-plugins-official](anthropics/claude-plugins-official) | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | دليل الإضافات الرسمية لـ Claude Code | `c9308d8` |
| 04 | [launch-your-agent](anthropics/launch-your-agent) | [anthropics/launch-your-agent](https://github.com/anthropics/launch-your-agent) | مساعد لبناء Agent أولي واختباره | `d5d0ffb` |
| 05 | [knowledge-work-plugins](anthropics/knowledge-work-plugins) | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | إضافات لوظائف المبيعات والتسويق والقانون والمالية وغيرها | `cda82fc` |
| 06 | [claude-quickstarts](anthropics/claude-quickstarts) | [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) | مشاريع جاهزة لـ Claude API | `9089c6a` |
| 07 | [prompt-eng-interactive-tutorial](anthropics/prompt-eng-interactive-tutorial) | [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | دورة تفاعلية في هندسة الأوامر | `0d27754` |

> ملاحظة: بعضها يحتاج Claude Code أو مفتاح Claude API (استخدام مدفوع).
> النسخ دي ثابتة ومش بتتحدث لوحدها؛ لأحدث نسخة ارجع للمستودع الأصلي.

## التركيب في Claude Code

- **Skills:** كل الـ 19 مهارة من `anthropics/skills`، ومعاهم `launch-your-agent` و`wrap-up` من `anthropics/launch-your-agent`، منسوخين في `.claude/skills/` (21 مهارة)، وClaude Code بيحمّلهم لوحده في أي جلسة على المستودع ده.
- **Plugins:** `.claude/settings.json` بيسجّل 3 متاجر إضافات: `claude-plugins-official` و`knowledge-work-plugins` و`anthropic-agent-skills`. لتركيب إضافة: `/plugin install <اسم-الإضافة>@<اسم-المتجر>`.
- **knowledge-work-plugins:** مفعّل منها 5: productivity وengineering وdesign وpdf-viewer وcowork-plugin-management. الإضافات التانية مقفولة (`false` في `.claude/settings.json`) لأنها محتاجة أدوات شغل زي CRM أو برامج حسابات: small-business وsales وmarketing وproduct-management وbio-research وfinance وlegal وhuman-resources وcustomer-support وoperations وenterprise-search، وكمان data لأنها موجودة أصلاً على الحساب. لتشغيل أي واحدة: `claude plugin enable <الاسم>@knowledge-work-plugins`. إضافات الشركات التانية (حوالي 106) مش متركبة؛ ركّب اللي محتاجه منها بـ `/plugin install <الاسم>@knowledge-work-plugins`.
- **claude-plugins-official مفعّلة:** 37 إضافة من اللي Anthropic عاملاها (مجلد `plugins/`)، زي code-review وfeature-dev وcommit-commands وpr-review-toolkit وplugin-dev وmcp-server-dev وsecurity-guidance وأدوات اللغات (LSP). ما اتفعّلش: explanatory-output-style وlearning-output-style (بيغيّروا أسلوب الردود)، وralph-loop (بيعيد نفس المهمة في حلقة)، وtheme-examples (مثال بس)، ولا إضافات الشركات التانية.
- **launch-your-agent:** شغّله بـ `/launch-your-agent`، وبعد ما تخلص `/wrap-up`. محتاج مفتاح Claude API. الـ `.gitignore` بيمنع رفع ملفات `.env` ومجلد `my-agent/` عشان المفتاح ما يتنشرش.
- **Mods من claude-code-playground مفعّلة:** blast-radius (بيوقف الأوامر الخطيرة زي `rm -rf` ويوريك هتغيّر إيه قبل ما تشتغل)، وreplay-theater (بيعرض تعديلات الملفات اللي Claude عملها في آخر رد واحد واحد)، وtoken-weather (بيبيّن قد إيه اتملى من الـ context). متسجّلين في `.claude-plugin/marketplace.json` في أول المستودع.
