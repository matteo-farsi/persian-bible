# کتاب مقدس به فارسی ساده

**ترجمهٔ آزاد و رایگان کتاب مقدس به فارسیِ ساده و امروزی.**
هر کسی می‌تواند آن را بخواند، چاپ کند، در سایت یا اپ خودش بگذارد، یا از رویش کار تازه بسازد.

> **کل کتاب مقدس آماده است:** عهد عتیق و عهد جدید، ۶۶ کتاب، ۱۱۸۹ فصل، ۳۱٬۱۰۵ آیه.

> زیرا خدا جهان را آن‌قدر محبت کرد که پسر یگانهٔ خود را داد، تا هر کس به او ایمان می‌آورد هلاک نشود، بلکه زندگی جاودان داشته باشد.
> — یوحنا ۳:۱۶

[English below ↓](#english)

## دانلود

| اگر می‌خواهید… | این را بردارید |
|---|---|
| روی کامپیوتر بخوانید یا چاپ کنید | **PDF**: [کل کتاب مقدس](book/bible-fa.pdf) · [فقط عهد جدید](book/new-testament-fa.pdf) |
| روی گوشی یا کتاب‌خوان بخوانید | **EPUB**: [کل کتاب مقدس](book/bible-fa.epub) · [فقط عهد جدید](book/new-testament-fa.epub) |
| در نرم‌افزارهای کتاب مقدس بگذارید | [**USFM**](usfm/) (یک فایل برای هر کتاب) |
| در برنامه یا سایت خودتان به کار ببرید | [**JSON**](json/) (یک فایل برای هر کتاب، یا [همه با هم](json/bible.json)) |
| در اکسل یا یک جدول باز کنید | [**CSV**](csv/) |
| هر آیه در یک خط داشته باشید | [**TXT**](text/bible.txt) |

همه با هم: دکمهٔ سبز **Code** بالای همین صفحه ← **Download ZIP**.

## کاملاً آزاد

این ترجمه با **[CC0](LICENSE)** منتشر شده: هر کس هر استفاده‌ای بخواهد می‌تواند از آن بکند، کپی، چاپ، پخش، تغییر،
حتی کار تجاری، **بی اجازه گرفتن و بی هیچ شرطی**. لازم نیست اسمی بیاورید. اگر خواستید، لینک همین صفحه را بگذارید تا
دیگران هم تازه‌ترین نسخه را پیدا کنند.

## اشتباه دیدید؟

این ترجمه تازه است و هنوز یک کارشناس کتاب مقدس آن را از اول تا آخر بازبینی نکرده. اگر جایی اشتباه یا جملهٔ نامفهومی دیدید،
لطفاً در **[Issues](https://github.com/matteo-farsi/persian-bible/issues)** بنویسید: کتاب، فصل و آیه، و این‌که چه چیزی بهتر است.

## برای برنامه‌نویس‌ها

- همهٔ فایل‌ها UTF-8 هستند. فایل‌های CSV علامت BOM دارند تا اکسل فارسی را درست نشان دهد.
- کد کتاب‌ها همان کدهای استاندارد USFM است (`GEN`، `EXO`، … `REV`) و شماره‌گذاری آیه‌ها مثل BSB (شماره‌گذاری انگلیسی).
- « / » داخل متن یک آیه یعنی «خط تازه» در شعر (مثلاً مزمور ۲۳).
- آیه‌هایی که داخل [ ] هستند در قدیمی‌ترین دست‌نوشته‌ها نیامده‌اند (مثل اعمال ۸:۳۷) و پانویس دارند.
- عنوان بخش‌ها (`headings`) جزو متن کتاب مقدس نیستند؛ برای راحتی خواندن اضافه شده‌اند.
- عنوان مزمورها (`title`، مثل «مزمور داوود») جزو متن‌اند، ولی شمارهٔ آیه ندارند.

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
| `csv/titles.csv` | `book, chapter, text` (عنوان مزمورها) |
| `text/bible.txt` | `GEN 1:1 متن آیه` (هر آیه یک خط) |

## منبع‌ها و قدردانی

متن پایه Berean Standard Bible است، سنجیده با متن عبری و یونانی. با سپاس از:

| منبع | به چه کار آمد | مجوز |
|---|---|---|
| [Berean Standard Bible](https://berean.bible) | متن پایه | Public Domain |
| [STEP Bible](https://www.STEPBible.org) (Tyndale House, Cambridge) | متن عبری و یونانی کلمه‌به‌کلمه | CC BY 4.0 |
| [World English Bible](https://ebible.org/web/) | نظر دوم، و آیه‌هایی که BSB فقط در پانویس دارد | Public Domain |
| [unfoldingWord® Translation Notes](https://unfoldingword.org/utn) | فهم اصطلاح‌ها و جمله‌های سخت | CC BY-SA 4.0 |
| ترجمهٔ قدیم فارسی (۱۸۹۵) | شکل آشنای اسم‌ها | Public Domain |

<sub>در ساختن این ترجمه از هوش مصنوعی Claude کمک گرفته شده است.</sub>

---

<a id="english"></a>
<div dir="ltr">

## English

**A free Bible translation in simple, modern Persian (Farsi).**

**Status:** the **whole Bible is complete**, Old and New Testament (66 books, 1189 chapters, 31,105 verses).

**Formats:** PDF ([whole Bible](book/bible-fa.pdf), [New Testament](book/new-testament-fa.pdf)) ·
EPUB ([whole Bible](book/bible-fa.epub), [New Testament](book/new-testament-fa.epub)) · [USFM](usfm/) (Bible software) ·
[JSON](json/) · [CSV](csv/) · [verse-per-line TXT](text/bible.txt). Everything: **Code → Download ZIP**.

**License: [CC0](LICENSE), no rights reserved.** Use it for anything (copy, share, adapt, sell) without asking and
without conditions; no credit is required. A link back to this page helps others find the latest version.

**Base text:** the Berean Standard Bible, checked against the Hebrew and Greek. This is a new translation and has not
yet been fully reviewed by a Bible scholar. Please report mistakes in [Issues](https://github.com/matteo-farsi/persian-bible/issues) (book, chapter, verse,
and what would be better).

**For developers:** UTF-8 everywhere (the CSV files carry a BOM so Excel shows Persian correctly). USFM book codes,
BSB (English) versification. A " / " inside a verse is a line break in poetry. Verses in [ ] are not in the oldest
manuscripts (e.g. Acts 8:37) and have a footnote. Section headings are not part of the Bible text;
psalm titles (`title`) are, but have no verse number.

**With thanks to:** Berean Standard Bible (Public Domain) · STEP Bible, Tyndale House, Cambridge, www.STEPBible.org
(CC BY 4.0) · World English Bible (Public Domain) · unfoldingWord® Translation Notes (CC BY-SA 4.0) · Persian Old
Version 1895 (Public Domain).

<sub>Claude AI was used in making this translation.</sub>

</div>
