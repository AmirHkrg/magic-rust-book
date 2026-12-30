<span id="accepting-command-line-arguments"></span>
## پذیرش آرگومان‌های خط فرمان

بیایید پروژهٔ جدیدی با، همان‌طور که همیشه، `cargo new` ایجاد کنیم. پروژهٔ خود را `minigrep` می‌نامیم تا از ابزار `grep` که ممکن است already در سیستم شما باشد متمایز شود:

```console
$ cargo new minigrep
     Created binary (application) `minigrep` project
$ cd minigrep
```

اولین task این است که `minigrep` دو آرگومان خط فرمان خود را بپذیرد: path فایل و string برای جستجو. یعنی می‌خواهیم برنامهٔ خود را با `cargo run`، دو hyphen برای نشان دادن اینکه آرگومان‌های بعدی برای برنامهٔ ما هستند نه برای `cargo`، string برای جستجو و path به فایل برای جستجو در آن، به این شکل اجرا کنیم:

```console
$ cargo run -- searchstring example-filename.txt
```

right now، برنامهٔ generate‌شده توسط `cargo new` نمی‌تواند آرگومان‌هایی که به آن می‌دهیم را process کند. برخی libraryهای existing در [crates.io](https://crates.io/) می‌توانند به نوشتن برنامه‌ای که آرگومان‌های خط فرمان را می‌پذیرد کمک کنند، اما چون شما فقط این concept را یاد می‌گیرید، بیایید این capability را خودمان implement کنیم.

<span id="reading-the-argument-values"></span>
### خواندن مقادیر آرگومان

برای فعال کردن `minigrep` برای خواندن مقادیر آرگومان‌های خط فرمان که به آن پاس می‌دهیم، به تابع `std::env::args` فراهم‌شده در کتابخانهٔ استاندارد راست نیاز داریم. این تابع iterator آرگومان‌های خط فرمان پاس‌داده‌شده به `minigrep` را برمی‌گرداند. ما iteratorها را به‌طور کامل در [فصل ۱۳][ch13]<!-- ignore --> پوشش می‌دهیم. فعلاً، فقط باید دو detail دربارهٔ iteratorها بدانید: iteratorها سری از مقادیر تولید می‌کنند و می‌توانیم متد `collect` را روی iterator فراخوانی کنیم تا آن را به collection، مانند vector، که حاوی تمام elementهایی که iterator تولید می‌کند تبدیل کنیم.

کد list 12-1 به برنامهٔ `minigrep` شما امکان می‌دهد هر آرگومان خط فرمان پاس‌داده‌شده را بخواند و سپس مقادیر را در vector collect کند.

<Listing number="12-1" file-name="src/main.rs" caption="collect کردن آرگومان‌های خط فرمان در vector و چاپ آن‌ها">

```rust
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-01/src/main.rs}}
```

</Listing>

اول، ماژول `std::env` را با statement `use` به scope می‌آوریم تا بتوانیم از تابع `args` آن استفاده کنیم. توجه کنید تابع `std::env::args` در دو سطح ماژول nest شده. همان‌طور که در [فصل ۷][ch7-idiomatic-use]<!-- ignore --> بحث کردیم، در caseهایی که function مورد نظر در بیش از یک ماژول nest شده، ما انتخاب کرده‌ایم ماژول parent را به scope بیاوریم به جای تابع. با انجام این کار، می‌توانیم به‌راحتی از functionهای دیگر `std::env` استفاده کنیم. همچنین کمتر ambiguous است از افزودن `use std::env::args` و سپس فراخوانی تابع فقط با `args`، زیرا `args` ممکن است به‌راحتی با تابعی که در ماژول فعلی تعریف شده اشتباه گرفته شود.

<span id="the-args-function-and-invalid-unicode"></span>
> ### تابع `args` و Unicode نامعتبر
>
> توجه کنید `std::env::args` اگر هر آرگومانی حاوی Unicode نامعتبر باشد panic می‌کند. اگر برنامهٔ شما نیاز دارد آرگومان‌هایی حاوی Unicode نامعتبر بپذیرد، به جای آن از `std::env::args_os` استفاده کنید. آن تابع iteratorی برمی‌گرداند که مقادیر `OsString` را به جای مقادیر `String` تولید می‌کند. ما اینجا برای سادگی از `std::env::args` استفاده کرده‌ایم زیرا مقادیر `OsString` per platform متفاوت هستند و کار با آن‌ها پیچیده‌تر از مقادیر `String` است.

در اولین خط `main`، `env::args` را فراخوانی می‌کنیم و بلافاصله از `collect` برای تبدیل iterator به vector حاوی تمام مقادیر تولیدشده توسط iterator استفاده می‌کنیم. می‌توانیم از تابع `collect` برای ایجاد بسیاری از kindهای collection استفاده کنیم، بنابراین type `args` را explicitly annotate می‌کنیم تا مشخص کنیم vector stringها می‌خواهیم. اگرچه بسیار به ندرت نیاز به annotate کردن انواع در راست دارید، `collect` یکی از توابعی است که اغلب نیاز به annotate کردن دارید زیرا راست نمی‌تواند kind collectionی که می‌خواهید را infer کند.

در نهایت، vector را با استفاده از macro debug چاپ می‌کنیم. بیایید کد را اول بدون آرگومان و سپس با دو آرگومان اجرا کنیم:

```console
{{#include ../listings/ch12-an-io-project/listing-12-01/output.txt}}
```

```console
{{#include ../listings/ch12-an-io-project/output-only-01-with-args/output.txt}}
```

توجه کنید اولین مقدار در vector `"target/debug/minigrep"` است که نام binary ما است. این با behavior arguments list در C match می‌کند که به برنامه‌ها امکان می‌دهد نامی که با آن invoke شده‌اند را در execution خود استفاده کنند. اغلب دسترسی به نام برنامه وقتی می‌خواهید آن را در پیام‌ها چاپ کنید یا behavior برنامه را بر اساس اینکه کدام command line alias برای invoke برنامه استفاده شده تغییر دهید مفید است. اما برای purposeهای این فصل، آن را ignore می‌کنیم و تنها دو آرگومانی که نیاز داریم ذخیره می‌کنیم.

<span id="saving-the-argument-values-in-variables"></span>
### ذخیرهٔ مقادیر آرگومان در متغیرها

برنامه اکنون می‌تواند به مقادیر مشخص‌شده به‌عنوان آرگومان‌های خط فرمان دسترسی داشته باشد. حال باید مقادیر دو آرگومان را در متغیرها ذخیره کنیم تا بتوانیم از مقادیر در بقیهٔ برنامه استفاده کنیم. این کار را در list 12-2 انجام می‌دهیم.

<Listing number="12-2" file-name="src/main.rs" caption="ایجاد متغیرها برای نگه‌داری آرگومان query و آرگومان path فایل">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-02/src/main.rs}}
```

</Listing>

همان‌طور که وقتی vector را چاپ کردیم دیدیم، نام برنامه اولین مقدار در vector را در `args[0]` می‌گیرد، بنابراین آرگومان‌ها را از index 1 شروع می‌کنیم. اولین آرگومانی که `minigrep` می‌گیرد stringی است که جستجو می‌کنیم، بنابراین reference به اولین آرگومان را در متغیر `query` قرار می‌دهیم. دومین آرگومان path فایل خواهد بود، بنابراین reference به دومین آرگومان را در متغیر `file_path` قرار می‌دهیم.

ما به‌طور موقت مقادیر این متغیرها را چاپ می‌کنیم تا ثابت کنیم کد همان‌طور که intend می‌کنیم کار می‌کند. بیایید این برنامه را دوباره با آرگومان‌های `test` و `sample.txt` اجرا کنیم:

```console
{{#include ../listings/ch12-an-io-project/listing-12-02/output.txt}}
```

عالی، برنامه کار می‌کند! مقادیر آرگومان‌هایی که نیاز داریم در متغیرهای درست ذخیره می‌شوند. بعداً برخی error handling برای مدیریت certain potential erroneous situationها، مانند وقتی کاربر هیچ آرگومانی فراهم نمی‌کند، اضافه می‌کنیم؛ فعلاً، آن situation را ignore می‌کنیم و به جای آن روی افزودن قابلیت خواندن فایل کار می‌کنیم.

[ch13]: ch13-00-functional-features.html
[ch7-idiomatic-use]: ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#creating-idiomatic-use-paths
