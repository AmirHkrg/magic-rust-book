<span id="working-with-environment-variables"></span>
## کار با environment variableها

binary `minigrep` را با افزودن feature اضافی بهبود می‌دهیم: option برای case-insensitive searching که کاربر می‌تواند از طریق environment variable روشن کند. می‌توانستیم این feature را command line option بسازیم و require کنیم userها آن را هر بار که می‌خواهند apply شود وارد کنند، اما با ساختن آن به‌عنوان environment variable، به userهای خود امکان می‌دهیم environment variable را یک بار set کنند و تمام جستجوهایشان در آن terminal session case insensitive باشد.

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-a-failing-test-for-the-case-insensitive-search-function"></a>

<span id="writing-a-failing-test-for-case-insensitive-search"></span>
### نوشتن تست failing برای function جستجوی case-insensitive

ابتدا function جدید `search_case_insensitive` را به library `minigrep` اضافه می‌کنیم که وقتی environment variable مقداری دارد فراخوانی می‌شود. ما continue به دنبال کردن TDD process می‌کنیم، بنابراین اولین گام again نوشتن تست failing است. تست جدیدی برای function جدید `search_case_insensitive` اضافه می‌کنیم و تست قدیمی خود را از `one_result` به `case_sensitive` rename می‌کنیم تا difference بین دو تست clarify شود، همان‌طور که در list 12-20 نشان داده شده.

<Listing number="12-20" file-name="src/lib.rs" caption="افزودن تست failing جدید برای function case-insensitive که در حال اضافه کردن آن هستیم">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-20/src/lib.rs:here}}
```

</Listing>

توجه کنید ما also محتوای تست قدیمی را ویرایش کرده‌ایم. خط جدیدی با متن `"Duct tape."` با capital _D_ اضافه کرده‌ایم که نباید با query `"duct"` match شود وقتی در case-sensitive manner جستجو می‌کنیم. تغییر تست قدیمی به این شکل به تضمین اینکه accidentally functionality جستجوی case-sensitive که already implement کرده‌ایم را break نمی‌کنیم کمک می‌کند. این تست حالا باید pass شود و باید continue به pass کردن کند وقتی روی جستجوی case-insensitive کار می‌کنیم.

تست جدید برای جستجوی case-_insensitive_ از `"rUsT"` به‌عنوان query خود استفاده می‌کند. در function `search_case_insensitive` که در حال اضافه کردن آن هستیم، query `"rUsT"` باید خط حاوی `"Rust:"` با capital _R_ را match کند و خط `"Trust me."` را هم match کند حتی اگر هر دو casing متفاوتی از query داشته باشند. این تست failing ما است و fail می‌کند to compile زیرا هنوز function `search_case_insensitive` را تعریف نکرده‌ایم. Feel free به اضافه کردن skeleton implementation که همیشه empty vector برمی‌گرداند، شبیه آنچه برای function `search` در list 12-16 انجام دادیم، برای دیدن compile و fail شدن تست.

<span id="implementing-the-search_case_insensitive-function"></span>
### Implement کردن function `search_case_insensitive`

function `search_case_insensitive`، نشان داده‌شده در list 12-21، almost همان function `search` خواهد بود. تنها difference این است که `query` و هر `line` را lowercase می‌کنیم تا هر چه case input argumentها باشد، هنگام بررسی اینکه آیا خط حاوی query است همان case باشند.

<Listing number="12-21" file-name="src/lib.rs" caption="تعریف function `search_case_insensitive` برای lowercase کردن query و خط before مقایسهٔ آن‌ها">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-21/src/lib.rs:here}}
```

</Listing>

ابتدا string `query` را lowercase می‌کنیم و آن را در متغیر جدیدی با همان نام، shadowing کردن original `query`، ذخیره می‌کنیم. فراخوانی `to_lowercase` روی query necessary است تا بدون توجه به اینکه query user `"rust"`، `"RUST"`، `"Rust"` یا `"rUsT"` باشد، query را به‌عنوان `"rust"` treat کنیم و insensitive به case باشیم. در حالی که `to_lowercase` basic Unicode را handle می‌کند، ۱۰۰ درصد accurate نخواهد بود. اگر در حال نوشتن real application بودیم، می‌خواستیم کمی کار بیشتر here انجام دهیم، اما این بخش دربارهٔ environment variableهاست نه Unicode، بنابراین here آن را به همین جا می‌گذاریم.

توجه کنید `query` اکنون `String` است rather than string slice زیرا فراخوانی `to_lowercase` دادهٔ جدید ایجاد می‌کند rather than referencing دادهٔ موجود. فرض کنید query `"rUsT"` است، به‌عنوان مثال: آن string slice حاوی lowercase `u` یا `t` برای استفادهٔ ما نیست، بنابراین باید `String` جدیدی حاوی `"rust"` allocate کنیم. وقتی `query` را به‌عنوان آرگومان به method `contains` پاس می‌دهیم now، باید ampersand اضافه کنیم زیرا signature method `contains` تعریف شده تا string slice بگیرد.

next، فراخوانی `to_lowercase` را روی هر `line` اضافه می‌کنیم تا تمام characterها را lowercase کنیم. حال که `line` و `query` را به lowercase تبدیل کرده‌ایم، matchها را بدون توجه به case query پیدا می‌کنیم.

بیایید ببینیم آیا این implementation تست‌ها را pass می‌کند:

```console
{{#include ../listings/ch12-an-io-project/listing-12-21/output.txt}}
```

عالی! آن‌ها pass شدند. حال بیایید function جدید `search_case_insensitive` را از function `run` فراخوانی کنیم. اول، option configuration را به struct `Config` اضافه می‌کنیم تا بین جستجوی case-sensitive و case-insensitive switch کنیم. افزودن این field باعث compiler error می‌شود زیرا هنوز این field را anywhere initialize نمی‌کنیم:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:here}}
```

ما field `ignore_case` را که Boolean نگه می‌دارد اضافه کردیم. next، function `run` باید value field `ignore_case` را بررسی کند و از آن برای تصمیم‌گیری دربارهٔ اینکه `search` یا `search_case_insensitive` را فراخوانی کند استفاده کند، همان‌طور که در list 12-22 نشان داده شده. این هنوز کامپایل نمی‌شود.

<Listing number="12-22" file-name="src/main.rs" caption="فراخوانی یا `search` یا `search_case_insensitive` بر اساس value در `config.ignore_case`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:there}}
```

</Listing>

در نهایت، باید environment variable را بررسی کنیم. functionهای کار با environment variableها در ماژول `env` کتابخانهٔ استاندارد هستند که already در بالای _src/main.rs_ in scope است. ما از function `var` از ماژول `env` برای بررسی اینکه آیا مقداری برای environment variable به نام `IGNORE_CASE` set شده استفاده می‌کنیم، همان‌طور که در list 12-23 نشان داده شده.

<Listing number="12-23" file-name="src/main.rs" caption="بررسی هر مقداری در environment variable به نام `IGNORE_CASE`">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-23/src/main.rs:here}}
```

</Listing>

در اینجا، متغیر جدید `ignore_case` ایجاد می‌کنیم. برای set کردن value آن، function `env::var` را فراخوانی می‌کنیم و نام environment variable `IGNORE_CASE` را به آن پاس می‌دهیم. function `env::var` `Result` برمی‌گرداند که در success case variant `Ok` حاوی value environment variable خواهد بود اگر environment variable به هر valueای set شده باشد. در error case variant `Err` را برمی‌گرداند اگر environment variable set نشده باشد.

ما از method `is_ok` روی `Result` برای بررسی اینکه آیا environment variable set شده استفاده می‌کنیم که به این معنی است برنامه باید جستجوی case-insensitive انجام دهد. اگر environment variable `IGNORE_CASE` به چیزی set نشده باشد، `is_ok` `false` برمی‌گرداند و برنامه جستجوی case-sensitive انجام می‌دهد. ما به _value_ environment variable اهمیت نمی‌دهیم، فقط به اینکه set یا unset است، بنابراین `is_ok` را به جای `unwrap`، `expect` یا هر method دیگری که روی `Result` دیده‌ایم بررسی می‌کنیم.

value در متغیر `ignore_case` را به نمونهٔ `Config` پاس می‌دهیم تا function `run` بتواند آن value را بخواند و تصمیم بگیرد `search_case_insensitive` یا `search` را فراخوانی کند، همان‌طور که در list 12-22 implement کردیم.

بیایید امتحان کنیم! اول، برنامهٔ خود را بدون set کردن environment variable و با query `to` اجرا می‌کنیم که باید هر خطی که حاوی واژهٔ _to_ در all lowercase است را match کند:

```console
{{#include ../listings/ch12-an-io-project/listing-12-23/output.txt}}
```

Looks like that still works! حال بیایید برنامه را با `IGNORE_CASE` set شده به `1` اما با همان query `to` اجرا کنیم:

```console
$ IGNORE_CASE=1 cargo run -- to poem.txt
```

اگر از PowerShell استفاده می‌کنید، باید environment variable را set کنید و برنامه را به‌عنوان commandهای جداگانه اجرا کنید:

```console
PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt
```

این باعث می‌شود `IGNORE_CASE` برای remainder session shell شما persist شود. می‌تواند با cmdlet `Remove-Item` unset شود:

```console
PS> Remove-Item Env:IGNORE_CASE
```

باید خطوطی که حاوی _to_ هستند و ممکن است uppercase letter داشته باشند را بگیریم:

<!-- manual-regeneration
cd listings/ch12-an-io-project/listing-12-23
IGNORE_CASE=1 cargo run -- to poem.txt
can't extract because of the environment variable
-->

```console
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

Excellent، خطوط حاوی _To_ را also گرفتیم! برنامهٔ `minigrep` ما حالا می‌تواند case-insensitive searching را controlled by environment variable انجام دهد. حال می‌دانید چگونه optionهایی را که با استفاده از هم command line argumentها و هم environment variableها set می‌شوند مدیریت کنید.

برخی برنامه‌ها allow می‌کنند argumentها _و_ environment variableها برای همان configuration. در آن caseها، برنامه‌ها decide می‌کنند که یکی یا دیگری precedence دارد. برای another exercise on your own، try کنید controlling case sensitivity را through either command line argument یا environment variable. decide کنید آیا command line argument یا environment variable باید precedence داشته باشد اگر برنامه با یکی set to case sensitive و یکی set to ignore case اجرا شود.

ماژول `std::env` حاوی بسیاری featureهای مفید بیشتر برای کار با environment variableها است: برای دیدن آنچه available است مستندات آن را بررسی کنید.
