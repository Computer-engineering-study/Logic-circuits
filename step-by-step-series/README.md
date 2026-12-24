# مدارهای منطقی — مجموعهٔ گام‌به‌گام (Step-by-Step Series)

مجموعهٔ ۱۴ درس تفکیک‌شده برای آموزش پیوستهٔ طراحی دیجیتال و مدارهای منطقی؛ از مبانی نمایش اعداد و کدهای مقاوم به خطا تا طراحی ماشین‌های حالت متناهی، ثبات‌ها و شمارنده‌ها.

- سیستم‌های عددی و کدهای باینری
- جبر بول، نقشهٔ کارنو، PI/EPI و الگوریتم کواین–مک‌کلاسکی
- مدارهای ترکیبی، تأخیر انتشار و هازاردهای منطقی
- لچ، فلیپ‌فلاپ، تحلیل و سنتز ترتیبی، کاهش حالات، ثبات‌ها و شمارنده‌ها

---

## نمای تصویری درس‌ها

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

---

## فهرست درس‌ها

**[فهرست کامل و نقشهٔ پیش‌نیازها →](topics/README.md)**

| # | موضوع | درس |
| :-: | --- | --- |
| ۰۱ | سیستم‌های نمایش اعداد و تبدیل | [Number Systems](topics/01-number-systems.md) |
| ۰۲ | کدهای دودویی و کشف/تصحیح خطا | [Codes](topics/02-codes.md) |
| ۰۳ | جبر بول و گیت‌های منطقی | [Boolean Algebra](topics/03-boolean-algebra.md) |
| ۰۴ | ساده‌سازی با نقشهٔ کارنو | [Karnaugh Map](topics/04-karnaugh-map.md) |
| ۰۵ | PI، EPI و الگوریتم Quine–McCluskey | [Prime Implicants](topics/05-prime-implicants.md) |
| ۰۶ | مدارهای ترکیبی استاندارد | [Combinational](topics/06-combinational-circuits.md) |
| ۰۷ | هازارد و نمودارهای زمانی | [Hazards & Timing](topics/07-hazards-timing.md) |
| ۰۸ | لچ و فلیپ‌فلاپ | [Latches & Flip-flops](topics/08-latches-flipflops.md) |
| ۰۹ | تحلیل مدارهای ترتیبی و پارامترهای زمانی | [Sequential Analysis](topics/09-sequential-analysis.md) |
| ۱۰ | ساخت مدارهای ترتیبی | [Sequential Design](topics/10-sequential-design.md) |
| ۱۱ | کاهش حالات | [State Reduction](topics/11-state-reduction.md) |
| ۱۲ | ثبات‌ها و شمارنده‌ها | [Registers & Counters](topics/12-registers-counters.md) |
| ۱۳ | مرجع روابط و فرمول‌ها | [Formula Reference](topics/13-cheat-sheet.md) |
| ۱۴ | مجموعه تمرین‌های حل‌شده | [Practice](topics/14-practice.md) |

---

## ساختار کلان مباحث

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

---

## مسیر مطالعه

| هدف | ترتیب پیشنهادی |
| --- | --- |
| یادگیری کامل از مبانی تا سیستم‌های ترتیبی | `۰۱ → ۱۴` به ترتیب پیش‌نیازها |
| تمرکز ویژه بر مدارهای ترتیبی و FSM | `۰۸ → ۰۹ → ۱۰ → ۱۱ → ۱۲` |
| جمع‌بندی روابط و حل مسئله | [مرجع فرمول‌ها](topics/13-cheat-sheet.md) + [تمرین‌ها](topics/14-practice.md) |

---

## یادداشت فنی

- نمودارهای حالت با **Mermaid** و مدارها با دیاگرام‌های استاندارد و تصاویر SVG/PNG ارائه شده‌اند.
- برای بازگشت به مسیر اصلی مخزن، [README اصلی](../README.md) را ببینید.
