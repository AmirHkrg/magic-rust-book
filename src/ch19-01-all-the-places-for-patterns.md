<span id="all-the-places-patterns-can-be-used"></span>
## همهٔ جاهایی که می‌توان از پترن استفاده کرد

پترن‌ها در تعدادی از جاهای راست ظاهر می‌شوند و شما بارها بدون اینکه
متوجه شوید از آن‌ها استفاده کرده‌اید! این بخش دربارهٔ همهٔ جاهایی که
پترن‌ها معتبر هستند بحث می‌کند.

<span id="match-arms"></span>
### شاخه‌های `match`

همان‌طور که در فصل ۶ بحث شد، ما در شاخه‌های عبارت‌های `match` از پترن‌ها
استفاده می‌کنیم. به‌صورت صوری، عبارت‌های `match` به‌صورت کلیدواژهٔ `match`،
مقداری برای تطبیق و یک یا چند شاخهٔ match تعریف می‌شوند که هر کدام شامل
یک پترن و یک عبارت هستند که در صورت تطبیق مقدار با پترن آن شاخه اجرا
می‌شود، به این شکل:

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre><code>match <em>VALUE</em> {
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
}</code></pre>

برای مثال، این عبارت `match` از Listing 6-5 است که روی مقدار `Option<i32>`
در متغیر `x` تطبیق می‌دهد:

```rust,ignore
match x {
    None => None,
    Some(i) => Some(i + 1),
}
```

پترن‌ها در این عبارت `match` مقادیر `None` و `Some(i)` هستند که در سمت چپ
هر پیکان قرار دارند.

یکی از الزام‌های عبارت‌های `match` این است که باید جامع باشند، به این معنا
که همهٔ امکان‌های مقدار در عبارت `match` باید حساب شوند. یک راه برای اطمینان
از پوشش همهٔ امکان‌ها، داشتن یک پترن catch-all برای آخرین شاخه است: برای
مثال، یک نام متغیر که با هر مقداری تطبیق دارد هرگز شکست نمی‌خورد و بنابراین
همهٔ موارد باقی‌مانده را پوشش می‌دهد.

پترن خاص `_` با هر چیزی تطبیق دارد، اما هرگز به متغیری bind نمی‌شود،
بنابراین اغلب در آخرین شاخهٔ match استفاده می‌شود. پترن `_` می‌تواند وقتی
می‌خواهید هر مقدار مشخص‌نشده‌ای را نادیده بگیرید مفید باشد، برای مثال. ما
پترن `_` را با جزئیات بیشتر در [«نادیده گرفتن مقادیر در یک
پترن»][ignoring-values-in-a-pattern]<!-- ignore --> بعداً در همین فصل پوشش
می‌دهیم.

<span id="let-statements"></span>
### statementهای `let`

پیش از این فصل، ما فقط به‌طور صریح استفاده از پترن‌ها با `match` و `if let`
را بحث کرده بودیم، اما در واقع ما در جاهای دیگری نیز از پترن‌ها استفاده
کرده‌ایم، از جمله در statementهای `let`. برای مثال، این انتساب سادهٔ متغیر با
`let` را در نظر بگیرید:

```rust
let x = 5;
```

هر بار که شما از statement `let` به این شکل استفاده کرده‌اید، از پترن‌ها
استفاده می‌کرده‌اید، اگرچه ممکن است متوجه آن نشده باشید! به‌صورت صوری‌تر،
یک statement `let` به این شکل است:

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre>
<code>let <em>PATTERN</em> = <em>EXPRESSION</em>;</code>
</pre>

در statementهایی مانند `let x = 5;` که در جایگاه PATTERN نام متغیر قرار
دارد، نام متغیر صرفاً شکلی بسیار ساده از یک پترن است. راست عبارت را با پترن
مقایسه می‌کند و هر نامی را که پیدا کند bind می‌کند. بنابراین، در مثال
`let x = 5;`، `x` یک پترن است که به این معناست «هر چه در اینجا تطبیق دارد را
به متغیر `x` bind کن.» از آنجا که نام `x` کل پترن است، این پترن عملاً به این
معناست «هر چه مقدار باشد، همه را به متغیر `x` bind کن.»

برای اینکه جنبهٔ تطبیق پترن در `let` را بهتر ببینید، Listing 19-1 را در
نظر بگیرید که از پترن با `let` برای destructure کردن یک tuple استفاده
می‌کند.


<Listing number="19-1" caption="Using a pattern to destructure a tuple and create three variables at once">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-01/src/main.rs:here}}
```

</Listing>

در اینجا، ما یک tuple را با یک پترن تطبیق می‌دهیم. راست مقدار `(1, 2, 3)`
را با پترن `(x, y, z)` مقایسه می‌کند و می‌بیند مقدار با پترن تطبیق دارد—یعنی
می‌بیند تعداد عناصر در هر دو یکسان است—بنابراین راست `1` را به `x`، `2` را
به `y` و `3` را به `z` bind می‌کند. می‌توانید این پترن tuple را به‌عنوان
جایگذاری سه پترن متغیر مجزا درون خودش در نظر بگیرید.

اگر تعداد عناصر در پترن با تعداد عناصر در tuple تطابق نداشته باشد، نوع
کلی تطابق نخواهد داشت و خطای کامپایل دریافت خواهیم کرد. برای مثال، Listing
19-2 تلاشی برای destructure کردن یک tuple با سه عنصر به دو متغیر را نشان
می‌دهد که کار نخواهد کرد.

<Listing number="19-2" caption="Incorrectly constructing a pattern whose variables don’t match the number of elements in the tuple">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-02/src/main.rs:here}}
```

</Listing>

تلاش برای کامپایل این کد به این خطای نوع می‌انجامد:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-02/output.txt}}
```

برای رفع خطا، می‌توانیم یک یا چند مقدار در tuple را با استفاده از `_` یا
`..` نادیده بگیریم، همان‌طور که در بخش [«نادیده گرفتن مقادیر در یک
پترن»][ignoring-values-in-a-pattern]<!-- ignore --> خواهید دید. اگر مشکل
این باشد که متغیرهای بیش از حد در پترن داریم، راه‌حل این است که با حذف
متغیرها نوع‌ها را تطابق دهیم تا تعداد متغیرها برابر تعداد عناصر در tuple
شود.

<span id="conditional-if-let-expressions"></span>
### عبارت‌های شرطی `if let`

در فصل ۶، بحث کردیم چگونه از عبارت‌های `if let` عمدتاً به‌عنوان راهی
کوتاه‌تر برای نوشتن معادل یک `match` که فقط یک case را تطبیق می‌دهد استفاده
کنیم. به‌طور اختیاری، `if let` می‌تواند `else` متناظری داشته باشد که حاوی
کدی است برای اجرا در صورتی که پترن در `if let` تطبیق نداشته باشد.

Listing 19-3 نشان می‌دهد که همچنین می‌توان عبارت‌های `if let`، `else if`
و `else if let` را با هم ترکیب کرد. انجام این کار انعطاف‌پذیری بیشتری نسبت
به عبارت `match` به ما می‌دهد که در آن فقط می‌توانیم یک مقدار برای مقایسه با
پترن‌ها بیان کنیم. همچنین، راست نیازی ندارد که شرط‌ها در مجموعه‌ای از شاخه‌های
`if let`، `else if` و `else if let` به هم مرتبط باشند.

کد در Listing 19-3 بر اساس مجموعه‌ای از بررسی‌ها برای چند شرط تعیین می‌کند
رنگ پس‌زمینه چه باشد. برای این مثال، متغیرهایی با مقادیر hardcoded ساخته‌ایم
که یک برنامهٔ واقعی ممکن است از ورودی کاربر دریافت کند.

<Listing number="19-3" file-name="src/main.rs" caption="Mixing `if let`, `else if`, `else if let`, and `else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-03/src/main.rs}}
```

</Listing>

اگر کاربر رنگ مورد علاقه‌اش را مشخص کند، آن رنگ به‌عنوان پس‌زمینه استفاده
می‌شود. اگر رنگ مورد علاقه‌ای مشخص نشده باشد و امروز سه‌شنبه باشد، رنگ
پس‌زمینه سبز است. در غیر این صورت، اگر کاربر سن خود را به‌صورت رشته مشخص کند
و ما بتوانیم آن را با موفقیت به عدد تجزیه کنیم، رنگ بسته به مقدار آن عدد
یا بنفش است یا نارنجی. اگر هیچ یک از این شرط‌ها اعمال نشود، رنگ پس‌زمینه
آبی است.

این ساختار شرطی به ما امکان می‌دهد الزامات پیچیده را پشتیبانی کنیم. با
مقادیر hardcoded که اینجا داریم، این مثال `Using purple as the background
color` را چاپ خواهد کرد.

می‌توانید ببینید `if let` همچنین می‌تواند متغیرهای جدیدی معرفی کند که
متغیرهای موجود را shadow می‌کنند، به همان شکلی که شاخه‌های `match` می‌توانند:
خط `if let Ok(age) = age` یک متغیر جدید `age` معرفی می‌کند که مقدار داخل
variant `Ok` را در خود دارد و متغیر موجود `age` را shadow می‌کند. این به این
معناست که باید شرط `if age > 30` را درون آن بلوک قرار دهیم: نمی‌توانیم این
دو شرط را در `if let Ok(age) = age && age > 30` ترکیب کنیم. `age` جدیدی که
می‌خواهیم با ۳۰ مقایسه کنیم تا وقتی scope جدید با آکولاد شروع نشود معتبر
نیست.

نکتهٔ منفی استفاده از عبارت‌های `if let` این است که کامپایلر exhaustiveness
را بررسی نمی‌کند، در حالی که با عبارت‌های `match` این کار را می‌کند. اگر
آخرین بلوک `else` را حذف می‌کردیم و در نتیجه برخی موارد را نادیده می‌گرفتیم،
کامپایلر ما را از این باگ منطقی احتمالی آگاه نمی‌کرد.

<span id="while-let-conditional-loops"></span>
### حلقه‌های شرطی `while let`

شبیه در ساختار به `if let`، حلقهٔ شرطی `while let` اجازه می‌دهد یک حلقهٔ
`while` تا زمانی که یک پترن به تطبیق ادامه می‌دهد اجرا شود. در Listing
19-4، یک حلقهٔ `while let` نشان می‌دهیم که منتظر پیام‌های ارسال‌شده بین threadها
می‌ماند، اما در این مورد به‌جای `Option` یک `Result` را بررسی می‌کند.

<Listing number="19-4" caption="Using a `while let` loop to print values for as long as `rx.recv()` returns `Ok`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-04/src/main.rs:here}}
```

</Listing>

این مثال `1`، `2` و سپس `3` را چاپ می‌کند. متد `recv` اولین پیام را از
سمت receiver کانال خارج می‌کند و `Ok(value)` را برمی‌گرداند. وقتی برای
اولین بار `recv` را در فصل ۱۶ دیدیم، خطا را مستقیماً unwrap کردیم، یا با
استفاده از یک حلقهٔ `for` با آن به‌عنوان یک iterator تعامل داشتیم. با این حال،
همان‌طور که Listing 19-4 نشان می‌دهد، ما می‌توانیم از `while let` نیز
استفاده کنیم، زیرا متد `recv` هر بار که پیامی می‌رسد تا وقتی sender وجود
دارد `Ok` برمی‌گرداند و سپس وقتی سمت sender قطع می‌شود `Err` تولید می‌کند.

<span id="for-loops"></span>
### حلقه‌های `for`

در یک حلقهٔ `for`، مقداری که مستقیماً پس از کلیدواژهٔ `for` می‌آید یک
پترن است. برای مثال، در `for x in y`، `x` پترن است. Listing 19-5 نشان می‌دهد
چگونه از یک پترن در یک حلقهٔ `for` برای destructure کردن، یا شکستن یک tuple
به‌عنوان بخشی از حلقهٔ `for` استفاده کنیم.


<Listing number="19-5" caption="Using a pattern in a `for` loop to destructure a tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-05/src/main.rs:here}}
```

</Listing>

کد در Listing 19-5 موارد زیر را چاپ خواهد کرد:


```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-05/output.txt}}
```

ما یک iterator را با استفاده از متد `enumerate` تطبیق می‌دهیم تا یک مقدار
و index آن مقدار را تولید کند که در یک tuple قرار می‌گیرند. اولین مقدار
تولیدشده tuple `(0, 'a')` است. وقتی این مقدار با پترن `(index, value)`
تطابق داده می‌شود، index برابر `0` و value برابر `'a'` خواهد بود و اولین
خط خروجی چاپ می‌شود.


<span id="function-parameters"></span>
### پارامترهای تابع

پارامترهای تابع نیز می‌توانند پترن باشند. کد در Listing 19-6 که تابعی به
نام `foo` را تعریف می‌کند که یک پارامتر به نام `x` از نوع `i32` می‌گیرد،
تا اینجا باید آشنا به نظر برسد.

<Listing number="19-6" caption="A function signature using patterns in the parameters">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-06/src/main.rs:here}}
```

</Listing>

بخش `x` یک پترن است! همان‌طور که با `let` انجام دادیم، می‌توانستیم یک tuple
را در آرگومان‌های تابع با پترن تطبیق دهیم. Listing 19-7 مقادیر در یک tuple
را در هنگام ارسال به تابع تقسیم می‌کند.

<Listing number="19-7" file-name="src/main.rs" caption="A function with parameters that destructure a tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-07/src/main.rs}}
```

</Listing>

این کد `Current location: (3, 5)` را چاپ می‌کند. مقادیر `&(3, 5)` با پترن
`&(x, y)` تطابق دارند، بنابراین `x` مقدار `3` و `y` مقدار `5` است.

ما همچنین می‌توانیم از پترن‌ها در لیست پارامترهای closure به همان شکلی که
در لیست پارامترهای تابع استفاده می‌کنیم استفاده کنیم، زیرا closureها مشابه
توابع هستند، همان‌طور که در فصل ۱۳ بحث شد.

در این نقطه، شما چند راه مختلف برای استفاده از پترن‌ها را دیده‌اید، اما
پترن‌ها در هر جایی که می‌توانیم از آن‌ها استفاده کنیم به یک شکل کار
نمی‌کنند. در برخی جاها، پترن‌ها باید irrefutable باشند؛ در شرایط دیگر،
می‌توانند refutable باشند. ما در ادامه این دو مفهوم را بحث خواهیم کرد.

[ignoring-values-in-a-pattern]: ch19-03-pattern-syntax.html#ignoring-values-in-a-pattern
