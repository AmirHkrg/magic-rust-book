<!-- Old headings. Do not remove or links may break. -->

<a id="using-trait-objects-that-allow-for-values-of-different-types"></a>

<span id="using-trait-objects-to-abstract-over-shared-behavior"></span>
## استفاده از Trait Objectها برای انتزاع روی رفتار مشترک

در فصل ۸، اشاره کردیم که یکی از محدودیت‌های vectorها این است که فقط
می‌توانند عناصری از یک نوع را ذخیره کنند. در Listing 8-9 یک workaround
ایجاد کردیم که در آن یک enum `SpreadsheetCell` با variantهایی برای نگه‌داشتن
integerها، floatها و text تعریف کردیم. این به این معنی بود که می‌توانستیم
typeهای متفاوتی از data را در هر cell ذخیره کنیم و همچنان vectorی داشته
باشیم که یک row از cellها را نمایندگی می‌کرد. این راه‌حل کاملاً خوبی است
وقتی itemهای interchangeable ما مجموعهٔ fixedای از typeها هستند که هنگام
کامپایل کد می‌شناسیم.

با این حال، گاهی می‌خواهیم کاربر library بتواند مجموعهٔ typeهای valid در
situation خاصی را extend کند. برای نشان دادن اینکه چگونه می‌توانیم این کار را
انجام دهیم، یک ابزار example رابط کاربری گرافیکی (GUI) ایجاد می‌کنیم که روی
listی از itemها iterate می‌کند و متد `draw` را روی هر یک برای کشیدن آن روی
screen فراخوانی می‌کند—تکنیکی رایج برای GUI toolها. یک library crate به نام
`gui` ایجاد می‌کنیم که structure یک GUI library را در خود دارد. این crate
ممکن است شامل چند type برای استفادهٔ افراد باشد، مانند `Button` یا
`TextField`. علاوه بر این، کاربران `gui` خواهند خواست typeهای خود را که قابل
draw کردن هستند ایجاد کنند: برای مثال، یک programmer ممکن است یک `Image`
اضافه کند و دیگری یک `SelectBox`.

در زمان نوشتن library، نمی‌توانیم تمام typeهایی که programmerهای دیگر ممکن
است بخواهند ایجاد کنند را بدانیم و تعریف کنیم. اما می‌دانیم `gui` نیاز دارد
بسیاری از valueهای typeهای مختلف را track کند، و نیاز دارد متد `draw` را روی
هر یک از این valueهای typed به شکل متفاوت فراخوانی کند. لازم نیست دقیقاً
بداند هنگام فراخوانی متد `draw` چه اتفاقی می‌افتد، فقط باید بداند آن value آن
متد را برای فراخوانی ما در دسترس دارد.

برای انجام این کار در زبانی با inheritance، ممکن است classی به نام `Component`
تعریف کنیم که متدی به نام `draw` روی آن دارد. دیگر classها، مانند `Button`،
`Image` و `SelectBox`، از `Component` inherit می‌کردند و بدین ترتیب متد `draw`
را inherit می‌کردند. هر یک می‌توانستند متد `draw` را override کنند تا behavior
سفارشی خود را تعریف کنند، اما framework می‌توانست تمام typeها را گویی
نمونه‌هایی از `Component` هستند تلقی کند و `draw` را روی آن‌ها فراخوانی کند.
اما چون راست inheritance ندارد، برای structure کردن `gui` library به گونه‌ای
که به کاربران اجازهٔ ایجاد typeهای جدید سازگار با library را بدهد به راه
دیگری نیاز داریم.

<span id="defining-a-trait-for-common-behavior"></span>
### تعریف یک صفت برای رفتار مشترک

برای پیاده‌سازی behaviorی که می‌خواهیم `gui` داشته باشد، صفتی به نام `Draw`
تعریف می‌کنیم که یک متد به نام `draw` خواهد داشت. سپس می‌توانیم vectorی
تعریف کنیم که یک trait object می‌پذیرد. یک _trait object_ هم به یک نمونه از
typeی که صفت مشخص‌شدهٔ ما را پیاده‌سازی می‌کند اشاره می‌کند و هم به یک table
که برای جستجوی متدهای صفت روی آن type در runtime استفاده می‌شود. یک trait
object را با مشخص کردن نوعی pointer، مانند یک reference یا smart pointer
`Box<T>`، سپس کلیدواژهٔ `dyn`، و سپس مشخص کردن صفت مربوطه ایجاد می‌کنیم.
(دربارهٔ دلیل اینکه trait objectها باید از pointer استفاده کنند در
[«Dynamically Sized Types and the `Sized` Trait»][dynamically-sized]<!-- ignore
--> در فصل ۲۰ صحبت خواهیم کرد.) می‌توانیم trait objectها را به جای یک نوع
generic یا concrete استفاده کنیم. هر جا trait object استفاده کنیم، سیستم type
راست در زمان کامپایل تضمین می‌کند هر valueای که در آن context استفاده می‌شود
صفت trait object را پیاده‌سازی خواهد کرد. در نتیجه، لازم نیست تمام typeهای
ممکن را در زمان کامپایل بدانیم.

اشاره کردیم که در راست، برای متمایز کردن از objectهای زبان‌های دیگر، به
structها و enumها «object» نمی‌گوییم. در یک struct یا enum، data در فیلدهای
struct و behavior در blockهای `impl` جدا هستند، در حالی که در زبان‌های دیگر،
data و behavior ترکیب‌شده در یک concept اغلب object نامیده می‌شود. Trait
objectها از objectهای زبان‌های دیگر این تفاوت را دارند که نمی‌توانیم data به
یک trait object اضافه کنیم. Trait objectها به اندازهٔ objectهای زبان‌های
دیگر به طور عمومی مفید نیستند: هدف خاص آن‌ها اجازه دادن به abstraction روی
behavior مشترک است.

Listing 18-3 نشان می‌دهد چگونه صفتی به نام `Draw` با یک متد به نام `draw`
تعریف کنیم.

<Listing number="18-3" file-name="src/lib.rs" caption="Definition of the `Draw` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-03/src/lib.rs}}
```

</Listing>

این syntax باید از بحث‌های ما دربارهٔ تعریف صفت‌ها در فصل ۱۰ آشنا باشد. در
ادامه syntax جدیدی می‌آید: Listing 18-4 structی به نام `Screen` را تعریف
می‌کند که vectorی به نام `components` نگه می‌دارد. این vector از type
`Box<dyn Draw>` است که یک trait object است؛ جایگزینی برای هر typeای داخل `Box`
است که صفت `Draw` را پیاده‌سازی می‌کند.

<Listing number="18-4" file-name="src/lib.rs" caption="Definition of the `Screen` struct with a `components` field holding a vector of trait objects that implement the `Draw` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-04/src/lib.rs:here}}
```

</Listing>

روی struct `Screen` متدی به نام `run` تعریف می‌کنیم که متد `draw` را روی هر
یک از `components`های آن فراخوانی می‌کند، همان‌طور که در Listing 18-5 نشان
داده شده است.

<Listing number="18-5" file-name="src/lib.rs" caption="A `run` method on `Screen` that calls the `draw` method on each component">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-05/src/lib.rs:here}}
```

</Listing>

این به شکل متفاوتی از تعریف structی که از generic type parameter با trait
boundها استفاده می‌کند کار می‌کند. یک generic type parameter فقط می‌تواند در
یک زمان با یک concrete type جایگزین شود، در حالی که trait objectها اجازه
می‌دهند چند concrete type در runtime جای trait object را بگیرند. برای مثال،
می‌توانستیم struct `Screen` را با استفاده از یک نوع generic و یک trait bound
تعریف کنیم، همان‌طور که در Listing 18-6.

<Listing number="18-6" file-name="src/lib.rs" caption="An alternate implementation of the `Screen` struct and its `run` method using generics and trait bounds">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-06/src/lib.rs:here}}
```

</Listing>

این ما را به یک نمونهٔ `Screen` محدود می‌کند که listی از componentها دارد که
همه از type `Button` یا همه از type `TextField` هستند. اگر همیشه collectionهای
homogeneous خواهید داشت، استفاده از genericها و trait boundها ترجیح داده
می‌شود زیرا definitionها در زمان کامپایل برای استفاده از concrete typeها
monomorphized خواهند شد.

از سوی دیگر، با روشی که از trait objectها استفاده می‌کند، یک نمونهٔ `Screen`
می‌تواند یک `Vec<T>` نگه دارد که هم `Box<Button>` و هم `Box<TextField>` را در
خود دارد. ببینیم این چگونه کار می‌کند و سپس دربارهٔ implications کارایی
runtime صحبت خواهیم کرد.

<span id="implementing-the-trait"></span>
### پیاده‌سازی صفت

حال چند type که صفت `Draw` را پیاده‌سازی می‌کنند اضافه می‌کنیم. type `Button`
را فراهم می‌کنیم. دوباره، در واقع پیاده‌سازی یک GUI library خارج از scope این
کتاب است، پس متد `draw` implementation مفیدی در بدنهٔ خود نخواهد داشت. برای
تصور اینکه implementation چگونه ممکن است باشد، یک struct `Button` ممکن است
فیلدهایی برای `width`، `height` و `label` داشته باشد، همان‌طور که در Listing
18-7 نشان داده شده است.

<Listing number="18-7" file-name="src/lib.rs" caption="A `Button` struct that implements the `Draw` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-07/src/lib.rs:here}}
```

</Listing>

فیلدهای `width`، `height` و `label` روی `Button` با فیلدهای دیگر componentها
متفاوت خواهند بود؛ برای مثال، type `TextField` ممکن است همان فیلدها را
به‌علاوهٔ یک فیلد `placeholder` داشته باشد. هر یک از typeهایی که می‌خواهیم
روی screen بکشیم صفت `Draw` را پیاده‌سازی می‌کنند اما در متد `draw` code
متفاوتی برای تعریف چگونگی کشیدن آن type خاص استفاده می‌کنند، همان‌طور که
`Button` اینجا دارد (بدون actual GUI code، همان‌طور که اشاره شد). type
`Button`، برای مثال، ممکن است block `impl` اضافی داشته باشد که شامل متدهای
مربوط به آنچه هنگام کلیک کاربر روی button اتفاق می‌افتد است. این نوع متدها به
typeهایی مانند `TextField` اعمال نخواهند شد.

اگر کسی که از library ما استفاده می‌کند تصمیم بگیرد struct `SelectBox`ای با
فیلدهای `width`، `height` و `options` پیاده‌سازی کند، صفت `Draw` را روی type
`SelectBox` نیز پیاده‌سازی خواهد کرد، همان‌طور که در Listing 18-8 نشان داده
شده است.

<Listing number="18-8" file-name="src/main.rs" caption="Another crate using `gui` and implementing the `Draw` trait on a `SelectBox` struct">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-08/src/main.rs:here}}
```

</Listing>

کاربر library ما حالا می‌تواند function `main` خود را برای ایجاد یک نمونهٔ
`Screen` بنویسد. به نمونهٔ `Screen` می‌توانند یک `SelectBox` و یک `Button`
اضافه کنند با قرار دادن هر یک در `Box<T>` تا به trait object تبدیل شود. سپس
می‌توانند متد `run` را روی نمونهٔ `Screen` فراخوانی کنند، که `draw` را روی
هر یک از componentها فراخوانی می‌کند. Listing 18-9 این implementation را نشان
می‌دهد.

<Listing number="18-9" file-name="src/main.rs" caption="Using trait objects to store values of different types that implement the same trait">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-09/src/main.rs:here}}
```

</Listing>

وقتی library را نوشتیم، نمی‌دانستیم کسی ممکن است type `SelectBox` را اضافه
کند، اما implementation `Screen` ما توانست روی type جدید عمل کند و آن را
بکشد زیرا `SelectBox` صفت `Draw` را پیاده‌سازی می‌کند، که به این معنی است
متد `draw` را پیاده‌سازی می‌کند.

این concept—نگران بودن فقط از messageهایی که یک value به آن‌ها پاسخ می‌دهد به
جای concrete type آن value—شبیه concept _duck typing_ در زبان‌های dynamically
typed است: اگر مثل یک duck راه می‌رود و مثل یک duck quack می‌کند، پس باید یک
duck باشد! در implementation `run` روی `Screen` در Listing 18-5، `run` نیازی
ندارد concrete type هر component را بداند. بررسی نمی‌کند که آیا یک component
نمونهٔ `Button` است یا `SelectBox`، فقط متد `draw` را روی component
فراخوانی می‌کند. با مشخص کردن `Box<dyn Draw>` به‌عنوان type valueهای داخل
vector `components`، `Screen` را طوری تعریف کرده‌ایم که به valueهایی نیاز دارد
که بتوانیم متد `draw` را روی آن‌ها فراخوانی کنیم.

مزیت استفاده از trait objectها و سیستم type راست برای نوشتن کدی شبیه کدی که
از duck typing استفاده می‌کند این است که هرگز نیاز نداریم در runtime بررسی
کنیم آیا یک value متد خاصی را پیاده‌سازی می‌کند یا نگران error گرفتن باشیم
اگر valueای متدی را پیاده‌سازی نکرده اما ما آن را فراخوانی می‌کنیم. راست کد
ما را کامپایل نخواهد کرد اگر valueها صفت‌هایی که trait objectها نیاز دارند را
پیاده‌سازی نکنند.

برای مثال، Listing 18-10 نشان می‌دهد چه اتفاقی می‌افتد اگر تلاش کنیم
`Screen`ای با یک `String` به‌عنوان یک component ایجاد کنیم.

<Listing number="18-10" file-name="src/main.rs" caption="Attempting to use a type that doesn’t implement the trait object’s trait">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-10/src/main.rs}}
```

</Listing>

این error را خواهیم گرفت زیرا `String` صفت `Draw` را پیاده‌سازی نمی‌کند:

```console
{{#include ../listings/ch18-oop/listing-18-10/output.txt}}
```

این error به ما می‌گوید یا چیزی را به `Screen` پاس می‌دهیم که قصد پاس دادن آن
را نداشتیم و بنابراین باید type متفاوتی پاس دهیم، یا باید `Draw` را روی
`String` پیاده‌سازی کنیم تا `Screen` بتواند `draw` را روی آن فراخوانی کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="trait-objects-perform-dynamic-dispatch"></a>

<span id="performing-dynamic-dispatch"></span>
### انجام Dynamic Dispatch

به یاد داشته باشید در [«Performance of Code Using
Generics»][performance-of-code-using-generics]<!-- ignore --> در فصل ۱۰ بحث ما
دربارهٔ فرآیند monomorphization انجام‌شده روی genericها توسط کامپایلر:
کامپایلر implementationهای nongeneric از توابع و متدها را برای هر concrete
typeای که به جای یک generic type parameter استفاده می‌کنیم تولید می‌کند. کدی
که از monomorphization نتیجه می‌شود _static dispatch_ انجام می‌دهد، که وقتی
کامپایلر در زمان کامپایل می‌داند چه متدی را فراخوانی می‌کنید. این در مقابل
_dynamic dispatch_ است، که وقتی کامپایلر در زمان کامپایل نمی‌تواند بگوید چه
متدی را فراخوانی می‌کنید. در موارد dynamic dispatch، کامپایلر codeی emit
می‌کند که در runtime خواهد دانست چه متدی را فراخوانی کند.

وقتی از trait objectها استفاده می‌کنیم، راست باید از dynamic dispatch استفاده
کند. کامپایلر تمام typeهایی که ممکن است با codeای که از trait objectها استفاده
می‌کند استفاده شوند را نمی‌داند، پس نمی‌داند کدام متد پیاده‌سازی‌شده روی
کدام type را فراخوانی کند. در عوض، در runtime، راست از pointerهای داخل trait
object برای دانستن اینکه چه متدی را فراخوانی کند استفاده می‌کند. این lookup
هزینهٔ runtimeای دارد که با static dispatch رخ نمی‌دهد. Dynamic dispatch
همچنین کامپایلر را از انتخاب inline کردن code یک متد بازمی‌دارد، که به نوبهٔ
خود برخی optimizationها را جلوگیری می‌کند، و راست قوانینی دربارهٔ اینکه کجا
می‌توانید و نمی‌توانید از dynamic dispatch استفاده کنید دارد که _dyn
compatibility_ نامیده می‌شود. آن قوانین خارج از scope این بحث هستند، اما
می‌توانید بیشتر دربارهٔ آن‌ها [در reference][dyn-compatibility]<!-- ignore -->
بخوانید. با این حال، flexibility اضافی در codeای که در Listing 18-5 نوشتیم به
دست آوردیم و توانستیم در Listing 18-9 آن را پشتیبانی کنیم، پس trade-offای
است که باید در نظر گرفت.

[performance-of-code-using-generics]: ch10-01-syntax.html#performance-of-code-using-generics
[dynamically-sized]: ch20-03-advanced-types.html#dynamically-sized-types-and-the-sized-trait
[dyn-compatibility]: https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility
