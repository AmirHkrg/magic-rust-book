# ترجمه پارسی کتاب رسمی زبان برنامه‌نویسی Rust

![Build Status](https://github.com/rust-lang/book/workflows/CI/badge.svg)

این مخزن شامل منبع کتاب *زبان برنامه‌نویسی راست* است.

[کتاب در قالب چاپی از No Starch Press موجود است][nostarch].

[nostarch]: https://nostarch.com/rust-programming-language-3e

همچنین می‌توانید کتاب را رایگان به‌صورت آنلاین بخوانید. لطفاً کتاب همراه با آخرین انتشارهای [stable]، [beta] یا [nightly] راست را ببینید. توجه داشته باشید که ممکن است مسائل موجود در آن نسخه‌ها قبلاً در این مخزن رفع شده باشند، زیرا آن انتشارها کمتر به‌روزرسانی می‌شوند.

[stable]: https://doc.rust-lang.org/stable/book/
[beta]: https://doc.rust-lang.org/beta/book/
[nightly]: https://doc.rust-lang.org/nightly/book/

برای دانلود تنها کد تمام listهای کد که در کتاب ظاهر می‌شوند، [releases] را ببینید.

[releases]: https://github.com/rust-lang/book/releases

## وضعیت توسعه

از سومین چاپ *زبان برنامه‌نویسی راست*، کتاب را در پوشش موضوعات مهم راست کامل می‌دانیم. به لطف تضمین‌های سازگاری رو به عقب راست، تمام مثال‌های کد کتاب که کامپایل می‌شوند، تا زمانی که `Cargo.toml` شما `edition = "2024"` را مشخص کند، به کامپایل ادامه خواهند داد.

بنابراین در حال حاضر پذیرش issue و pull request جدید را متوقف کرده‌ایم. [مشابه دانلد کنوث](https://www-cs-faculty.stanford.edu/~knuth/moratorium.html)، با سیل گزارش‌ها مواجهیم و به زمان برای جبران تدریجی نیاز داریم.

هر issue یا pull request ثبت‌شده به‌طور خودکار بسته خواهد شد، مگر اینکه حساب ثبت‌کننده در سازمان GitHub راست باشد یا issue برای ترجمه باشد. issueهای ترجمهٔ کتاب معاف هستند تا افرادی که روی ترجمه کار می‌کنند بتوانند یکدیگر را بیابند.

اگر راست تغییرات یا افزودنی‌های بزرگی داشته باشد، در آن زمان مکث را دوباره ارزیابی خواهیم کرد. به‌روزرسانی خروجی کامپایلر در نسخهٔ آنلاین کتاب با هر انتشار پایدار راست ادامه خواهد یافت.

## پیش‌نیازها

ساخت کتاب نیازمند [mdBook] است، ایده‌آل‌ترین حالت همان نسخه‌ای که rust-lang/rust در [این فایل][rust-mdbook] استفاده می‌کند. برای دریافت آن:

[mdBook]: https://github.com/rust-lang/mdBook
[rust-mdbook]: https://github.com/rust-lang/rust/blob/HEAD/src/tools/rustbook/Cargo.toml

```bash
$ cargo install mdbook --locked --version <version_num>
```

## ساخت

برای ساخت کتاب، تایپ کنید:

```bash
$ mdbook build
```

خروجی در زیرشاخهٔ `book` خواهد بود. برای مشاهدهٔ آن، آن را در مرورگر وب خود باز کنید.

_Firefox:_

```bash
$ firefox book/index.html                       # Linux
$ open -a "Firefox" book/index.html             # OS X
$ Start-Process "firefox.exe" .\book\index.html # Windows (PowerShell)
$ start firefox.exe .\book\index.html           # Windows (Cmd)
```

_Chrome:_

```bash
$ google-chrome book/index.html                 # Linux
$ open -a "Google Chrome" book/index.html       # OS X
$ Start-Process "chrome.exe" .\book\index.html  # Windows (PowerShell)
$ start chrome.exe .\book\index.html            # Windows (Cmd)
```

برای اجرای تست‌ها:

```bash
$ cd packages/trpl
$ mdbook test --library-path packages/trpl/target/debug/deps
```

### ترجمه‌ها

ما عاشق کمک به ترجمهٔ کتاب هستیم! برچسب [Translations] را برای پیوستن به تلاش‌های در حال انجام ببینید. برای شروع کار روی زبان جدید یک issue جدید باز کنید! ما منتظر [پشتیبانی mdbook] برای چندزبانه بودن پیش از ادغام هر کدام هستیم، اما آزادانه شروع کنید!

[Translations]: https://github.com/rust-lang/book/issues?q=is%3Aopen+is%3Aissue+label%3ATranslations
[mdbook support]: https://github.com/rust-lang/mdBook/issues/5

## Spellchecking

برای اسکن فایل‌های منبع به دنبال خطاهای املایی، می‌توانید از اسکریپت `spellcheck.sh` موجود در دایرکتوری `ci` استفاده کنید. این اسکریپت به یک dictionary از واژه‌های معتبر نیاز دارد که در `ci/dictionary.txt` فراهم شده است. اگر اسکریپت یک مثبت کاذب تولید کرد (مثلاً شما از واژهٔ `BTreeMap` استفاده کردید که اسکریپت آن را نامعتبر می‌داند)، باید این واژه را به `ci/dictionary.txt` اضافه کنید (برای یکنواختی ترتیب مرتب‌شده را حفظ کنید).
