# کتاب مقدس به فارسی ساده

**ترجمهٔ آزاد و رایگان کتاب مقدس به فارسیِ ساده و امروزی.**
هر کسی می‌تواند آن را بخواند، چاپ کند، در سایت یا اپ خودش بگذارد، یا از رویش کار تازه بسازد.

> **الان چه چیزی آماده است؟** کل **عهد جدید**: ۲۷ کتاب، ۲۶۰ فصل، ۷٬۹۶۰ آیه.
> عهد عتیق در حال ترجمه است و وقتی آماده شد، همین‌جا اضافه می‌شود.

> زیرا خدا جهان را آن‌قدر محبت کرد که پسر یگانهٔ خود را داد، تا هر کس به او ایمان می‌آورد هلاک نشود، بلکه زندگی جاودان داشته باشد.
> — یوحنا ۳:۱۶

[English below ↓](#english)

## دانلود

| اگر می‌خواهید… | این را بردارید |
|---|---|
| روی کامپیوتر بخوانید یا چاپ کنید | [**PDF**](book/new-testament-fa.pdf) |
| روی گوشی یا کتاب‌خوان بخوانید | [**EPUB**](book/new-testament-fa.epub) |
| در نرم‌افزارهای کتاب مقدس بگذارید | [**USFM**](usfm/) (یک فایل برای هر کتاب) |
| در برنامه یا سایت خودتان به کار ببرید | [**JSON**](json/) (یک فایل برای هر کتاب، یا [همه با هم](json/new-testament.json)) |
| در اکسل یا یک جدول باز کنید | [**CSV**](csv/) |
| هر آیه در یک خط داشته باشید | [**TXT**](text/new-testament.txt) |

همه با هم: دکمهٔ سبز **Code** بالای همین صفحه ← **Download ZIP**.

## استفاده آزاد است، با دو شرط

این ترجمه با مجوز **[CC BY-SA 4.0](LICENSE)** منتشر شده: می‌توانید آن را کپی، چاپ، پخش و تغییر دهید، حتی برای کار تجاری.
فقط:

1. **نام را بیاورید.** هر جا از آن استفاده کردید، بنویسید از کجا آمده؛ مثلاً:
   > کتاب مقدس، ترجمهٔ آزاد به فارسی ساده — Matteo — https://github.com/matteo-farsi/persian-bible — CC BY-SA 4.0
2. **آزاد نگهش دارید.** اگر تغییرش دادید و نسخهٔ خودتان را منتشر کردید، آن را هم با همین مجوز منتشر کنید.

## چطور ترجمه شده؟

- **متن پایه:** Berean Standard Bible (انگلیسی امروزی و دقیق)، سنجیده با **متن عبری و یونانی** کلمه‌به‌کلمه.
- این ترجمه **با کمک ابزارهای هوش مصنوعی** انجام شده، با روشی چندمرحله‌ای برای هر فصل:
  1. ترجمه به فارسی ساده، با قانون‌های ثابت نوشتن و فهرست ثابت واژه‌ها و اسم‌ها؛
  2. برگرداندن دوباره به انگلیسی، بی‌دیدن متن اصلی، تا هر جا معنی جابه‌جا شده پیدا شود؛
  3. بازبینی آیه‌به‌آیه و درست کردن.
- بعد کل عهد جدید یک بار دیگر آیه‌به‌آیه کنار متن پایه خوانده و اشتباه‌ها درست شد.
- اسم‌ها به همان شکل آشنای کتاب مقدس فارسی (ترجمهٔ ۱۸۹۵) نوشته شده‌اند.
- هدف: **خواننده بفهمد.** جمله‌ها امروزی‌اند، نه کتابی.

## اشتباه دیدید؟

این نسخهٔ اول است و هنوز یک کارشناس کتاب مقدس آن را از اول تا آخر بازبینی نکرده. اگر جایی اشتباه یا جملهٔ نامفهومی دیدید،
لطفاً در **[Issues](https://github.com/matteo-farsi/persian-bible/issues)** بنویسید: کتاب، فصل و آیه، و این‌که چه چیزی بهتر است.

## برای برنامه‌نویس‌ها

- همهٔ فایل‌ها UTF-8 هستند. فایل‌های CSV علامت BOM دارند تا اکسل فارسی را درست نشان دهد.
- کد کتاب‌ها همان کدهای استاندارد USFM است (`MAT`، `MRK`، … `REV`) و شماره‌گذاری آیه‌ها مثل BSB (شماره‌گذاری انگلیسی).
- « / » داخل متن یک آیه یعنی «خط تازه» در شعر (مثلاً لوقا ۱:۴۶).
- آیه‌هایی که داخل [ ] هستند در قدیمی‌ترین دست‌نوشته‌ها نیامده‌اند (مثل اعمال ۸:۳۷) و پانویس دارند.
- عنوان بخش‌ها (`headings`) جزو متن کتاب مقدس نیستند؛ برای راحتی خواندن اضافه شده‌اند.

```json
{
  "book": "JHN", "name": "یوحنا", "name_en": "John",
  "chapters": [
    { "chapter": 3,
      "headings":  [{ "before_verse": 1, "text": "…" }],
      "verses":    [{ "verse": 16, "text": "زیرا خدا جهان را آن‌قدر محبت کرد که پسر یگانهٔ خود را داد…" }],
      "footnotes": [{ "verse": 5, "text": "…" }] }
  ]
}
```

| فایل | ستون‌ها |
|---|---|
| `csv/verses.csv` | `book, book_name, chapter, verse, text` |
| `csv/headings.csv` | `book, chapter, before_verse, text` |
| `csv/footnotes.csv` | `book, chapter, verse, text` |
| `text/new-testament.txt` | `MAT 1:1 متن آیه` (هر آیه یک خط) |

## منبع‌ها و قدردانی

| منبع | به چه کار آمد | مجوز |
|---|---|---|
| [Berean Standard Bible](https://berean.bible) | متن پایه | Public Domain |
| [STEP Bible](https://www.STEPBible.org) (Tyndale House, Cambridge) | متن عبری و یونانی کلمه‌به‌کلمه | CC BY 4.0 |
| [World English Bible](https://ebible.org/web/) | نظر دوم، و آیه‌هایی که BSB فقط در پانویس دارد | Public Domain |
| [unfoldingWord® Translation Notes](https://unfoldingword.org/utn) | فهم اصطلاح‌ها و جمله‌های سخت | CC BY-SA 4.0 |
| ترجمهٔ قدیم فارسی (۱۸۹۵) | شکل آشنای اسم‌ها | Public Domain |

---

<a id="english"></a>
<div dir="ltr">

## English

**A free Bible translation in simple, modern Persian (Farsi).**

**Status:** the **New Testament is complete** (27 books, 260 chapters, 7,960 verses).
The Old Testament is being translated and will be added here.

**Formats:** [PDF](book/new-testament-fa.pdf) · [EPUB](book/new-testament-fa.epub) · [USFM](usfm/) (Bible software) ·
[JSON](json/) · [CSV](csv/) · [verse-per-line TXT](text/new-testament.txt). Everything: **Code → Download ZIP**.

**License: [CC BY-SA 4.0](LICENSE).** You may copy, share and adapt it, also commercially, as long as you
(1) give credit, for example: *Persian Bible, free translation in simple Persian — Matteo — https://github.com/matteo-farsi/persian-bible — CC BY-SA 4.0*,
and (2) share adapted versions under the same license.

**How it was made:** the base text is the Berean Standard Bible, checked against the Hebrew and Greek (STEP Bible).
It was translated with the help of AI tools, in a multi-step process for every chapter: translation with fixed style
rules and a fixed list of terms and names; a blind back-translation into English to catch any shift in meaning; and a
verse-by-verse review with corrections. The whole New Testament was then read again verse by verse against the base
text. Names follow the familiar forms of the 1895 Persian Bible. The goal is a text the reader understands.

This is a first release and has not yet been fully reviewed by a Bible scholar. Please report mistakes in
[Issues](https://github.com/matteo-farsi/persian-bible/issues) (book, chapter, verse, and what would be better).

**For developers:** UTF-8 everywhere (the CSV files carry a BOM so Excel shows Persian correctly). USFM book codes,
BSB (English) versification. A " / " inside a verse is a line break in poetry. Verses in [ ] are not in the oldest
manuscripts (e.g. Acts 8:37) and have a footnote. Section headings are not part of the Bible text.

**Sources:** Berean Standard Bible (Public Domain) · STEP Bible, Tyndale House, Cambridge, www.STEPBible.org (CC BY 4.0) ·
World English Bible (Public Domain) · unfoldingWord® Translation Notes (CC BY-SA 4.0) · Persian Old Version 1895 (Public Domain).

</div>
