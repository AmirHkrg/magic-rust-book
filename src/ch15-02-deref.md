<!-- Old headings. Do not remove or links may break. -->

<a id="treating-smart-pointers-like-regular-references-with-the-deref-trait"></a>
<a id="treating-smart-pointers-like-regular-references-with-deref"></a>

<span id="treating-smart-pointers-like-regular-references"></span>
## برخورد با اشاره‌گر‌های هوشمند مانند ارجاع‌های معمولی

پیاده‌سازی صفت `Deref` به شما اجازه می‌دهد behavior عملگر _dereference_ `*` را (که نباید با عملگر ضرب یا glob اشتباه گرفته شود) سفارشی کنید. با پیاده‌سازی `Deref` به نحوی که یک اشاره‌گر هوشمند بتواند مانند یک ارجاع معمولی رفتار کند، می‌توانید کدی بنویسید که روی ارجاع‌ها کار می‌کند و از آن کد با اشاره‌گر‌های هوشمند هم استفاده کنید.

ابتدا ببینیم عملگر dereference با ارجاع‌های معمولی چگونه کار می‌کند. سپس تلاش می‌کنیم یک نوع سفارشی که مانند `Box<T>` رفتار می‌کند تعریف کنیم و ببینیم چرا عملگر dereference روی نوع تازه‌تعریف‌شده ما مانند یک ارجاع کار نمی‌کند. بررسی می‌کنیم چگونه پیاده‌سازی صفت `Deref` امکان می‌دهد اشاره‌گر‌های هوشمند به شیوه‌ای شبیه ارجاع‌ها کار کنند. سپس به قابلیت deref coercion راست نگاه می‌کنیم و ببینیم چگونه به ما اجازه می‌دهد با هر دو، ارجاع‌ها یا اشاره‌گر‌های هوشمند کار کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="following-the-pointer-to-the-value-with-the-dereference-operator"></a>
<a id="following-the-pointer-to-the-value"></a>

<span id="following-the-reference-to-the-value"></span>
### دنبال کردن ارجاع تا مقدار

یک ارجاع معمولی نوعی اشاره‌گر است، و یکی از راه‌های فکر کردن به اشاره‌گر این است که آن را یک فلش به مقداری که جای دیگری ذخیره شده ببینیم. در list 15-6، یک ارجاع به مقدار `i32` ایجاد می‌کنیم و سپس از عملگر dereference برای دنبال کردن ارجاع تا مقدار استفاده می‌کنیم.

<Listing number="15-6" file-name="src/main.rs" caption="استفاده از عملگر dereference برای دنبال کردن ارجاع به مقدار `i32`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-06/src/main.rs}}
```

</Listing>

متغیر `x` مقدار `i32` برابر `5` را نگه می‌دارد. `y` را برابر یک ارجاع به `x` قرار می‌دهیم. می‌توانیم assert کنیم که `x` برابر `5` است. با این حال، اگر بخواهیم دربارهٔ مقدار داخل `y` assert کنیم، باید از `*y` استفاده کنیم تا ارجاع را تا مقداری که به آن اشاره می‌کند دنبال کنیم (از این رو _dereference_) تا کامپایلر بتواند مقدار واقعی را مقایسه کند. وقتی `y` را dereference می‌کنیم، به مقدار integerای که `y` به آن اشاره می‌کند دسترسی داریم و می‌توانیم آن را با `5` مقایسه کنیم.

اگر به جای آن تلاش کنیم `assert_eq!(5, y);` بنویسیم، این خطای کامپایل را می‌گیریم:

```console
{{#include ../listings/ch15-smart-pointers/output-only-01-comparing-to-reference/output.txt}}
```

مقایسهٔ یک عدد و یک ارجاع به عدد مجاز نیست زیرا آن‌ها انواع متفاوتی هستند. باید از عملگر dereference استفاده کنیم تا ارجاع را تا مقداری که به آن اشاره می‌کند دنبال کنیم.

<span id="using-boxt-like-a-reference"></span>
### استفاده از `Box<T>` مانند یک ارجاع

می‌توانیم کد list 15-6 را بازنویسی کنیم تا به جای ارجاع از `Box<T>` استفاده کند؛ عملگر dereference استفاده‌شده روی `Box<T>` در list 15-7 به همان شکلی کار می‌کند که عملگر dereference روی ارجاع در list 15-6 کار می‌کند.

<Listing number="15-7" file-name="src/main.rs" caption="استفاده از عملگر dereference روی `Box<i32>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-07/src/main.rs}}
```

</Listing>

تفاوت اصلی list 15-7 با list 15-6 این است که در اینجا `y` را برابر نمونه‌ای از box که به کپی مقدار `x` اشاره می‌کند قرار می‌دهیم به جای ارجاعی که به مقدار `x` اشاره می‌کند. در آخرین assert، می‌توانیم از عملگر dereference برای دنبال کردن اشاره‌گر box به همان شکلی که وقتی `y` یک ارجاع بود استفاده کنیم. در ادامه بررسی می‌کنیم چه چیزی دربارهٔ `Box<T>` خاص است که امکان استفاده از عملگر dereference را فراهم می‌کند با تعریف نوع box خودمان.

<span id="defining-our-own-smart-pointer"></span>
### تعریف اشاره‌گر هوشمند خودمان

بیایید یک نوع wrapper شبیه نوع `Box<T>` که کتابخانهٔ استاندارد فراهم می‌کند بسازیم تا تجربه کنیم چگونه انواع اشاره‌گر هوشمند به‌طور پیش‌فرض متفاوت از ارجاع‌ها رفتار می‌کنند. سپس نگاه می‌کنیم چگونه توانایی استفاده از عملگر dereference را اضافه کنیم.

> نکته: یک تفاوت بزرگ بین نوع `MyBox<T>` که می‌خواهیم بسازیم و `Box<T>` واقعی این است: نسخهٔ ما داده‌هایش را روی heap ذخیره نمی‌کند. ما در این مثال روی `Deref` تمرکز می‌کنیم، بنابراین اینکه داده‌ها واقعاً کجا ذخیره می‌شوند کمتر از behavior شبیه اشاره‌گر مهم است.

نوع `Box<T>` در نهایت به‌عنوان یک tuple struct با یک عنصر تعریف می‌شود، بنابراین list 15-8 یک نوع `MyBox<T>` به همان شکل تعریف می‌کند. همچنین یک تابع `new` برای match کردن تابع `new` تعریف‌شده روی `Box<T>` تعریف می‌کنیم.

<Listing number="15-8" file-name="src/main.rs" caption="تعریف نوع `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-08/src/main.rs:here}}
```

</Listing>

structی به نام `MyBox` تعریف می‌کنیم و type parameter جنریک `T` اعلان می‌کنیم زیرا می‌خواهیم نوع ما بتواند مقادیر از هر نوعی را نگه دارد. نوع `MyBox` یک tuple struct با یک عنصر از نوع `T` است. تابع `MyBox::new` یک پارامتر از نوع `T` می‌گیرد و نمونهٔ `MyBox`ای که مقدار پاس‌داده‌شده را نگه می‌دارد برمی‌گرداند.

بیایید تلاش کنیم تابع `main` در list 15-7 را به list 15-8 اضافه کنیم و آن را تغییر دهیم تا به جای `Box<T>` از نوع `MyBox<T>` استفاده کند. کد در list 15-9 کامپایل نمی‌شود، زیرا راست نمی‌داند چگونه `MyBox` را dereference کند.

<Listing number="15-9" file-name="src/main.rs" caption="تلاش برای استفاده از `MyBox<T>` به همان شکلی که از ارجاع‌ها و `Box<T>` استفاده می‌کردیم">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-09/src/main.rs:here}}
```

</Listing>

در اینجا خطای کامپایل حاصل آمده است:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-09/output.txt}}
```

نوع `MyBox<T>` ما قابل dereference کردن نیست زیرا این توانایی را روی نوعمان پیاده‌سازی نکرده‌ایم. برای فعال کردن dereferencing با عملگر `*`، صفت `Deref` را پیاده‌سازی می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="treating-a-type-like-a-reference-by-implementing-the-deref-trait"></a>

<span id="implementing-the-deref-trait"></span>
### پیاده‌سازی صفت `Deref`

همان‌طور که در [«پیاده‌سازی یک صفت روی نوع»][impl-trait]<!-- ignore --> در فصل ۱۰ بحث کردیم، برای پیاده‌سازی یک صفت باید implementation برای متدهای required صفت فراهم کنیم. صفت `Deref` که کتابخانهٔ استاندارد فراهم می‌کند require می‌کند یک متد به نام `deref` پیاده‌سازی کنیم که `self` را borrow می‌کند و یک ارجاع به دادهٔ داخلی برمی‌گرداند. list 15-10 یک پیاده‌سازی `Deref` برای اضافه کردن به تعریف `MyBox<T>` را شامل می‌شود.

<Listing number="15-10" file-name="src/main.rs" caption="پیاده‌سازی `Deref` روی `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-10/src/main.rs:here}}
```

</Listing>

syntax `type Target = T;` یک associated type برای صفت `Deref` تعریف می‌کند تا استفاده کند. associated typeها راهی کمی متفاوت برای اعلان type parameter جنریک هستند، اما فعلاً نیازی نیست نگرانشان باشید؛ در فصل ۲۰ با جزئیات بیشتر پوشش می‌دهیم.

بدنهٔ متد `deref` را با `&self.0` پر می‌کنیم تا `deref` یک ارجاع به مقداری که می‌خواهیم با عملگر `*` به آن دسترسی داشته باشیم برمی‌گرداند؛ recall کنید از [«ایجاد انواع متفاوت با tuple structها»][tuple-structs]<!-- ignore --> در فصل ۵ که `.0` به اولین مقدار در یک tuple struct دسترسی پیدا می‌کند. تابع `main` در list 15-9 که `*` را روی مقدار `MyBox<T>` فراخوانی می‌کند حالا کامپایل می‌شود و assertها pass می‌شوند!

بدون صفت `Deref`، کامپایلر تنها می‌تواند ارجاع‌های `&` را dereference کند. متد `deref` به کامپایلر توانایی می‌دهد مقداری از هر نوعی که `Deref` را پیاده‌سازی می‌کند بگیرد و متد `deref` را فراخوانی کند تا یک ارجاع که می‌داند چگونه dereference کند به دست آورد.

وقتی `*y` را در list 15-9 وارد کردیم، پشت صحنه راست در واقع این کد را اجرا کرد:

```rust,ignore
*(y.deref())
```

راست عملگر `*` را با فراخوانی متد `deref` و سپس یک dereference معمولی جایگزین می‌کند تا ما نیازی نداشته باشیم دربارهٔ اینکه آیا باید متد `deref` را فراخوانی کنیم یا نه فکر کنیم. این قابلیت راست به ما اجازه می‌دهد کدی بنویسیم که به‌طور identical چه با ارجاع معمولی و چه با نوعی که `Deref` را پیاده‌سازی می‌کند کار می‌کند.

دلیل اینکه متد `deref` یک ارجاع به مقدار برمی‌گرداند، و اینکه dereference معمولی خارج از پرانتزها در `*(y.deref())` همچنان لازم است، به ownership system برمی‌گردد. اگر متد `deref` مستقیماً مقدار را به جای ارجاع به مقدار برمی‌گرداند، مقدار از `self` move می‌شد. ما نمی‌خواهیم در این مورد یا در بیشتر caseهایی که از عملگر dereference استفاده می‌کنیم ownership مقدار داخلی داخل `MyBox<T>` را بگیریم.

توجه کنید عملگر `*` با فراخوانی متد `deref` و سپس فراخوانی عملگر `*` فقط یک بار، هر بار که در کد ما `*` استفاده می‌کنیم جایگزین می‌شود. چون جایگزینی عملگر `*` به‌طور بی‌نهایت recurse نمی‌کند، به دادهٔ نوع `i32` می‌رسیم که با `5` در `assert_eq!` در list 15-9 match می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="implicit-deref-coercions-with-functions-and-methods"></a>
<a id="using-deref-coercions-in-functions-and-methods"></a>

<span id="using-deref-coercion-in-functions-and-methods"></span>
### استفاده از Deref Coercion در توابع و متدها

_Deref coercion_ یک ارجاع به نوعی که صفت `Deref` را پیاده‌سازی می‌کند به یک ارجاع به نوع دیگر تبدیل می‌کند. برای مثال، deref coercion می‌تواند `&String` را به `&str` تبدیل کند زیرا `String` صفت `Deref` را به نحوی پیاده‌سازی می‌کند که `&str` برمی‌گرداند. Deref coercion یک convenience است که راست روی آرگومان‌های توابع و متدها انجام می‌دهد و تنها روی انواعی کار می‌کند که صفت `Deref` را پیاده‌سازی می‌کنند. وقتی یک ارجاع به مقدار نوع خاصی را به‌عنوان آرگومان به تابع یا متدی پاس می‌دهیم که parameter type آن match نمی‌کند، به‌طور خودکار اتفاق می‌افتد. دنباله‌ای از فراخوانی‌های متد `deref` نوعی را که فراهم کرده‌ایم به نوعی که پارامتر نیاز دارد تبدیل می‌کند.

Deref coercion به راست اضافه شد تا برنامه‌نویسان هنگام نوشتن فراخوانی‌های تابع و متد نیازی نداشته باشند بسیاری از ارجاع‌ها و dereferenceهای explicit با `&` و `*` اضافه کنند. قابلیت deref coercion همچنین به ما اجازه می‌دهد کد بیشتری بنویسیم که بتواند هم با ارجاع‌ها و هم با اشاره‌گر‌های هوشمند کار کند.

برای دیدن deref coercion در عمل، بیایید از نوع `MyBox<T>` که در list 15-8 تعریف کردیم و همچنین پیاده‌سازی `Deref` که در list 15-10 اضافه کردیم استفاده کنیم. list 15-11 تعریف تابعی را نشان می‌دهد که پارامتر string slice دارد.

<Listing number="15-11" file-name="src/main.rs" caption="تابع `hello` که پارامتر `name` از نوع `&str` دارد">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-11/src/main.rs:here}}
```

</Listing>

می‌توانیم تابع `hello` را با یک string slice به‌عنوان آرگومان فراخوانی کنیم، برای مثال `hello("Rust");`. Deref coercion امکان فراخوانی `hello` با یک ارجاع به مقدار نوع `MyBox<String>` را فراهم می‌کند، همان‌طور که در list 15-12 نشان داده شده است.

<Listing number="15-12" file-name="src/main.rs" caption="فراخوانی `hello` با ارجاع به مقدار `MyBox<String>` که به دلیل deref coercion کار می‌کند">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-12/src/main.rs:here}}
```

</Listing>

در اینجا تابع `hello` را با آرگومان `&m` فراخوانی می‌کنیم که یک ارجاع به مقدار `MyBox<String>` است. چون صفت `Deref` را روی `MyBox<T>` در list 15-10 پیاده‌سازی کردیم، راست می‌تواند `&MyBox<String>` را به `&String` تبدیل کند با فراخوانی `deref`. کتابخانهٔ استاندارد یک پیاده‌سازی `Deref` روی `String` فراهم می‌کند که یک string slice برمی‌گرداند، و این در مستندات API برای `Deref` آمده است. راست `deref` را دوباره فراخوانی می‌کند تا `&String` را به `&str` تبدیل کند که با تعریف تابع `hello` match می‌کند.

اگر راست deref coercion را پیاده‌سازی نکرده بود، مجبور بودیم به جای کد در list 15-12 کد در list 15-13 را بنویسیم تا `hello` را با مقدار نوع `&MyBox<String>` فراخوانی کنیم.

<Listing number="15-13" file-name="src/main.rs" caption="کدی که مجبور بودیم بنویسیم اگر راست deref coercion نداشت">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-13/src/main.rs:here}}
```

</Listing>

`(*m)` مقدار `MyBox<String>` را به `String` dereference می‌کند. سپس `&` و `[..]` یک string slice از `String` می‌گیرند که برابر کل string است تا با signature تابع `hello` match کند. این کد بدون deref coercion خواندن، نوشتن و فهمیدن آن سخت‌تر است با تمام این symbols درگیر. Deref coercion به راست اجازه می‌دهد این تبدیل‌ها را به‌طور خودکار برای ما انجام دهد.

وقتی صفت `Deref` برای انواع درگیر تعریف شده باشد، راست انواع را تحلیل می‌کند و از `Deref::deref` به تعداد لازم استفاده می‌کند تا یک ارجاع به دست آید که با parameter type match شود. تعداد دفعاتی که `Deref::deref` باید درج شود در compile time حل می‌شود، بنابراین استفاده از deref coercion هیچ runtime penalty ندارد!

<!-- Old headings. Do not remove or links may break. -->

<a id="how-deref-coercion-interacts-with-mutability"></a>

<span id="handling-deref-coercion-with-mutable-references"></span>
### رسیدگی به Deref Coercion با ارجاع‌های mutable

مشابه اینکه چگونه از صفت `Deref` برای override کردن عملگر `*` روی ارجاع‌های immutable استفاده می‌کنید، می‌توانید از صفت `DerefMut` برای override کردن عملگر `*` روی ارجاع‌های mutable استفاده کنید.

راست deref coercion را وقتی سه case زیر از انواع و پیاده‌سازی‌های صفت را پیدا می‌کند انجام می‌دهد:

1. از `&T` به `&U` وقتی `T: Deref<Target=U>`
2. از `&mut T` به `&mut U` وقتی `T: DerefMut<Target=U>`
3. از `&mut T` به `&U` وقتی `T: Deref<Target=U>`

دو case اول یکسان هستند به جز اینکه دومی mutability را پیاده‌سازی می‌کند. case اول بیان می‌کند اگر `&T` داشته باشید و `T` صفت `Deref` را به نوعی `U` پیاده‌سازی کند، می‌توانید به‌طور transparent یک `&U` به دست آورید. case دوم بیان می‌کند همان deref coercion برای ارجاع‌های mutable هم اتفاق می‌افتد.

case سوم trickier است: راست همچنین یک ارجاع mutable را به immutable coerce می‌کند. اما عکس آن _ممکن نیست_: ارجاع‌های immutable هرگز به mutable coerce نمی‌شوند. چون به دلیل borrowing rules، اگر یک ارجاع mutable داشته باشید، آن ارجاع mutable باید تنها ارجاع به آن داده باشد (در غیر این صورت، برنامه کامپایل نمی‌شود). تبدیل یک ارجاع mutable به یک ارجاع immutable هرگز borrowing rules را break نمی‌کند. تبدیل یک ارجاع immutable به mutable require می‌کرد که ارجاع immutable اولیه تنها ارجاع immutable به آن داده باشد، اما borrowing rules این را تضمین نمی‌کنند. بنابراین، راست نمی‌تواند فرض کند تبدیل یک ارجاع immutable به mutable ممکن است.

[impl-trait]: ch10-02-traits.html#implementing-a-trait-on-a-type
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
