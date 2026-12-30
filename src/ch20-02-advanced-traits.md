<span id="advanced-traits"></span>
## تریت‌های پیشرفته

ما ابتدا در بخش [«تعریف behavior مشترک با
تریت‌ها»][traits]<!-- ignore --> در فصل ۱۰ دربارهٔ تریت‌ها بحث کردیم، اما
جزئیات پیشرفته‌تر را بررسی نکردیم. حال که بیشتر دربارهٔ راست
می‌دانید، می‌توانیم وارد جزئیات شویم.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-placeholder-types-in-trait-definitions-with-associated-types"></a>
<a id="associated-types"></a>

<span id="defining-traits-with-associated-types"></span>
### تعریف تریت‌ها با انواع مرتبط (associated typeها)

_انواع مرتبط_ (associated typeها) یک placeholder نوع را به یک تریت
متصل می‌کنند به‌طوری که تعریف متدهای تریت می‌تواند از این
placeholder typeها در signatureهای خود استفاده کند. پیاده‌ساز تریت،
نوع concreteای را که باید به جای placeholder type برای آن پیاده‌سازی
خاص استفاده شود مشخص می‌کند. به این ترتیب، می‌توانیم تریتی تعریف
کنیم که از برخی typeها استفاده می‌کند بدون اینکه دقیقاً بدانیم آن
typeها تا زمان پیاده‌سازی تریت چه هستند.

ما بیشتر ویژگی‌های پیشرفتهٔ این فصل را به‌عنوان چیزهایی که به‌ندرت
نیاز می‌شوند توصیف کرده‌ایم. انواع مرتبط جایی در میانه قرار دارند:
آن‌ها کمتر از ویژگی‌های توضیح‌داده‌شده در بقیهٔ کتاب استفاده
می‌شوند اما بیشتر از بسیاری از دیگر ویژگی‌های بحث‌شده در این فصل.

یک مثال از تریتی با یک نوع مرتبط، تریت `Iterator` است که کتابخانهٔ
استاندارد فراهم می‌کند. نوع مرتبط `Item` نام دارد و جایگزین type
مقدارهایی می‌شود که نوع پیاده‌سازی‌کنندهٔ تریت `Iterator` روی آن‌ها
iterate می‌کند. تعریف تریت `Iterator` همان‌طور که در Listing 20-13
نشان داده شده است.

<Listing number="20-13" caption="The definition of the `Iterator` trait that has an associated type `Item`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-13/src/lib.rs}}
```

</Listing>

نوع `Item` یک placeholder است و تعریف متد `next` نشان می‌دهد که
مقدارهایی از نوع `Option<Self::Item>` را برمی‌گرداند. پیاده‌سازهای
تریت `Iterator` نوع concrete برای `Item` را مشخص می‌کنند و متد `next`
یک `Option` حاوی مقداری از آن نوع concrete را برمی‌گرداند.

انواع مرتبط ممکن است مفهومی شبیه به generics به نظر برسند، چون
generics به ما امکان می‌دهند تابعی را بدون مشخص کردن اینکه چه
typeهایی را می‌تواند handle کند تعریف کنیم. برای بررسی تفاوت میان
این دو مفهوم، پیاده‌سازی تریت `Iterator` روی نوعی به نام `Counter`
را بررسی می‌کنیم که نوع `Item` را `u32` مشخص می‌کند:

<Listing file-name="src/lib.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-22-iterator-on-counter/src/lib.rs:ch19}}
```

</Listing>

این syntax قابل مقایسه با syntax generics به نظر می‌رسد. پس چرا فقط
تریت `Iterator` را با generics، همان‌طور که در Listing 20-14 نشان داده
شده، تعریف نمی‌کنیم؟

<Listing number="20-14" caption="A hypothetical definition of the `Iterator` trait using generics">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-14/src/lib.rs}}
```

</Listing>

تفاوت این است که هنگام استفاده از generics، همان‌طور که در Listing
20-14، باید typeها را در هر پیاده‌سازی annotate کنیم؛ چون همچنین
می‌توانیم `Iterator<String> for Counter` یا هر نوع دیگری را
پیاده‌سازی کنیم، می‌توانستیم چند پیاده‌سازی از `Iterator` برای
`Counter` داشته باشیم. به عبارت دیگر، وقتی تریتی یک type parameter
جنریک دارد، می‌تواند برای یک نوع چند بار پیاده‌سازی شود و هر بار
concrete typeهای type parameterهای جنریک را تغییر دهد. وقتی متد `next`
را روی `Counter` استفاده می‌کنیم، باید annotationهای نوع فراهم کنیم تا
مشخص کنیم کدام پیاده‌سازی از `Iterator` را می‌خواهیم استفاده کنیم.

با انواع مرتبط، نیازی به annotate کردن typeها نداریم، چون نمی‌توانیم
تریتی را روی یک نوع چند بار پیاده‌سازی کنیم. در Listing 20-13 با
تعریفی که از انواع مرتبط استفاده می‌کند، فقط یک بار می‌توانیم
انتخاب کنیم نوع `Item` چه خواهد بود، چون فقط یک `impl Iterator for
Counter` می‌تواند وجود داشته باشد. نیازی نداریم همه جا که `next` را
روی `Counter` فراخوانی می‌کنیم مشخص کنیم که ایتریتوری از مقدارهای
`u32` می‌خواهیم.

انواع مرتبط همچنین بخشی از contract تریت می‌شوند: پیاده‌سازهای تریت
باید نوعی را برای جایگزینی placeholder نوع مرتبط فراهم کنند. انواع
مرتبط اغلب نامی دارند که توصیف می‌کند نوع چگونه استفاده خواهد شد و
document کردن نوع مرتبط در مستندات API یک practice خوب است.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-generic-type-parameters-and-operator-overloading"></a>

<span id="using-default-generic-parameters-and-operator-overloading"></span>
### استفاده از پارامترهای نوع پیش‌فرض و operator overloading

وقتی از type parameterهای جنریک استفاده می‌کنیم، می‌توانیم یک concrete
type پیش‌فرض برای نوع جنریک مشخص کنیم. این نیاز پیاده‌سازهای تریت را
برای مشخص کردن یک concrete type در صورتی که concrete type پیش‌فرض کار
کند از بین می‌برد. شما concrete type پیش‌فرض را هنگام اعلان یک نوع
جنریک با syntax `<PlaceholderType=ConcreteType>` مشخص می‌کنید.

مثالی عالی از situationی که این technique مفید است _operator
overloading_ است، جایی که behavior یک operator (مانند `+`) را در
situationهای خاص customize می‌کنید.

راست به شما اجازه نمی‌دهد operatorهای خود را ایجاد کنید یا operatorهای
دلخواه را overload کنید. اما می‌توانید عملیات‌ها و تریت‌های متناظر
فهرست‌شده در `std::ops` را با پیاده‌سازی تریت‌های مرتبط با operator
overload کنید. برای مثال، در Listing 20-15، operator `+` را برای جمع
دو نمونهٔ `Point` با هم overload می‌کنیم. این کار را با پیاده‌سازی
تریت `Add` روی struct `Point` انجام می‌دهیم.

<Listing number="20-15" file-name="src/main.rs" caption="Implementing the `Add` trait to overload the `+` operator for `Point` instances">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-15/src/main.rs}}
```

</Listing>

متد `add` مقدارهای `x` دو نمونهٔ `Point` و مقدارهای `y` دو نمونهٔ
`Point` را برای ایجاد یک `Point` جدید جمع می‌کند. تریت `Add` یک
associated type به نام `Output` دارد که type بازگردانده‌شده از متد
`add` را تعیین می‌کند.

Concrete type پیش‌فرض در این کد درون تریت `Add` است. اینجا تعریف آن
است:

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

این کد باید به‌طور کلی آشنا به نظر برسد: یک تریت با یک متد و یک
associated type. بخش جدید `Rhs=Self` است: این syntax _پارامترهای نوع
پیش‌فرض_ (default type parameters) نامیده می‌شود. type parameter
جنریک `Rhs` (مخفف “right-hand side”) type پارامتر `rhs` را در متد
`add` تعریف می‌کند. اگر هنگام پیاده‌سازی تریت `Add` concrete typeای
برای `Rhs` مشخص نکنیم، type `Rhs` به‌طور پیش‌فرض `Self` خواهد بود،
که همان typeای است که `Add` را روی آن پیاده‌سازی می‌کنیم.

وقتی `Add` را برای `Point` پیاده‌سازی کردیم، از پیش‌فرض برای `Rhs`
استفاده کردیم چون می‌خواستیم دو نمونهٔ `Point` را جمع کنیم. بیایید
مثالی از پیاده‌سازی تریت `Add` را بررسی کنیم که در آن می‌خواهیم
type `Rhs` را customize کنیم به جای استفاده از پیش‌فرض.

دو struct به نام‌های `Millimeters` و `Meters` داریم که مقدارها را در
unitهای متفاوت نگه می‌دارند. این پیچیدن نازک یک type موجود در struct
دیگر _الگوی newtype_ نامیده می‌شود که در بخش [«پیاده‌سازی تریت‌های
خارجی با الگوی Newtype»][newtype]<!-- ignore --> با جزئیات بیشتر توضیح
می‌دهیم. می‌خواهیم مقدارهای به millimeter را به مقدارهای به meter
اضافه کنیم و پیاده‌سازی `Add` conversion را به‌درستی انجام دهد.
می‌توانیم `Add` را برای `Millimeters` با `Meters` به‌عنوان `Rhs`
پیاده‌سازی کنیم، همان‌طور که در Listing 20-16 نشان داده شده است.

<Listing number="20-16" file-name="src/lib.rs" caption="Implementing the `Add` trait on `Millimeters` to add `Millimeters` and `Meters`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-16/src/lib.rs}}
```

</Listing>

برای جمع `Millimeters` و `Meters`، `impl Add<Meters>` را مشخص می‌کنیم
تا مقدار type parameter `Rhs` را به جای استفاده از پیش‌فرض `Self`
تنظیم کنیم.

از پارامترهای نوع پیش‌فرض در دو روش اصلی استفاده خواهید کرد:

1. برای extend کردن یک نوع بدون break کردن کد موجود
2. برای اجازه دادن به customize کردن در caseهای خاصی که بیشتر کاربران به آن نیاز ندارند

تریت `Add` کتابخانهٔ استاندارد مثالی از هدف دوم است: معمولاً دو نوع
like را جمع می‌کنید، اما تریت `Add` توانایی customize کردن beyond
that را فراهم می‌کند. استفاده از یک type parameter پیش‌فرض در تعریف
تریت `Add` به این معنی است که بیشتر وقت‌ها نیازی ندارید پارامتر
اضافی را مشخص کنید. به عبارت دیگر، مقداری boilerplate پیاده‌سازی
لازم نیست و استفاده از تریت راحت‌تر می‌شود.

هدف اول شبیه هدف دوم اما در reverse است: اگر بخواهید یک type parameter
به تریت موجود اضافه کنید، می‌توانید به آن یک پیش‌فرض بدهید تا
extension functionality تریت بدون break کردن کد پیاده‌سازی موجود ممکن
شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="fully-qualified-syntax-for-disambiguation-calling-methods-with-the-same-name"></a>
<a id="disambiguating-between-methods-with-the-same-name"></a>

<span id="disambiguating-between-identically-named-methods"></span>
### تمایز بین متدهایی با نام یکسان

هیچ چیز در راست جلوی داشتن متدی با نام یکسان توسط یک تریت با متد
تریت دیگر را نمی‌گیرد، و راست همچنین جلوی پیاده‌سازی هر دو تریت
روی یک نوع را نمی‌گیرد. همچنین ممکن است متدی را directly روی نوع با
نام یکسان متدهای تریت‌ها پیاده‌سازی کنید.

هنگام فراخوانی متدهایی با نام یکسان، باید به راست بگویید کدام یک را
می‌خواهید استفاده کنید. کد در Listing 20-17 را در نظر بگیرید که در آن
دو تریت `Pilot` و `Wizard` را تعریف کرده‌ایم که هر دو متدی به نام
`fly` دارند. سپس هر دو تریت را روی نوع `Human` که already متدی به نام
`fly` روی آن پیاده‌سازی شده پیاده‌سازی می‌کنیم. هر متد `fly` کار
متفاوتی انجام می‌دهد.

<Listing number="20-17" file-name="src/main.rs" caption="Two traits are defined to have a `fly` method and are implemented on the `Human` type, and a `fly` method is implemented on `Human` directly.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-17/src/main.rs:here}}
```

</Listing>

وقتی `fly` را روی نمونه‌ای از `Human` فراخوانی می‌کنیم، کامپایلر
به‌طور پیش‌فرض متدی را که directly روی نوع پیاده‌سازی شده فراخوانی
می‌کند، همان‌طور که در Listing 20-18 نشان داده شده است.

<Listing number="20-18" file-name="src/main.rs" caption="Calling `fly` on an instance of `Human`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-18/src/main.rs:here}}
```

</Listing>

اجرای این کد `*waving arms furiously*` را چاپ می‌کند و نشان می‌دهد
راست متد `fly` پیاده‌سازی‌شده روی `Human` را directly فراخوانی کرده
است.

برای فراخوانی متدهای `fly` از تریت `Pilot` یا تریت `Wizard`، باید از
syntax صریح‌تری برای مشخص کردن اینکه کدام متد `fly` را منظور داریم
استفاده کنیم. Listing 20-19 این syntax را نشان می‌دهد.

<Listing number="20-19" file-name="src/main.rs" caption="Specifying which trait’s `fly` method we want to call">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-19/src/main.rs:here}}
```

</Listing>

مشخص کردن نام تریت پیش از نام متد به راست روشن می‌کند کدام
پیاده‌سازی `fly` را می‌خواهیم فراخوانی کنیم. همچنین می‌توانستیم
`Human::fly(&person)` بنویسیم که معادل `person.fly()` استفاده‌شده در
Listing 20-19 است، اما اگر نیازی به disambiguate کردن نباشد نوشتن آن
کمی طولانی‌تر است.

اجرای این کد موارد زیر را چاپ می‌کند:

```console
{{#include ../listings/ch20-advanced-features/listing-20-19/output.txt}}
```

چون متد `fly` یک پارامتر `self` می‌پذیرد، اگر دو _type_ داشتیم که هر
دو یک _تریت_ را پیاده‌سازی می‌کنند، راست می‌توانست بر اساس type
`self` تشخیص دهد کدام پیاده‌سازی تریت را استفاده کند.

با این حال، associated functionهایی که method نیستند پارامتر `self`
ندارند. وقتی چند type یا تریت وجود دارند که non-method functionهایی
با نام تابع یکسان تعریف می‌کنند، راست همیشه نمی‌داند کدام type را
منظور دارید مگر اینکه از fully qualified syntax استفاده کنید. برای
مثال، در Listing 20-20، تریتی برای یک animal shelter که می‌خواهد همهٔ
baby dogها را Spot نام‌گذاری کند ایجاد می‌کنیم. یک تریت `Animal` با
یک associated non-method function به نام `baby_name` می‌سازیم. تریت
`Animal` برای struct `Dog` پیاده‌سازی می‌شود که روی آن همچنین یک
associated non-method function به نام `baby_name` را directly فراهم
می‌کنیم.

<Listing number="20-20" file-name="src/main.rs" caption="A trait with an associated function and a type with an associated function of the same name that also implements the trait">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-20/src/main.rs}}
```

</Listing>

کد نام‌گذاری همهٔ puppyها به Spot را در associated function
`baby_name` که روی `Dog` تعریف شده پیاده‌سازی می‌کنیم. نوع `Dog`
همچنین تریت `Animal` را که characteristicهای همهٔ animalها را توصیف
می‌کند پیاده‌سازی می‌کند. baby dogها puppy نامیده می‌شوند و این در
پیاده‌سازی تریت `Animal` روی `Dog` در function `baby_name` مرتبط با
تریت `Animal` بیان می‌شود.

در `main`، تابع `Dog::baby_name` را فراخوانی می‌کنیم که associated
function تعریف‌شده روی `Dog` را directly فراخوانی می‌کند. این کد
موارد زیر را چاپ می‌کند:

```console
{{#include ../listings/ch20-advanced-features/listing-20-20/output.txt}}
```

این خروجی آن چیزی نیست که می‌خواستیم. می‌خواهیم تابع `baby_name`
که بخشی از تریت `Animal` است و روی `Dog` پیاده‌سازی کرده‌ایم را
فراخوانی کنیم تا کد `A baby dog is called a puppy` را چاپ کند.
Technique مشخص کردن نام تریت که در Listing 20-19 استفاده کردیم اینجا
کمک نمی‌کند؛ اگر `main` را به کد در Listing 20-21 تغییر دهیم، خطای
کامپایل می‌گیریم.

<Listing number="20-21" file-name="src/main.rs" caption="Attempting to call the `baby_name` function from the `Animal` trait, but Rust doesn’t know which implementation to use">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-21/src/main.rs:here}}
```

</Listing>

چون `Animal::baby_name` پارامتر `self` ندارد و ممکن است typeهای دیگری
تریت `Animal` را پیاده‌سازی کنند، راست نمی‌تواند تشخیص دهد کدام
پیاده‌سازی `Animal::baby_name` را می‌خواهیم. این خطای کامپایلر را
می‌گیریم:

```console
{{#include ../listings/ch20-advanced-features/listing-20-21/output.txt}}
```

برای disambiguate کردن و گفتن به راست که می‌خواهیم از پیاده‌سازی
`Animal` برای `Dog` استفاده کنیم در مقابل پیاده‌سازی `Animal` برای
type دیگری، باید از fully qualified syntax استفاده کنیم. Listing 20-22
نحوهٔ استفاده از fully qualified syntax را نشان می‌دهد.

<Listing number="20-22" file-name="src/main.rs" caption="Using fully qualified syntax to specify that we want to call the `baby_name` function from the `Animal` trait as implemented on `Dog`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-22/src/main.rs:here}}
```

</Listing>

ما به راست یک type annotation درون angle bracketها می‌دهیم که نشان
می‌دهد می‌خواهیم متد `baby_name` را از تریت `Animal` همان‌طور که روی
`Dog` پیاده‌سازی شده فراخوانی کنیم با گفتن اینکه می‌خواهیم type
`Dog` را برای این فراخوانی تابع به‌عنوان `Animal` در نظر بگیریم. این
کد حالا آنچه می‌خواهیم را چاپ می‌کند:

```console
{{#include ../listings/ch20-advanced-features/listing-20-22/output.txt}}
```

به‌طور کلی، fully qualified syntax به این شکل تعریف می‌شود:

```rust,ignore
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

برای associated functionهایی که method نیستند، `receiver` وجود نخواهد
داشت: فقط list دیگر آرگومان‌ها خواهد بود. شما می‌توانید fully
qualified syntax را همه جا که تابع یا متدی را فراخوانی می‌کنید
استفاده کنید. با این حال، مجاز هستید هر بخش از این syntax را که راست
می‌تواند از اطلاعات دیگر در برنامه تشخیص دهد حذف کنید. شما تنها در
caseهایی که چند پیاده‌سازی با نام یکسان وجود دارند و راست به کمک
نیاز دارد تا تشخیص دهد کدام پیاده‌سازی را می‌خواهید فراخوانی کنید به
این syntax verboseتر نیاز دارید.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-supertraits-to-require-one-traits-functionality-within-another-trait"></a>

<span id="using-supertraits"></span>
### استفاده از supertraitها

گاهی ممکن است تعریف تریتی بنویسید که به تریت دیگری وابسته است: برای
اینکه نوعی تریت اول را پیاده‌سازی کند، می‌خواهید آن نوع را ملزم
کنید تریت دوم را نیز پیاده‌سازی کند. این کار را برای این انجام
می‌دهید که تعریف تریت شما بتواند از associated itemهای تریت دوم
استفاده کند. تریتی که تعریف تریت شما به آن تکیه دارد _supertrait_
تریت شما نامیده می‌شود.

برای مثال، فرض کنید می‌خواهیم تریت `OutlinePrint` با متد
`outline_print` بسازیم که یک مقدار داده‌شده را به‌گونه‌ای format و
چاپ می‌کند که در asteriskها frame شود. یعنی با داشتن struct `Point`
که تریت `Display` کتابخانهٔ استاندارد را پیاده‌سازی می‌کند تا نتیجه
`(x, y)` باشد، وقتی `outline_print` را روی نمونهٔ `Point`ای که `x` آن
`1` و `y` آن `3` است فراخوانی می‌کنیم، باید موارد زیر را چاپ کند:

```text
**********
*        *
* (1, 3) *
*        *
**********
```

در پیاده‌سازی متد `outline_print`، می‌خواهیم از functionality تریت
`Display` استفاده کنیم. بنابراین، باید مشخص کنیم تریت `OutlinePrint`
تنها برای typeهایی کار می‌کند که `Display` را نیز پیاده‌سازی
می‌کنند و functionalityای که `OutlinePrint` نیاز دارد را فراهم
می‌کنند. می‌توانیم این کار را در تعریف تریت با مشخص کردن
`OutlinePrint: Display` انجام دهیم. این technique شبیه افزودن یک trait
bound به تریت است. Listing 20-23 پیاده‌سازی تریت `OutlinePrint` را
نشان می‌دهد.

<Listing number="20-23" file-name="src/main.rs" caption="Implementing the `OutlinePrint` trait that requires the functionality from `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-23/src/main.rs:here}}
```

</Listing>

چون مشخص کرده‌ایم `OutlinePrint` به تریت `Display` نیاز دارد،
می‌توانیم از تابع `to_string` استفاده کنیم که به‌طور خودکار برای هر
typeای که `Display` را پیاده‌سازی می‌کند پیاده‌سازی می‌شود. اگر سعی
می‌کردیم `to_string` را بدون افزودن colon و مشخص کردن تریت `Display`
پس از نام تریت استفاده کنیم، خطایی می‌گرفتیم که می‌گفت هیچ متدی به
نام `to_string` برای type `&Self` در scope فعلی یافت نشد.

بیایید ببینیم وقتی سعی می‌کنیم `OutlinePrint` را روی typeای که
`Display` را پیاده‌سازی نمی‌کند، مانند struct `Point`، پیاده‌سازی
کنیم چه اتفاقی می‌افتد:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/src/main.rs:here}}
```

</Listing>

خطایی می‌گیریم که می‌گوید `Display` required است اما پیاده‌سازی نشده
است:

```console
{{#include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/output.txt}}
```

برای fix کردن این، `Display` را روی `Point` پیاده‌سازی می‌کنیم و
constraintای که `OutlinePrint` نیاز دارد را برآورده می‌کنیم، به این
شکل:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-03-impl-display-for-point/src/main.rs:here}}
```

</Listing>

سپس پیاده‌سازی تریت `OutlinePrint` روی `Point` با موفقیت کامپایل
می‌شود و می‌توانیم `outline_print` را روی نمونهٔ `Point` فراخوانی
کنیم تا آن را در outlineای از asteriskها نمایش دهد.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-to-implement-external-traits-on-external-types"></a>
<a id="using-the-newtype-pattern-to-implement-external-traits"></a>

<span id="implementing-external-traits-with-the-newtype-pattern"></span>
### پیاده‌سازی تریت‌های خارجی با الگوی Newtype

در بخش [«پیاده‌سازی یک تریت روی یک نوع»][implementing-a-trait-on-a-type]<!--
ignore --> در فصل ۱۰، orphan rule را ذکر کردیم که می‌گوید تنها اجازه
داریم تریتی را روی نوعی پیاده‌سازی کنیم اگر یا تریت یا نوع، یا هر
دو، local به crate ما باشند. می‌توان از این محدودیت با استفاده از
الگوی newtype عبور کرد که شامل ایجاد یک نوع جدید در یک tuple struct
است. (ما tuple structها را در بخش [«ایجاد انواع متفاوت با Tuple
Structها»][tuple-structs]<!-- ignore --> در فصل ۵ پوشش دادیم.) tuple
struct یک field خواهد داشت و یک wrapper نازک حول typeای خواهد بود که
می‌خواهیم تریتی را روی آن پیاده‌سازی کنیم. سپس wrapper type local به
crate ما است و می‌توانیم تریت را روی wrapper پیاده‌سازی کنیم.
_Newtype_ اصطلاحی است که از زبان برنامه‌نویسی Haskell می‌آید. هیچ
runtime performance penalty برای استفاده از این الگو وجود ندارد و
wrapper type در زمان کامپایل elide می‌شود.

به‌عنوان مثال، فرض کنید می‌خواهیم `Display` را روی `Vec<T>`
پیاده‌سازی کنیم، که orphan rule ما را از انجام مستقیم آن بازمی‌دارد
چون تریت `Display` و type `Vec<T>` خارج از crate ما تعریف شده‌اند.
می‌توانیم struct `Wrapper` بسازیم که نمونه‌ای از `Vec<T>` را نگه
می‌دارد؛ سپس می‌توانیم `Display` را روی `Wrapper` پیاده‌سازی کنیم و
از مقدار `Vec<T>` استفاده کنیم، همان‌طور که در Listing 20-24 نشان
داده شده است.

<Listing number="20-24" file-name="src/main.rs" caption="Creating a `Wrapper` type around `Vec<String>` to implement `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-24/src/main.rs}}
```

</Listing>

پیاده‌سازی `Display` از `self.0` برای دسترسی به `Vec<T>` داخلی
استفاده می‌کند چون `Wrapper` یک tuple struct است و `Vec<T>` item با
index 0 در tuple است. سپس می‌توانیم از functionality تریت `Display`
روی `Wrapper` استفاده کنیم.

Downside استفاده از این technique این است که `Wrapper` یک نوع جدید
است، پس متدهای مقداری که نگه می‌دارد را ندارد. باید همهٔ متدهای
`Vec<T>` را directly روی `Wrapper` پیاده‌سازی کنیم به‌طوری که متدها به
`self.0` delegate کنند، که این به ما اجازه می‌دهد `Wrapper` را دقیقاً
مانند `Vec<T>` تلقی کنیم. اگر می‌خواستیم نوع جدید همهٔ متدهای نوع
داخلی را داشته باشد، پیاده‌سازی تریت `Deref` روی `Wrapper` برای
بازگرداندن نوع داخلی یک راه‌حل خواهد بود (پیاده‌سازی تریت `Deref`
را در بخش [«رفتار Smart Pointerها مانند Referenceهای معمولی»][smart-pointer-deref]<!--
ignore --> در فصل ۱۵ بحث کردیم). اگر نمی‌خواستیم type `Wrapper` همهٔ
متدهای نوع داخلی را داشته باشد—برای مثال، برای restrict کردن behavior
type `Wrapper`—باید فقط متدهایی را که می‌خواهیم به‌صورت دستی
پیاده‌سازی کنیم.

این الگوی newtype حتی وقتی تریت‌ها درگیر نیستند نیز مفید است. بیایید
focus را تغییر دهیم و به چند راه پیشرفته برای تعامل با type system
راست نگاهی بیندازیم.

[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
[implementing-a-trait-on-a-type]: ch10-02-traits.html#implementing-a-trait-on-a-type
[traits]: ch10-02-traits.html
[smart-pointer-deref]: ch15-02-deref.html#treating-smart-pointers-like-regular-references
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
