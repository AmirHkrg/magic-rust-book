<span id="storing-utf-8-encoded-text-with-strings"></span>
## ذخیرهٔ متن UTF-8 encoded با stringها

در فصل ۴ دربارهٔ stringها صحبت کردیم، اما اکنون آن‌ها را به‌طور کامل‌تر بررسی می‌کنیم. تازه‌کاران راست معمولاً روی stringها گیر می‌کنند به دلیل ترکیب سه دلیل: گرایش راست به exposed کردن خطاهای ممکن، stringها ساختار دادهٔ پیچیده‌تری از آنچه بسیاری از برنامه‌نویسان به آن‌ها اعتبار می‌دهند و UTF-8. این عوامل به شیوه‌ای ترکیب می‌شوند که می‌تواند هنگام آمدن از زبان‌های برنامه‌نویسی دیگر دشوار به نظر برسد.

ما stringها را در context کالکشن‌ها بحث می‌کنیم زیرا stringها به‌عنوان کالکشنی از byteها پیاده‌سازی می‌شوند، به‌علاوهٔ برخی متدها برای فراهم کردن عملکرد مفید هنگامی که آن byteها به‌عنوان متن تفسیر می‌شوند. در این بخش، دربارهٔ عملیات روی `String` که هر نوع کالکشن دارد بحث می‌کنیم، مانند ایجاد، به‌روزرسانی و خواندن. همچنین دربارهٔ راه‌هایی که `String` از دیگر کالکشن‌ها متفاوت است بحث می‌کنیم، یعنی اینکه چگونه indexing در `String` به دلیل تفاوت‌های بین نحوهٔ تفسیر دادهٔ `String` توسط انسان‌ها و کامپیوترها پیچیده است.

<!-- Old headings. Do not remove or links may break. -->

<a id="what-is-a-string"></a>

<span id="defining-strings"></span>
### تعریف stringها

اول، آنچه را که با اصطلاح _string_ منظور داریم تعریف می‌کنیم. راست تنها یک نوع string در زبان core دارد که string slice `str` است که معمولاً در فرم borrowed، `&str`، دیده می‌شود. در فصل ۴ دربارهٔ string sliceها صحبت کردیم که referenceهایی به برخی دادهٔ string UTF-8 encoded ذخیره‌شده جای دیگر هستند. string literalها، برای مثال، در binary برنامه ذخیره می‌شوند و بنابراین string slice هستند.

نوع `String` که توسط کتابخانهٔ استاندارد راست فراهم می‌شود نه در زبان core کدگذاری شده، یک نوع string قابل رشد، mutable، owned و UTF-8 encoded است. وقتی راستی‌ها در راست به «stringها» اشاره می‌کنند، ممکن است به هر یک از نوع‌های `String` یا string slice `&str` اشاره کنند، نه فقط یکی از آن نوع‌ها. اگرچه این بخش بیشتر دربارهٔ `String` است، هر دو نوع به‌طور گسترده در کتابخانهٔ استاندارد راست استفاده می‌شوند و هر دو `String` و string sliceها UTF-8 encoded هستند.

<span id="creating-a-new-string"></span>
### ایجاد یک string جدید

بسیاری از همان عملیات موجود با `Vec<T>` با `String` نیز موجود هستند زیرا `String` در واقع به‌عنوان wrapperی حول vectorی از byteها با برخی تضمین‌ها، محدودیت‌ها و قابلیت‌های اضافی پیاده‌سازی می‌شود. مثال تابعی که با `Vec<T>` و `String` به یک شکل کار می‌کند تابع `new` برای ایجاد نمونه است، همان‌طور که در list 8-11 نشان داده شده.

<Listing number="8-11" caption="ایجاد یک `String` جدید و خالی">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-11/src/main.rs:here}}
```

</Listing>

این خط string جدید و خالی‌ای به نام `s` ایجاد می‌کند که سپس می‌توانیم داده در آن load کنیم. اغلب، دادهٔ اولیه‌ای خواهیم داشت که می‌خواهیم string را با آن شروع کنیم. برای آن، از متد `to_string` استفاده می‌کنیم که روی هر نوعی که trait `Display` را پیاده‌سازی می‌کند، مانند string literalها، در دسترس است. list 8-12 دو مثال نشان می‌دهد.

<Listing number="8-12" caption="استفاده از متد `to_string` برای ایجاد `String` از string literal">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-12/src/main.rs:here}}
```

</Listing>

این کد string حاوی `initial contents` ایجاد می‌کند.

همچنین می‌توانیم از تابع `String::from` برای ایجاد `String` از string literal استفاده کنیم. کد list 8-13 معادل کد list 8-12 است که از `to_string` استفاده می‌کند.

<Listing number="8-13" caption="استفاده از تابع `String::from` برای ایجاد `String` از string literal">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-13/src/main.rs:here}}
```

</Listing>

چون stringها برای بسیاری از کارها استفاده می‌شوند، می‌توانیم از بسیاری از APIهای generic برای stringها استفاده کنیم که گزینه‌های بسیاری در اختیار ما قرار می‌دهد. برخی از آن‌ها ممکن است redundant به نظر برسند، اما همهٔ آن‌ها جای خود را دارند! در این مورد، `String::from` و `to_string` همان کار را انجام می‌دهند، بنابراین کدام را انتخاب می‌کنید موضوع style و readability است.

به یاد داشته باشید stringها UTF-8 encoded هستند، بنابراین می‌توانیم هر دادهٔ به‌درستی encoded را در آن‌ها include کنیم، همان‌طور که در list 8-14 نشان داده شده.

<Listing number="8-14" caption="ذخیرهٔ salutationها به زبان‌های مختلف در stringها">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:here}}
```

</Listing>

همهٔ این‌ها مقادیر `String` معتبری هستند.

<span id="updating-a-string"></span>
### به‌روزرسانی یک string

`String` می‌تواند در اندازه رشد کند و محتوای آن می‌تواند تغییر کند، درست مانند محتوای `Vec<T>`، اگر دادهٔ بیشتری در آن push کنید. علاوه بر این، می‌توانید به‌طور راحت از عملگر `+` یا ماکرو `format!` برای concatenate کردن مقادیر `String` استفاده کنید.

<!-- Old headings. Do not remove or links may break. -->

<a id="appending-to-a-string-with-push_str-and-push"></a>

<span id="appending-with-push_str-or-push"></span>
#### افزودن با `push_str` یا `push`

می‌توانیم `String` را با استفاده از متد `push_str` برای append کردن یک string slice رشد دهیم، همان‌طور که در list 8-15 نشان داده شده.

<Listing number="8-15" caption="افزودن یک string slice به `String` با استفاده از متد `push_str`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-15/src/main.rs:here}}
```

</Listing>

پس از این دو خط، `s` حاوی `foobar` خواهد بود. متد `push_str` یک string slice می‌گیرد زیرا لزوماً نمی‌خواهیم ownership پارامتر را بگیریم. برای مثال، در کد list 8-16، می‌خواهیم بتوانیم از `s2` پس از append کردن محتوای آن به `s1` استفاده کنیم.

<Listing number="8-16" caption="استفاده از string slice پس از append کردن محتوای آن به `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-16/src/main.rs:here}}
```

</Listing>

اگر متد `push_str` ownership `s2` را می‌گرفت، نمی‌توانستیم مقدار آن را در آخرین خط چاپ کنیم. با این حال، این کد همان‌طور که انتظار داریم کار می‌کند!

متد `push` یک کاراکتر واحد به‌عنوان پارامتر می‌گیرد و آن را به `String` اضافه می‌کند. list 8-17 حرف _l_ را با استفاده از متد `push` به `String` اضافه می‌کند.

<Listing number="8-17" caption="افزودن یک کاراکتر به مقدار `String` با استفاده از `push`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-17/src/main.rs:here}}
```

</Listing>

در نتیجه، `s` حاوی `lol` خواهد بود.

<!-- Old headings. Do not remove or links may break. -->

<a id="concatenation-with-the--operator-or-the-format-macro"></a>

<span id="concatenating-with--or-format"></span>
#### Concatenate کردن با `+` یا `format!`

اغلب، می‌خواهید دو string موجود را ترکیب کنید. یک راه برای انجام این کار استفاده از عملگر `+` است، همان‌طور که در list 8-18 نشان داده شده.

<Listing number="8-18" caption="استفاده از عملگر `+` برای ترکیب دو مقدار `String` به یک مقدار `String` جدید">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-18/src/main.rs:here}}
```

</Listing>

string `s3` حاوی `Hello, world!` خواهد بود. دلیل اینکه `s1` پس از addition دیگر معتبر نیست و دلیل اینکه ما از reference به `s2` استفاده کردیم به signature متدی که هنگام استفاده از عملگر `+` فراخوانی می‌شود برمی‌گردد. عملگر `+` از متد `add` استفاده می‌کند که signature آن چیزی شبیه این است:

```rust,ignore
fn add(self, s: &str) -> String {
```

در کتابخانهٔ استاندارد، `add` با استفاده از generics و associated types تعریف شده. اینجا، ما concrete types را جایگزین کرده‌ایم که همان چیزی است که هنگام فراخوانی این متد با مقادیر `String` اتفاق می‌افتد. در فصل ۱۰ دربارهٔ generics بحث خواهیم کرد. این signature سرنخ‌هایی را به ما می‌دهد که برای فهم بخش‌های tricky عملگر `+` نیاز داریم.

اول، `s2` دارای `&` است، به این معنی که ما reference string دوم را به string اول اضافه می‌کنیم. این به دلیل پارامتر `s` در تابع `add` است: ما فقط می‌توانیم یک string slice را به `String` اضافه کنیم؛ نمی‌توانیم دو مقدار `String` را با هم اضافه کنیم. اما صبر کنید—نوع `&s2` `&String` است، نه `&str`، همان‌طور که در دومین پارامتر `add` مشخص شده. پس چرا list 8-18 کامپایل می‌شود؟

دلیل اینکه می‌توانیم از `&s2` در فراخوانی `add` استفاده کنیم این است که کامپایلر می‌تواند آرگومان `&String` را به `&str` coerce کند. هنگامی که `add` را فراخوانی می‌کنیم، راست از deref coercion استفاده می‌کند که در اینجا `&s2` را به `&s2[..]` تبدیل می‌کند. در فصل ۱۵ دربارهٔ deref coercion بیشتر بحث خواهیم کرد. چون `add` ownership پارامتر `s` را نمی‌گیرد، `s2` پس از این عملیات همچنان `String` معتبری خواهد بود.

دوم، می‌بینیم در signature که `add` ownership `self` را می‌گیرد زیرا `self` `&` _ندارد_. این به این معنی است که `s1` در list 8-18 به فراخوانی `add` moved خواهد شد و پس از آن دیگر معتبر نخواهد بود. بنابراین، اگرچه `let s3 = s1 + &s2;` به نظر می‌رسد هر دو string را copy می‌کند و یکی جدید می‌سازد، این statement در واقع ownership `s1` را می‌گیرد، محتوای `s2` را append می‌کند و سپس ownership نتیجه را برمی‌گرداند. به عبارت دیگر، به نظر می‌رسد بسیاری از copyها انجام می‌شود، اما این‌طور نیست؛ پیاده‌سازی کارآمدتر از copying است.

اگر نیاز به concatenate کردن چند string داشته باشید، رفتار عملگر `+` ناخوشایند می‌شود:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-01-concat-multiple-strings/src/main.rs:here}}
```

در این نقطه، `s` برابر `tic-tac-toe` خواهد بود. با تمام کاراکترهای `+` و `"`، تشخیص آنچه در جریان است دشوار است. برای ترکیب stringها به شیوه‌های پیچیده‌تر، می‌توانیم به جای آن از ماکرو `format!` استفاده کنیم:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-02-format/src/main.rs:here}}
```

این کد نیز `s` را به `tic-tac-toe` تنظیم می‌کند. ماکرو `format!` مانند `println!` کار می‌کند، اما به جای چاپ خروجی روی صفحه، `String`ای را با محتوا برمی‌گرداند. نسخهٔ کد با استفاده از `format!` بسیار آسان‌تر خوانده می‌شود و کد تولیدشده توسط ماکرو `format!` از referenceها استفاده می‌کند بنابراین این فراخوانی ownership هیچ‌یک از پارامترهای خود را نمی‌گیرد.

<span id="indexing-into-strings"></span>
### Indexing در stringها

در بسیاری از زبان‌های برنامه‌نویسی دیگر، دسترسی به کاراکترهای منفرد در string با اشاره به آن‌ها از طریق index عملیاتی معتبر و رایج است. با این حال، اگر تلاش کنید با استفاده از syntax indexing به بخش‌هایی از `String` در راست دسترسی پیدا کنید، خطایی دریافت خواهید کرد. کد نامعتبر list 8-19 را در نظر بگیرید.

<Listing number="8-19" caption="تلاش برای استفاده از syntax indexing با `String`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-19/src/main.rs:here}}
```

</Listing>

این کد خطای زیر را تولید می‌کند:

```console
{{#include ../listings/ch08-common-collections/listing-08-19/output.txt}}
```

خطا داستان را می‌گوید: stringهای راست از indexing پشتیبانی نمی‌کنند. اما چرا نه؟ برای پاسخ به این سؤال، باید بحث کنیم راست چگونه stringها را در حافظه ذخیره می‌کند.

<span id="internal-representation"></span>
#### نمایش داخلی

`String` wrapperی حول `Vec<u8>` است. بیایید به برخی از example stringهای UTF-8 encoded درست ما از list 8-14 نگاه کنیم. اول، این یکی:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:spanish}}
```

در این مورد، `len` برابر `4` خواهد بود، به این معنی که vector ذخیره‌کنندهٔ string `"Hola"` 4 byte طول دارد. هر یک از این حروف هنگام encode در UTF-8 1 byte می‌گیرد. خط بعدی، با این حال، ممکن است شما را شگفت‌زده کند (توجه کنید این string با حرف بزرگ Cyrillic _Ze_ شروع می‌شود، نه عدد ۳):

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:russian}}
```

اگر از شما پرسیده می‌شد string چقدر طول دارد، ممکن است ۱۲ بگویید. در واقع، پاسخ راست ۲۴ است: آن تعداد byteای است که برای encode کردن “Здравствуйте” در UTF-8 نیاز است، زیرا هر Unicode scalar value در آن string 2 byte ذخیره‌سازی می‌گیرد. بنابراین، index به byteهای string همیشه با Unicode scalar value معتبر مرتبط نخواهد بود. برای نشان دادن، این کد نامعتبر راست را در نظر بگیرید:

```rust,ignore,does_not_compile
let hello = "Здравствуйте";
let answer = &hello[0];
```

شما از قبل می‌دانید `answer` برابر `З`، اولین حرف، نخواهد بود. هنگام encode در UTF-8، اولین byte `З` برابر `208` و دومی `151` است، بنابراین به نظر می‌رسد `answer` در واقع باید `208` باشد، اما `208` به‌تنهایی کاراکتر معتبری نیست. برگرداندن `208` احتمالاً آن چیزی نیست که کاربر وقتی اولین حرف این string را درخواست می‌کند می‌خواهد؛ با این حال، آن تنها داده‌ای است که راست در byte index 0 دارد. کاربران عموماً نمی‌خواهند مقدار byte برگردانده شود، حتی اگر string تنها حروف لاتین داشته باشد: اگر `&"hi"[0]` کد معتبری بود که مقدار byte را برمی‌گرداند، `104` را برمی‌گرداند، نه `h`.

پاسخ بنابراین این است که برای جلوگیری از برگرداندن مقدار غیرمنتظره و ایجاد bugهایی که ممکن است بلافاصله کشف نشوند، راست این کد را اصلاً کامپایل نمی‌کند و اشتباه‌فهمی‌ها را در اوایل فرآیند توسعه جلوگیری می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="bytes-and-scalar-values-and-grapheme-clusters-oh-my"></a>

<span id="bytes-scalar-values-and-grapheme-clusters"></span>
#### Byteها، Scalar Valueها و Grapheme Clusterها

نکتهٔ دیگر دربارهٔ UTF-8 این است که در واقع سه راه مرتبط برای نگاه کردن به stringها از منظر راست وجود دارد: به‌عنوان byteها، scalar valueها و grapheme clusterها (نزدیک‌ترین چیز به آنچه _حرف_ می‌نامیم).

اگر به کلمهٔ Hindi “नमस्ते” نوشته‌شده به script Devanagari نگاه کنیم، به‌عنوان vectorی از مقادیر `u8` ذخیره می‌شود که به این شکل است:

```text
[224, 164, 168, 224, 164, 174, 224, 164, 184, 224, 165, 141, 224, 164, 164,
224, 165, 135]
```

آن ۱۸ byte است و نحوهٔ ذخیرهٔ نهایی این داده توسط کامپیوترهاست. اگر آن‌ها را به‌عنوان Unicode scalar valueها نگاه کنیم، که آنچه نوع `char` راست است، آن byteها به این شکل هستند:

```text
['न', 'म', 'स', '्', 'त', 'े']
```

در اینجا شش مقدار `char` وجود دارد، اما چهارمی و ششمی حروف نیستند: آن‌ها diacritic هستند که به‌تنهایی معنی ندارند. در نهایت، اگر آن‌ها را به‌عنوان grapheme clusterها نگاه کنیم، آنچه یک شخص چهار حرف تشکیل‌دهندهٔ کلمهٔ Hindi می‌نامد به دست می‌آوریم:

```text
["न", "म", "स्", "ते"]
```

راست راه‌های متفاوتی برای تفسیر دادهٔ خام string که کامپیوترها ذخیره می‌کنند فراهم می‌کند تا هر برنامه بتواند تفسیری را که نیاز دارد انتخاب کند، بدون توجه به زبان انسانی داده.

دلیل نهایی اینکه راست به ما اجازه نمی‌دهد در `String` index کنیم تا کاراکتر بگیریم این است که عملیات indexing انتظار می‌رود همیشه زمان ثابت (O(1)) بگیرد. اما تضمین آن عملکرد با `String` ممکن نیست، زیرا راست باید محتوا را از ابتدا تا index طی کند تا تعیین کند چند کاراکتر معتبر وجود داشت.

<span id="slicing-strings"></span>
### برش دادن stringها

Indexing در string اغلب ایدهٔ بدی است زیرا روشن نیست نوع برگشتی عملیات string-indexing چه باید باشد: مقدار byte، کاراکتر، grapheme cluster یا string slice. اگر واقعاً نیاز به استفاده از indexها برای ایجاد string slice دارید، بنابراین راست از شما می‌خواهد دقیق‌تر باشید.

به جای indexing با استفاده از `[]` با یک عدد واحد، می‌توانید از `[]` با یک range استفاده کنید تا string sliceای حاوی byteهای خاص ایجاد کنید:

```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```

در اینجا، `s` `&str`ای خواهد بود که حاوی ۴ byte اول string است. پیش‌تر ذکر کردیم که هر یک از این کاراکترها ۲ byte بود، به این معنی که `s` برابر `Зд` خواهد بود.

اگر تلاش می‌کردیم تنها بخشی از byteهای یک کاراکتر را با چیزی مانند `&hello[0..1]` برش دهیم، راست در runtime panic می‌کرد درست مانند وقتی index نامعتبری در vector دسترسی یابد:

```console
{{#include ../listings/ch08-common-collections/output-only-01-not-char-boundary/output.txt}}
```

باید هنگام ایجاد string slice با rangeها مراقب باشید، زیرا این کار می‌تواند برنامهٔ شما را crash کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="methods-for-iterating-over-strings"></a>

<span id="iterating-over-strings"></span>
### پیمایش روی stringها

بهترین راه برای عمل کردن روی بخش‌های stringها این است که صریح باشید دربارهٔ اینکه آیا characters یا byteها می‌خواهید. برای Unicode scalar valueهای منفرد، از متد `chars` استفاده کنید. فراخوانی `chars` روی “Зд” دو مقدار از نوع `char` جدا و برمی‌گرداند و می‌توانید روی نتیجه پیمایش کنید تا به هر عنصر دسترسی پیدا کنید:

```rust
for c in "Зд".chars() {
    println!("{c}");
}
```

این کد موارد زیر را چاپ می‌کند:

```text
З
д
```

به‌طور جایگزین، متد `bytes` هر byte خام را برمی‌گرداند که ممکن است برای domain شما مناسب باشد:

```rust
for b in "Зд".bytes() {
    println!("{b}");
}
```

این کد ۴ byteای را که این string را تشکیل می‌دهند چاپ می‌کند:

```text
208
151
208
180
```

اما به یاد داشته باشید که Unicode scalar valueهای معتبر ممکن است از بیش از ۱ byte تشکیل شوند.

گرفتن grapheme clusterها از stringها، مانند script Devanagari، پیچیده است، بنابراین این عملکرد توسط کتابخانهٔ استاندارد فراهم نمی‌شود. crateهایی در [crates.io](https://crates.io/)<!-- ignore --> در دسترس هستند اگر این عملکرد را نیاز دارید.

<!-- Old headings. Do not remove or links may break. -->

<a id="strings-are-not-so-simple"></a>

<span id="handling-the-complexities-of-strings"></span>
### مدیریت پیچیدگی‌های stringها

به‌طور خلاصه، stringها پیچیده‌اند. زبان‌های برنامه‌نویسی مختلف انتخاب‌های متفاوتی دربارهٔ نحوهٔ ارائهٔ این پیچیدگی به برنامه‌نویس می‌کنند. راست انتخاب کرده که مدیریت صحیح دادهٔ `String` را رفتار پیش‌فرض برای تمام برنامه‌های راست قرار دهد، که به این معنی است برنامه‌نویسان باید پیش از هر چیز بیشتر دربارهٔ مدیریت دادهٔ UTF-8 فکر کنند. این trade-off پیچیدگی بیشتر stringها را نسبت به آنچه در زبان‌های برنامه‌نویسی دیگر آشکار است exposed می‌کند، اما از شما در برابر مدیریت خطاهای مرتبط با کاراکترهای non-ASCII در مراحل بعدی چرخهٔ توسعه جلوگیری می‌کند.

خبر خوب این است که کتابخانهٔ استاندارد عملکرد بسیاری روی انواع `String` و `&str` برای کمک به مدیریت صحیح این وضعیت‌های پیچیده فراهم می‌کند. حتماً مستندات را برای متدهای مفید مانند `contains` برای جستجو در string و `replace` برای جایگزینی بخش‌های string با string دیگر بررسی کنید.

بیایید به چیزی کمی کمتر پیچیده برویم: hash mapها!
