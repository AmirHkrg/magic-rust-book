<span id="how-to-write-tests"></span>
## چگونه تست بنویسیم

_تست‌ها_ توابع راست هستند که verify می‌کنند کد non-test به شیوهٔ expected کار می‌کند. بدنهٔ توابع تست معمولاً این سه action را انجام می‌دهند:

- Set up هر داده یا state لازم.
- اجرای کدی که می‌خواهید تست کنید.
- Assert کردن اینکه نتایج همان چیزی هستند که expect می‌کنید.

بیایید featureهایی را که راست به‌طور خاص برای نوشتن تست‌هایی که این actionها را انجام می‌دهند فراهم می‌کند بررسی کنیم، که شامل attribute `test`، چند macro و attribute `should_panic` است.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-anatomy-of-a-test-function"></a>

<span id="structuring-test-functions"></span>
### ساختار توابع تست

در ساده‌ترین شکل، تست در راست تابعی است که با attribute `test` annotate شده. Attributeها metadata دربارهٔ pieceهای کد راست هستند؛ یک مثال attribute `derive` است که با structها در فصل ۵ استفاده کردیم. برای تبدیل تابع به تابع تست، `#[test]` را در خط قبل از `fn` اضافه کنید. وقتی تست‌های خود را با دستور `cargo test` اجرا می‌کنید، راست binary test runnerی می‌سازد که توابع annotate‌شده را اجرا می‌کند و گزارش می‌دهد آیا هر تابع تست pass یا fail شده.

هر بار که پروژهٔ library جدیدی با Cargo ایجاد می‌کنیم، ماژول تست با تابع تست در آن به‌طور خودکار برای ما generate می‌شود. این ماژول templateای برای نوشتن تست‌های شما فراهم می‌کند تا نیاز نباشد exact structure و syntax را هر بار که پروژهٔ جدیدی شروع می‌کنید جستجو کنید. می‌توانید به تعداد دلخواه تابع تست اضافی و به تعداد دلخواه ماژول تست اضافه کنید!

برخی aspectهای چگونگی کار تست‌ها را با experiment کردن با template تست پیش از اینکه واقعاً هر کدی را تست کنیم بررسی می‌کنیم. سپس تست‌های واقعی‌ای می‌نویسیم که برخی کد نوشته‌شدهٔ ما را فراخوانی می‌کنند و assert می‌کنند که behavior آن correct است.

بیایید پروژهٔ library جدیدی به نام `adder` ایجاد کنیم که دو عدد را جمع می‌کند:

```console
$ cargo new adder --lib
     Created library `adder` project
$ cd adder
```

محتوای فایل _src/lib.rs_ در library `adder` شما باید شبیه list 11-1 باشد.

<Listing number="11-1" file-name="src/lib.rs" caption="کد generate‌شده به‌طور خودکار توسط `cargo new`">

<!-- manual-regeneration
cd listings/ch11-writing-automated-tests
rm -rf listing-11-01
cargo new listing-11-01 --lib --name adder
cd listing-11-01
echo "$ cargo test" > output.txt
RUSTFLAGS="-A unused_variables -A dead_code" RUST_TEST_THREADS=1 cargo test >> output.txt 2>&1
git diff output.txt # commit any relevant changes; discard irrelevant ones
cd ../../..
-->

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

</Listing>

فایل با تابع example `add` شروع می‌شود تا چیزی برای تست داشته باشیم.

فعلاً، بیایید solely روی تابع `it_works` تمرکز کنیم. توجه کنید attribute `#[test]`: این attribute نشان می‌دهد این تابع تست است، بنابراین test runner می‌داند این تابع را به‌عنوان تست treat کند. ممکن است توابع non-test نیز در ماژول `tests` داشته باشیم برای help کردن در set up scenarioهای رایج یا انجام operationهای رایج، بنابراین همیشه باید مشخص کنیم کدام توابع تست هستند.

بدنهٔ تابع example از macro `assert_eq!` برای assert کردن اینکه `result`، که حاوی نتیجهٔ فراخوانی `add` با ۲ و ۲ است، برابر ۴ است استفاده می‌کند. این assertion به‌عنوان مثالی از format تست رایج عمل می‌کند. بیایید آن را اجرا کنیم تا ببینیم این تست pass می‌شود.

دستور `cargo test` تمام تست‌ها را در پروژهٔ ما اجرا می‌کند، همان‌طور که در list 11-2 نشان داده شده.

<Listing number="11-2" caption="خروجی اجرای تست generate‌شده به‌طور خودکار">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-01/output.txt}}
```

</Listing>

Cargo تست را کامپایل و اجرا کرد. خط `running 1 test` را می‌بینیم. خط بعدی نام تابع تست generate‌شده، `tests::it_works`، و اینکه نتیجهٔ اجرای آن تست `ok` است را نشان می‌دهد. خلاصهٔ کلی `test result: ok.` به این معنی است که تمام تست‌ها pass شدند و بخشی که `1 passed; 0 failed` می‌خواند تعداد تست‌هایی که pass یا fail شدند را جمع می‌زند.

ممکن است تستی را به‌عنوان ignored mark کنیم تا در instance خاصی اجرا نشود؛ در بخش [«Ignoring Tests Unless Specifically Requested»][ignoring]<!-- ignore --> بعداً در این فصل پوشش می‌دهیم. چون اینجا این کار را نکرده‌ایم، خلاصه `0 ignored` نشان می‌دهد. همچنین می‌توانیم آرگومانی به دستور `cargo test` پاس دهیم تا تنها تست‌هایی که نامشان با stringی match می‌کند اجرا شوند؛ این _filtering_ نامیده می‌شود و در بخش [«Running a Subset of Tests by Name»][subset]<!-- ignore --> پوشش می‌دهیم. در اینجا، تست‌های در حال اجرا را filter نکرده‌ایم، بنابراین انتهای خلاصه `0 filtered out` نشان می‌دهد.

statistic `0 measured` برای benchmark testهایی است که performance را اندازه‌گیری می‌کنند. benchmark testها، در زمان نوشتن این، تنها در nightly Rust در دسترس هستند. [مستندات دربارهٔ benchmark testها][bench] را برای یادگیری بیشتر ببینید.

بخش بعدی خروجی تست که از `Doc-tests adder` شروع می‌شود برای نتایج هر documentation testی است. هنوز documentation testی نداریم، اما راست می‌تواند هر code exampleای که در API documentation ما ظاهر می‌شود را کامپایل کند. این ویژگی به شما کمک می‌کند docs و کد خود را in sync نگه‌دارید! نحوهٔ نوشتن documentation testها را در بخش [«Documentation Comments as Tests»][doc-comments]<!-- ignore --> فصل ۱۴ بحث خواهیم کرد. فعلاً، خروجی `Doc-tests` را ignore می‌کنیم.

بیایید شروع کنیم به customize کردن تست به نیازهای خود. اول، نام تابع `it_works` را به نام دیگری، مانند `exploration`، تغییر دهید، به این شکل:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/src/lib.rs}}
```

سپس `cargo test` را دوباره اجرا کنید. خروجی اکنون `exploration` را به جای `it_works` نشان می‌دهد:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/output.txt}}
```

حال تست دیگری اضافه می‌کنیم، اما این بار تستی که fail می‌شود! تست‌ها وقتی چیزی در تابع تست panic می‌کند fail می‌شوند. هر تست در thread جدیدی اجرا می‌شود و وقتی main thread می‌بیند test threadی مرده، تست به‌عنوان failed mark می‌شود. در فصل ۹، صحبت کردیم که ساده‌ترین راه برای panic کردن فراخوانی macro `panic!` است. تست جدید را به‌عنوان تابعی به نام `another` وارد کنید، بنابراین فایل _src/lib.rs_ شما شبیه list 11-3 خواهد بود.

<Listing number="11-3" file-name="src/lib.rs" caption="افزودن تست دوم که fail می‌شود زیرا macro `panic!` را فراخوانی می‌کنیم">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-03/src/lib.rs}}
```

</Listing>

تست‌ها را دوباره با `cargo test` اجرا کنید. خروجی باید شبیه list 11-4 باشد که نشان می‌دهد تست `exploration` ما pass شد و `another` fail شد.

<Listing number="11-4" caption="نتایج تست وقتی یک تست pass و یک تست fail می‌شود">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-03/output.txt}}
```

</Listing>

<!-- manual-regeneration
rg panicked listings/ch11-writing-automated-tests/listing-11-03/output.txt
check the line number of the panic matches the line number in the following paragraph
 -->

به جای `ok`، خط `test tests::another` `FAILED` نشان می‌دهد. دو بخش جدید بین نتایج individual و خلاصه ظاهر می‌شوند: اول جزئیات reason هر test failure را نمایش می‌دهد. در این مورد، جزئیات می‌گوید `tests::another` fail شد زیرا با پیام `Make this test fail` در خط ۱۷ فایل _src/lib.rs_ panic کرد. بخش بعدی تنها نام‌های تمام تست‌های failing را فهرست می‌کند که وقتی تست‌ها و خروجی test failure بسیار هستند مفید است. می‌توانیم از نام تست failing برای اجرای تنها آن تست برای debug کردن آسان‌تر استفاده کنیم؛ در بخش [«Controlling How Tests Are Run»][controlling-how-tests-are-run]<!-- ignore --> بیشتر دربارهٔ نحوهٔ اجرای تست‌ها صحبت خواهیم کرد.

خط خلاصه در پایان نمایش داده می‌شود: به‌طور کلی، نتیجهٔ تست ما `FAILED` است. یک تست pass و یک تست fail داشتیم.

حال که دیدید نتایج تست در scenarioهای مختلف به چه شکل است، بیایید به برخی macroهای دیگر به جز `panic!` که در تست‌ها مفید هستند نگاه کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="checking-results-with-the-assert-macro"></a>

<span id="checking-results-with-assert"></span>
### بررسی نتایج با `assert!`

Macro `assert!`، فراهم‌شده توسط کتابخانهٔ استاندارد، وقتی می‌خواهید تضمین کنید که conditionی در تست به `true` evaluate می‌شود مفید است. به macro `assert!` آرگومانی می‌دهیم که به Boolean evaluate می‌شود. اگر مقدار `true` باشد، هیچ اتفاقی نمی‌افتد و تست pass می‌شود. اگر مقدار `false` باشد، macro `assert!` `panic!` را فراخوانی می‌کند تا تست fail شود. استفاده از macro `assert!` به ما کمک می‌کند تضمین کنیم کد ما به شیوه‌ای که intend می‌کنیم کار می‌کند.

در فصل ۵، list 5-15، از struct `Rectangle` و متد `can_hold` استفاده کردیم که اینجا در list 11-5 تکرار شده‌اند. بیایید این کد را در فایل _src/lib.rs_ قرار دهیم و سپس برخی تست برای آن با استفاده از macro `assert!` بنویسیم.

<Listing number="11-5" file-name="src/lib.rs" caption="struct `Rectangle` و متد `can_hold` آن از فصل ۵">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-05/src/lib.rs}}
```

</Listing>

متد `can_hold` Boolean برمی‌گرداند، که به این معنی است use case کاملی برای macro `assert!` است. در list 11-6، تستی می‌نویسیم که متد `can_hold` را exercise می‌کند با ایجاد نمونهٔ `Rectangle` که width 8 و height 7 دارد و assert کردن اینکه می‌تواند نمونهٔ `Rectangle` دیگری را که width 5 و height 1 دارد نگه‌دارد.

<Listing number="11-6" file-name="src/lib.rs" caption="تست `can_hold` که بررسی می‌کند آیا rectangle بزرگ‌تر indeed می‌تواند rectangle کوچک‌تر را نگه‌دارد">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-06/src/lib.rs:here}}
```

</Listing>

توجه کنید خط `use super::*;` داخل ماژول `tests`. ماژول `tests` ماژول معمولی است که usual visibility ruleهایی که در فصل ۷ در بخش [«Paths for Referring to an Item in the Module Tree»][paths-for-referring-to-an-item-in-the-module-tree]<!-- ignore --> پوشش دادیم را دنبال می‌کند. چون ماژول `tests` inner module است، باید کد under test در outer module را به scope ماژول inner بیاوریم. ما اینجا glob استفاده می‌کنیم، بنابراین هر چیزی که در outer module تعریف می‌کنیم برای این ماژول `tests` در دسترس است.

تست خود را `larger_can_hold_smaller` نامیده‌ایم و دو نمونهٔ `Rectangle` که نیاز داریم ایجاد کرده‌ایم. سپس macro `assert!` را فراخوانی کرده و نتیجهٔ فراخوانی `larger.can_hold(&smaller)` را به آن پاس داده‌ایم. این expression باید `true` برگرداند، بنابراین تست ما باید pass شود. بیایید بفهمیم!

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-06/output.txt}}
```

Indeed pass می‌شود! بیایید تست دیگری اضافه کنیم، این بار assert کردن اینکه rectangle کوچک‌تر نمی‌تواند rectangle بزرگ‌تر را نگه‌دارد:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/src/lib.rs:here}}
```

چون نتیجهٔ correct تابع `can_hold` در این مورد `false` است، باید آن نتیجه را قبل از پاس دادن به macro `assert!` negate کنیم. در نتیجه، تست ما وقتی `can_hold` `false` برگرداند pass می‌شود:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/output.txt}}
```

دو تست که pass می‌شوند! حال ببینیم وقتی bugی در کد خود معرفی می‌کنیم چه اتفاقی برای نتایج تست ما می‌افتد. implementation متد `can_hold` را با جایگزین کردن علامت بزرگ‌تر (`>`) با علامت کوچک‌تر (`<`) هنگام مقایسهٔ widthها تغییر می‌دهیم:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/src/lib.rs:here}}
```

اجرای تست‌ها اکنون موارد زیر را تولید می‌کند:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/output.txt}}
```

تست‌های ما bug را گرفتند! چون `larger.width` برابر `8` و `smaller.width` برابر `5` است، مقایسهٔ widthها در `can_hold` اکنون `false` برمی‌گرداند: 8 کوچک‌تر از 5 نیست.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-equality-with-the-assert_eq-and-assert_ne-macros"></a>

<span id="testing-equality-with-assert_eq-and-assert_ne"></span>
### تست کردن equality با `assert_eq!` و `assert_ne!`

راه رایج برای verify کردن functionality تست برای equality بین نتیجهٔ کد under test و مقداری است که expect می‌کنید کد برگرداند. می‌توانید این کار را با استفاده از macro `assert!` و پاس دادن expression استفاده‌کننده از عملگر `==` انجام دهید. با این حال، این آنقدر تست رایجی است که کتابخانهٔ استاندارد pair macro—`assert_eq!` و `assert_ne!`—را برای انجام این تست به‌طور راحت‌تر فراهم می‌کند. این macroها دو آرگومان را به ترتیب برای equality یا inequality مقایسه می‌کنند. همچنین وقتی assertion fail می‌شود دو مقدار را چاپ می‌کنند که تشخیص _چرا_ تست fail شد را آسان‌تر می‌سازد؛ برعکس، macro `assert!` تنها نشان می‌دهد که مقدار `false` برای expression `==` گرفته، بدون چاپ مقادیری که به `false` value منجر شدند.

در list 11-7، تابعی به نام `add_two` می‌نویسیم که `2` را به پارامتر خود اضافه می‌کند و سپس این تابع را با استفاده از macro `assert_eq!` تست می‌کنیم.

<Listing number="11-7" file-name="src/lib.rs" caption="تست کردن تابع `add_two` با استفاده از macro `assert_eq!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-07/src/lib.rs}}
```

</Listing>

بیایید بررسی کنیم که pass می‌شود!

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-07/output.txt}}
```

متغیری به نام `result` ایجاد می‌کنیم که حاوی نتیجهٔ فراخوانی `add_two(2)` است. سپس `result` و `4` را به‌عنوان آرگومان‌ها به macro `assert_eq!` پاس می‌دهیم. خط خروجی برای این تست `test tests::it_adds_two ... ok` است و متن `ok` نشان می‌دهد تست ما pass شد!

بیایید bugی را در کد خود معرفی کنیم تا ببینیم `assert_eq!` وقتی fail می‌شود به چه شکل است. implementation تابع `add_two` را تغییر دهید تا به جای آن ۳ اضافه کند:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/src/lib.rs:here}}
```

تست‌ها را دوباره اجرا کنید:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/output.txt}}
```

تست ما bug را گرفت! تست `tests::it_adds_two` fail شد و پیام به ما می‌گوید assertion failed `left == right` بود و مقادیر `left` و `right` چه بودند. این پیام به ما کمک می‌کند debug را شروع کنیم: آرگومان `left`، که در آن نتیجهٔ فراخوانی `add_two(2)` را داشتیم، `5` بود، اما آرگومان `right` `4` بود. می‌توانید تصور کنید این به‌ویژه وقتی تست‌های بسیاری در حال اجرا هستند بسیار مفید خواهد بود.

توجه کنید در برخی زبان‌ها و test frameworkها، پارامترهای توابع assertion equality `expected` و `actual` نامیده می‌شوند و ترتیبی که آرگومان‌ها را مشخص می‌کنیم مهم است. با این حال، در راست، آن‌ها `left` و `right` نامیده می‌شوند و ترتیبی که مقدار expect‌شده و مقدار تولیدشده توسط کد را مشخص می‌کنیم مهم نیست. می‌توانستیم assertion این تست را به‌عنوان `assert_eq!(4, result)` بنویسیم که همان پیام failure را تولید می‌کرد که `` assertion `left == right` failed `` نمایش می‌دهد.

Macro `assert_ne!` وقتی دو مقداری که به آن می‌دهیم برابر نباشند pass می‌شود و وقتی برابر باشند fail می‌شود. این macro بیشتر برای caseهایی مفید است که مطمئن نیستیم مقدار _چه خواهد بود_، اما می‌دانیم مقدار definitely _نباید_ چه باشد. برای مثال، اگر تابعی را تست می‌کنیم که guaranteed است input خود را به نحوی تغییر دهد، اما نحوهٔ تغییر input بسته به روز هفته‌ای که تست‌های خود را اجرا می‌کنیم متفاوت است، بهترین چیز برای assert کردن ممکن است این باشد که output تابع برابر input نباشد.

در زیر سطح، macroهای `assert_eq!` و `assert_ne!` به ترتیب از عملگرهای `==` و `!=` استفاده می‌کنند. وقتی assertionها fail می‌شوند، این macroها آرگومان‌های خود را با استفاده از debug formatting چاپ می‌کنند، به این معنی که مقادیر مقایسه‌شده باید traitهای `PartialEq` و `Debug` را پیاده‌سازی کنند. تمام انواع primitive و بیشتر انواع کتابخانهٔ استاندارد این traitها را پیاده‌سازی می‌کنند. برای structها و enumهایی که خودتان تعریف می‌کنید، باید `PartialEq` را برای assert کردن equality آن انواع پیاده‌سازی کنید. همچنین باید `Debug` را پیاده‌سازی کنید تا مقادیر را وقتی assertion fail می‌شود چاپ کنید. چون هر دو trait traitهای derivable هستند، همان‌طور که در list 5-12 فصل ۵ ذکر شد، این معمولاً به سادگی افزودن annotation `#[derive(PartialEq, Debug)]` به تعریف struct یا enum شماست. پیوست C، [«Derivable Traits»][derivable-traits]<!-- ignore -->، برای جزئیات بیشتر دربارهٔ این و دیگر traitهای derivable را ببینید.

<span id="adding-custom-failure-messages"></span>
### افزودن پیام‌های failure سفارشی

همچنین می‌توانید پیام سفارشی‌ای برای چاپ شدن با پیام failure به‌عنوان آرگومان‌های اختیاری به macroهای `assert!`، `assert_eq!` و `assert_ne!` اضافه کنید. هر آرگومان مشخص‌شده after آرگومان‌های required به macro `format!` (بحث‌شده در [«Concatenating with `+` or `format!`»][concatenating]<!-- ignore --> فصل ۸) پاس داده می‌شود، بنابراین می‌توانید format stringی که حاوی placeholderهای `{}` و مقدارهایی برای قرار گرفتن در آن placeholderها دارد پاس دهید. پیام‌های سفارشی برای مستندسازی اینکه assertion چه معنی دارد مفید هستند؛ وقتی تست fail می‌شود، idea بهتری دربارهٔ اینکه مشکل با کد چیست خواهید داشت.

برای مثال، فرض کنید تابعی داریم که افراد را با نام greet می‌کند و می‌خواهیم تست کنیم که نامی که به تابع پاس می‌دهیم در output ظاهر می‌شود:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-05-greeter/src/lib.rs}}
```

requirementهای این برنامه هنوز agree نشده‌اند و ما pretty sure هستیم که متن `Hello` در ابتدای greeting تغییر خواهد کرد. تصمیم گرفتیم نیازی نباشد تست را وقتی requirementها تغییر می‌کنند به‌روزرسانی کنیم، بنابراین به جای بررسی equality دقیق با مقدار برگشتی از تابع `greeting`، تنها assert می‌کنیم که output حاوی متن پارامتر input است.

حال bugی را در این کد با تغییر `greeting` به‌طوری که `name` را exclude کند معرفی می‌کنیم تا ببینیم test failure پیش‌فرض به چه شکل است:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/src/lib.rs:here}}
```

اجرای این تست موارد زیر را تولید می‌کند:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/output.txt}}
```

این نتیجه تنها نشان می‌دهد که assertion fail شده و assertion در کدام خط است. پیام failure مفیدتری مقدار را از تابع `greeting` چاپ می‌کرد. بیایید پیام failure سفارشی‌ای composed of format string با placeholder filled in با actual valueای که از تابع `greeting` گرفتیم اضافه کنیم:

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/src/lib.rs:here}}
```

حال وقتی تست را اجرا می‌کنیم، پیام خطای informativeتری می‌گیریم:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/output.txt}}
```

می‌توانیم مقداری را که در تست output actually گرفتیم ببینیم که به ما کمک می‌کند debug کنیم آنچه اتفاق افتاد به جای آنچه expect می‌کردیم اتفاق بیفتد.

<span id="checking-for-panics-with-should_panic"></span>
### بررسی panicها با `should_panic`

علاوه بر بررسی return valueها، مهم است بررسی کنیم که کد ما شرایط خطای را به شیوه‌ای که expect می‌کنیم مدیریت می‌کند. برای مثال، type `Guess` را که در فصل ۹، list 9-13 ایجاد کردیم در نظر بگیرید. کد دیگری که از `Guess` استفاده می‌کند به guarantee متکی است که نمونه‌های `Guess` تنها مقادیر بین ۱ و ۱۰۰ را خواهند داشت. می‌توانیم تستی بنویسیم که تضمین کند تلاش برای ایجاد نمونهٔ `Guess` با مقداری خارج از آن محدوده panic می‌کند.

این کار را با افزودن attribute `should_panic` به تابع تست خود انجام می‌دهیم. تست وقتی کد inside تابع panic کند pass می‌شود؛ تست وقتی کد inside تابع panic نکند fail می‌شود.

list 11-8 تستی را نشان می‌دهد که بررسی می‌کند شرایط خطای `Guess::new` وقتی expect می‌کنیم رخ می‌دهند.

<Listing number="11-8" file-name="src/lib.rs" caption="تست کردن اینکه conditionی باعث `panic!` می‌شود">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-08/src/lib.rs}}
```

</Listing>

attribute `#[should_panic]` را after attribute `#[test]` و قبل از تابع تستی که به آن اعمال می‌شود قرار می‌دهیم. بیایید نگاه کنیم نتیجه وقتی این تست pass می‌شود به چه شکل است:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-08/output.txt}}
```

Looks good! حال bugی را در کد خود با حذف conditionی که تابع `new` وقتی مقدار بزرگ‌تر از ۱۰۰ است panic می‌کند معرفی می‌کنیم:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/src/lib.rs:here}}
```

وقتی تست list 11-8 را اجرا می‌کنیم، fail می‌شود:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/output.txt}}
```

در این مورد پیام بسیار مفیدی نمی‌گیریم، اما وقتی به تابع تست نگاه می‌کنیم، می‌بینیم که با `#[should_panic]` annotate شده. failureای که گرفتیم به این معنی است که کد در تابع تست panic نکرد.

تست‌هایی که از `should_panic` استفاده می‌کنند می‌توانند imprecise باشند. تست `should_panic` حتی اگر تست برای reasonی متفاوت از آنچه expect می‌کردیم panic کند pass می‌شود. برای preciseتر کردن تست‌های `should_panic`، می‌توانیم پارامتر اختیاری `expected` را به attribute `should_panic` اضافه کنیم. test harness تضمین می‌کند که failure message حاوی متن فراهم‌شده باشد. برای مثال، کد modified `Guess` در list 11-9 را در نظر بگیرید که در آن تابع `new` با پیام‌های متفاوت بسته به اینکه مقدار خیلی کوچک یا خیلی بزرگ باشد panic می‌کند.

<Listing number="11-9" file-name="src/lib.rs" caption="تست برای `panic!` با پیام panic حاوی substring مشخص‌شده">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-09/src/lib.rs:here}}
```

</Listing>

این تست pass می‌شود زیرا مقداری که در پارامتر `expected` attribute `should_panic` قرار داده‌ایم substringی از پیامی است که تابع `Guess::new` با آن panic می‌کند. می‌توانستیم entire panic messageای را که expect می‌کنیم مشخص کنیم که در این مورد `Guess value must be less than or equal to 100, got 200` خواهد بود. آنچه انتخاب می‌کنید مشخص کنید بستگی به این دارد که چقدر از پیام panic unique یا dynamic است و چقدر می‌خواهید تست شما precise باشد. در این مورد، substring پیام panic برای تضمین اینکه کد در تابع تست case `else if value > 100` را اجرا می‌کند کافی است.

برای دیدن اینکه وقتی تست `should_panic` با پیام `expected` fail می‌شود چه اتفاقی می‌افتد، بیایید دوباره bugی را در کد خود با swap کردن بدنه‌های بلوک‌های `if value < 1` و `else if value > 100` معرفی کنیم:

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/src/lib.rs:here}}
```

این بار وقتی تست `should_panic` را اجرا می‌کنیم، fail می‌شود:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/output.txt}}
```

پیام failure نشان می‌دهد که این تست indeed به شکلی که expect می‌کردیم panic کرد، اما پیام panic حاوی string expected `less than or equal to 100` نبود. پیام panic که در این مورد گرفتیم `Guess value must be greater than or equal to 1, got 200` بود. حال می‌توانیم شروع به figuring out کنیم bug ما کجا است!

<span id="using-resultt-e-in-tests"></span>
### استفاده از `Result<T, E>` در تست‌ها

تمام تست‌های ما تا کنون وقتی fail می‌شوند panic می‌کنند. می‌توانیم همچنین تست‌هایی بنویسیم که از `Result<T, E>` استفاده می‌کنند! در اینجا تست list 11-1 است که برای استفاده از `Result<T, E>` و برگرداندن `Err` به جای panic بازنویسی شده:

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-10-result-in-tests/src/lib.rs:here}}
```

تابع `it_works` اکنون return type `Result<(), String>` دارد. در بدنهٔ تابع، به جای فراخوانی macro `assert_eq!`، `Ok(())` را وقتی تست pass می‌شود و `Err` با `String` داخل آن وقتی تست fail می‌شود برمی‌گردانیم.

نوشتن تست‌ها به‌طوری که `Result<T, E>` برگردانند به شما امکان می‌دهد از question mark operator در بدنهٔ تست‌ها استفاده کنید که می‌تواند راه راحتی برای نوشتن تست‌هایی باشد که باید fail شوند اگر هر operationی در آن‌ها variant `Err` را برگرداند.

نمی‌توانید از annotation `#[should_panic]` روی تست‌هایی که از `Result<T, E>` استفاده می‌کنند استفاده کنید. برای assert کردن اینکه operationی variant `Err` را برمی‌گرداند، question mark operator را روی مقدار `Result<T, E>` استفاده _نکنید_. به جای آن، از `assert!(value.is_err())` استفاده کنید.

حال که چند راه برای نوشتن تست‌ها می‌دانید، بیایید نگاه کنیم وقتی تست‌های خود را اجرا می‌کنیم چه اتفاقی می‌افتد و گزینه‌های مختلفی که می‌توانیم با `cargo test` استفاده کنیم را بررسی کنیم.

[concatenating]: ch08-02-strings.html#concatenating-with--or-format
[bench]: ../unstable-book/library-features/test.html
[ignoring]: ch11-02-running-tests.html#ignoring-tests-unless-specifically-requested
[subset]: ch11-02-running-tests.html#running-a-subset-of-tests-by-name
[controlling-how-tests-are-run]: ch11-02-running-tests.html#controlling-how-tests-are-run
[derivable-traits]: appendix-03-derivable-traits.html
[doc-comments]: ch14-02-publishing-to-crates-io.html#documentation-comments-as-tests
[paths-for-referring-to-an-item-in-the-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
