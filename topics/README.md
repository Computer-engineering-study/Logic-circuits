# فهرست فصل‌های مدارهای منطقی

فصل‌های این بخش برای درک عمیق مبانی نظری و مهندسی مدارهای دیجیتال تدوین شده‌اند و از ساختار جبری و نمایش عدد تا سنتز و بهینه‌سازی ماشین‌های حالت را پوشش می‌دهند.

## نمای تصویری فصل‌ها

<table>
<tr>
<td align="center" valign="bottom" width="25%"><a href="./01-number-systems-and-codes.md"><img src="../assets/ones-vs-twos-complement.svg" height="130" alt="۰۱ · اعداد و کدها"></a><br><sub><b>۰۱ · اعداد و کدها</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./02-boolean-algebra-and-gates.md"><img src="../assets/logic-gates-overview.png" height="130" alt="۰۲ · گیت‌ها و جبر بول"></a><br><sub><b>۰۲ · گیت‌ها و جبر بول</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./03-pi-epi-and-quine-mccluskey.md"><img src="../assets/kmap-4var-groups.png" height="130" alt="۰۳ · کارنو، PI و EPI"></a><br><sub><b>۰۳ · کارنو، PI و EPI</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./04-timing-diagrams-and-hazards.md"><img src="../assets/propagation-delay-timing.svg" height="130" alt="۰۴ · هازارد و زمان‌بندی"></a><br><sub><b>۰۴ · هازارد و زمان‌بندی</b></sub></td>
</tr>
<tr>
<td align="center" valign="bottom" width="25%"><a href="./05-combinational-circuits.md"><img src="../assets/full-adder.svg" height="130" alt="۰۵ · مدارهای ترکیبی"></a><br><sub><b>۰۵ · مدارهای ترکیبی</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./06-flip-flops-and-sequential-analysis.md"><img src="../assets/d-flip-flop-edge-triggered.svg" height="130" alt="۰۶ · فلیپ‌فلاپ‌ها"></a><br><sub><b>۰۶ · فلیپ‌فلاپ‌ها</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./07-sequential-design-registers-counters.md"><img src="../assets/synchronous-counter.svg" height="130" alt="۰۷ · ثبات و شمارنده"></a><br><sub><b>۰۷ · ثبات و شمارنده</b></sub></td>
<td align="center" valign="bottom" width="25%"><a href="./08-state-reduction.md"><img src="../assets/turnstile-fsm.svg" height="130" alt="۰۸ · کاهش حالات"></a><br><sub><b>۰۸ · کاهش حالات</b></sub></td>
</tr>
</table>

| # | عنوان فصل | مباحث کلیدی | فایل |
| :-: | :--- | :--- | :--- |
| ۰۱ | **سیستم‌های اعداد، تبدیل مبنا و کدها** | نمایش چندجمله‌ای در مبنای $r$؛ حساب در مکمل ۱ و مکمل ۲ ($\mathbb{Z}/2^n\mathbb{Z}$)؛ اثبات شرط سرریز؛ BCD و Excess-3؛ کد گری و اثبات جبری؛ فاصلهٔ همینگ و کد $(7,4)$ همینگ؛ ممیز شناور IEEE 754 | [01-number-systems-and-codes.md](./01-number-systems-and-codes.md) |
| ۰۲ | **گیت‌ها، جبر بول و فرم‌های متعارف** | اصول موضوعهٔ هانتینگتون؛ دوگانگی؛ اثبات قضایای جبر بول؛ ساختار CMOS گیت‌های NAND/NOR؛ کامل‌بودن تابعی؛ قضیهٔ بسط شنون؛ مینترم و ماکسترم؛ هندسهٔ ابرمکعب $Q_n$ در کارنو | [02-boolean-algebra-and-gates.md](./02-boolean-algebra-and-gates.md) |
| ۰۳ | **PI، EPI، کارنو و کواین–مک‌کلاسکی** | زیرمکعب‌های $k$-بعدی؛ مضمن اول و اساسی؛ توابع ناقص (Don't Care)؛ کارنوی ۵ متغیره؛ الگوریتم Q-M؛ تسلط سطری و ستونی در جدول پوشش؛ جداول چرخه‌ای و روش پتریگ | [03-pi-epi-and-quine-mccluskey.md](./03-pi-epi-and-quine-mccluskey.md) |
| ۰۴ | **دیاگرام‌های زمانی و هازاردهای منطقی** | تأخیر اینرسی و انتقالی؛ $t_{pd}$ و $t_{cd}$؛ هازارد استاتیک-۱، استاتیک-۰ و دینامیک؛ حذف هازارد با جملات اجماع در کارنو؛ هازاردهای تابعی در تغییر هم‌زمان چند ورودی | [04-timing-diagrams-and-hazards.md](./04-timing-diagrams-and-hazards.md) |
| ۰۵ | **مدارهای ترکیبی** | نیم‌جمع‌کننده و تمام‌جمع‌کننده؛ تحلیل مسیر بحرانی RCA و جمع‌کنندهٔ CLA؛ جمع/تفریق‌کنندهٔ مشترک؛ جمع‌کنندهٔ BCD؛ مقایسه‌گر چندبیتی؛ دیکدر و انکدر اولویت‌دار؛ سنتز توابع با MUX و بافرهای سه‌حالته | [05-combinational-circuits.md](./05-combinational-circuits.md) |
| ۰۶ | **فلیپ‌فلاپ‌ها، زمان‌بندی و تحلیل ترتیبی** | لچ SR/D؛ ساختار Master–Slave و پدیدهٔ 1s-catching؛ فلیپ‌فلاپ لبه‌ماشه‌ای؛ معادلات مشخصه و تحریک؛ تبدیل فلیپ‌فلاپ‌ها؛ $t_{su}, t_h, t_{skew}, f_{max}$؛ متاستابیلیتی و همگام‌ساز؛ تحلیل میلی و مور | [06-flip-flops-and-sequential-analysis.md](./06-flip-flops-and-sequential-analysis.md) |
| ۰۷ | **طراحی مدارهای ترتیبی، ثبات‌ها و شمارنده‌ها** | سنتز سیستماتیک FSM؛ آشکارساز دنبالهٔ میلی و مور؛ تحلیل حالات قفل‌شونده؛ ثبات شیفتی همه‌کاره؛ شمارندهٔ موجی و همگام؛ شمارنده‌های Mod-$N$، حلقوی، جانسون و LFSR | [07-sequential-design-registers-counters.md](./07-sequential-design-registers-counters.md) |
| ۰۸ | **کاهش حالات و تخصیص کد حالت** | هم‌ارزی $k$-مرحله‌ای و قضیهٔ مور؛ تطبیق سطرها؛ جدول استلزام و افراز متوالی؛ ماشین‌های ناقص و گراف ادغام (سازگاری در برابر هم‌ارزی)؛ قواعد تخصیص بهینهٔ حالت | [08-state-reduction.md](./08-state-reduction.md) |
| ۰۹ | **مرجع فرمول‌ها و قضایای کلیدی** | تجمیع معادلات جبری، روابط کدگذاری، جدول‌های تحریک فلیپ‌فلاپ‌ها و نامساوی‌های تحلیل زمانی | [09-formula-sheet.md](./09-formula-sheet.md) |

---

[بازگشت به صفحهٔ اصلی](../README.md) · [نحوهٔ مطالعه](../how-to-read.md) · [نقشهٔ راه](../roadmap.md) · [واژه‌نامه](../glossary.md)
