<!-- Old headings. Do not remove or links may break. -->
<a id="developing-the-librarys-functionality-with-test-driven-development"></a>

<span id="adding-functionality-with-test-driven-development"></span>
## افزودن functionality با test-driven development

حال که search logic را در _src/lib.rs_ از function `main` جدا کرده‌ایم، نوشتن تست برای core functionality کد ما بسیار آسان‌تر است. می‌توانیم functionها را directly با آرگومان‌های متفاوت فراخوانی کنیم و return valueها را بدون نیاز به فراخوانی binary خود از command line بررسی کنیم.

در این بخش، searching logic را به برنامهٔ `minigrep` با استفاده از test-driven development (TDD) process با گام‌های زیر اضافه می‌کنیم:

1. تستی بنویسید که fail می‌شود و آن را اجرا کنید تا مطمئن شوید به دلیلی که expect می‌کنید fail می‌شود.
2. فقط به اندازهٔ کافی کد بنویسید یا modify کنید تا تست جدید pass شود.
3. کدی که just اضافه یا تغییر دادید را refactor کنید و مطمئن شوید تست‌ها continue به pass کردن می‌کنند.
4. از گام ۱ تکرار کنید!

اگرچه فقط یکی از بسیاری از راه‌ها برای نوشتن نرم‌افزار است، TDD می‌تواند به drive کردن code design کمک کند. نوشتن تست پیش از نوشتن کدی که تست را pass می‌کند به حفظ test coverage بالا در طول فرآیند کمک می‌کند.

ما test-drive کردن implementation functionality را که actually جستجوی query string را در محتوای فایل انجام می‌دهد و list خطوطی که query را match می‌کنند را تولید می‌کند با functionی به نام `search` پوشش می‌دهیم.

<span id="writing-a-failing-test"></span>
### نوشتن تست failing

در _src/lib.rs_، ماژول `tests` را با test function اضافه می‌کنیم، همان‌طور که در [فصل ۱۱][ch11-anatomy]<!-- ignore --> انجام دادیم. test function behaviorی را که می‌خواهیم function `search` داشته باشد مشخص می‌کند: query و text برای جستجو را می‌گیرد و تنها خطوط text که حاوی query هستند را برمی‌گرداند. list 12-15 این تست را نشان می‌دهد.

<Listing number="12-15" file-name="src/lib.rs" caption="ایجاد تست failing برای function `search` برای functionalityای که آرزو داریم داشته باشیم">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-15/src/lib.rs:here}}
```

</Listing>

این تست string `"duct"` را جستجو می‌کند. textی که جستجو می‌کنیم سه خط است که تنها یکی حاوی `"duct"` است (توجه کنید backslash after opening double quote به راست می‌گوید newline character را در ابتدای محتوای این string literal قرار ندهد). assert می‌کنیم که مقدار برگشتی از function `search` تنها خطی را که expect می‌کنیم contain می‌کند.

اگر این تست را اجرا کنیم، right now fail می‌شود زیرا macro `unimplemented!` با پیام “not implemented” panic می‌کند. در accordance با principleهای TDD، گام کوچکی بر می‌داریم و فقط به اندازهٔ کافی کد برای جلوگیری از panic هنگام فراخوانی function با تعریف function `search` برای همیشه برگرداندن empty vector اضافه می‌کنیم، همان‌طور که در list 12-16 نشان داده شده. سپس تست باید کامپایل شود و fail شود زیرا empty vector با vector حاوی خط `"safe, fast, productive."` match نمی‌کند.

<Listing number="12-16" file-name="src/lib.rs" caption="تعریف just enough از function `search` تا فراخوانی آن panic نکند">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-16/src/lib.rs:here}}
```

</Listing>

حال بحث کنیم چرا نیاز داریم lifetime `'a` explicit در signature function `search` تعریف کنیم و از آن lifetime با آرگومان `contents` و return value استفاده کنیم. یادآوری کنید در [فصل ۱۰][ch10-lifetimes]<!-- ignore --> که lifetime parameterها specify می‌کنند کدام argument lifetime به lifetime return value متصل است. در این مورد، نشان می‌دهیم که vector برگشتی باید contain string sliceهایی باشد که به sliceهای آرگومان `contents` (rather than آرگومان `query`) اشاره می‌کنند.

به عبارت دیگر، به راست می‌گوییم دادهٔ برگشتی توسط function `search` به اندازهٔ دادهٔ پاس‌داده‌شده به function `search` در آرگومان `contents` عمر خواهد کرد. این مهم است! دادهٔ referenced _by_ یک slice باید برای valid بودن reference valid باشد؛ اگر کامپایلر فرض کند ما string sliceهای `query` rather than `contents` می‌سازیم، safety checking را incorrectly انجام می‌دهد.

اگر lifetime annotationها را فراموش کنیم و تلاش کنیم این function را کامپایل کنیم، این خطا را می‌گیریم:

```console
{{#include ../listings/ch12-an-io-project/output-only-02-missing-lifetimes/output.txt}}
```

راست نمی‌تواند بداند کدام یک از دو پارامتر را برای output نیاز داریم، بنابراین باید explicitly به آن بگوییم. توجه کنید help text پیشنهاد می‌کند همان lifetime parameter را برای تمام پارامترها و output type مشخص کنید که incorrect است! چون `contents` پارامتری است که تمام text ما را contain می‌کند و می‌خواهیم بخش‌های آن text را که match می‌کنند برگردانیم، می‌دانیم `contents` تنها پارامتری است که باید با syntax lifetime به return value متصل شود.

دیگر زبان‌های برنامه‌نویسی از شما نمی‌خواهند آرگومان‌ها را به return valueها در signature متصل کنید، اما این practice با گذشت زمان آسان‌تر خواهد شد. ممکن است بخواهید این مثال را با مثال‌های بخش [«Validating References with Lifetimes»][validating-references-with-lifetimes]<!-- ignore --> در فصل ۱۰ مقایسه کنید.

<span id="writing-code-to-pass-the-test"></span>
### نوشتن کد برای pass کردن تست

right now، تست ما fail می‌شود زیرا همیشه empty vector برمی‌گردانیم. برای fix کردن آن و implement کردن `search`، برنامهٔ ما باید این گام‌ها را دنبال کند:

1. iterate through هر خط contents.
2. بررسی کنید آیا خط حاوی query string ما است.
3. اگر هست، آن را به list مقادیری که برمی‌گردانیم اضافه کنید.
4. اگر نیست، هیچ کاری نکنید.
5. list نتایجی که match می‌کنند را برگردانید.

بیایید هر گام را کار کنیم، شروع با iterating through خطوط.

<span id="iterating-through-lines-with-the-lines-method"></span>
#### Iterate کردن through خطوط با method `lines`

راست method مفیدی برای handle کردن line-by-line iteration stringها دارد که به‌طور convenient `lines` نامیده می‌شود و همان‌طور که در list 12-17 نشان داده شده کار می‌کند. توجه کنید این هنوز کامپایل نمی‌شود.

<Listing number="12-17" file-name="src/lib.rs" caption="Iterate کردن through هر خط در `contents`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-17/src/lib.rs:here}}
```

</Listing>

method `lines` iterator برمی‌گرداند. iteratorها را به‌طور کامل در [فصل ۱۳][ch13-iterators]<!-- ignore --> بحث می‌کنیم. اما یادآوری کنید این شیوهٔ استفاده از iterator را در [list 3-5][ch3-iter]<!-- ignore --> دیدید که در آنجا از حلقهٔ `for` با iterator برای اجرای برخی کد روی هر item در collection استفاده کردیم.

<span id="searching-each-line-for-the-query"></span>
#### جستجوی query در هر خط

next، بررسی می‌کنیم آیا خط فعلی حاوی query string ما است. خوشبختانه، stringها method مفیدی به نام `contains` دارند که این کار را برای ما انجام می‌دهد! فراخوانی method `contains` را در function `search` اضافه کنید، همان‌طور که در list 12-18 نشان داده شده. توجه کنید این هنوز کامپایل نمی‌شود.

<Listing number="12-18" file-name="src/lib.rs" caption="افزودن functionality برای دیدن اینکه آیا خط حاوی string در `query` است">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-18/src/lib.rs:here}}
```

</Listing>

در حال حاضر، ما functionality را build می‌کنیم. برای کامپایل کد، باید مقداری از body برگردانیم همان‌طور که در signature function نشان دادیم.

<span id="storing-matching-lines"></span>
#### ذخیرهٔ خطوط match‌شده

برای پایان دادن به این function، به راهی برای ذخیرهٔ خطوط match‌شده‌ای که می‌خواهیم برگردانیم نیاز داریم. برای آن، می‌توانیم vector mutable قبل از حلقهٔ `for` ایجاد کنیم و method `push` را برای ذخیرهٔ `line` در vector فراخوانی کنیم. after حلقهٔ `for`، vector را برمی‌گردانیم، همان‌طور که در list 12-19 نشان داده شده.

<Listing number="12-19" file-name="src/lib.rs" caption="ذخیرهٔ خطوطی که match می‌کنند تا بتوانیم آن‌ها را برگردانیم">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:here}}
```

</Listing>

حال function `search` باید تنها خطوطی که حاوی `query` هستند را برگرداند و تست ما باید pass شود. بیایید تست را اجرا کنیم:

```console
{{#include ../listings/ch12-an-io-project/listing-12-19/output.txt}}
```

تست ما pass شد، بنابراین می‌دانیم کار می‌کند!

در این نقطه، می‌توانستیم opportunityهایی برای refactor کردن implementation function جستجو while keeping تست‌ها pass کردن برای حفظ همان functionality را در نظر بگیریم. کد در function جستجو آنقدر بد نیست، اما از برخی featureهای مفید iteratorها استفاده نمی‌کند. ما به این مثال در [فصل ۱۳][ch13-iterators]<!-- ignore --> برمی‌گردیم که در آنجا iteratorها را به‌طور کامل بررسی می‌کنیم و نحوهٔ بهبود آن را می‌بینیم.

حال کل برنامه باید کار کند! بیایید آن را امتحان کنیم، اول با واژه‌ای که باید exactly یک خط از شعر Emily Dickinson را برگرداند: _frog_.

```console
{{#include ../listings/ch12-an-io-project/no-listing-02-using-search-in-run/output.txt}}
```

Cool! حال واژه‌ای را که چند خط را match می‌کند امتحان کنیم، مانند _body_:

```console
{{#include ../listings/ch12-an-io-project/output-only-03-multiple-matches/output.txt}}
```

و در نهایت، بیایید مطمئن شویم هیچ خطی وقتی واژه‌ای را جستجو می‌کنیم که anywhere در شعر نیست، مانند _monomorphization_، نمی‌گیریم:

```console
{{#include ../listings/ch12-an-io-project/output-only-04-no-matches/output.txt}}
```

عالی! نسخهٔ mini خودمان از ابزار classic ساختیم و بسیار یاد گرفتیم دربارهٔ چگونگی structure کردن applicationها. همچنین کمی دربارهٔ file input و output، طول عمرها، تست و command line parsing یاد گرفتیم.

برای round out کردن این پروژه، به‌طور مختصر demonstrate می‌کنیم چگونه با environment variableها کار کنیم و چگونه به standard error چاپ کنیم که هر دو هنگام نوشتن command line programها مفید هستند.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[ch11-anatomy]: ch11-01-writing-tests.html#the-anatomy-of-a-test-function
[ch10-lifetimes]: ch10-03-lifetime-syntax.html
[ch3-iter]: ch03-05-control-flow.html#looping-through-a-collection-with-for
[ch13-iterators]: ch13-02-iterators.html
