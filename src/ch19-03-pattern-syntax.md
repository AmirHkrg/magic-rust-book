<span id="pattern-syntax"></span>
## نحو پترن‌ها

در این بخش، همهٔ نحوهٔ نوشتاری که در پترن‌ها معتبر است را گردآوری
می‌کنیم و بحث می‌کنیم که چرا و چه زمانی ممکن است بخواهید از هر کدام
استفاده کنید.

<span id="matching-literals"></span>
### تطبیق با لیترال‌ها

همان‌طور که در فصل ۶ دیدید، می‌توانید پترن‌ها را مستقیماً با
لیترال‌ها تطبیق دهید. کد زیر چند مثال ارائه می‌دهد:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-01-literals/src/main.rs:here}}
```

این کد `one` را چاپ می‌کند زیرا مقدار `x` برابر `1` است. این نحو
وقتی مفید است که بخواهید کدتان در صورت دریافت یک مقدار concrete خاص
کاری انجام دهد.

<span id="matching-named-variables"></span>
### تطبیق با متغیرهای نام‌دار

متغیرهای نام‌دار پترن‌های غیرقابل ردی هستند که با هر مقداری تطبیق
دارند و ما بارها در این کتاب از آن‌ها استفاده کرده‌ایم. با این حال،
وقتی از متغیرهای نام‌دار در عبارت‌های `match`، `if let` یا `while let`
استفاده می‌کنید یک پیچیدگی وجود دارد. از آنجا که هر یک از این
constructها یک scope جدید شروع می‌کند، متغیرهایی که به‌عنوان بخشی از
یک پترن درون این عبارت‌ها اعلان می‌شوند متغیرهایی با همان نام در
بیرون این constructs را shadow خواهند کرد، همان‌طور که در مورد همهٔ
متغیرها صادق است. در Listing 19-11، ما متغیری به نام `x` با مقدار
`Some(5)` و متغیری به نام `y` با مقدار `10` اعلان می‌کنیم. سپس یک
عبارت `match` روی مقدار `x` می‌سازیم. به پترن‌ها در شاخه‌های match و
`println!` در انتها نگاه کنید و پیش از اجرای این کد یا خواندن بیشتر
تلاش کنید حدس بزنید این کد چه چیزی چاپ خواهد کرد.

<Listing number="19-11" file-name="src/main.rs" caption="A `match` expression with an arm that introduces a new variable which shadows an existing variable `y`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-11/src/main.rs:here}}
```

</Listing>

بیایید مرور کنیم وقتی عبارت `match` اجرا می‌شود چه اتفاقی می‌افتد.
پترن در اولین شاخهٔ match با مقدار تعریف‌شدهٔ `x` تطبیق ندارد، پس کد
ادامه می‌یابد.

پترن در دومین شاخهٔ match یک متغیر جدید به نام `y` معرفی می‌کند که
با هر مقداری درون یک مقدار `Some` تطبیق دارد. از آنجا که ما در یک
scope جدید درون عبارت `match` هستیم، این یک متغیر `y` جدید است، نه `y`ای
که در ابتدا با مقدار `10` اعلان کردیم. این binding جدید `y` با هر
مقداری درون `Some` تطبیق دارد، که همان چیزی است که در `x` داریم.
بنابراین این `y` جدید به مقدار داخلی `Some` در `x` bind می‌شود. آن
مقدار `5` است، پس عبارت آن شاخه اجرا می‌شود و `Matched, y = 5` را
چاپ می‌کند.

اگر `x` به جای `Some(5)` یک مقدار `None` بود، پترن‌های دو شاخهٔ اول
تطبیق نمی‌داشتند، پس مقدار با underscore تطبیق می‌یافت. ما متغیر `x`
را در پترن شاخهٔ underscore معرفی نکردیم، پس `x` در عبارت هنوز `x`
بیرونی است که shadow نشده است. در این حالت فرضی، `match` مقدار
`Default case, x = None` را چاپ می‌کرد.

وقتی عبارت `match` تمام می‌شود، scope آن به پایان می‌رسد و همراه آن
scope `y` داخلی نیز. آخرین `println!` مقدار
`at the end: x = Some(5), y = 10` را تولید می‌کند.

برای ساختن یک عبارت `match` که مقادیر `x` و `y` بیرونی را با هم
مقایسه کند، به جای معرفی متغیری جدید که متغیر موجود `y` را shadow
کند، باید به جای آن از یک شرط match guard استفاده کنیم. ما در بخش
[«افزودن شرط‌ها با Match Guardها»](#adding-conditionals-with-match-guards)<!-- ignore --> دربارهٔ match guardها صحبت خواهیم کرد.

<!-- Old headings. Do not remove or links may break. -->
<a id="multiple-patterns"></a>

<span id="matching-multiple-patterns"></span>
### تطبیق با چند پترن

در عبارت‌های `match`، می‌توانید با استفاده از نحو `|` چند پترن را
تطبیق دهید که عملگر _یا_ (or) پترن است. برای مثال، در کد زیر، ما
مقدار `x` را با شاخه‌های match تطبیق می‌دهیم که اولین آن‌ها یک گزینهٔ
_یا_ دارد، به این معنا که اگر مقدار `x` با هر یک از مقادیر آن شاخه
تطبیق داشته باشد، کد آن شاخه اجرا خواهد شد:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-02-multiple-patterns/src/main.rs:here}}
```

این کد `one or two` را چاپ می‌کند.

<span id="matching-ranges-of-values-with-"></span>
### تطبیق با بازه‌هایی از مقادیر با `..=`

نحو `..=` به ما اجازه می‌دهد با یک بازهٔ inclusive از مقادیر تطبیق
دهیم. در کد زیر، وقتی یک پترن با هر یک از مقادیر درون بازهٔ
داده‌شده تطبیق داشته باشد، آن شاخه اجرا می‌شود:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-03-ranges/src/main.rs:here}}
```

اگر `x` برابر `1`، `2`، `3`، `4` یا `5` باشد، اولین شاخه تطبیق
خواهد داشت. این نحو برای چند مقدار match راحت‌تر از استفاده از عملگر
`|` برای بیان همان ایده است؛ اگر از `|` استفاده می‌کردیم، باید
`1 | 2 | 3 | 4 | 5` را مشخص می‌کردیم. مشخص کردن یک بازه بسیار
کوتاه‌تر است، به‌خصوص اگر بخواهیم، مثلاً، با هر عددی بین 1 و 1,000
تطبیق دهیم!

کامپایلر در زمان کامپایل بررسی می‌کند که بازه خالی نباشد، و از آنجا
که تنها انواعی که راست می‌تواند بگوید بازهٔ آن‌ها خالی هست یا نه
`char` و مقادیر عددی هستند، بازه‌ها فقط با مقادیر عددی یا `char`
مجازند.

در اینجا مثالی با استفاده از بازه‌هایی از مقادیر `char` آمده است:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-04-ranges-of-char/src/main.rs:here}}
```

راست می‌تواند بگوید `'c'` در بازهٔ اولین پترن است و `early ASCII letter` را چاپ می‌کند.

<span id="destructuring-to-break-apart-values"></span>
### تجزیه برای شکستن مقادیر به بخش‌ها

همچنین می‌توانیم از پترن‌ها برای تجزیهٔ structها، enumها و tupleها
استفاده کنیم تا از بخش‌های مختلف این مقادیر استفاده کنیم. بیایید هر
مقدار را مرور کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs"></a>

<span id="structs"></span>
#### Structها

Listing 19-12 یک struct `Point` با دو field به نام‌های `x` و `y` را
نشان می‌دهد که می‌توانیم با استفاده از یک پترن همراه با statement
`let` آن را تجزیه کنیم.

<Listing number="19-12" file-name="src/main.rs" caption="Destructuring a struct’s fields into separate variables">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-12/src/main.rs}}
```

</Listing>

این کد متغیرهای `a` و `b` را ایجاد می‌کند که با مقادیر fieldهای `x`
و `y` struct `p` تطبیق دارند. این مثال نشان می‌دهد که نام متغیرها در
پترن لازم نیست با نام fieldهای struct مطابقت داشته باشد. با این حال،
مطابقت دادن نام متغیرها با نام fieldها برای به خاطر سپردن اینکه کدام
متغیرها از کدام fieldها آمده‌اند رایج است. به دلیل این استفادهٔ رایج،
و از آنجا که نوشتن `let Point { x: x, y: y } = p;` شامل تکرار زیادی
است، راست یک shorthand برای پترن‌هایی که با fieldهای struct تطبیق دارند
دارد: شما فقط باید نام field struct را فهرست کنید و متغیرهای
ایجادشده از پترن همان نام‌ها را خواهند داشت. Listing 19-13 به همان
شکل کد Listing 19-12 رفتار می‌کند، اما متغیرهای ایجادشده در پترن
`let` به جای `a` و `b`، `x` و `y` هستند.

<Listing number="19-13" file-name="src/main.rs" caption="Destructuring struct fields using struct field shorthand">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-13/src/main.rs}}
```

</Listing>

این کد متغیرهای `x` و `y` را ایجاد می‌کند که با fieldهای `x` و `y`
متغیر `p` تطبیق دارند. نتیجه این است که متغیرهای `x` و `y` حاوی
مقادیر struct `p` هستند.

ما همچنین می‌توانیم با لیترال‌ها به‌عنوان بخشی از پترن struct تجزیه
کنیم به جای ایجاد متغیر برای همهٔ fieldها. انجام این کار به ما اجازه
می‌دهد برخی fieldها را برای مقادیر خاص آزمایش کنیم در حالی که
متغیرهایی برای تجزیهٔ دیگر fieldها ایجاد می‌کنیم.

در Listing 19-14، یک عبارت `match` داریم که مقادیر `Point` را به سه
مورد جدا می‌کند: نقاطی که مستقیماً روی محور `x` قرار دارند (که وقتی
`y = 0` صادق است)، روی محور `y` (`x = 0`)، یا روی هیچ‌کدام از محورها.

<Listing number="19-14" file-name="src/main.rs" caption="Destructuring and matching literal values in one pattern">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-14/src/main.rs:here}}
```

</Listing>

اولین شاخه با مشخص کردن اینکه field `y` در صورتی تطبیق دارد که
مقدارش با لیترال `0` تطبیق داشته باشد، با هر نقطه‌ای که روی محور `x`
قرار دارد تطبیق خواهد داشت. پترن همچنان یک متغیر `x` ایجاد می‌کند
که می‌توانیم در کد این شاخه استفاده کنیم.

به‌طور مشابه، دومین شاخه با مشخص کردن اینکه field `x` در صورتی
تطبیق دارد که مقدارش `0` باشد و ایجاد یک متغیر `y` برای مقدار field
`y`، با هر نقطه‌ای روی محور `y` تطبیق دارد. سومین شاخه هیچ لیترالی
مشخص نمی‌کند، پس با هر `Point` دیگری تطبیق دارد و برای هر دو field
`x` و `y` متغیر ایجاد می‌کند.

در این مثال، مقدار `p` به دلیل اینکه `x` حاوی `0` است با دومین
شاخه تطبیق دارد، پس این کد `On the y axis at 7` را چاپ خواهد کرد.

به یاد داشته باشید که یک عبارت `match` پس از پیدا کردن اولین پترن
تطبیق‌یافته بررسی شاخه‌ها را متوقف می‌کند، بنابراین حتی اگر
`Point { x: 0, y: 0 }` روی محور `x` و محور `y` باشد، این کد فقط
`On the x axis at 0` را چاپ خواهد کرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-enums"></a>

<span id="enums"></span>
#### Enumها

ما در این کتاب enumها را تجزیه کرده‌ایم (برای مثال، Listing 6-5 در
فصل ۶)، اما هنوز به‌طور صریح بحث نکرده‌ایم که پترن تجزیهٔ یک enum
متناسب با روشی است که دادهٔ ذخیره‌شده درون enum تعریف شده است.
به‌عنوان مثال، در Listing 19-15، ما از enum `Message` در Listing 6-2
استفاده می‌کنیم و یک `match` با پترن‌هایی می‌نویسیم که هر مقدار
داخلی را تجزیه خواهند کرد.

<Listing number="19-15" file-name="src/main.rs" caption="Destructuring enum variants that hold different kinds of values">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-15/src/main.rs}}
```

</Listing>

این کد `Change color to red 0, green 160, and blue 255` را چاپ خواهد
کرد. مقدار `msg` را تغییر دهید تا کد دیگر شاخه‌ها را در حال اجرا
ببینید.

برای variantهای enum بدون هیچ داده‌ای، مانند `Message::Quit`،
نمی‌توانیم مقدار را بیشتر از این تجزیه کنیم. ما فقط می‌توانیم با
مقدار لیترال `Message::Quit` تطبیق دهیم، و هیچ متغیری در آن پترن
نیست.

برای variantهای enum شبیه struct، مانند `Message::Move`، می‌توانیم از
پترنی مشابه پترنی که برای تطبیق با structها مشخص می‌کنیم استفاده
کنیم. پس از نام variant، آکولاد می‌گذاریم و سپس fieldها را همراه با
متغیرها فهرست می‌کنیم تا بخش‌ها را از هم جدا کنیم و در کد این شاخه
استفاده کنیم. در اینجا از فرم shorthand استفاده می‌کنیم همان‌طور که
در Listing 19-13 کردیم.

برای variantهای enum شبیه tuple، مانند `Message::Write` که یک tuple
با یک عنصر در خود دارد و `Message::ChangeColor` که یک tuple با سه
عنصر در خود دارد، پترن مشابه پترنی است که برای تطبیق با tupleها مشخص
می‌کنیم. تعداد متغیرها در پترن باید با تعداد عناصر variantی که با آن
تطبیق می‌دهیم مطابقت داشته باشد.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-nested-structs-and-enums"></a>

<span id="nested-structs-and-enums"></span>
#### Structها و Enumهای تو در تو

تاکنون، همهٔ مثال‌های ما structها یا enumها را یک سطح در عمق تطبیق
می‌دادند، اما تطبیق می‌تواند روی آیتم‌های تو در تو نیز کار کند! برای
مثال، می‌توانیم کد Listing 19-15 را refactor کنیم تا از رنگ‌های RGB و
HSV در پیام `ChangeColor` پشتیبانی کند، همان‌طور که در Listing 19-16
نشان داده شده.

<Listing number="19-16" caption="Matching on nested enums">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-16/src/main.rs}}
```

</Listing>

پترن اولین شاخه در عبارت `match` با یک variant enum
`Message::ChangeColor` که حاوی یک variant `Color::Rgb` است تطبیق دارد؛
سپس پترن به سه مقدار داخلی `i32` bind می‌شود. پترن دومین شاخه نیز با
یک variant enum `Message::ChangeColor` تطبیق دارد، اما enum داخلی به
جای آن با `Color::Hsv` تطبیق دارد. ما می‌توانیم این شرط‌های پیچیده را
در یک عبارت `match` مشخص کنیم، حتی اگر دو enum درگیر باشند.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs-and-tuples"></a>

<span id="structs-and-tuples"></span>
#### Structها و Tupleها

می‌توانیم پترن‌های تجزیه را به روش‌های حتی پیچیده‌تر ترکیب، تطبیق و
تو در تو کنیم. مثال زیر یک تجزیهٔ پیچیده را نشان می‌دهد که در آن
structها و tupleها را درون یک tuple تو در تو می‌کنیم و همهٔ مقادیر
primitive را تجزیه می‌کنیم:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-05-destructuring-structs-and-tuples/src/main.rs:here}}
```

این کد به ما اجازه می‌دهد انواع پیچیده را به بخش‌های تشکیل‌دهندهٔ
آن‌ها بشکنیم تا بتوانیم مقادیری را که به آن‌ها علاقه داریم جداگانه
استفاده کنیم.

تجزیه با پترن‌ها یک راه راحت برای استفاده از بخش‌های مقادیر، مانند
مقدار هر field در یک struct، به‌صورت جدا از یکدیگر است.

<span id="ignoring-values-in-a-pattern"></span>
### نادیده گرفتن مقادیر در یک پترن

همان‌طور که دیده‌اید، گاهی مفید است که در یک پترن مقادیر را نادیده
بگیرید، مثلاً در آخرین شاخهٔ یک `match`، تا یک catch-all به دست آورید
که در واقع کاری انجام نمی‌دهد اما همهٔ مقادیر ممکن باقی‌مانده را
حساب می‌کند. چند راه برای نادیده گرفتن مقادیر کامل یا بخش‌هایی از
مقادیر در یک پترن وجود دارد: استفاده از پترن `_` (که آن را
دیده‌اید)، استفاده از پترن `_` درون یک پترن دیگر، استفاده از نامی
که با underscore شروع می‌شود، یا استفاده از `..` برای نادیده گرفتن
بخش‌های باقی‌ماندهٔ یک مقدار. بیایید بررسی کنیم چگونه و چرا از هر یک
از این پترن‌ها استفاده کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-entire-value-with-_"></a>

<span id="an-entire-value-with-_"></span>
#### یک مقدار کامل با `_`

ما از underscore به‌عنوان یک پترن wildcard استفاده کرده‌ایم که با هر
مقداری تطبیق دارد اما به مقدار bind نمی‌شود. این به‌خصوص به‌عنوان
آخرین شاخه در یک عبارت `match` مفید است، اما می‌توانیم آن را در هر
پترنی، از جمله پارامترهای تابع، نیز استفاده کنیم، همان‌طور که در
Listing 19-17 نشان داده شده.

<Listing number="19-17" file-name="src/main.rs" caption="Using `_` in a function signature">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-17/src/main.rs}}
```

</Listing>

این کد مقدار `3` را که به‌عنوان اولین آرگومان پاس داده شده کاملاً
نادیده می‌گیرد و `This code only uses the y parameter: 4` را چاپ
می‌کند.

در بیشتر موارد وقتی دیگر به یک پارامتر خاص تابع نیاز ندارید،
signature را تغییر می‌دهید تا آن پارامتر استفاده‌نشده را شامل نشود.
نادیده گرفتن یک پارامتر تابع می‌تواند به‌خصوص در مواردی مفید باشد که،
برای مثال، در حال پیاده‌سازی یک trait هستید وقتی به یک type signature
خاص نیاز دارید اما بدنهٔ تابع در پیاده‌سازی شما به یکی از پارامترها
نیاز ندارد. آنگاه از دریافت هشدار کامپایلر دربارهٔ پارامترهای تابع
استفاده‌نشده جلوگیری می‌کنید، همان‌طور که اگر از یک نام استفاده
می‌کردید رخ می‌داد.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-parts-of-a-value-with-a-nested-_"></a>

<span id="parts-of-a-value-with-a-nested-_"></span>
#### بخش‌هایی از یک مقدار با `_` تو در تو

همچنین می‌توانیم `_` را درون یک پترن دیگر استفاده کنیم تا فقط بخشی
از یک مقدار را نادیده بگیریم، برای مثال، وقتی می‌خواهیم فقط برای
بخشی از یک مقدار آزمایش کنیم اما در کد متناظری که می‌خواهیم اجرا
کنیم به دیگر بخش‌ها نیازی نداریم. Listing 19-18 کدی را نشان می‌دهد
که مسئول مدیریت مقدار یک setting است. الزامات کسب‌وکار این است که
کاربر نباید بتواند یک customization موجود از یک setting را overwrite
کند اما می‌تواند setting را unset کند و اگر در حال حاضر unset است به
آن مقدار بدهد.

<Listing number="19-18" caption="Using an underscore within patterns that match `Some` variants when we don’t need to use the value inside the `Some`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-18/src/main.rs:here}}
```

</Listing>

این کد ابتدا `Can't overwrite an existing customized value` و سپس
`setting is Some(5)` را چاپ می‌کند. در اولین شاخهٔ match، نیازی
نداریم با مقادیر داخل هر یک از variantهای `Some` تطبیق دهیم یا از
آن‌ها استفاده کنیم، اما باید برای حالتی که `setting_value` و
`new_setting_value` variant `Some` هستند آزمایش کنیم. در آن حالت،
دلیل تغییر ندادن `setting_value` را چاپ می‌کنیم و آن تغییر نمی‌کند.

در همهٔ موارد دیگر (اگر یکی از `setting_value` یا `new_setting_value`
برابر `None` باشد) که با پترن `_` در دومین شاخه بیان می‌شود،
می‌خواهیم به `new_setting_value` اجازه دهیم به `setting_value` تبدیل
شود.

همچنین می‌توانیم در چند جای یک پترن از underscore استفاده کنیم تا
مقادیر خاصی را نادیده بگیریم. Listing 19-19 مثالی از نادیده گرفتن
دومین و چهارمین مقدار در یک tuple با پنج آیتم را نشان می‌دهد.

<Listing number="19-19" caption="Ignoring multiple parts of a tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-19/src/main.rs:here}}
```

</Listing>

این کد `Some numbers: 2, 8, 32` را چاپ می‌کند و مقادیر `4` و `16`
نادیده گرفته می‌شوند.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-unused-variable-by-starting-its-name-with-_"></a>

<span id="an-unused-variable-by-starting-its-name-with-_"></span>
#### یک متغیر استفاده‌نشده با شروع نام آن با `_`

اگر متغیری ایجاد کنید اما آن را هیچ‌جا استفاده نکنید، راست معمولاً
هشدار می‌دهد زیرا یک متغیر استفاده‌نشده می‌تواند یک باگ باشد. با
این حال، گاهی مفید است بتوانید متغیری ایجاد کنید که هنوز از آن
استفاده نخواهید کرد، مثلاً وقتی در حال prototyping هستید یا فقط
پروژه را شروع کرده‌اید. در این وضعیت، می‌توانید به راست بگویید
دربارهٔ متغیر استفاده‌نشده هشدار ندهد با شروع نام متغیر با یک
underscore. در Listing 19-20، ما دو متغیر استفاده‌نشده ایجاد
می‌کنیم، اما وقتی این کد را کامپایل می‌کنیم، باید فقط دربارهٔ یکی
از آن‌ها هشدار بگیریم.

<Listing number="19-20" file-name="src/main.rs" caption="Starting a variable name with an underscore to avoid getting unused variable warnings">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-20/src/main.rs}}
```

</Listing>

در اینجا، هشداری دربارهٔ استفاده نکردن از متغیر `y` دریافت
می‌کنیم، اما هشداری دربارهٔ استفاده نکردن از `_x` دریافت نمی‌کنیم.

توجه کنید تفاوت ظریفی بین استفادهٔ صرف از `_` و استفاده از نامی که
با underscore شروع می‌شود وجود دارد. نحو `_x` همچنان مقدار را به
متغیر bind می‌کند، در حالی که `_` اصلاً bind نمی‌کند. برای نشان دادن
موردی که این تمایز مهم است، Listing 19-21 به ما یک خطا خواهد داد.

<Listing number="19-21" caption="An unused variable starting with an underscore still binds the value, which might take ownership of the value.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-21/src/main.rs:here}}
```

</Listing>

ما خطایی دریافت خواهیم کرد زیرا مقدار `s` همچنان به `_s` move
می‌شود، که مانع استفادهٔ دوباره از `s` می‌شود. با این حال، استفادهٔ
صرف از underscore هرگز به مقدار bind نمی‌شود. Listing 19-22 بدون هیچ
خطایی کامپایل خواهد شد زیرا `s` به `_` move نمی‌شود.

<Listing number="19-22" caption="Using an underscore does not bind the value.">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-22/src/main.rs:here}}
```

</Listing>

این کد به خوبی کار می‌کند زیرا ما هرگز `s` را به چیزی bind نمی‌کنیم؛
move نمی‌شود.

<a id="ignoring-remaining-parts-of-a-value-with-"></a>

<span id="remaining-parts-of-a-value-with-"></span>
#### بخش‌های باقی‌ماندهٔ یک مقدار با `..`

با مقادیری که بخش‌های زیادی دارند، می‌توانیم از نحو `..` استفاده
کنیم تا از بخش‌های خاصی استفاده کنیم و بقیه را نادیده بگیریم، بدون
نیاز به فهرست کردن underscore برای هر مقدار نادیده‌گرفته‌شده. پترن
`..` هر بخشی از یک مقدار را که به‌طور صریح در بقیهٔ پترن تطبیق
نداده‌ایم نادیده می‌گیرد. در Listing 19-23، یک struct `Point` داریم
که یک مختصات در فضای سه‌بعدی را نگه می‌دارد. در عبارت `match`،
می‌خواهیم فقط روی مختصات `x` کار کنیم و مقادیر fieldهای `y` و `z` را
نادیده بگیریم.

<Listing number="19-23" caption="Ignoring all fields of a `Point` except for `x` by using `..`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-23/src/main.rs:here}}
```

</Listing>

ما مقدار `x` را فهرست می‌کنیم و سپس فقط پترن `..` را می‌گنجانیم. این
کار سریع‌تر از فهرست کردن `y: _` و `z: _` است، به‌خصوص وقتی با
structهایی کار می‌کنیم که fieldهای زیادی دارند در موقعیت‌هایی که
فقط یک یا دو field مرتبط هستند.

نحو `..` به اندازهٔ نیازش به مقادیر گسترش می‌یابد. Listing 19-24 نشان
می‌دهد چگونه از `..` با یک tuple استفاده کنیم.

<Listing number="19-24" file-name="src/main.rs" caption="Matching only the first and last values in a tuple and ignoring all other values">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-24/src/main.rs}}
```

</Listing>

در این کد، اولین و آخرین مقدار با `first` و `last` تطبیق داده
می‌شوند. `..` با همهٔ چیزهایی که در میانه هستند تطبیق می‌دهد و
آن‌ها را نادیده می‌گیرد.

با این حال، استفاده از `..` باید غیرمبهم باشد. اگر مشخص نباشد کدام
مقادیر برای تطبیق در نظر گرفته شده‌اند و کدام باید نادیده گرفته
شوند، راست به ما یک خطا می‌دهد. Listing 19-25 مثالی از استفادهٔ مبهم
از `..` را نشان می‌دهد، پس کامپایل نخواهد شد.

<Listing number="19-25" file-name="src/main.rs" caption="An attempt to use `..` in an ambiguous way">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-25/src/main.rs}}
```

</Listing>

وقتی این مثال را کامپایل می‌کنیم، این خطا را دریافت می‌کنیم:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-25/output.txt}}
```

برای راست غیرممکن است تعیین کند چند مقدار در tuple را پیش از تطبیق
یک مقدار با `second` نادیده بگیرد و سپس چند مقدار دیگر را بعد از آن
نادیده بگیرد. این کد می‌تواند به این معنا باشد که می‌خواهیم `2` را
نادیده بگیریم، `second` را به `4` bind کنیم و سپس `8`، `16` و `32`
را نادیده بگیریم؛ یا می‌خواهیم `2` و `4` را نادیده بگیریم، `second`
را به `8` bind کنیم و سپس `16` و `32` را نادیده بگیریم؛ و به همین
ترتیب. نام متغیر `second` هیچ معنای خاصی برای راست ندارد، پس خطای
کامپایلر دریافت می‌کنیم زیرا استفاده از `..` در دو جا به این شکل
مبهم است.

<!-- Old headings. Do not remove or links may break. -->

<a id="extra-conditionals-with-match-guards"></a>

<span id="adding-conditionals-with-match-guards"></span>
### افزودن شرط‌ها با Match Guardها

یک _match guard_ یک شرط `if` اضافی است که پس از پترن در یک شاخهٔ
`match` مشخص می‌شود و برای انتخاب آن شاخه باید آن نیز تطبیق داشته
باشد. match guardها برای بیان ایده‌های پیچیده‌تر از آنچه یک پترن به
تنهایی اجازه می‌دهد مفیدند. توجه کنید، با این حال، آن‌ها فقط در
عبارت‌های `match` در دسترس هستند، نه در عبارت‌های `if let` یا `while
let`.

شرط می‌تواند از متغیرهای ایجادشده در پترن استفاده کند. Listing 19-26
یک `match` را نشان می‌دهد که اولین شاخهٔ آن پترن `Some(x)` دارد و
همچنین یک match guard به صورت `if x % 2 == 0` دارد (که اگر عدد زوج
باشد `true` خواهد بود).

<Listing number="19-26" caption="Adding a match guard to a pattern">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-26/src/main.rs:here}}
```

</Listing>

این مثال `The number 4 is even` را چاپ خواهد کرد. وقتی `num` با پترن
اولین شاخه مقایسه می‌شود، تطبیق دارد زیرا `Some(4)` با `Some(x)`
تطبیق دارد. سپس match guard بررسی می‌کند که باقی‌ماندهٔ تقسیم `x` بر
2 برابر 0 هست یا نه، و از آنجا که هست، اولین شاخه انتخاب می‌شود.

اگر `num` به جای آن `Some(5)` بود، match guard در اولین شاخه `false`
می‌بود زیرا باقی‌ماندهٔ تقسیم 5 بر 2 برابر 1 است که برابر 0 نیست.
سپس راست به دومین شاخه می‌رفت که تطبیق می‌داشت زیرا دومین شاخه match
guard ندارد و بنابراین با هر variant `Some` تطبیق دارد.

هیچ راهی برای بیان شرط `if x % 2 == 0` درون یک پترن وجود ندارد، پس
match guard به ما توانایی بیان این منطق را می‌دهد. downside این
expressiveness اضافی این است که کامپایلر وقتی عبارت‌های match guard
درگیر هستند تلاشی برای بررسی exhaustiveness نمی‌کند.

وقتی Listing 19-11 را بحث می‌کردیم، اشاره کردیم که می‌توانیم از
match guardها برای حل مشکل pattern-shadowing خود استفاده کنیم. به یاد
داشته باشید که ما یک متغیر جدید درون پترن در عبارت `match` ایجاد
کردیم به جای استفاده از متغیر بیرون `match`. آن متغیر جدید به این
معنا بود که نمی‌توانستیم با مقدار متغیر بیرونی آزمایش کنیم. Listing
19-27 نشان می‌دهد چگونه می‌توانیم از یک match guard برای رفع این
مشکل استفاده کنیم.

<Listing number="19-27" file-name="src/main.rs" caption="Using a match guard to test for equality with an outer variable">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-27/src/main.rs}}
```

</Listing>

این کد اکنون `Default case, x = Some(5)` را چاپ خواهد کرد. پترن در
دومین شاخهٔ match متغیر جدیدی به نام `y` معرفی نمی‌کند که `y`
بیرونی را shadow کند، به این معنا که می‌توانیم `y` بیرونی را در match
guard استفاده کنیم. به جای مشخص کردن پترن به صورت `Some(y)` که `y`
بیرونی را shadow می‌کرد، ما `Some(n)` را مشخص می‌کنیم. این یک
متغیر جدید `n` ایجاد می‌کند که چیزی را shadow نمی‌کند زیرا متغیر `n`ای
خارج از `match` وجود ندارد.

match guard `if n == y` یک پترن نیست و بنابراین متغیر جدیدی معرفی
نمی‌کند. این `y` همان `y` بیرونی است نه یک `y` جدید که آن را shadow
کند، و می‌توانیم با مقایسهٔ `n` با `y` به دنبال مقداری باشیم که
مقداری برابر با `y` بیرونی دارد.

همچنین می‌توانید از عملگر _یا_ `|` در یک match guard برای مشخص کردن
چند پترن استفاده کنید؛ شرط match guard به همهٔ پترن‌ها اعمال خواهد
شد. Listing 19-28 تقدم را هنگام ترکیب یک پترن که از `|` استفاده
می‌کند با یک match guard نشان می‌دهد. بخش مهم این مثال این است که
match guard `if y` به `4`، `5` _و_ `6` اعمال می‌شود، حتی اگر به نظر
برسد `if y` فقط به `6` اعمال می‌شود.

<Listing number="19-28" caption="Combining multiple patterns with a match guard">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-28/src/main.rs:here}}
```

</Listing>

شرط match بیان می‌کند که شاخه فقط در صورتی تطبیق دارد که مقدار `x`
برابر `4`، `5` یا `6` _و_ `y` برابر `true` باشد. وقتی این کد اجرا
می‌شود، پترن اولین شاخه تطبیق دارد زیرا `x` برابر `4` است، اما match
guard `if y` برابر `false` است، پس اولین شاخه انتخاب نمی‌شود. کد به
دومین شاخه می‌رود که تطبیق دارد و این برنامه `no` را چاپ می‌کند.
دلیل این است که شرط `if` به کل پترن `4 | 5 | 6` اعمال می‌شود، نه
فقط به آخرین مقدار `6`. به عبارت دیگر، تقدم یک match guard در رابطه
با یک پترن به این شکل رفتار می‌کند:

```text
(4 | 5 | 6) if y => ...
```

نه این:

```text
4 | 5 | (6 if y) => ...
```

پس از اجرای کد، رفتار تقدم مشهود است: اگر match guard فقط به
آخرین مقدار در فهرست مقادیر مشخص‌شده با استفاده از عملگر `|` اعمال
می‌شد، شاخه تطبیق می‌داشت و برنامه `yes` را چاپ می‌کرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="-bindings"></a>

<span id="using--bindings"></span>
### استفاده از bindها با `@`

عملگر _at_ `@` به ما اجازه می‌دهد متغیری ایجاد کنیم که هم‌زمان با
آزمایش یک مقدار برای تطبیق با پترن، آن مقدار را در خود نگه می‌دارد.
در Listing 19-29، می‌خواهیم آزمایش کنیم که field `id` در
`Message::Hello` در بازهٔ `3..=7` باشد. ما همچنین می‌خواهیم مقدار را
به متغیر `id` bind کنیم تا بتوانیم آن را در کد مرتبط با شاخه
استفاده کنیم.

<Listing number="19-29" caption="Using `@` to bind to a value in a pattern while also testing it">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-29/src/main.rs:here}}
```

</Listing>

این مثال `Found an id in range: 5` را چاپ خواهد کرد. با مشخص کردن
`id @` پیش از بازهٔ `3..=7`، هر مقداری که با بازه تطبیق داشته
باشد را در متغیری به نام `id` capture می‌کنیم در حالی که هم‌زمان
آزمایش می‌کنیم مقدار با پترن بازه تطبیق داشته باشد.

در دومین شاخه، که در پترن فقط یک بازه مشخص شده، کد مرتبط با شاخه
متغیری ندارد که حاوی مقدار واقعی field `id` باشد. مقدار field `id`
می‌توانست 10، 11 یا 12 باشد، اما کدی که با آن پترن می‌آید نمی‌داند
کدام است. کد پترن نمی‌تواند از مقدار field `id` استفاده کند زیرا ما
مقدار `id` را در یک متغیر ذخیره نکرده‌ایم.

در آخرین شاخه، که در آن یک متغیر بدون بازه مشخص کرده‌ایم، مقدار برای
استفاده در کد شاخه در متغیری به نام `id` در دسترس است. دلیل آن
استفادهٔ ما از نحو shorthand field struct است. اما ما در این شاخه هیچ
آزمایشی روی مقدار field `id` اعمال نکرده‌ایم، همان‌طور که در دو
شاخهٔ اول کردیم: هر مقداری با این پترن تطبیق خواهد داشت.

استفاده از `@` به ما اجازه می‌دهد یک مقدار را آزمایش کنیم و آن را در
یک متغیر درون یک پترن ذخیره کنیم.

<span id="summary"></span>
## خلاصه

پترن‌های راست در تمایز بین انواع مختلف داده بسیار مفیدند. وقتی در
عبارت‌های `match` استفاده می‌شوند، راست اطمینان می‌دهد که پترن‌های
شما همهٔ مقادیر ممکن را پوشش دهند، یا برنامهٔ شما کامپایل نخواهد شد.
پترن‌ها در statementهای `let` و پارامترهای تابع آن constructs را
مفیدتر می‌کنند و تجزیهٔ مقادیر به بخش‌های کوچکتر و انتساب آن بخش‌ها
به متغیرها را امکان‌پذیر می‌سازند. ما می‌توانیم پترن‌های ساده یا
پیچیده بسازیم تا نیازهایمان را برآورده کنند.

در ادامه، برای فصل ماقبل آخر کتاب، به برخی جنبه‌های پیشرفتهٔ طیفی از
ویژگی‌های راست نگاه خواهیم کرد.
