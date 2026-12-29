# LAB 54 — مختبر هندسة إلكترونيات القدرة والمحركات الكهربائية | Power Electronics & Electric Drives Engineering Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

- المعاينة / Preview: https://murtaza-omr.github.io/lab-power-electronics-drives/
- المستودع / Repository: https://github.com/Murtaza-omr/lab-power-electronics-drives
- المنصة الموحدة / Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى / Developer Mortada platform: https://murtaza-omr.github.io/

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) ضمن MURTAZA ENGINEERING & TECHNOLOGY LABS، بلوحة تحكم حية في الصدارة بـ18 مؤشراً محسوباً من مدخلاتك، ورسوم canvas حية، وتصدير CSV/JSON بوسوم مصدر ووحدات، وسجل أحداث، ومساعد صابونة AI داخل المختبر (إجابات محلية لأسئلة المختبر المعروفة من بياناتك الحية، وما عداها عبر موقع صابونة، بلا أي حقل مفتاح API، وسجل الأسئلة المحلية لا يُرسل للخادم). القيم الافتراضية أمثلة تعليمية قابلة للتحرير، ليست بيانات مصنّع ولا قياسات ولا تصميم منتج ولا سلامة كهربائية. أي قسم غير صالح يمسح مؤشراته ويظهر تحذيراً بدل قيم قديمة. مؤشرا PF وTHD-I يأتيان افتراضياً من عيّنة موجة اصطناعية موسومة حتى تستبدلها ببياناتك.

### الأقسام والمعادلات
1. **محولات DC–DC** — Buck ‏`D=Vout/Vin`، Boost ‏`D=1−Vin/Vout`، Buck-Boost ‏`D=Vout/(Vin+Vout)` (مقدار، عاكس قطبية)، تموّج محث ΔiL بتوازن فولت-ثانية، حد CCM/DCM ‏(Lcrit وK/Kcrit)، تموّج مكثف تقريبي موسوم بلا ESR، إجهادات مفتاح/دايود مثالية، وكفاءة من خسائر تدخلها (موسومة).
2. **المقوّمات** — جسر أحادي الطور بحمل مقاوم `Vdc=2√2/π·Vrms` وعامل تموّج وPIV، جسر ثلاثي الطور `Vdc=3√2/π·VLL≈1.350·VLL`، وثايرستور `Vdc=Vdc0·cosα` بتوصيل مستمر مفترض موسوم وPF تقريبي `≈0.955·cosα`.
3. **عاكس SPWM** — موجة جهد طور (±Vdc/2) مولّدة عددياً بمقارنة جيبية-مثلثية، أساسي وتوافقيات بـDFT من العيّنات حتى التوافقية 200، THD كلي غير مرشّح من RMS وTHD نطاق DFT، تحذير فوق تضمين، وخطأ زمن ميت تقريبي موسوم.
4. **محرك DC بمقطّع** — `Va=D·Vbus`، `Va=ke·ω+Ra·Ia`، `Te=kt·Ia` ‏(kt=ke SI)، خط سرعة-عزم، تيار بدء بلا تحديد (تعليمي، خطر فعلياً)، وكفاءة نقطة التشغيل.
5. **محرك حثّي V/f** — `ns=120f/P`، عزم مقنّن، منحنى Kloss تقريبي موسوم `T=2Tmax/(s/sb+sb/s)`، نسبة V/f، جهد تشغيل مسقوف فوق التردد الأساسي (إضعاف مجال)، وتيار خط من كفاءة وPF تدخلهما.
6. **خسائر وحرارة** — توصيل تقريبي موسوم `Von·Iavg`، تبديل `(Eon+Eoff)·fsw`، استرداد دايود، حرارة وصلة بسلسلة Rth مستقرة، Rth مبدّد مطلوبة لهدف Tj، وهامش تخفيض.
7. **مغناطيسيات** — `E=½LI²`، لفات `N=√(L/AL)`، فيض `B=LI/(N·Ae)` وهامش تشبع، لفات دنيا من Ae/Bmax، طاقة وقدرة Flyback بنقل كامل مفترض (DCM مثالي موسوم)، وخسارة نحاس تقريبية موسومة.
8. **موجة CSV صارمة** — ترويسة بالضبط ‏`time_s,voltage_v,current_a`، 16–20000 صف، زمن متزايد قطعاً، بلا تطبيع صامت وأخطاء بأرقام الأسطر؛ RMS وقدرة شبه منحرفة وPF وعامل قمة وأساس/توافقيات DFT عند f1 تدخله وTHD تقريبي حتى توافقية مختارة. العيّنة المدمجة اصطناعية موسومة، وتعديل النص يلغي النتائج حتى إعادة التحليل.

### طريقة الاستخدام خطوة بخطوة
1. افتح رابط المعاينة؛ اللوحة الحية في الأعلى تعرض 18 مؤشراً من القيم الافتراضية التعليمية.
2. بدّل اللغة بزر English/العربية أعلى الصفحة إن أردت (أو `?lang=en`).
3. عدّل أي مدخل في أي قسم — تتحدث النتائج واللوحة والرسوم فوراً. القيم خارج المدى أو غير الرقمية تظهر تحذيراً وتمسح مؤشرات قسمها حتى تُصحَّح.
4. في DC–DC بدّل الطوبولوجيا وراقب D وΔiL وهامش CCM؛ في SPWM جرّب ma فوق 1 لرؤية تحذير فوق التضمين.
5. في CSV: الصق موجتك ثم «حلّل CSV» (الرفع يحلّل تلقائياً)، أو جرّب العيّنة الاصطناعية الموسومة.
6. اسأل صابونة AI (الكرة الحمراء) عن Buck أو SPWM أو المحركات — تجيب محلياً من قيمك الحية؛ الأسئلة العامة تذهب لخادم صابونة.
7. نزّل نتائجك CSV أو JSON من قسم التصدير (مدخلات ونتائج ووحدات ووسوم مصدر؛ خلايا مهربة من حقن الصيغ).

### الحدود
تعليمي فقط: ليس تصميم منتج ولا تصنيعاً ولا سلامة كهربائية ولا امتثال أكواد ولا بيانات مصنّع ولا اختيار مكوّنات. دوائر القدرة الحقيقية خطيرة وتتطلب مهندساً مؤهلاً وحماية ومعايير معتمدة. النماذج مبسطة موسومة بمدخلات قابلة للتحرير. التفاصيل في `docs/MODEL_NOTES.md` والمراجع في `docs/REFERENCES.md`.

### التواصل
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA

## English

A bilingual (Arabic RTL / English LTR) interactive university lab in MURTAZA ENGINEERING & TECHNOLOGY LABS, with a prominent live dashboard of 18 indicators computed from your inputs, live canvas charts, CSV/JSON export with source labels and units, a session event log, and the Sabouna AI assistant inside the lab (local answers for recognised lab questions from your live data, anything else via the Sabouna site, never an API-key field, and local Q&A history is never sent to the server). Defaults are editable educational examples, not manufacturer data, measurements, product design, or electrical safety. An invalid section clears its indicators and shows a warning instead of stale values. The PF and THD-I indicators come by default from a labelled synthetic waveform sample until you replace it with your data.

### Sections & equations
1. **DC–DC converters** — buck `D=Vout/Vin`, boost `D=1−Vin/Vout`, buck-boost `D=Vout/(Vin+Vout)` (magnitude, inverting), inductor ripple ΔiL by volt-second balance, CCM/DCM boundary (Lcrit, K/Kcrit), labelled approximate capacitor ripple without ESR, ideal switch/diode stresses, efficiency from losses you enter (labelled).
2. **Rectifiers** — single-phase bridge with resistive load `Vdc=2√2/π·Vrms`, ripple factor and PIV; three-phase bridge `Vdc=3√2/π·VLL≈1.350·VLL`; thyristor `Vdc=Vdc0·cosα` under labelled assumed continuous conduction with approx. PF `≈0.955·cosα`.
3. **SPWM inverter** — numerically generated phase-leg voltage (±Vdc/2) by sine–triangle comparison, fundamental/harmonics by DFT of the samples to harmonic 200, total unfiltered THD from RMS plus DFT-band THD, overmodulation warning, labelled approximate dead-time error.
4. **DC motor chopper** — `Va=D·Vbus`, `Va=ke·ω+Ra·Ia`, `Te=kt·Ia` (kt=ke in SI), speed–torque line, unlimited starting current (educational, dangerous in reality), operating-point efficiency.
5. **Induction motor V/f** — `ns=120f/P`, rated torque, labelled approximate Kloss curve `T=2Tmax/(s/sb+sb/s)`, V/f ratio, voltage capped above base frequency (field weakening), line current from efficiency and PF you enter.
6. **Losses & thermal** — labelled approximate conduction `Von·Iavg`, switching `(Eon+Eoff)·fsw`, diode recovery, steady-state junction temperature via Rth chain, required heatsink Rth for a target Tj, derating margin.
7. **Magnetics** — `E=½LI²`, turns `N=√(L/AL)`, flux `B=LI/(N·Ae)` and saturation margin, minimum turns from Ae/Bmax, flyback energy/power assuming full transfer (ideal DCM, labelled), labelled approximate copper loss.
8. **Strict waveform CSV** — exact header `time_s,voltage_v,current_a`, 16–20000 rows, strictly increasing time, no silent normalisation, line-numbered errors; RMS, trapezoidal power, PF, crest factor, DFT fundamental/harmonics at your f1 and approximate THD to a chosen harmonic. Built-in sample is labelled synthetic; editing invalidates results until re-analysis.

### Step-by-step usage
1. Open the preview link; the live dashboard at the top shows 18 indicators from the educational defaults.
2. Switch language with the English/العربية button if you wish (or `?lang=en`).
3. Edit any input in any section — results, dashboard, and charts update instantly. Out-of-range or non-numeric values show a warning and clear that section's indicators until fixed.
4. In DC–DC switch topology and watch D, ΔiL and CCM margin; in SPWM try ma above 1 to see the overmodulation warning.
5. In CSV: paste your waveform then "Analyse CSV" (uploads analyse automatically), or try the labelled synthetic sample.
6. Ask Sabouna AI (the red sphere) about buck, SPWM, or motors — she answers locally from your live values; general questions go to the Sabouna server.
7. Download CSV or JSON from the Export section (inputs, results, units, source labels; formula-injection-safe cells).

### Limits
Educational only: not product design, manufacturing, electrical safety, code compliance, manufacturer data, or component selection. Real power circuits are dangerous and require a qualified engineer, protection, and approved standards. Labelled simplified models with editable inputs. Details in `docs/MODEL_NOTES.md`, references in `docs/REFERENCES.md`.

### Contact
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA
