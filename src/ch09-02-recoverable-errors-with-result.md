<span id="recoverable-errors-with-result"></span>
## خطاهای recoverable با `Result`

بیشتر خطاها به اندازه‌ای جدی نیستند که کل برنامه را متوقف کنند. گاهی وقتی تابعی شکست می‌خورد، به دلیلی است که می‌توانید به‌راحتی تفسیر و پاسخ دهید. برای مثال، اگر تلاش کنید فایلی را باز کنید و آن عملیات به این دلیل شکست بخورد که فایل وجود ندارد، ممکن است بخواهید به جای termination پردازش، فایل را ایجاد کنید.

یادآوری کنیم از [«مدیریت شکست احتمالی با `Result`»][handle_failure]<!-- ignore --> در فصل ۲ که enum `Result` به‌عنوان داشتن دو variant، `Ok` و `Err`، تعریف شده است، به این شکل:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`T` و `E` generic type parameter هستند: در فصل ۱۰ دربارهٔ generics به‌طور کامل‌تر بحث خواهیم کرد. آنچه اکنون باید بدانید این است که `T` نوع مقداری را که در success case در variant `Ok` برگردانده خواهد شد نمایندگی می‌کند و `E` نوع خطا را که در failure case در variant `Err` برگردانده خواهد شد نمایندگی می‌کند. چون `Result` این generic type parameterها را دارد، می‌توانیم از نوع `Result` و توابع تعریف‌شده روی آن در بسیاری از situationهای مختلف استفاده کنیم که در آن‌ها مقدار success و مقدار error که می‌خواهیم برگردانیم ممکن است متفاوت باشند.

بیایید تابعی را فراخوانی کنیم که مقدار `Result` برمی‌گرداند زیرا تابع ممکن است شکست بخورد. در list 9-3، تلاش می‌کنیم فایلی را باز کنیم.

<Listing number="9-3" file-name="src/main.rs" caption="باز کردن یک فایل">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-03/src/main.rs}}
```

</Listing>

return type `File::open` `Result<T, E>` است. generic parameter `T` توسط implementation `File::open` با نوع مقدار success، `std::fs::File`، که file handle است پر شده. نوع `E` استفاده‌شده در مقدار error `std::io::Error` است. این return type به این معنی است که فراخوانی `File::open` ممکن است succeed شود و file handleای برگرداند که بتوانیم از آن بخوانیم یا در آن بنویسیم. فراخوانی تابع همچنین ممکن است شکست بخورد: برای مثال، فایل ممکن است وجود نداشته باشد یا ممکن است permission برای دسترسی به فایل نداشته باشیم. تابع `File::open` باید راهی داشته باشد تا به ما بگوید succeed شد یا شکست خورد و در عین حال یا file handle یا اطلاعات error را به ما بدهد. این اطلاعات دقیقاً آن چیزی است که enum `Result` convey می‌کند.

در موردی که `File::open` succeed می‌شود، مقدار در متغیر `greeting_file_result` نمونه‌ای از `Ok` خواهد بود که file handle را در خود دارد. در موردی که شکست می‌خورد، مقدار در `greeting_file_result` نمونه‌ای از `Err` خواهد بود که اطلاعات بیشتری دربارهٔ نوع خطای رخ‌داده در خود دارد.

باید به کد list 9-3 اضافه کنیم تا بسته به مقداری که `File::open` برمی‌گرداند actionهای متفاوتی انجام دهیم. list 9-4 یک راه برای مدیریت `Result` با استفاده از ابزار پایه، عبارت `match` که در فصل ۶ بحث کردیم نشان می‌دهد.

<Listing number="9-4" file-name="src/main.rs" caption="استفاده از عبارت `match` برای مدیریت variantهای `Result` که ممکن است برگردانده شوند">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-04/src/main.rs}}
```

</Listing>

توجه کنید، مانند enum `Option`، enum `Result` و variantهای آن توسط prelude به scope آورده شده‌اند، بنابراین نیازی نیست `Result::` را پیش از variantهای `Ok` و `Err` در match armها مشخص کنیم.

هنگامی که نتیجه `Ok` است، این کد مقدار `file` درون variant `Ok` را برمی‌گرداند و سپس آن file handle را به متغیر `greeting_file` assign می‌کنیم. پس از `match`، می‌توانیم از file handle برای خواندن یا نوشتن استفاده کنیم.

arm دیگر `match` caseای را مدیریت می‌کند که `Err` value را از `File::open` می‌گیریم. در این مثال، انتخاب کردیم ماکرو `panic!` را فراخوانی کنیم. اگر فایلی به نام _hello.txt_ در current directory ما نباشد و این کد را اجرا کنیم، خروجی زیر را از ماکرو `panic!` خواهیم دید:

```console
{{#include ../listings/ch09-error-handling/listing-09-04/output.txt}}
```

همان‌طور که معمول است، این خروجی دقیقاً می‌گوید چه چیزی اشتباه رفته.

<span id="matching-on-different-errors"></span>
### match کردن روی خطاهای مختلف

کد list 9-4 در هر صورت `panic!` می‌کند، هر دلیلی که `File::open` شکست خورده باشد. با این حال، می‌خواهیم actionهای متفاوتی برای دلایل شکست متفاوت انجام دهیم. اگر `File::open` به این دلیل شکست خورد که فایل وجود ندارد، می‌خواهیم فایل را ایجاد کنیم و handle به فایل جدید را برگردانیم. اگر `File::open` به هر دلیل دیگری شکست خورد—برای مثال، چون permission برای باز کردن فایل نداشتیم—می‌خواهیم کد همچنان `panic!` کند همان‌طور که در list 9-4 انجام داد. برای این، عبارت `match` داخلی اضافه می‌کنیم، همان‌طور که در list 9-5 نشان داده شده.

<Listing number="9-5" file-name="src/main.rs" caption="مدیریت انواع مختلف خطا به شیوه‌های متفاوت">

<!-- ignore this test because otherwise it creates hello.txt which causes other
tests to fail lol -->

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-05/src/main.rs}}
```

</Listing>

نوع مقداری که `File::open` درون variant `Err` برمی‌گرداند `io::Error` است که structی فراهم‌شده توسط کتابخانهٔ استاندارد است. این struct متدی به نام `kind` دارد که می‌توانیم فراخوانی کنیم تا مقدار `io::ErrorKind` بگیریم. enum `io::ErrorKind` توسط کتابخانهٔ استاندارد فراهم می‌شود و variantهایی نمایندگی انواع مختلف خطاهایی که ممکن است از عملیات `io` نتیجه شوند دارد. variantی که می‌خواهیم استفاده کنیم `ErrorKind::NotFound` است که نشان می‌دهد فایلی که تلاش می‌کنیم باز کنیم هنوز وجود ندارد. بنابراین، ما روی `greeting_file_result` match می‌کنیم، اما همچنین `match` داخلی روی `error.kind()` داریم.

شرطی که در match داخلی می‌خواهیم بررسی کنیم این است که آیا مقدار برگشتی `error.kind()` variant `NotFound` enum `ErrorKind` است. اگر هست، تلاش می‌کنیم فایل را با `File::create` ایجاد کنیم. با این حال، چون `File::create` نیز ممکن است شکست بخورد، نیاز به arm دوم در عبارت `match` داخلی داریم. وقتی فایل نمی‌تواند ایجاد شود، پیام خطای متفاوتی چاپ می‌شود. arm دوم `match` بیرونی همان‌طور باقی می‌ماند، بنابراین برنامه روی هر خطایی جز خطای فایل گم‌شده panic می‌کند.

<span id="alternatives-to-using-match-with-resultt-e"></span>
> #### جایگزین‌های استفاده از `match` با `Result<T, E>`
>
> That’s a lot of `match`! عبارت `match` بسیار مفید است اما بسیار primitive نیز هست. در فصل ۱۳، دربارهٔ closureها یاد خواهید گرفت که با بسیاری از متدهای تعریف‌شده روی `Result<T, E>` استفاده می‌شوند. این متدها می‌توانند مختصرتر از استفاده از `match` هنگام مدیریت مقادیر `Result<T, E>` در کد شما باشند.
>
> برای مثال، اینجا راه دیگری برای نوشتن منطق یکسان نشان داده‌شده در list 9-5، این بار با استفاده از closureها و متد `unwrap_or_else`:
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore
> use std::fs::File;
> use std::io::ErrorKind;
>
> fn main() {
>     let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
>         if error.kind() == ErrorKind::NotFound {
>             File::create("hello.txt").unwrap_or_else(|error| {
>                 panic!("Problem creating the file: {error:?}");
>             })
>         } else {
>             panic!("Problem opening the file: {error:?}");
>         }
>     });
> }
> ```
>
> اگرچه این کد behavior یکسانی با list 9-5 دارد، هیچ عبارت `match` ندارد و خواندن آن تمیزتر است. پس از خواندن فصل ۱۳ به این مثال برگردید و متد `unwrap_or_else` را در مستندات کتابخانهٔ استاندارد جستجو کنید. متدهای بسیار بیشتری می‌توانند عبارت‌های `match` بزرگ و تو در تو را وقتی با خطاها سروکار دارید پاک‌سازی کنند.

<!-- Old headings. Do not remove or links may break. -->

<a id="shortcuts-for-panic-on-error-unwrap-and-expect"></a>

<span id="shortcuts-for-panic-on-error"></span>
#### میانبرهای panic on error

استفاده از `match` به اندازهٔ کافی کار می‌کند، اما می‌تواند کمی verbose باشد و intent را همیشه به خوبی communicate نمی‌کند. نوع `Result<T, E>` بسیاری از helper methodها را روی خود تعریف کرده برای انجام وظایف مختلف و خاص‌تر. متد `unwrap` میانبری است که دقیقاً مانند عبارت `match` که در list 9-4 نوشتیم پیاده‌سازی شده. اگر مقدار `Result` variant `Ok` باشد، `unwrap` مقدار درون `Ok` را برمی‌گرداند. اگر `Result` variant `Err` باشد، `unwrap` ماکرو `panic!` را برای ما فراخوانی می‌کند. در اینجا مثالی از `unwrap` در عمل:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-04-unwrap/src/main.rs}}
```

</Listing>

اگر این کد را بدون فایل _hello.txt_ اجرا کنیم، پیام خطایی از فراخوانی `panic!` که متد `unwrap` انجام می‌دهد خواهیم دید:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-04-unwrap
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:4:49:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

به‌طور مشابه، متد `expect` به ما امکان می‌دهد پیام خطای `panic!` را نیز انتخاب کنیم. استفاده از `expect` به جای `unwrap` و فراهم کردن پیام‌های خطای خوب می‌تواند intent شما را convey کند و ردیابی منبع panic را آسان‌تر کند. syntax `expect` به این شکل است:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-05-expect/src/main.rs}}
```

</Listing>

ما `expect` را به همان شکل `unwrap` استفاده می‌کنیم: برای برگرداندن file handle یا فراخوانی ماکرو `panic!`. پیام خطایی که `expect` در فراخوانی `panic!` خود استفاده می‌کند پارامتری خواهد بود که به `expect` پاس می‌دهیم، به جای پیام پیش‌فرض `panic!` که `unwrap` استفاده می‌کند. اینجا به چه شکل است:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-05-expect
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:5:10:
hello.txt should be included in this project: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

در کد production-quality، بیشتر راستی‌ها `expect` را به جای `unwrap` انتخاب می‌کنند و context بیشتری دربارهٔ اینکه چرا عملیات همیشه باید succeed شود فراهم می‌کنند. به این ترتیب، اگر فرضیات شما هرگز اشتباه از آب درآیند، اطلاعات بیشتری برای استفاده در debugging خواهید داشت.

<span id="propagating-errors"></span>
### propagate کردن خطاها

وقتی implementation تابعی چیزی را فراخوانی می‌کند که ممکن است شکست بخورد، به جای مدیریت خطا درون خود تابع، می‌توانید خطا را به کد فراخواننده برگردانید تا آن تصمیم بگیرد چه کاری انجام دهد. این _propagate کردن_ خطا نامیده می‌شود و کنترل بیشتری به کد فراخواننده می‌دهد که ممکن است اطلاعات یا منطق بیشتری داشته باشد که dictate می‌کند چگونه خطا مدیریت شود نسبت به آنچه در context کد شما در دسترس است.

برای مثال، list 9-6 تابعی نشان می‌دهد که username را از فایل می‌خواند. اگر فایل وجود نداشته باشد یا خوانده نشود، این تابع آن خطاها را به کدی که تابع را فراخوانی کرده برگرداند.

<Listing number="9-6" file-name="src/main.rs" caption="تابعی که خطاها را به کد فراخواننده با استفاده از `match` برمی‌گرداند">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-06/src/main.rs:here}}
```

</Listing>

این تابع را می‌توان به‌طور بسیار کوتاه‌تری نوشت، اما ما ابتدا بسیاری از آن را به‌طور دستی انجام می‌دهیم تا error handling را بررسی کنیم؛ در پایان، راه کوتاه‌تر را نشان می‌دهیم. اول return type تابع را بررسی کنیم: `Result<String, io::Error>`. این به این معنی است که تابع مقداری از نوع `Result<T, E>` برمی‌گرداند، که generic parameter `T` با concrete type `String` و generic type `E` با concrete type `io::Error` پر شده.

اگر این تابع بدون هیچ مشکلی succeed شود، کدی که این تابع را فراخوانی می‌کند مقدار `Ok`ای را دریافت می‌کند که `String` را در خود دارد—`username` که این تابع از فایل خواند. اگر این تابع با هر مشکلی مواجه شود، کد فراخواننده مقدار `Err`ای را دریافت می‌کند که نمونهٔ `io::Error` را در خود دارد که اطلاعات بیشتری دربارهٔ اینکه مشکلات چه بودند فراهم می‌کند. ما `io::Error` را به‌عنوان return type این تابع انتخاب کردیم زیرا آن نوع error valueای است که هر دو عملیاتی که در بدنهٔ این تابع فراخوانی می‌کنیم که ممکن است شکست بخورند—تابع `File::open` و متد `read_to_string`—برمی‌گردانند.

بدنهٔ تابع با فراخوانی تابع `File::open` شروع می‌شود. سپس `Result` را با `match` مشابه `match` در list 9-4 مدیریت می‌کنیم. اگر `File::open` succeed شود، file handle در متغیر pattern `file` به متغیر mutable `username_file` تبدیل می‌شود و تابع ادامه می‌یابد. در case `Err`، به جای فراخوانی `panic!`، از کلیدواژهٔ `return` برای early return کامل از تابع استفاده می‌کنیم و مقدار error را از `File::open`، اکنون در متغیر pattern `e`، به کد فراخواننده به‌عنوان error value این تابع برمی‌گردانیم.

بنابراین، اگر file handleی در `username_file` داشته باشیم، تابع سپس `String` جدیدی در متغیر `username` ایجاد می‌کند و متد `read_to_string` را روی file handle در `username_file` فراخوانی می‌کند تا محتوای فایل را به `username` بخواند. متد `read_to_string` نیز `Result` برمی‌گرداند زیرا ممکن است شکست بخورد، حتی اگر `File::open` succeed شده باشد. بنابراین، نیاز به `match` دیگری برای مدیریت آن `Result` داریم: اگر `read_to_string` succeed شود، آنگاه تابع ما succeed شده و username را از فایل که اکنون در `username` است wrap‌شده در `Ok` برمی‌گردانیم. اگر `read_to_string` شکست بخورد، error value را به همان شکلی که error value را در `match`ای که return value `File::open` را مدیریت می‌کرد برگردانیم. با این حال، نیازی نیست explicitly `return` بگوییم، زیرا این آخرین expression در تابع است.

کدی که این کد را فراخوانی می‌کند سپس مدیریت گرفتن یا مقدار `Ok` که username را در خود دارد یا مقدار `Err` که `io::Error` را در خود دارد را بر عهده دارد. تصمیم‌گیری دربارهٔ اینکه با آن مقادیر چه کاری انجام دهد بر عهدهٔ کد فراخواننده است. اگر کد فراخواننده مقدار `Err` بگیرد، می‌تواند `panic!` فراخوانی کند و برنامه را crash کند، از username پیش‌فرض استفاده کند یا username را از جایی غیر از فایل جستجو کند، برای مثال. ما اطلاعات کافی دربارهٔ اینکه کد فراخواننده در واقع چه کاری تلاش می‌کند انجام دهد نداریم، بنابراین تمام اطلاعات success یا error را به بالا propagate می‌کنیم تا آن به‌طور مناسب مدیریت کند.

این pattern propagate کردن خطاها در راست بسیار رایج است که راست question mark operator `?` را فراهم می‌کند تا این کار را آسان‌تر کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-shortcut-for-propagating-errors-the--operator"></a>

<span id="the--operator-shortcut"></span>
#### میانبر عملگر `?`

list 9-7 implementation `read_username_from_file` را نشان می‌دهد که functionality یکسانی با list 9-6 دارد، اما این implementation از عملگر `?` استفاده می‌کند.

<Listing number="9-7" file-name="src/main.rs" caption="تابعی که خطاها را به کد فراخواننده با استفاده از عملگر `?` برمی‌گرداند">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-07/src/main.rs:here}}
```

</Listing>

`?` قرارگرفته پس از مقدار `Result` تعریف شده تا تقریباً به همان شکل عبارت‌های `match` که در list 9-6 برای مدیریت مقادیر `Result` تعریف کردیم کار کند. اگر مقدار `Result` `Ok` باشد، مقدار درون `Ok` از این expression برگردانده می‌شود و برنامه ادامه می‌یابد. اگر مقدار `Err` باشد، `Err` از کل تابع برگردانده می‌شود گویی از کلیدواژهٔ `return` استفاده کرده‌ایم تا مقدار error به کد فراخواننده propagate شود.

تفاوتی بین آنچه عبارت `match` list 9-6 انجام می‌دهد و آنچه عملگر `?` انجام می‌دهد وجود دارد: error valueهایی که `?` روی آن‌ها فراخوانی می‌شود از تابع `from`، تعریف‌شده در trait `From` در کتابخانهٔ استاندارد، عبور می‌کنند که برای تبدیل مقادیر از یک نوع به نوع دیگر استفاده می‌شود. هنگامی که `?` تابع `from` را فراخوانی می‌کند، نوع خطای دریافت‌شده به نوع خطای تعریف‌شده در return type تابع فعلی تبدیل می‌شود. این وقتی مفید است که تابعی یک نوع error را برگرداند تا تمام راه‌هایی که تابع ممکن است شکست بخورد را نمایندگی کند، حتی اگر بخش‌هایی ممکن است به دلایل بسیار متفاوتی شکست بخورند.

برای مثال، می‌توانستیم return type تابع `read_username_from_file` در list 9-7 را تغییر دهیم تا نوع error سفارشی به نام `OurError` که خودمان تعریف می‌کنیم را برگرداند. اگر همچنین `impl From<io::Error> for OurError` را تعریف کنیم تا نمونهٔ `OurError` را از `io::Error` بسازد، آنگاه فراخوانی‌های `?` در بدنهٔ `read_username_from_file` `from` را فراخوانی می‌کنند و انواع خطا را بدون نیاز به افزودن کد بیشتر به تابع تبدیل می‌کنند.

در context list 9-7، `?` در پایان فراخوانی `File::open` مقدار درون `Ok` را به متغیر `username_file` برمی‌گرداند. اگر خطایی رخ دهد، `?` early return کامل از تابع انجام می‌دهد و هر مقدار `Err` را به کد فراخواننده می‌دهد. همین برای `?` در پایان فراخوانی `read_to_string` اعمال می‌شود.

عملگر `?` boilerplate بسیاری را حذف می‌کند و implementation این تابع را ساده‌تر می‌سازد. می‌توانستیم حتی این کد را بیشتر کوتاه کنیم با chaining فراخوانی متدها بلافاصله پس از `?`، همان‌طور که در list 9-8 نشان داده شده.

<Listing number="9-8" file-name="src/main.rs" caption="chaining فراخوانی متدها پس از عملگر `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-08/src/main.rs:here}}
```

</Listing>

ما ایجاد `String` جدید در `username` را به ابتدای تابع منتقل کرده‌ایم؛ آن بخش تغییر نکرده است. به جای ایجاد متغیر `username_file`، فراخوانی `read_to_string` را مستقیماً onto نتیجهٔ `File::open("hello.txt")?` chained کرده‌ایم. همچنان `?` در پایان فراخوانی `read_to_string` داریم و همچنان وقتی هر دو `File::open` و `read_to_string` succeed می‌شوند مقدار `Ok` حاوی `username` برمی‌گردانیم به جای برگرداندن خطاها. functionality دوباره همان list 9-6 و list 9-7 است؛ این فقط راه دیگر و ergonomicallyتر برای نوشتن آن است.

list 9-9 راهی برای even shorter کردن این با استفاده از `fs::read_to_string` نشان می‌دهد.

<Listing number="9-9" file-name="src/main.rs" caption="استفاده از `fs::read_to_string` به جای باز کردن و سپس خواندن فایل">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-09/src/main.rs:here}}
```

</Listing>

خواندن فایل به string عملیاتی fairly common است، بنابراین کتابخانهٔ استاندارد تابع راحت `fs::read_to_string` را فراهم می‌کند که فایل را باز می‌کند، `String` جدیدی ایجاد می‌کند، محتوای فایل را می‌خواند، محتوا را در آن `String` می‌گذارد و آن را برمی‌گرداند. البته، استفاده از `fs::read_to_string` opportunity برای توضیح تمام error handling را به ما نمی‌دهد، بنابراین ابتدا راه طولانی‌تر را انجام دادیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="where-the--operator-can-be-used"></a>

<span id="where-to-use-the--operator"></span>
#### کجا از عملگر `?` استفاده کنیم

عملگر `?` تنها می‌تواند در توابعی استفاده شود که return type آن‌ها با مقداری که `?` روی آن استفاده می‌شود compatible باشد. این به این دلیل است که عملگر `?` تعریف شده تا early return مقداری از تابع را perform کند، به همان شیوهٔ عبارت `match` که در list 9-6 تعریف کردیم. در list 9-6، `match` از مقدار `Result` استفاده می‌کرد و arm early return مقدار `Err(e)` را برگرداند. return type تابع باید `Result` باشد تا با این `return` compatible باشد.

در list 9-10، ببینیم خطایی که هنگام استفاده از عملگر `?` در تابع `main` با return typeای که با نوع مقداری که `?` روی آن استفاده می‌کنیم incompatible است می‌گیریم.

<Listing number="9-10" file-name="src/main.rs" caption="تلاش برای استفاده از `?` در تابع `main` که `()` برمی‌گرداند کامپایل نمی‌شود.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-10/src/main.rs}}
```

</Listing>

این کد فایلی را باز می‌کند که ممکن است شکست بخورد. عملگر `?` `Result` value برگشتی از `File::open` را دنبال می‌کند، اما این تابع `main` return type `()` دارد، نه `Result`. وقتی این کد را کامپایل می‌کنیم، پیام خطای زیر را می‌گیریم:

```console
{{#include ../listings/ch09-error-handling/listing-09-10/output.txt}}
```

این خطا اشاره می‌کند که ما فقط مجاز به استفاده از عملگر `?` در تابعی هستیم که `Result`، `Option` یا نوع دیگری که `FromResidual` را پیاده‌سازی می‌کند برمی‌گرداند.

برای رفع خطا، دو انتخاب دارید. یک انتخاب تغییر return type تابع شما به چیزی compatible با مقداری که عملگر `?` روی آن استفاده می‌کنید است، تا جایی که هیچ محدودیتی که از آن جلوگیری کند وجود نداشته باشد. انتخاب دیگر استفاده از `match` یا یکی از متدهای `Result<T, E>` برای مدیریت `Result<T, E>` به شیوه‌ای مناسب است.

پیام خطا همچنین ذکر کرد که `?` می‌تواند با مقادیر `Option<T>` نیز استفاده شود. مانند استفاده از `?` روی `Result`، شما فقط می‌توانید `?` را روی `Option` در تابعی استفاده کنید که `Option` برمی‌گرداند. behavior عملگر `?` هنگام فراخوانی روی `Option<T>` شبیه behavior آن هنگام فراخوانی روی `Result<T, E>` است: اگر مقدار `None` باشد، `None` early return از تابع در آن نقطه خواهد شد. اگر مقدار `Some` باشد، مقدار درون `Some` مقدار resultant expression است و تابع ادامه می‌یابد. list 9-11 مثال تابعی را دارد که آخرین کاراکتر اولین خط در متن داده‌شده را می‌یابد.

<Listing number="9-11" caption="استفاده از عملگر `?` روی مقدار `Option<T>`">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-11/src/main.rs:here}}
```

</Listing>

این تابع `Option<char>` برمی‌گرداند زیرا ممکن است کاراکتری آنجا باشد، اما ممکن هم هست نباشد. این کد آرگومان string slice `text` را می‌گیرد و متد `lines` را روی آن فراخوانی می‌کند که iteratorی روی خطوط در string برمی‌گرداند. چون این تابع می‌خواهد اولین خط را بررسی کند، `next` را روی iterator فراخوانی می‌کند تا اولین مقدار را از iterator بگیرد. اگر `text` string خالی باشد، این فراخوانی `next` `None` برمی‌گرداند، که در آن صورت از `?` برای متوقف کردن و برگرداندن `None` از `last_char_of_first_line` استفاده می‌کنیم. اگر `text` string خالی نباشد، `next` مقدار `Some` حاوی string slice اولین خط در `text` برمی‌گرداند.

`?` string slice را extract می‌کند و می‌توانیم `chars` را روی آن string slice فراخوانی کنیم تا iterator کاراکترهای آن بگیریم. ما به آخرین کاراکتر در این اولین خط علاقه‌مندیم، بنابراین `last` را فراخوانی می‌کنیم تا آخرین آیتم در iterator را برگرداند. این یک `Option` است زیرا ممکن است اولین خط string خالی باشد؛ برای مثال، اگر `text` با blank line شروع شود اما کاراکترهایی در خطوط دیگر داشته باشد، مانند `"\nhi"`. با این حال، اگر آخرین کاراکتری در اولین خط وجود داشته باشد، در variant `Some` برگردانده می‌شود. عملگر `?` در میانه راه conciseی برای express کردن این منطق فراهم می‌کند و به ما امکان می‌دهد تابع را در یک خط implement کنیم. اگر نمی‌توانستیم از عملگر `?` روی `Option` استفاده کنیم، مجبور بودیم این منطق را با method callهای بیشتر یا عبارت `match` implement کنیم.

توجه کنید می‌توانید عملگر `?` را روی `Result` در تابعی که `Result` برمی‌گرداند استفاده کنید و می‌توانید عملگر `?` را روی `Option` در تابعی که `Option` برمی‌گرداند استفاده کنید، اما نمی‌توانید mix and match کنید. عملگر `?` به‌طور خودکار `Result` را به `Option` یا vice versa تبدیل نمی‌کند؛ در آن موارد، می‌توانید از متدهایی مانند متد `ok` روی `Result` یا متد `ok_or` روی `Option` برای انجام conversion به‌طور explicit استفاده کنید.

تا اینجا، تمام توابع `main` که استفاده کرده‌ایم `()` برمی‌گردانند. تابع `main` خاص است زیرا entry point و exit point برنامهٔ executable است و محدودیت‌هایی دربارهٔ اینکه return type آن چه می‌تواند باشد برای اینکه برنامه به‌طور expected رفتار کند وجود دارد.

خوشبختانه، `main` همچنین می‌تواند `Result<(), E>` برگرداند. list 9-12 کد list 9-10 را دارد، اما return type `main` را به `Result<(), Box<dyn Error>>` تغییر داده‌ایم و مقدار برگشتی `Ok(())` را به انتها اضافه کرده‌ایم. این کد اکنون کامپایل می‌شود.

<Listing number="9-12" file-name="src/main.rs" caption="تغییر `main` برای برگرداندن `Result<(), E>` امکان استفاده از عملگر `?` روی مقادیر `Result` را می‌دهد.">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-12/src/main.rs}}
```

</Listing>

نوع `Box<dyn Error>` trait object است که در [«استفاده از Trait Objectها برای Abstract کردن روی Behavior مشترک»][trait-objects]<!-- ignore --> در فصل ۱۸ دربارهٔ آن صحبت خواهیم کرد. فعلاً، می‌توانید `Box<dyn Error>` را به‌عنوان «هر نوع error» بخوانید. استفاده از `?` روی مقدار `Result` در تابع `main` با error type `Box<dyn Error>` مجاز است زیرا به هر مقدار `Err` اجازه می‌دهد early return شود. حتی اگر بدنهٔ این تابع `main` فقط هرگز errorهایی از نوع `std::io::Error` برگرداند، با مشخص کردن `Box<dyn Error>`، این signature همچنان correct خواهد بود حتی اگر کد بیشتری که errorهای دیگر برمی‌گرداند به بدنهٔ `main` اضافه شود.

وقتی تابع `main` `Result<(), E>` برمی‌گرداند، executable با مقدار `0` خارج می‌شود اگر `main` `Ok(())` برگرداند و با مقدار nonzero خارج می‌شود اگر `main` مقدار `Err` برگرداند. executableهای نوشته‌شده به C وقتی خارج می‌شوند integer برمی‌گردانند: برنامه‌هایی که successfully خارج می‌شوند integer `0` را برمی‌گردانند و برنامه‌هایی که error دارند integerی غیر از `0` برمی‌گردانند. راست نیز برای سازگاری با این convention از executableها integer برمی‌گرداند.

تابع `main` می‌تواند هر نوعی را که [trait `std::process::Termination`][termination]<!-- ignore --> را پیاده‌سازی می‌کند برگرداند که حاوی تابع `report` است که `ExitCode` برمی‌گرداند. برای اطلاعات بیشتر دربارهٔ پیاده‌سازی trait `Termination` برای انواع خود، مستندات کتابخانهٔ استاندارد را consult کنید.

حال که جزئیات فراخوانی `panic!` یا برگرداندن `Result` را بحث کردیم، بیایید به موضوع اینکه چگونه تصمیم بگیریم کدام یک در کدام موارد مناسب است بازگردیم.


[handle_failure]: ch02-00-guessing-game-tutorial.html#handling-potential-failure-with-result
[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[termination]: ../std/process/trait.Termination.html
