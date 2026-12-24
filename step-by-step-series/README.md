# Logic-circuits — مدارهای منطقی برای مهندسی کامپیوتر

> **یک درس‌نامهٔ ساده، قدم‌به‌قدم و پر از مثال حل‌شده**: از «۰ و ۱» تا شمارنده‌ها و طراحی ماشین حالت.
> هدف: **یادگیری عمیق به ساده‌ترین زبان ممکن**.

مدارهای منطقی، مبانی طراحی سیستم‌های دیجیتال را پوشش می‌دهد و پیش‌نیاز مهمی برای درک معماری و ساختار داخلی کامپیوتر است.

- سیستم‌های عددی و کدها
- جبر بول و ساده‌سازی توابع
- مدارهای ترکیبی و ترتیبی
- فلیپ‌فلاپ‌ها، ثبات‌ها و شمارنده‌ها

---

## 🖼️ نمای تصویری درس‌ها — ۱۲ درس در یک نگاه

<table>
<tr>
<td align="center" valign="bottom" width="25%"><a href="./topics/01-number-systems.md"><img src="../assets/ones-vs-twos-complement.svg" height="130" alt="۰۱ · اعداد"></a><br><sub><b>۰۱ · اعداد</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/02-codes.md"><img src="../assets/hamming-7-4.svg" height="130" alt="۰۲ · کدها"></a><br><sub><b>۰۲ · کدها</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/03-boolean-algebra.md"><img src="../assets/logic-gates-overview.png" height="130" alt="۰۳ · جبر بول"></a><br><sub><b>۰۳ · جبر بول</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/04-karnaugh-map.md"><img src="../assets/kmap-5var-groups.jpg" height="130" alt="۰۴ · کارنو"></a><br><sub><b>۰۴ · کارنو</b></sub></td>
</tr>
<tr>
<td align="center" valign="bottom" width="25%"><a href="./topics/05-prime-implicants.md"><img src="../assets/kmap-4var-groups.png" height="130" alt="۰۵ · PI و EPI"></a><br><sub><b>۰۵ · PI و EPI</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/06-combinational-circuits.md"><img src="../assets/full-adder.svg" height="130" alt="۰۶ · ترکیبی"></a><br><sub><b>۰۶ · ترکیبی</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/07-hazards-timing.md"><img src="../assets/full-adder-propagation-delay.svg" height="130" alt="۰۷ · هازارد"></a><br><sub><b>۰۷ · هازارد</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/08-latches-flipflops.md"><img src="../assets/d-flip-flop-edge-triggered.svg" height="130" alt="۰۸ · فلیپ‌فلاپ"></a><br><sub><b>۰۸ · فلیپ‌فلاپ</b></sub></td>
</tr>
<tr>
<td align="center" valign="bottom" width="25%"><a href="./topics/09-sequential-analysis.md"><img src="../assets/moore-machine.svg" height="130" alt="۰۹ · تحلیل ترتیبی"></a><br><sub><b>۰۹ · تحلیل ترتیبی</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/10-sequential-design.md"><img src="../assets/mealy-machine.svg" height="130" alt="۱۰ · طراحی ترتیبی"></a><br><sub><b>۱۰ · طراحی ترتیبی</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/11-state-reduction.md"><img src="../assets/turnstile-fsm.svg" height="130" alt="۱۱ · کاهش حالات"></a><br><sub><b>۱۱ · کاهش حالات</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./topics/12-registers-counters.md"><img src="../assets/ripple-counter.svg" height="130" alt="۱۲ · ثبات و شمارنده"></a><br><sub><b>۱۲ · ثبات و شمارنده</b></sub></td>
</tr>
</table>

<sub>روی هر تصویر بزن تا مستقیم وارد همان درس شوی.</sub>

## 📚 درس‌نامهٔ کامل — هر موضوع، یک صفحه

هر درس **یک صفحهٔ مستقل** دارد با ساختار ثابت:

| بخش | چه چیزی می‌گیری |
| --- | --- |
| 🎯 در یک نگاه | کل فصل در چند خط ساده |
| 💡 مثال روزمره | تشبیه قبل از فرمول |
| 📖 درس کامل | قدم‌به‌قدم، هر نماد معرفی می‌شود |
| ✍️ مثال‌های حل‌شده | با تمام حساب‌وکتاب |
| ❓ سؤال‌های ذهنی | پاسخ «چرا این‌طور است؟» (با جواب مخفی) |
| ⚠️ دام‌های امتحانی | اشتباه‌های رایج و پاسخ درست |

👉 **[فهرست کامل، نقشهٔ راه و مسیرهای مطالعه →](topics/README.md)**

| # | موضوع | درس | ⏱ |
| --- | --- | --- | --- |
| ۰۱ | سیستم‌های نمایش اعداد و تبدیل | [Number Systems](topics/01-number-systems.md) | ۲۰′ |
| ۰۲ | کدهای دودویی | [Codes](topics/02-codes.md) | ۲۰′ |
| ۰۳ | جبر بول و گیت‌ها | [Boolean Algebra](topics/03-boolean-algebra.md) | ۲۵′ |
| ۰۴ | ساده‌سازی با کارنو | [Karnaugh Map](topics/04-karnaugh-map.md) | ۲۵′ |
| ۰۵ | PI و EPI و Quine–McCluskey | [Prime Implicants](topics/05-prime-implicants.md) | ۲۵′ |
| ۰۶ | مدارهای ترکیبی | [Combinational](topics/06-combinational-circuits.md) | ۳۰′ |
| ۰۷ | هازارد و نمودارهای زمانی | [Hazards & Timing](topics/07-hazards-timing.md) | ۲۰′ |
| ۰۸ | لچ و فلیپ‌فلاپ | [Latches & Flip-flops](topics/08-latches-flipflops.md) | ۳۰′ |
| ۰۹ | تحلیل مدارهای ترتیبی و پارامترها | [Sequential Analysis](topics/09-sequential-analysis.md) | ۳۰′ |
| ۱۰ | ساخت مدارهای ترتیبی | [Sequential Design](topics/10-sequential-design.md) | ۳۵′ |
| ۱۱ | کاهش حالات | [State Reduction](topics/11-state-reduction.md) | ۲۰′ |
| ۱۲ | ثبات‌ها و شمارنده‌ها | [Registers & Counters](topics/12-registers-counters.md) | ۳۵′ |
| ۱۳ | برگهٔ تقلب | [Cheat Sheet](topics/13-cheat-sheet.md) | ۱۰′ |
| ۱۴ | تمرین‌های حل‌شده | [Practice](topics/14-practice.md) | ۳۰′ |

---

## 🧠 تصویر بزرگ: همهٔ درس در یک شکل

```
 ┌───────────────┐    ┌──────────────┐    ┌───────────────────┐
 │ اعداد و کدها  │ →  │ جبر بول و    │ →  │ مدارهای ترکیبی    │
 │ (۰۱، ۰۲)      │    │ ساده‌سازی    │    │ (۰۶ ، ۰۷ هازارد)  │
 │               │    │ (۰۳، ۰۴، ۰۵) │    │ بدون حافظه        │
 └───────────────┘    └──────────────┘    └─────────┬─────────┘
                                                    │ + حافظه (فیدبک)
                                                    ▼
 ┌──────────────────────┐    ┌──────────────────────┐   ┌─────────────────┐
 │ ثبات و شمارنده (۱۲)  │ ←  │ تحلیل / طراحی /     │ ← │ لچ و فلیپ‌فلاپ │
 │                      │    │ کاهش حالات (۰۹-۱۱)  │   │ (۰۸)            │
 └──────────────────────┘    └──────────────────────┘   └─────────────────┘
```

**یک جمله:** *مدار ترکیبی = «تابع»؛ مدار ترتیبی = «تابع + حافظه».*

---

## 🗺 چطور مطالعه کنم؟

| هدف | مسیر |
| --- | --- |
| از صفر یاد بگیرم | `۰۱ → ۱۴` به ترتیب، روزی ۲ درس |
| شب امتحان | `۰۴ ۰۵ ۰۸ ۰۹ ۱۰ ۱۱ ۱۲ ۱۳ ۱۴` |
| فقط مرور | [برگهٔ تقلب](topics/13-cheat-sheet.md) + [تمرین‌ها](topics/14-practice.md) |

## 🤝 مشارکت

اشتباه دیدی؟ Issue یا Pull Request بده. هر درس یک فایل Markdown ساده است.

## 📝 توضیح فنی

- نمودارهای حالت با **Mermaid** نوشته شده‌اند و مستقیم روی GitHub نمایش داده می‌شوند.
- مدارها با ASCII-art کشیده شده‌اند تا در هر ویرایشگری خوانا باشند.
- تمام مثال‌ها دستی بررسی و صحت‌سنجی شده‌اند.
