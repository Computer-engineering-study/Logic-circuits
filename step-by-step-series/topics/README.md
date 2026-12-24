# 📚 فهرست کامل درس‌ها و مسیرهای مطالعه

[← بازگشت به صفحهٔ اصلی](../README.md)

## 🧭 نقشهٔ راه (کل درس در یک نگاه)

```mermaid
flowchart LR
    A[01 اعداد] --> B[02 کدها]
    B --> C[03 جبر بول و گیت‌ها]
    C --> D[04 کارنو]
    D --> E[05 PI و EPI]
    C --> F[06 مدارهای ترکیبی]
    E --> F
    F --> G[07 هازارد و زمان‌بندی]
    C --> H[08 لچ و فلیپ‌فلاپ]
    H --> I[09 تحلیل ترتیبی]
    I --> J[10 طراحی ترتیبی]
    I --> K[11 کاهش حالات]
    J --> L[12 ثبات و شمارنده]
    K --> L
    L --> M[13 برگهٔ تقلب]
    M --> N[14 تمرین]
```

## 🖼️ نمای تصویری درس‌ها

<table>
<tr>
<td align="center" valign="bottom" width="25%"><a href="./01-number-systems.md"><img src="../../assets/ones-vs-twos-complement.svg" height="130" alt="۰۱ · اعداد"></a><br><sub><b>۰۱ · اعداد</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./02-codes.md"><img src="../../assets/hamming-7-4.svg" height="130" alt="۰۲ · کدها"></a><br><sub><b>۰۲ · کدها</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./03-boolean-algebra.md"><img src="../../assets/logic-gates-overview.png" height="130" alt="۰۳ · جبر بول"></a><br><sub><b>۰۳ · جبر بول</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./04-karnaugh-map.md"><img src="../../assets/kmap-5var-groups.jpg" height="130" alt="۰۴ · کارنو"></a><br><sub><b>۰۴ · کارنو</b></sub></td>
</tr>
<tr>
<td align="center" valign="bottom" width="25%"><a href="./05-prime-implicants.md"><img src="../../assets/kmap-4var-groups.png" height="130" alt="۰۵ · PI و EPI"></a><br><sub><b>۰۵ · PI و EPI</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./06-combinational-circuits.md"><img src="../../assets/full-adder.svg" height="130" alt="۰۶ · ترکیبی"></a><br><sub><b>۰۶ · ترکیبی</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./07-hazards-timing.md"><img src="../../assets/full-adder-propagation-delay.svg" height="130" alt="۰۷ · هازارد"></a><br><sub><b>۰۷ · هازارد</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./08-latches-flipflops.md"><img src="../../assets/d-flip-flop-edge-triggered.svg" height="130" alt="۰۸ · فلیپ‌فلاپ"></a><br><sub><b>۰۸ · فلیپ‌فلاپ</b></sub></td>
</tr>
<tr>
<td align="center" valign="bottom" width="25%"><a href="./09-sequential-analysis.md"><img src="../../assets/moore-machine.svg" height="130" alt="۰۹ · تحلیل ترتیبی"></a><br><sub><b>۰۹ · تحلیل ترتیبی</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./10-sequential-design.md"><img src="../../assets/mealy-machine.svg" height="130" alt="۱۰ · طراحی ترتیبی"></a><br><sub><b>۱۰ · طراحی ترتیبی</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./11-state-reduction.md"><img src="../../assets/turnstile-fsm.svg" height="130" alt="۱۱ · کاهش حالات"></a><br><sub><b>۱۱ · کاهش حالات</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./12-registers-counters.md"><img src="../../assets/ripple-counter.svg" height="130" alt="۱۲ · ثبات و شمارنده"></a><br><sub><b>۱۲ · ثبات و شمارنده</b></sub></td>
</tr>
</table>

<sub>روی هر تصویر بزن تا مستقیم وارد همان درس شوی.</sub>

## 📖 درس‌ها

### 🟦 بخش ۱ · سیستم‌های عددی و کدها

| # | درس | یاد می‌گیری | ⏱ |
| --- | --- | --- | --- |
| ۰۱ | [سیستم‌های عددی و تبدیل مبنا](01-number-systems.md) | مبناها، مکمل ۱ و ۲، جمع/تفریق، سرریز، IEEE-754 | ۲۰′ |
| ۰۲ | [کدهای دودویی](02-codes.md) | BCD، Excess-3، Gray، ASCII، Parity، Hamming | ۲۰′ |

### 🟩 بخش ۲ · جبر بول و ساده‌سازی

| # | درس | یاد می‌گیری | ⏱ |
| --- | --- | --- | --- |
| ۰۳ | [جبر بول و گیت‌ها](03-boolean-algebra.md) | قضایا، دمورگان، minterm/maxterm، NAND/NOR | ۲۵′ |
| ۰۴ | [نقشهٔ کارنو](04-karnaugh-map.md) | گروه‌بندی، don't care، SOP و POS | ۲۵′ |
| ۰۵ | [PI و EPI و Quine–McCluskey](05-prime-implicants.md) | جدول PI، Petrick، روش جدولی | ۲۵′ |

### 🟨 بخش ۳ · مدارهای ترکیبی

| # | درس | یاد می‌گیری | ⏱ |
| --- | --- | --- | --- |
| ۰۶ | [مدارهای ترکیبی](06-combinational-circuits.md) | جمع‌کننده، CLA، مقایسه‌کننده، دیکدر، انکودر، MUX | ۳۰′ |
| ۰۷ | [هازارد و نمودارهای زمانی](07-hazards-timing.md) | tpd، glitch، static/dynamic، جملهٔ اجماع | ۲۰′ |

### 🟧 بخش ۴ · مدارهای ترتیبی

| # | درس | یاد می‌گیری | ⏱ |
| --- | --- | --- | --- |
| ۰۸ | [لچ و فلیپ‌فلاپ](08-latches-flipflops.md) | SR، D، JK، T، جدول تحریک، setup/hold | ۳۰′ |
| ۰۹ | [تحلیل مدارهای ترتیبی و پارامترها](09-sequential-analysis.md) | Moore/Mealy، جدول و نمودار حالت، `f_max` | ۳۰′ |
| ۱۰ | [ساخت مدارهای ترتیبی](10-sequential-design.md) | ۸ قدم طراحی، کدگذاری حالت، آشکارساز دنباله | ۳۵′ |
| ۱۱ | [کاهش حالات](11-state-reduction.md) | افراز و پالایش، جدول ایمپلیکیشن | ۲۰′ |
| ۱۲ | [ثبات‌ها و شمارنده‌ها](12-registers-counters.md) | شیفت، ring/Johnson، ripple/sync، mod-N، LFSR | ۳۵′ |

### 🟥 بخش ۵ · مرور

| # | درس | | ⏱ |
| --- | --- | --- | --- |
| ۱۳ | [برگهٔ تقلب](13-cheat-sheet.md) | همهٔ فرمول‌ها در یک صفحه | ۱۰′ |
| ۱۴ | [تمرین‌های حل‌شده](14-practice.md) | ۱۵ سؤال با جواب | ۳۰′ |

---

## 🎯 مسیرهای پیشنهادی

### 🐢 مسیر مبتدی (کامل، آرام)
`۰۱ → ۰۲ → ۰۳ → ۰۴ → ۰۵ → ۰۶ → ۰۷ → ۰۸ → ۰۹ → ۱۰ → ۱۱ → ۱۲ → ۱۳ → ۱۴`
هر روز ۲ درس. در ۷ روز تمام می‌شود.

### 🐇 مسیر امتحان (یک شب مانده)
`۰۴ → ۰۵ → ۰۸ → ۰۹ → ۱۰ → ۱۱ → ۱۲ → ۱۳ → ۱۴`
(این‌ها بیشترین نمره را دارند.)

### 🔧 مسیر «فقط ترتیبی»
`۰۸ → ۰۹ → ۱۰ → ۱۱ → ۱۲`

---

## 🔑 روش یادگیری (برای هر درس)

1. **🎯 در یک نگاه** را بخوان (۱ دقیقه).
2. **💡 مثال روزمره** را بخوان تا ایده جا بیفتد.
3. **📖 درس** را با **کاغذ و قلم** دنبال کن؛ هر جدول درستی و کارنو را خودت دوباره بکش.
4. **✍️ مثال‌ها** را بپوشان، خودت حل کن، بعد مقایسه کن.
5. **❓ سؤال‌های ذهنی** را قبل از باز کردن جواب پاسخ بده.
6. **⚠️ دام‌ها** را یک بار با دقت بخوان؛ بیشتر نمره‌های از دست‌رفته آنجاست.

## 📘 واژه‌نامه (فارسی ↔ English)

| فارسی | English |
| --- | --- |
| مدار ترکیبی | Combinational circuit |
| مدار ترتیبی | Sequential circuit |
| فلیپ‌فلاپ | Flip-flop |
| لچ | Latch |
| لبهٔ بالارونده | Rising edge |
| جدول درستی | Truth table |
| ایمپلیکنت اول | Prime Implicant (PI) |
| ایمپلیکنت اول اساسی | Essential PI (EPI) |
| بی‌اهمیت | Don't care |
| هازارد | Hazard |
| تأخیر انتشار | Propagation delay |
| زمان آماده‌سازی | Setup time |
| زمان نگه‌داری | Hold time |
| جدول حالت | State table |
| نمودار حالت | State diagram |
| کاهش حالات | State reduction |
| شمارندهٔ ناهمگام | Asynchronous (ripple) counter |
| شمارندهٔ همگام | Synchronous counter |
| ثبات شیفت | Shift register |
| مکمل ۲ | Two's complement |
| سرریز | Overflow |
