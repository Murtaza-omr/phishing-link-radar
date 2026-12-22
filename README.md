# رادار روابط التصيّد | Phishing Link Radar

**المبرمج مرتضى / Programmer Mortada**

🔗 المعاينة الحية Live Preview: https://murtaza-omr.github.io/phishing-link-radar/
📦 المستودع Repository: https://github.com/Murtaza-omr/phishing-link-radar
🏠 منصة المبرمج مرتضى Mortada Platform: https://murtaza-omr.github.io/

## بالعربي

أداة أمن سيبراني دفاعية حقيقية تفحص أي رابط مشبوه **محلياً داخل متصفحك** قبل أن تضغطه — لا يُرسل الرابط لأي خادم ولا يُفتح. مثل أدوات فحص الروابط المنتشرة في أمريكا وأوروبا، وبالعربي.

### ماذا يفحص فعلياً؟
- **انتحال العلامات العالمية** (PayPal, Google, Microsoft, البنوك، المحافظ…) بمسافة تحرير Levenshtein والحروف المتشابهة (paypa1, rn بدل m) والعلامة المدفونة في نطاق فرعي أو داخل اسم غريب.
- **خدعة @** التي تخفي الوجهة الحقيقية، و**عناوين IP** العامة والخاصة، و**Punycode ‏(xn--)** والحروف غير اللاتينية.
- **مختصرات الروابط**، **امتدادات نطاقات مشبوهة**، **كلمات طُعم** (login/verify/wallet)، نطاقات فرعية عميقة، شرطات وأرقام مريبة، **عشوائية الاسم (Entropy/DGA)**، منافذ غريبة، ملفات تنفيذية (.exe/.apk)، ترميز مزدوج، ومعاملات إعادة توجيه مخفية.
- **درجة خطر شفافة 0–100**: كل حيلة تضيف نقاطاً معلنة بجانبها مع الدليل، وحكم: منخفض / حذر / عالٍ / حرج.
- **لوحة تحكم حية**: متوسط الخطر، عدد الروابط العالية والآمنة، الحيل المكتشفة، توزيع المستويات، أكثر الحيل ظهوراً، وسجل أحداث.
- فحص جماعي حتى 50 رابطاً، أمثلة آمنة جاهزة، تصدير CSV/JSON، نسخ ملخص آمن Defanged، ثنائي اللغة عربي RTL/إنجليزي LTR، ومساعد **صابونة AI** 🔴 يشرح نتيجتك.

### طريقة الاستخدام
1. افتح رابط المعاينة.
2. الصق الرابط المشبوه (أو عدة روابط، كل رابط بسطر) — لا تضغطه في مكانه الأصلي.
3. اضغط «افحص الآن» واقرأ الدرجة وكل دليل ونقاطه.
4. إذا كان عالياً أو حرجاً: لا تدخل أي كلمة مرور، وادخل حسابك من التطبيق الرسمي بنفسك.
5. اسأل صابونة AI «اشرح نتيجتي» لتفسير مبسط، أو صدّر النتائج CSV/JSON.

> ملاحظة صادقة: الدرجة تقدير من أدلة ظاهرة في بنية الرابط نفسه، وليست حكماً نهائياً على محتوى الموقع. عند الشك دائماً تحقق من المصدر الرسمي.

## English

A real defensive cybersecurity tool that checks any suspicious link **locally in your browser** before you tap it — the link is never sent to a server and never opened. Like link-checking tools common in the US and Europe, in Arabic and English.

### What it really checks
- **Global brand impersonation** (PayPal, Google, Microsoft, banks, wallets…) via Levenshtein edit distance, lookalike letters (paypa1, rn for m), and brands buried in subdomains or foreign names.
- **The @ trick** hiding the real destination, public/private **IP hosts**, **Punycode (xn--)** and non-Latin letters.
- **URL shorteners**, **suspicious TLDs**, **bait words** (login/verify/wallet), deep subdomains, suspicious hyphens/digits, **name randomness (entropy/DGA)**, odd ports, executable files (.exe/.apk), double encoding, and hidden redirect parameters.
- **Transparent 0–100 risk score**: every trick adds announced points with its evidence, and a verdict: low / caution / high / critical.
- **Live dashboard**: average risk, high/safe counts, tricks detected, level distribution, most common tricks, and an event log.
- Bulk scan up to 50 links, safe built-in examples, CSV/JSON export, defanged summary copy, full Arabic RTL/English LTR, and the **Sabouna AI** 🔴 assistant explaining your result.

### How to use
1. Open the live preview.
2. Paste the suspicious link (or many, one per line) — do not tap it where you received it.
3. Press “Scan now” and read the score with every piece of evidence and its points.
4. If high or critical: never enter a password; open your account from the official app yourself.
5. Ask Sabouna AI “Explain my result”, or export CSV/JSON.

> Honest note: the score estimates risk from evidence visible in the link structure itself; it is not a final verdict on site content. When in doubt, always verify via the official source.

## التواصل Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
