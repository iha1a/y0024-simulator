# محاكي لوحة الاتصالات Y-0024

محاكي تفاعلي لمجموعة تدريب الاتصالات التماثلية والرقمية **Yildirim Y-0024**. أعمل فيه على تجارب المخبر الاثنتي عشرة كأنني أمام البورد: توصيل، وتشغيل، وضبط، وقياس، من الآيباد أو الموبايل أو الحاسوب، بلا تنزيل ولا تسجيل.

**جرّبيه هنا:** https://iha1a.github.io/y0024-simulator/

![المحاكي: مرشح التمرير المنخفض على الراسم، ومقابض المولّد](screenshot.png)

## تحميله

| الطريقة | لمن | كيف |
|---|---|---|
| **الموقع** | كل الأجهزة | افتحي الرابط. ولإضافته إلى الشاشة الرئيسية: في Safari زر المشاركة، وفي Chrome القائمة ⋮. بعد أول فتح يعمل بلا إنترنت. |
| **ملف HTML واحد** | الحاسوب | افتحي [y0024-simulator.html](y0024-simulator.html) واضغطي زر التنزيل، ثم افتحي الملف في المتصفح. فيه كل شيء مع الخط، ويعمل بلا إنترنت. على الآيفون لا تعمل الملفات المحلية، فاستعملي الرابط. |

## المشكلة

أنا طالبة هندسة معلوماتية في السنة الثالثة. في العملي لمادة أساسيات الاتصالات نطبّق اثنتي عشرة تجربة على هذا البورد: المهتزات، ومرشحات التمرير العالي والمنخفض وتمرير الحزمة، والتعديل المطالي، والتعديل المطالي مع كبت الحامل، والتعديل الترددي.

البورد موجود في المخبر فقط، فلم أكن أستطيع التدرّب على التوصيل في البيت. كنت أحفظ القوانين، لكن أمام البورد لا أعرف أين أضع كل سلك: أي وحدة تغذية، وأي مقبس على أي لوحة، وأين أوصل الراسم.

## الحل

رسمتُ البورد كما هو في المخبر، من صوره ومن رسوم مقرر العملي:

- **الوحدة الأساسية:** PS01 وPS02 وPS03، وOSC01 (RF OSCILLATOR) وOSC02 (DATA OSCILLATOR)، وFG01 وFG02، بأسماء المقابس المطبوعة عليها (SINUS، T/S، SQUARE...).
- **اللوحات الثلاث:** Y-0024/001 (OSCILLATORS وFILTERS)، وY-0024/002 (AM وDSB)، وY-0024/003 (FREQUENCY MODULATOR وDEMODULATOR)، وكل تجربة في مكانها مع التجارب المجاورة لها، كما في المخبر.
- **الراسم** بقناتين CH1 وCH2 وGND.

ألمس مقبساً ثم مقبساً آخر فيُرسم السلك، ولون السلك يتبع وظيفته: الأحمر للموجب، والأزرق للسالب، والأسود للأرضي، والأصفر للإشارة، والأخضر للراسم.

### كيف يتحقق من التوصيل

لا يقارن المحاكي الأسلاك سلكاً سلكاً، بل يقارن **الدارة**: يجمع المقابس الموصولة ببعضها في مجموعات (بخوارزمية union-find)، ومنها الوصلات الداخلية في اللوحة نفسها، مثل خط الأرضي، والمقبس GND تحت Fc الموصول بـ Fm في لوحة AM. ثم يقارن هذه المجموعات بمجموعات الحل الصحيح.

لذلك يقبل كل توصيل صحيح مهما كان ترتيب الأسلاك، مثل تبديل CH1 وCH2، أو استعمال FG02 بدل FG01، أو تغذية لوحتين بالتسلسل. ويشرح كل خطأ بسببه: قِصَر بين مخرجين، أو جهد تغذية خطأ، أو لوحة تجربة أخرى، أو SQUARE بدل T/S.

بعد التوصيل الصحيح أشغّل القاطع الرئيسي، فيعمل الراسم.

## ماذا أفعل بعد التوصيل

كل تجربة ثلاث محطات: **الفكرة**، ثم **التوصيل** (خطوة بخطوة أو وحدي)، ثم **التجربة**:

- **المقابض** دائرية وحولها أرقامها: أضغط الرقم فيدور المقبض إليه، أو أديره بالسحب أو بعجلة الفأرة أو بالأسهم.
- **الراسم:** ‏VOLTS/DIV وTIME/DIV وPOSITION والقدح وAC/DC/GND وAutoset، ومؤشرات تبيّن Vpp وVp والدور، وVmax وVmin في AM.
- **الدارة من الداخل:** أقصر J1 وJ2، وأحرّك القلب داخل الوشيعة، وأرصّ لفّاتها، وأضغط الكريستالة، وأرى القيم قبل التغيير وبعده.
- **القانون:** لكل تجربة قانونها الحي: ألمس رمزاً فيه فيظهر المقبض الذي يحرّكه، وأرى كيف يتغيّر الناتج، ثم أركّب القانون قطعة قطعة من ذاكرتي.
- **قياساتي:** أسجّل كل قراءة في جدول، ومنه منحنى الربح، وتردد القطع، ونسبة الخطأ عن النظري.

الأرقام من دفتر المخبر، وما لم يقسه الدفتر مأخوذ من المقرر ومكتوب بجانبه. رصّ الوشيعة والضغط على الكريستالة تقريبيان.

## القاعدة التي جعلتني أحفظ التوصيل

قبل أي سلك ثلاثة أسئلة: **من يغذّي؟ من يعطي الإشارة؟ أين أنظر؟** وأجوبتها في التجارب الاثنتي عشرة خمس عائلات فقط:

| التجارب | التغذية | الإشارة |
|---|---|---|
| المهتزات | PS03: ‏+12V والأرضي | لا شيء، المهتز يولّد إشارته |
| المرشحات | PS03: ‏±12V (المضخم 741) | FG01 (T/S) إلى FG |
| AM وفكّه | بلا تغذية (عناصر غير فعالة) | OSC01 (SINUS) إلى Fc، وFG01 إلى Fm |
| DSB وفكّه | PS03: ‏±12V (MC1496) | OSC01 إلى Fc (وإلى Fc الفاك)، وFG01 إلى Fm |
| FM وفكّه | PS02: ‏±5V | FG01 إلى Fm فقط، والحامل من VCO |

والراسم دائماً: CH1 على الدخل، وCH2 على الخرج، وGND إلى أرضي اللوحة.

## التقنية

- ملف HTML واحد: SVG للبورد، وJavaScript عادي بلا مكتبات ولا خادم، وخطا Amiri وIBM Plex Sans Arabic.
- القراءات والتجارب التي وصّلتها تُحفظ في المتصفح نفسه (localStorage).
- رابط مباشر لكل تجربة، مثل `#e21` للتعديل المطالي.
- الموقع تطبيق ويب قابل للتثبيت (manifest وservice worker)، فيعمل بلا إنترنت بعد أول فتح.
- الخطان Amiri وIBM Plex Sans Arabic مرخّصان برخصة SIL Open Font License، ونصّاها في `FONT-LICENSE-Amiri-OFL.txt` و`FONT-LICENSE-IBM-Plex-OFL.txt`.
- رموز القوانين بخط STIX، ورخصته في `FONT-LICENSE-STIX.txt`.

**تشغيله محلياً:** افتحي `index.html` في أي متصفح.

**على الآيباد أو الآيفون:** افتحي الرابط في Safari، ثم زر المشاركة، ثم «إضافة إلى الشاشة الرئيسية».

## ملاحظات

- المحتوى من مقرر العملي ودفتر المخبر وصور البورد. القيم في صفحات التجارب مقاسة في مخبرنا، وقد تختلف قليلاً من بورد لآخر.
- مشروع للتعلّم، غير تابع لشركة Yildirim Elektronik.

---

## English

An interactive wiring simulator for the **Yildirim Y-0024** analog and digital communication training set, built so I could practise wiring the 12 lab experiments (oscillators, active filters, AM, DSB, FM) at home, the way I do them on the real board.

- The board, units, jack names and positions follow photos of the real lab board.
- Wiring is checked as a circuit, not wire by wire: connected jacks are merged with union-find (including links printed inside each panel) and compared with the solution's nets, so any equivalent wiring is accepted and every mistake is explained.
- Wire it step by step or on your own, switch the main power on, then turn the real knobs: generators, VOLTS/DIV, TIME/DIV, trigger. Every trace is computed live, with cursors for Vpp, Vp and period.
- Short the jumpers, move the coil core or squeeze the crystal and compare before and after. Log your own readings to get the gain curve, cutoff and error.
- Every law is live: tap a symbol to get the knob behind it, watch the result change, then rebuild the formula from memory.
- One self-contained HTML file, no dependencies. Readings are stored in `localStorage`.
