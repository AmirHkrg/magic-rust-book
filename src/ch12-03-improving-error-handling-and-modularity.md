<span id="refactoring-to-improve-modularity-and-error-handling"></span>
## Refactoring برای بهبود modularity و error handling

برای بهبود برنامهٔ خود، چهار problem را که با structure برنامه و نحوهٔ مدیریت potential errorها مرتبط هستند fix می‌کنیم. اول، تابع `main` ما اکنون دو task انجام می‌دهد: argumentها را parse می‌کند و فایل‌ها را می‌خواند. با رشد برنامه، تعداد taskهای separate که تابع `main` handle می‌کند افزایش می‌یابد. با کسب responsibility بیشتر توسط تابع، reason کردن دربارهٔ آن سخت‌تر، test کردن آن سخت‌تر و تغییر آن بدون break کردن یکی از بخش‌های آن سخت‌تر می‌شود. best است functionality را separate کنیم تا هر تابع responsible برای یک task باشد.

این issue همچنین به دومین problem مرتبط است: اگرچه `query` و `file_path` configuration variable برای برنامهٔ ما هستند، متغیرهایی مانند `contents` برای انجام logic برنامه استفاده می‌شوند. هر چه `main` طولانی‌تر شود، متغیرهای بیشتری باید به scope بیاوریم؛ هر چه متغیرهای بیشتری در scope داشته باشیم، track کردن purpose هر یک سخت‌تر می‌شود. best است configuration variableها را در یک structure گروه‌بندی کنیم تا purpose آن‌ها clear شود.

سومین problem این است که ما از `expect` برای چاپ پیام خطا وقتی خواندن فایل شکست می‌خورد استفاده کرده‌ایم، اما پیام خطا فقط `Should have been able to read the file` را چاپ می‌کند. خواندن فایل می‌تواند به چند دلیل شکست بخورد: برای مثال، فایل ممکن است گم شده باشد یا ممکن است permission برای باز کردن آن نداشته باشیم. right now، بدون توجه به situation، همان پیام خطا را برای همه چاپ می‌کنیم که هیچ اطلاعاتی به کاربر نمی‌دهد!

چهارمین problem این است که ما از `expect` برای مدیریت خطا استفاده می‌کنیم و اگر کاربر برنامهٔ ما را بدون مشخص کردن آرگومان‌های کافی اجرا کند، خطای `index out of bounds` را از راست می‌گیرد که problem را به‌طور clear توضیح نمی‌دهد. best می‌بود تمام کد error-handling در یک جا باشد تا future maintainerها تنها یک جا برای consult کردن کد وقتی error-handling logic نیاز به تغییر داشت داشته باشند. داشتن تمام کد error-handling در یک جا همچنین تضمین می‌کند که پیام‌هایی که چاپ می‌کنیم برای end userهای ما meaningful خواهند بود.

بیایید این چهار problem را با refactor کردن پروژهٔ خود address کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="separation-of-concerns-for-binary-projects"></a>

<span id="separating-concerns-in-binary-projects"></span>
### Separating concerns در binary projectها

problem سازمان‌دهی allocate کردن responsibility برای taskهای متعدد به تابع `main` در بسیاری از binary projectها common است. در نتیجه، بسیاری از برنامه‌نویسان راست مفید می‌یابند separate concernهای برنامهٔ binary را وقتی تابع `main` شروع به بزرگ شدن می‌کند split کنند. این فرآیند گام‌های زیر را دارد:

- برنامهٔ خود را به فایل _main.rs_ و فایل _lib.rs_ split کنید و logic برنامهٔ خود را به _lib.rs_ منتقل کنید.
- تا جایی که command line parsing logic شما کوچک است، می‌تواند در تابع `main` باقی بماند.
- وقتی command line parsing logic شروع به complicating می‌کند، آن را از تابع `main` به functionها یا typeهای دیگر extract کنید.

responsibilityهایی که after این فرآیند در تابع `main` باقی می‌مانند باید محدود به موارد زیر باشند:

- فراخوانی command line parsing logic با مقادیر آرگومان
- set up کردن هر configuration دیگر
- فراخوانی تابع `run` در _lib.rs_
- مدیریت خطا اگر `run` خطایی برگرداند

این pattern دربارهٔ separating concernهاست: _main.rs_ running برنامه را handle می‌کند و _lib.rs_ تمام logic task at hand را handle می‌کند. چون نمی‌توانید تابع `main` را directly تست کنید، این structure به شما امکان می‌دهد تمام logic برنامهٔ خود را با move کردن آن از تابع `main` تست کنید. کدی که در تابع `main` باقی می‌ماند به اندازهٔ کافی کوچک خواهد بود تا correctness آن را با خواندن verify کنید. بیایید برنامهٔ خود را با دنبال کردن این فرآیند rework کنیم.

<span id="extracting-the-argument-parser"></span>
#### Extract کردن argument parser

functionality برای parse کردن argumentها را به تابعی که `main` آن را فراخوانی می‌کند extract می‌کنیم. list 12-5 شروع جدید تابع `main` را نشان می‌دهد که تابع جدید `parse_config` را فراخوانی می‌کند که در _src/main.rs_ تعریف خواهیم کرد.

<Listing number="12-5" file-name="src/main.rs" caption="Extract کردن تابع `parse_config` از `main`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-05/src/main.rs:here}}
```

</Listing>

ما همچنان آرگومان‌های خط فرمان را در vector collect می‌کنیم، اما به جای assign کردن مقدار آرگومان در index 1 به متغیر `query` و مقدار آرگومان در index 2 به متغیر `file_path` داخل تابع `main`، کل vector را به تابع `parse_config` پاس می‌دهیم. تابع `parse_config` سپس logicی که تعیین می‌کند کدام آرگومان در کدام متغیر می‌رود را نگه می‌دارد و مقادیر را به `main` برمی‌گرداند. ما همچنان متغیرهای `query` و `file_path` را در `main` ایجاد می‌کنیم، اما `main` دیگر responsibility تعیین چگونگی correspond کردن آرگومان‌های خط فرمان و متغیرها را ندارد.

این rework ممکن است برای برنامهٔ کوچک ما overkill به نظر برسد، اما ما در گام‌های کوچک و incremental refactor می‌کنیم. پس از انجام این تغییر، برنامه را دوباره اجرا کنید تا verify کنید argument parsing همچنان کار می‌کند. بررسی progress اغلب خوب است تا شناسایی cause problemها وقتی رخ می‌دهند آسان‌تر شود.

<span id="grouping-configuration-values"></span>
#### گروه‌بندی مقادیر configuration

می‌توانیم گام کوچک دیگری برای بهبود بیشتر تابع `parse_config` برداریم. در حال حاضر، tuple برمی‌گردانیم، اما سپس بلافاصله آن tuple را به بخش‌های individual again break می‌کنیم. این sign است که شاید abstraction درست را هنوز نداریم.

indicator دیگری که نشان می‌دهد جای بهبود وجود دارد `config` part `parse_config` است که imply می‌کند دو مقداری که برمی‌گردانیم مرتبط هستند و هر دو بخشی از یک configuration value هستند. ما right now این معنی را در structure داده convey نمی‌کنیم other than با گروه‌بندی دو مقدار در tuple؛ به جای آن دو مقدار را در یک struct قرار می‌دهیم و به هر field نام معناداری می‌دهیم. انجام این کار به future maintainerهای این کد کمک می‌کند بفهمند چگونه مقادیر مختلف به یکدیگر مرتبط‌اند و purpose آن‌ها چیست.

list 12-6 بهبودهای تابع `parse_config` را نشان می‌دهد.

<Listing number="12-6" file-name="src/main.rs" caption="Refactor کردن `parse_config` برای برگرداندن نمونه‌ای از struct `Config`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-06/src/main.rs:here}}
```

</Listing>

ما structی به نام `Config` اضافه کرده‌ایم که fieldهایی به نام `query` و `file_path` دارد. signature تابع `parse_config` اکنون نشان می‌دهد که مقدار `Config` برمی‌گرداند. در بدنهٔ `parse_config`، که قبلاً string sliceهایی که به مقادیر `String` در `args` اشاره می‌کردند را برمی‌گرداندیم، اکنون `Config` را تعریف می‌کنیم تا مقادیر `String` owned را contain کند. متغیر `args` در `main` owner مقادیر آرگومان است و تنها به تابع `parse_config` اجازهٔ borrow دادن آن‌ها را می‌دهد، به این معنی که اگر `Config` تلاش کند ownership مقادیر در `args` را بگیرد، ruleهای borrowing راست را نقض می‌کنیم.

راه‌های بسیاری برای مدیریت دادهٔ `String` داریم؛ راحت‌ترین، اگرچه کمی inefficient، route فراخوانی متد `clone` روی مقادیر است. این کار copy کامل داده را برای ownership نمونهٔ `Config` ایجاد می‌کند که time و memory بیشتری از ذخیرهٔ reference به دادهٔ string می‌گیرد. با این حال، clone کردن داده همچنین کد ما را بسیار straightforward می‌سازد زیرا نیازی نیست lifetime referenceها را مدیریت کنیم؛ در این circumstance، صرف‌نظر کردن از کمی performance برای به دست آوردن simplicity trade-off worthwhile است.

<span id="the-trade-offs-of-using-clone"></span>
> ### trade-offهای استفاده از `clone`
>
> تمایلی در میان بسیاری از Rustaceanها برای avoid کردن استفاده از `clone` برای fix کردن problemهای ownership به دلیل runtime cost آن وجود دارد. در [فصل ۱۳][ch13]<!-- ignore -->، یاد می‌گیرید چگونه از methodهای efficientتر در این نوع situation استفاده کنید. اما فعلاً، کپی کردن چند string برای continue کردن progress خوب است زیرا این copyها را فقط یک بار انجام می‌دهید و file path و query string شما بسیار کوچک هستند. داشتن برنامهٔ working که کمی inefficient است بهتر از try کردن برای hyperoptimize کردن کد در اولین pass است. با کسب experience بیشتر با راست، شروع کردن با efficientترین solution آسان‌تر خواهد بود، اما فعلاً فراخوانی `clone` کاملاً acceptable است.

ما `main` را به‌روزرسانی کرده‌ایم تا نمونهٔ `Config` برگشتی از `parse_config` را در متغیری به نام `config` قرار دهد و کدی که قبلاً از متغیرهای separate `query` و `file_path` استفاده می‌کرد را به‌روزرسانی کرده‌ایم تا به جای آن از fieldهای struct `Config` استفاده کند.

حال کد ما به‌طور clearتر convey می‌کند که `query` و `file_path` مرتبط هستند و purpose آن‌ها configure کردن نحوهٔ کار برنامه است. هر کدی که از این مقادیر استفاده می‌کند می‌داند آن‌ها را در نمونهٔ `config` در fieldهایی که برای purpose آن‌ها نام‌گذاری شده‌اند بیابد.

<span id="creating-a-constructor-for-config"></span>
#### ایجاد constructor برای `Config`

تا اینجا، logic responsible برای parse کردن آرگومان‌های خط فرمان را از `main` extract کرده و در تابع `parse_config` قرار داده‌ایم. انجام این کار به ما کمک کرد ببینیم `query` و `file_path` مرتبط هستند و این relationship باید در کد ما convey شود. سپس struct `Config` را اضافه کردیم تا purpose مرتبط `query` و `file_path` را نام‌گذاری کند و بتوانیم نام مقادیر را به‌عنوان نام field struct از تابع `parse_config` برگردانیم.

پس حالا که purpose تابع `parse_config` ایجاد نمونهٔ `Config` است، می‌توانیم `parse_config` را از plain function به functionی به نام `new` که با struct `Config` associated است تغییر دهیم. انجام این تغییر کد ما را idiomaticتر می‌سازد. می‌توانیم نمونهٔ typeها را در کتابخانهٔ استاندارد، مانند `String`، با فراخوانی `String::new` ایجاد کنیم. به‌طور مشابه، با تغییر `parse_config` به function `new` associated با `Config`، می‌توانیم نمونه‌های `Config` را با فراخوانی `Config::new` ایجاد کنیم. list 12-7 تغییراتی که نیاز داریم را نشان می‌دهد.

<Listing number="12-7" file-name="src/main.rs" caption="تغییر `parse_config` به `Config::new`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-07/src/main.rs:here}}
```

</Listing>

ما `main` را where که `parse_config` را فراخوانی می‌کردیم به‌روزرسانی کردیم تا به جای آن `Config::new` را فراخوانی کند. نام `parse_config` را به `new` تغییر دادیم و آن را داخل بلوک `impl` منتقل کردیم که function `new` را با `Config` associate می‌کند. try کنید این کد را دوباره کامپایل کنید تا مطمئن شوید کار می‌کند.

<span id="fixing-the-error-handling"></span>
### Fix کردن error handling

حال روی fix کردن error handling خود کار می‌کنیم. یادآوری کنید تلاش برای دسترسی به مقادیر در vector `args` در index 1 یا index 2 باعث panic برنامه می‌شود اگر vector کمتر از سه item داشته باشد. برنامه را بدون هیچ آرگومانی امتحان کنید؛ به این شکل خواهد بود:

```console
{{#include ../listings/ch12-an-io-project/listing-12-07/output.txt}}
```

خط `index out of bounds: the len is 1 but the index is 1` پیام خطایی است که برای programmerها intended است. به end userهای ما کمک نمی‌کند بفهمند instead چه باید بکنند. بیایید حالا آن را fix کنیم.

<span id="improving-the-error-message"></span>
#### بهبود پیام خطا

در list 12-8، checkی در تابع `new` اضافه می‌کنیم که slice را قبل از دسترسی به index 1 و index 2 بررسی می‌کند که به اندازهٔ کافی طولانی باشد. اگر slice به اندازهٔ کافی طولانی نباشد، برنامه panic می‌کند و پیام خطای بهتری نمایش می‌دهد.

<Listing number="12-8" file-name="src/main.rs" caption="افزودن check برای تعداد آرگومان‌ها">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-08/src/main.rs:here}}
```

</Listing>

این کد شبیه [تابع `Guess::new` که در list 9-13 نوشتیم][ch9-custom-types]<!-- ignore --> است که `panic!` را وقتی آرگومان `value` خارج از range مقادیر valid بود فراخوانی کردیم. به جای بررسی range مقادیر here، ما بررسی می‌کنیم که length `args` حداقل `3` باشد و بقیهٔ تابع می‌تواند تحت assumption که این condition برآورده شده operate کند. اگر `args` کمتر از سه item داشته باشد، این condition `true` خواهد بود و ما macro `panic!` را برای فوراً پایان دادن برنامه فراخوانی می‌کنیم.

با این چند خط اضافی کد در `new`، بیایید برنامه را دوباره بدون هیچ آرگومانی اجرا کنیم تا ببینیم خطا حالا به چه شکل است:

```console
{{#include ../listings/ch12-an-io-project/listing-12-08/output.txt}}
```

این output بهتر است: اکنون پیام خطای reasonable داریم. با این حال، همچنین اطلاعات extraneous داریم که نمی‌خواهیم به userهای خود بدهیم. شاید techniqueای که در list 9-13 استفاده کردیم best one برای استفاده here نباشد: فراخوانی `panic!` بیشتر برای programming problem مناسب است تا usage problem، [همان‌طور که در فصل ۹ بحث شد][ch9-error-guidelines]<!-- ignore -->. به جای آن، technique دیگری که در فصل ۹ یاد گرفتید را استفاده می‌کنیم—[برگرداندن `Result`][ch9-result]<!-- ignore --> که either success یا error را نشان می‌دهد.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-a-result-from-new-instead-of-calling-panic"></a>

<span id="returning-a-result-instead-of-calling-panic"></span>
#### برگرداندن `Result` به جای فراخوانی `panic!`

به جای آن می‌توانیم مقدار `Result` برگردانیم که در success case نمونهٔ `Config` را contain می‌کند و در error case problem را describe می‌کند. همچنین نام تابع را از `new` به `build` تغییر می‌دهیم زیرا بسیاری از programmerها expect دارند functionهای `new` هرگز fail نکنند. وقتی `Config::build` به `main` communicate می‌کند، می‌توانیم از نوع `Result` برای signal دادن اینکه problemی بود استفاده کنیم. سپس می‌توانیم `main` را تغییر دهیم تا variant `Err` را به error عملی‌تری برای userهای ما بدون surrounding text دربارهٔ `thread 'main'` و `RUST_BACKTRACE` که فراخوانی `panic!` cause می‌کند تبدیل کند.

list 12-9 تغییراتی را که برای return value functionی که حالا `Config::build` می‌نامیم نیاز داریم و body function needed برای برگرداندن `Result` را نشان می‌دهد. توجه کنید این تا وقتی `main` را also در listing بعدی به‌روزرسانی نکنیم کامپایل نمی‌شود.

<Listing number="12-9" file-name="src/main.rs" caption="برگرداندن `Result` از `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-09/src/main.rs:here}}
```

</Listing>

function `build` ما `Result` با نمونهٔ `Config` در success case و string literal در error case برمی‌گرداند. error valueهای ما همیشه string literalهایی خواهند بود که lifetime `'static` دارند.

ما دو تغییر در body function انجام داده‌ایم: به جای فراخوانی `panic!` وقتی user آرگومان‌های کافی پاس نمی‌دهد، اکنون مقدار `Err` برمی‌گردانیم و مقدار return `Config` را در `Ok` wrap کرده‌ایم. این تغییرات function را با new type signature آن conform می‌کنند.

برگرداندن مقدار `Err` از `Config::build` به تابع `main` امکان می‌دهد مقدار `Result` برگشتی از function `build` را مدیریت کند و process را در error case به‌طور cleanتر exit کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="calling-confignew-and-handling-errors"></a>

<span id="calling-configbuild-and-handling-errors"></span>
#### فراخوانی `Config::build` و مدیریت خطاها

برای مدیریت error case و چاپ پیام user-friendly، باید `main` را به‌روزرسانی کنیم تا `Result` برگشتی از `Config::build` را مدیریت کند، همان‌طور که در list 12-10 نشان داده شده. ما همچنین responsibility exit کردن command line tool با nonzero error code را از `panic!` away می‌بریم و به جای آن آن را by hand implement می‌کنیم. nonzero exit status conventionی برای signal دادن به processی که برنامهٔ ما را فراخوانی کرده که برنامه با error state exit کرده است.

<Listing number="12-10" file-name="src/main.rs" caption="Exit کردن با error code اگر build کردن `Config` شکست بخورد">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-10/src/main.rs:here}}
```

</Listing>

در این listing، از methodی که هنوز به‌طور کامل پوشش نداده‌ایم استفاده کرده‌ایم: `unwrap_or_else` که توسط کتابخانهٔ استاندارد روی `Result<T, E>` تعریف شده. استفاده از `unwrap_or_else` به ما امکان می‌دهد custom، non-`panic!` error handling تعریف کنیم. اگر `Result` مقدار `Ok` باشد، behavior این method شبیه `unwrap` است: مقدار داخلی که `Ok` wrap کرده را برمی‌گرداند. با این حال، اگر مقدار `Err` باشد، این method کد در closure را فراخوانی می‌کند که anonymous functionی است که تعریف و به‌عنوان آرگومان به `unwrap_or_else` پاس داده‌ایم. closureها را به‌طور کامل‌تر در [فصل ۱۳][ch13]<!-- ignore --> پوشش می‌دهیم. فعلاً، فقط باید بدانید `unwrap_or_else` مقدار داخلی `Err` را که در این مورد static string `"not enough arguments"` است که در list 12-9 اضافه کردیم به closure ما در آرگومان `err` که بین vertical pipeها ظاهر می‌شود پاس می‌دهد. کد در closure سپس می‌تواند از مقدار `err` وقتی اجرا می‌شود استفاده کند.

ما خط `use` جدیدی اضافه کرده‌ایم تا `process` را از کتابخانهٔ استاندارد به scope بیاوریم. کد در closure که در error case اجرا می‌شود فقط دو خط است: `err` را چاپ می‌کنیم و سپس `process::exit` را فراخوانی می‌کنیم. function `process::exit` برنامه را immediately متوقف می‌کند و عددی را که به‌عنوان exit status code پاس داده شده برگرداند. این شبیه handling مبتنی بر `panic!` است که در list 12-8 استفاده کردیم، اما دیگر تمام extra output را نمی‌گیریم. بیایید امتحان کنیم:

```console
{{#include ../listings/ch12-an-io-project/listing-12-10/output.txt}}
```

عالی! این output بسیار user-friendlyتر است.

<!-- Old headings. Do not remove or links may break. -->

<a id="extracting-logic-from-the-main-function"></a>

<span id="extracting-logic-from-main"></span>
### Extract کردن logic از `main`

حال که refactoring configuration parsing را به پایان رساندیم، به logic برنامه turn می‌کنیم. همان‌طور که در [«Separating Concerns in Binary Projects»](#separation-of-concerns-for-binary-projects)<!-- ignore --> بیان کردیم، functionی به نام `run` extract می‌کنیم که تمام logicی که right now در `main` است و با setting up configuration یا handling errorها مرتبط نیست را نگه می‌دارد. وقتی تمام شد، تابع `main` concise و آسان برای verify کردن by inspection خواهد بود و می‌توانیم برای تمام logic دیگر تست بنویسیم.

list 12-11 بهبود کوچک و incremental extract کردن function `run` را نشان می‌دهد.

<Listing number="12-11" file-name="src/main.rs" caption="Extract کردن function `run` حاوی بقیهٔ logic برنامه">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-11/src/main.rs:here}}
```

</Listing>

function `run` اکنون تمام logic باقی‌مانده از `main` را contain می‌کند، شروع از خواندن فایل. function `run` نمونهٔ `Config` را به‌عنوان آرگومان می‌گیرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-errors-from-the-run-function"></a>

<span id="returning-errors-from-run"></span>
#### برگرداندن خطاها از `run`

با جدا شدن logic باقی‌ماندهٔ برنامه در function `run`، می‌توانیم error handling را بهبود دهیم، همان‌طور که با `Config::build` در list 12-9 انجام دادیم. به جای اجازه دادن به برنامه برای panic کردن با فراخوانی `expect`، function `run` `Result<T, E>` را وقتی چیزی اشتباه می‌شود برمی‌گرداند. این به ما امکان می‌دهد logic حول handling errorها را further در `main` در شیوهٔ user-friendly consolidate کنیم. list 12-12 تغییراتی را که برای signature و body `run` نیاز داریم نشان می‌دهد.

<Listing number="12-12" file-name="src/main.rs" caption="تغییر function `run` برای برگرداندن `Result`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-12/src/main.rs:here}}
```

</Listing>

ما سه تغییر significant here انجام داده‌ایم. اول، return type function `run` را به `Result<(), Box<dyn Error>>` تغییر دادیم. این function قبلاً unit type، `()`، برمی‌گرداند و آن را به‌عنوان مقدار برگشتی در case `Ok` نگه می‌داریم.

برای error type، از trait object `Box<dyn Error>` استفاده کردیم (و `std::error::Error` را با statement `use` در بالا به scope آوردیم). trait objectها را در [فصل ۱۸][ch18]<!-- ignore --> پوشش خواهیم داد. فعلاً، فقط بدانید `Box<dyn Error>` به این معنی است که function مقداری را که trait `Error` را پیاده‌سازی می‌کند برمی‌گرداند، اما نیازی نیست مشخص کنیم return value دقیقاً چه type خواهد بود. این flexibility به ما می‌دهد error valueهایی که ممکن است در error caseهای مختلف typeهای متفاوت داشته باشند را برگردانیم. کلیدواژهٔ `dyn` کوتاه‌شدهٔ _dynamic_ است.

دوم، فراخوانی `expect` را به نفع عملگر `?` حذف کرده‌ایم، همان‌طور که در [فصل ۹][ch9-question-mark]<!-- ignore --> بحث کردیم. به جای `panic!` on error، `?` مقدار error را از function فعلی برای caller برگرداند تا handle کند.

سوم، function `run` اکنون مقدار `Ok` را در success case برمی‌گرداند. ما success type function `run` را به‌عنوان `()` در signature اعلان کرده‌ایم که به این معنی است باید مقدار unit type را در مقدار `Ok` wrap کنیم. syntax `Ok(())` ممکن است در ابتدا کمی strange به نظر برسد. اما استفاده از `()` به این شکل idiomatic way برای نشان دادن این است که `run` را تنها برای side effectهای آن فراخوانی می‌کنیم؛ مقداری که نیاز داریم را برنمی‌گرداند.

وقتی این کد را اجرا می‌کنید، کامپایل می‌شود اما warning نمایش می‌دهد:

```console
{{#include ../listings/ch12-an-io-project/listing-12-12/output.txt}}
```

راست به ما می‌گوید کد ما مقدار `Result` را ignore کرده و مقدار `Result` ممکن است نشان دهد errorی رخ داده. اما ما بررسی نمی‌کنیم آیا errorی بود یا نه و کامپایلر به ما یادآوری می‌کند که احتمالاً meant داشتیم error-handling code here داشته باشیم! بیایید حالا آن problem را rectify کنیم.

<span id="handling-errors-returned-from-run-in-main"></span>
#### مدیریت خطاها برگشتی از `run` در `main`

ما errorها را بررسی و handle می‌کنیم با استفاده از techniqueای مشابه آنچه با `Config::build` در list 12-10 استفاده کردیم، اما با تفاوت کوچک:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/no-listing-01-handling-errors-in-main/src/main.rs:here}}
```

ما از `if let` به جای `unwrap_or_else` برای بررسی اینکه آیا `run` مقدار `Err` برمی‌گرداند و فراخوانی `process::exit(1)` اگر چنین است استفاده می‌کنیم. function `run` مقداری را که می‌خواهیم `unwrap` کنیم به همان شکلی که `Config::build` نمونهٔ `Config` را برمی‌گرداند برنمی‌گرداند. چون `run` `()` را در success case برمی‌گرداند، تنها به detect کردن error اهمیت می‌دهیم، بنابراین نیازی به `unwrap_or_else` برای برگرداندن مقدار unwrapped که تنها `()` خواهد بود نداریم.

bodyهای `if let` و functionهای `unwrap_or_else` در هر دو case یکسان هستند: error را چاپ می‌کنیم و exit می‌کنیم.

<span id="splitting-code-into-a-library-crate"></span>
### Split کردن کد به library crate

پروژهٔ `minigrep` ما so far خوب به نظر می‌رسد! حال کد _src/main.rs_ را split می‌کنیم و برخی کد را در فایل _src/lib.rs_ قرار می‌دهیم. به این ترتیب، می‌توانیم کد را تست کنیم و فایل _src/main.rs_ با responsibilityهای کمتر داشته باشیم.

بیایید logic responsible برای searching text را در _src/lib.rs_ به جای _src/main.rs_ تعریف کنیم که به ما (یا هر کس دیگری که از library `minigrep` ما استفاده می‌کند) امکان می‌دهد function جستجو را از contextهای بیشتری از binary `minigrep` ما فراخوانی کند.

اول، signature function `search` را در _src/lib.rs_ همان‌طور که در list 12-13 نشان داده شده تعریف می‌کنیم، با body که macro `unimplemented!` را فراخوانی می‌کند. signature را به‌طور کامل‌تر وقتی implementation را پر می‌کنیم توضیح می‌دهیم.

<Listing number="12-13" file-name="src/lib.rs" caption="تعریف function `search` در *src/lib.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-13/src/lib.rs}}
```

</Listing>

ما از کلیدواژهٔ `pub` روی تعریف function برای designate کردن `search` به‌عنوان بخشی از public API library crate ما استفاده کرده‌ایم. حال library crateای داریم که می‌توانیم از binary crate خود استفاده کنیم و آن را تست کنیم!

حال باید کد تعریف‌شده در _src/lib.rs_ را به scope binary crate در _src/main.rs_ بیاوریم و آن را فراخوانی کنیم، همان‌طور که در list 12-14 نشان داده شده.

<Listing number="12-14" file-name="src/main.rs" caption="استفاده از function `search` library crate `minigrep` در *src/main.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-14/src/main.rs:here}}
```

</Listing>

ما خط `use minigrep::search` را اضافه می‌کنیم تا function `search` را از library crate به scope binary crate بیاوریم. سپس، در function `run`، به جای چاپ محتوای فایل، function `search` را فراخوانی می‌کنیم و مقادیر `config.query` و `contents` را به‌عنوان آرگومان پاس می‌دهیم. سپس `run` از حلقهٔ `for` برای چاپ هر خط برگشتی از `search` که query را match کرده استفاده می‌کند. این همچنین زمان خوبی برای حذف فراخوانی‌های `println!` در function `main` که query و file path را نمایش می‌دادند تا برنامهٔ ما تنها نتایج جستجو را چاپ کند (اگر errorی رخ ندهد).

توجه کنید function جستجو تمام نتایج را در vectorی که برمی‌گرداند قبل از هر چاپ جمع‌آوری می‌کند. این implementation ممکن است نمایش نتایج را هنگام جستجوی فایل‌های بزرگ کند کند، زیرا نتایج به‌طور incremental چاپ نمی‌شوند؛ در فصل ۱۳ راه ممکن برای fix کردن این با استفاده از iteratorها را بحث خواهیم کرد.

Whew! کار بسیاری بود، اما خود را برای success در آینده آماده کرده‌ایم. حال مدیریت خطا بسیار آسان‌تر است و کد ما modularتر شده است. تقریباً تمام کار ما از اینجا به بعد در _src/lib.rs_ خواهد بود.

بیایید از این modularity جدید برای انجام کاری که با کد قدیمی دشوار بود اما با کد جدید آسان است بهره ببریم: تست می‌نویسیم!

[ch13]: ch13-00-functional-features.html
[ch9-custom-types]: ch09-03-to-panic-or-not-to-panic.html#creating-custom-types-for-validation
[ch9-error-guidelines]: ch09-03-to-panic-or-not-to-panic.html#guidelines-for-error-handling
[ch9-result]: ch09-02-recoverable-errors-with-result.html
[ch18]: ch18-00-oop.html
[ch9-question-mark]: ch09-02-recoverable-errors-with-result.html#a-shortcut-for-propagating-errors-the--operator
