<span id="the-slice-type"></span>
## نوع Slice

_Sliceها_ به شما امکان می‌دهند به دنبالهٔ contiguous عناصر در یک [کالکشن](ch08-00-common-collections.md)<!-- ignore --> reference بدهید. یک slice نوعی reference است، بنابراین مالکیت ندارد.

در اینجا یک مسئلهٔ برنامه‌نویسی کوچک: تابعی بنویسید که رشته‌ای از واژه‌های جداشده با فاصله بگیرد و اولین واژه‌ای را که در آن رشته می‌یابد برگرداند. اگر تابع فاصله‌ای در رشته نیابد، کل رشته یک واژه است، بنابراین کل رشته باید برگردانده شود.

> نکته: برای اهداف معرفی sliceها، در این بخش فرض می‌کنیم فقط ASCII. بحث کامل‌تر مدیریت UTF-8 در بخش [«ذخیرهٔ متن UTF-8 Encoded با رشته‌ها»][strings]<!-- ignore --> در فصل ۸ است.

بیایید بررسی کنیم چگونه signature این تابع را بدون استفاده sliceها می‌نوشتیم، تا مشکلی که sliceها حل می‌کنند را بفهمیم:

```rust,ignore
fn first_word(s: &String) -> ?
```

تابع `first_word` پارامتری از نوع `&String` دارد. مالکیت نیاز نداریم، بنابراین این خوب است. (در راست idiomatic، توابع مالکیت آرگومان‌های خود را نمی‌گیرند مگر اینکه نیاز داشته باشند و دلایل آن هنگام ادامهٔ کار روشن خواهد شد.) اما چه چیزی باید برگردانیم؟ واقعاً راهی برای صحبت دربارهٔ *بخشی* از رشته نداریم. با این حال، می‌توانیم index پایان واژه، مشخص‌شده با فاصله، را برگردانیم. بیایید این را امتحان کنیم، همان‌طور که در list 4-7 نشان داده شده.

<Listing number="4-7" file-name="src/main.rs" caption="تابع `first_word` که مقدار byte index را در پارامتر `String` برمی‌گرداند">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

</Listing>

از آنجا که باید `String` را عنصر به عنصر طی کنیم و بررسی کنیم که آیا مقداری فاصله است، `String` خود را به array بایت‌ها با استفاده متد `as_bytes` تبدیل می‌کنیم.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

سپس با استفاده متد `iter` iterator روی array بایت‌ها ایجاد می‌کنیم:

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

ما در [فصل ۱۳][ch13]<!-- ignore --> iteratorها را با جزئیات بیشتری بررسی خواهیم کرد. فعلاً بدانید که `iter` متدی است که هر عنصر را در کالکشن برمی‌گرداند و `enumerate` نتیجهٔ `iter` را wrap می‌کند و هر عنصر را به‌عنوان بخشی از tuple برمی‌گرداند. اولین عنصر tuple برگردانده‌شده از `enumerate` index است و دومین عنصر reference به عنصر است. این کمی راحت‌تر از محاسبهٔ index خودمان است.

از آنجا که متد `enumerate` tuple برمی‌گرداند، می‌توانیم از patternها برای destructure کردن آن tuple استفاده کنیم. ما در [فصل ۶][ch6]<!-- ignore --> patternها را بیشتر بررسی خواهیم کرد. در حلقهٔ `for`، patternی مشخص می‌کنیم که `i` برای index در tuple و `&item` برای بایت واحد در tuple دارد. از آنجا که `.iter().enumerate()` reference به عنصر را می‌دهد، در pattern از `&` استفاده می‌کنیم.

درون حلقهٔ `for`، بایتی که space را نمایندگی می‌کند را با استفاده syntax byte literal جستجو می‌کنیم. اگر space بیابیم، position را برمی‌گردانیم. در غیر این صورت، طول رشته را با `s.len()` برمی‌گردانیم.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

اکنون راهی برای یافتن index پایان اولین واژه در رشته داریم، اما مشکلی وجود دارد. ما `usize` را به‌تنهایی برمی‌گردانیم، اما این تنها در زمینهٔ `&String` عدد معناداری است. به عبارت دیگر، از آنجا که مقدار جداگانه‌ای از `String` است، تضمینی نیست که در آینده همچنان معتبر باشد. برنامهٔ list 4-8 را در نظر بگیرید که از تابع `first_word` در list 4-7 استفاده می‌کند.

<Listing number="4-8" file-name="src/main.rs" caption="ذخیرهٔ نتیجهٔ فراخوانی تابع `first_word` و سپس تغییر محتوای `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-08/src/main.rs:here}}
```

</Listing>

این برنامه بدون هیچ خطایی کامپایل می‌شود و اگر پس از فراخوانی `s.clear()` از `word` استفاده می‌کردیم نیز همین‌طور. از آنجا که `word` اصلاً به state `s` متصل نیست، `word` همچنان مقدار `5` را دارد. می‌توانستیم آن مقدار `5` را با متغیر `s` استفاده کنیم تا اولین واژه را بیرون بکشیم، اما این یک باگ می‌بود زیرا محتوای `s` پس از ذخیرهٔ `5` در `word` تغییر کرده است.

نگران بودن دربارهٔ اینکه index در `word` از داده در `s` عقب بیفتد tedious و مستعد خطا است! مدیریت این indexها حتی شکننده‌تر می‌شود اگر تابع `second_word` بنویسیم. signature آن باید به این شکل باشد:

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

اکنون در حال پیگیری index شروع _و_ پایان هستیم و حتی مقادیر بیشتری داریم که از داده در state خاصی محاسبه شده‌اند اما اصلاً به آن state متصل نیستند. سه متغیر نامرتبط در گردش داریم که باید همگام نگه داشته شوند.

خوشبختانه، راست راه‌حلی برای این مشکل دارد: string sliceها.

<span id="string-slices"></span>
### String Sliceها

یک _string slice_ reference به دنبالهٔ contiguous عناصر `String` است و به این شکل به نظر می‌رسد:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-17-slice/src/main.rs:here}}
```

به جای reference به کل `String`، `hello` reference به بخشی از `String` است که در بخش اضافی `[0..5]` مشخص شده. ما sliceها را با استفاده range درون square bracketها با مشخص کردن `[starting_index..ending_index]` می‌سازیم که _`starting_index`_ اولین position در slice است و _`ending_index`_ یکی بیشتر از آخرین position در slice است. درون، فرمت دادهٔ slice position شروع و طول slice را ذخیره می‌کند که برابر _`ending_index`_ منهای _`starting_index`_ است. بنابراین، در مورد `let world = &s[6..11];`، `world` sliceای خواهد بود که pointer به بایت در index 6 `s` با مقدار طول `5` دارد.

شکل 4-7 این را در نمودار نشان می‌دهد.

<img alt="Three tables: a table representing the stack data of s, which points to the byte at index 0 in a table of the string data &quot;hello world&quot; on the heap. The third table represents the stack data of the slice world, which has a length value of 5 and points to byte 6 of the heap data table." src="img/trpl04-07.svg" class="center" style="width: 50%;" />

<span class="caption">شکل 4-7: string slice که به بخشی از `String` اشاره می‌کند</span>

با syntax range `..` راست، اگر می‌خواهید از index 0 شروع کنید، می‌توانید مقدار پیش از دو period را حذف کنید. به عبارت دیگر، این‌ها برابرند:

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

به همین ترتیب، اگر slice آخرین بایت `String` را شامل می‌شود، می‌توانید عدد انتهایی را حذف کنید. یعنی این‌ها برابرند:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

می‌توانید هر دو مقدار را نیز حذف کنید تا slice کل رشته را بگیرید. بنابراین این‌ها برابرند:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> نکته: indexهای range string slice باید در مرزهای معتبر کاراکتر UTF-8 رخ دهند. اگر تلاش کنید string slice در میانهٔ کاراکتر multibyte ایجاد کنید، برنامهٔ شما با خطا خارج می‌شود.

با تمام این اطلاعات در ذهن، بیایید `first_word` را دوباره بنویسیم تا slice برگرداند. نوعی که «string slice» را نشان می‌دهد به‌صورت `&str` نوشته می‌شود:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

</Listing>

index پایان واژه را به همان شیوه‌ای که در list 4-7 انجام دادیم می‌گیریم، با جستجوی اولین اتفاق space. وقتی space می‌یابیم، string slice با استفاده شروع رشته و index space به‌عنوان indexهای شروع و پایان برمی‌گردانیم.

اکنون وقتی `first_word` را فراخوانی می‌کنیم، مقدار واحدی برمی‌گردانیم که به دادهٔ زیرین متصل است. مقدار از reference به نقطهٔ شروع slice و تعداد عناصر در slice تشکیل شده است.

برگرداندن slice همچنین برای تابع `second_word` کار می‌کرد:

```rust,ignore
fn second_word(s: &String) -> &str {
```

اکنون API سرراستی داریم که به‌مراتب سخت‌تر است خراب شود زیرا کامپایلر تضمین می‌کند referenceها به `String` معتبر بمانند. باگ در برنامهٔ list 4-8 را به یاد دارید، وقتی index پایان اولین واژه را گرفتیم اما سپس رشته را پاک کردیم تا index ما نامعتبر شود؟ آن کد از نظر منطقی نادرست بود اما خطای فوری نشان نمی‌داد. مشکلات بعداً نمایان می‌شدند اگر به تلاش برای استفاده index اولین واژه با رشتهٔ خالی‌شده ادامه می‌دادیم. sliceها این باگ را غیرممکن می‌کنند و به ما بسیار زودتر اطلاع می‌دهند که مشکلی در کد ما وجود دارد. استفاده نسخهٔ slice `first_word` خطای زمان کامپایل پرتاب می‌کند:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/src/main.rs:here}}
```

</Listing>

در اینجا خطای کامپایلر:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

به یاد دارید از قوانین قرض‌گیری که اگر immutable reference به چیزی دارید، نمی‌توانید mutable reference نیز بگیرید. از آنجا که `clear` باید `String` را truncate کند، باید mutable reference بگیرد. `println!` پس از فراخوانی `clear` از reference در `word` استفاده می‌کند، بنابراین immutable reference باید همچنان در آن نقطه فعال باشد. راست mutable reference در `clear` و immutable reference در `word` را از همزمان وجود داشتن بازمی‌دارد و کامپایل شکست می‌خورد. نه تنها راست API ما را آسان‌تر برای استفاده کرده، بلکه کل کلاسی از خطاها را در زمان کامپایل حذف کرده است!

<!-- Old headings. Do not remove or links may break. -->

<a id="string-literals-are-slices"></a>

<span id="string-literals-as-slices"></span>
#### String Literalها به‌عنوان Sliceها

به یاد دارید گفتیم string literalها داخل باینری ذخیره می‌شوند. اکنون که sliceها را می‌دانیم، می‌توانیم string literalها را به‌درستی بفهمیم:

```rust
let s = "Hello, world!";
```

نوع `s` در اینجا `&str` است: sliceای که به آن نقطهٔ خاص باینری اشاره می‌کند. این همچنین است که چرا string literalها تغییرناپذیرند؛ `&str` immutable reference است.

<span id="string-slices-as-parameters"></span>
#### String Sliceها به‌عنوان پارامترها

دانستن اینکه می‌توانید sliceهای literalها و مقادیر `String` بگیرید ما را به یک بهبود دیگر در `first_word` می‌رساند و آن signature آن است:

```rust,ignore
fn first_word(s: &String) -> &str {
```

راستیٔ باتجربه‌تر به جای آن signature نشان‌داده‌شده در list 4-9 را می‌نویسد زیرا به ما امکان می‌دهد همان تابع را هم روی مقادیر `&String` و هم `&str` استفاده کنیم.

<Listing number="4-9" caption="بهبود تابع `first_word` با استفاده string slice برای نوع پارامتر `s`">

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

</Listing>

اگر string slice دارید، می‌توانید آن را مستقیماً پاس دهید. اگر `String` دارید، می‌توانید slice `String` یا reference به `String` پاس دهید. این انعطاف‌پذیری از deref coercions بهره می‌برد که در بخش [«استفاده Deref Coercions در توابع و متدها»][deref-coercions]<!-- ignore --> در فصل ۱۵ پوشش خواهیم داد.

تعریف تابع برای گرفتن string slice به جای reference به `String` API ما را کلی‌تر و مفیدتر می‌کند بدون از دست دادن هیچ عملکردی:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

</Listing>

<span id="other-slices"></span>
### Sliceهای دیگر

String sliceها، همان‌طور که ممکن است حدس بزنید، خاص رشته‌ها هستند. اما نوع slice کلی‌تری نیز وجود دارد. این array را در نظر بگیرید:

```rust
let a = [1, 2, 3, 4, 5];
```

همان‌طور که ممکن است بخواهیم به بخشی از رشته اشاره کنیم، ممکن است بخواهیم به بخشی از array اشاره کنیم. ما این کار را به این شکل انجام می‌دهیم:

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

این slice نوع `&[i32]` دارد. همان‌طور که string sliceها کار می‌کنند کار می‌کند، با ذخیرهٔ reference به اولین عنصر و طول. این نوع slice را برای انواع کالکشن‌های دیگر استفاده خواهید کرد. ما این کالکشن‌ها را با جزئیات بررسی خواهیم کرد وقتی در فصل ۸ دربارهٔ vectorها صحبت می‌کنیم.

<span id="summary"></span>
## خلاصه

مفاهیم مالکیت، قرض‌گیری و sliceها امنیت حافظه را در برنامه‌های راست در زمان کامپایل تضمین می‌کنند. زبان راست به شما کنترل بر استفاده حافظهٔ خود را به همان شیوهٔ دیگر زبان‌های برنامه‌نویسی سیستمی می‌دهد. اما داشتن مالک داده که به‌طور خودکار داده را وقتی مالک از scope خارج می‌شود پاکسازی می‌کند به این معنی است که نیازی ندارید کد اضافی برای به دست آوردن این کنترل بنویسید و دیباگ کنید.

مالکیت بر نحوهٔ کار بسیاری از بخش‌های دیگر راست تأثیر می‌گذارد، بنابراین ما در سراسر بقیهٔ کتاب این مفاهیم را بیشتر بررسی خواهیم کرد. بیایید به فصل ۵ برویم و نگاه کنیم به گروه‌بندی بخش‌های داده در `struct`.

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#patterns-that-bind-to-values
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[deref-coercions]: ch15-02-deref.html#using-deref-coercions-in-functions-and-methods