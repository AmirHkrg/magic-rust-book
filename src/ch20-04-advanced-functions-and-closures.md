<span id="advanced-functions-and-closures"></span>
## توابع و کلوژرهای پیشرفته

این بخش برخی ویژگی‌های پیشرفتهٔ مرتبط با توابع و کلوژرها را بررسی می‌کند، از جمله اشاره‌گرهای تابع و بازگرداندن کلوژرها.

<span id="function-pointers"></span>
### اشاره‌گرهای تابع

ما دربارهٔ نحوهٔ پاس دادن کلوژرها به توابع صحبت کرده‌ایم؛ شما همچنین می‌توانید توابع معمولی را به توابع پاس دهید! این technique وقتی مفید است که می‌خواهید تابعی را که قبلاً تعریف کرده‌اید پاس دهید نه اینکه کلوژر جدیدی تعریف کنید. توابع به type `fn` (با _f_ کوچک) coerce می‌شوند، نه trait کلوژر `Fn`. type `fn` یک _اشاره‌گر تابع_ (function pointer) نامیده می‌شود. پاس دادن توابع با اشاره‌گرهای تابع به شما امکان می‌دهد توابع را به‌عنوان آرگومان به توابع دیگر استفاده کنید.

syntax برای مشخص کردن اینکه یک پارامتر اشاره‌گر تابع است شبیه syntax کلوژرهاست، همان‌طور که در Listing 20-28 نشان داده شده است، که در آن تابعی به نام `add_one` تعریف کرده‌ایم که 1 به پارامتر خود اضافه می‌کند. تابع `do_twice` دو پارامتر می‌پذیرد: یک اشاره‌گر تابع به هر تابعی که پارامتری از نوع `i32` می‌پذیرد و `i32` برمی‌گرداند، و یک مقدار `i32`. تابع `do_twice` تابع `f` را دو بار فراخوانی می‌کند و مقدار `arg` را به آن پاس می‌دهد، سپس دو نتیجهٔ فراخوانی تابع را با هم جمع می‌کند. تابع `main` تابع `do_twice` را با آرگومان‌های `add_one` و `5` فراخوانی می‌کند.

<Listing number="20-28" file-name="src/main.rs" caption="Using the `fn` type to accept a function pointer as an argument">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-28/src/main.rs}}
```

</Listing>

این کد `The answer is: 12` را چاپ می‌کند. مشخص می‌کنیم که پارامتر `f` در `do_twice` یک `fn` است که یک پارامتر از نوع `i32` می‌پذیرد و `i32` برمی‌گرداند. سپس می‌توانیم `f` را در body تابع `do_twice` فراخوانی کنیم. در `main`، می‌توانیم نام تابع `add_one` را به‌عنوان اولین آرگومان به `do_twice` پاس دهیم.

برخلاف کلوژرها، `fn` یک type است نه یک trait، پس `fn` را directly به‌عنوان type پارامتر مشخص می‌کنیم به جای اعلان یک type parameter جنریک با یکی از تریت‌های `Fn` به‌عنوان trait bound.

اشاره‌گرهای تابع هر سه closure trait (`Fn`، `FnMut` و `FnOnce`) را پیاده‌سازی می‌کنند، به این معنی که همیشه می‌توانید یک اشاره‌گر تابع را به‌عنوان آرگومان به تابعی که کلوژر می‌پذیرد پاس دهید. بهترین practice این است که توابع را با استفاده از یک type جنریک و یکی از closure traitها بنویسید تا توابع شما بتوانند هم توابع و هم کلوژرها را بپذیرند.

با این حال، یک مثال از situationای که می‌خواهید فقط `fn` را بپذیرید نه کلوژرها، زمانی است که با کد خارجی که کلوژر ندارد interface می‌کنید: توابع C می‌توانند توابع را به‌عنوان آرگومان بپذیرند، اما C کلوژر ندارد.

به‌عنوان مثالی از situationای که می‌توانید یا یک کلوژر inline تعریف‌شده یا یک تابع named استفاده کنید، بیایید به یک استفاده از متد `map` فراهم‌شده توسط trait `Iterator` در کتابخانهٔ استاندارد نگاه کنیم. برای استفاده از متد `map` جهت تبدیل یک vector از عدد به vector از string، می‌توانیم یک کلوژر استفاده کنیم، همان‌طور که در Listing 20-29.

<Listing number="20-29" caption="Using a closure with the `map` method to convert numbers to strings">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-29/src/main.rs:here}}
```

</Listing>

یا می‌توانستیم یک تابع را به‌عنوان آرگومان به `map` name کنیم به جای کلوژر. Listing 20-30 نشان می‌دهد این چگونه به نظر می‌رسد.

<Listing number="20-30" caption="Using the `String::to_string` function with the `map` method to convert numbers to strings">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-30/src/main.rs:here}}
```

</Listing>

توجه کنید که باید از fully qualified syntax که در بخش [«تریت‌های پیشرفته»][advanced-traits] دربارهٔ آن صحبت کردیم استفاده کنیم چون چند تابع با نام `to_string` در دسترس هستند.

اینجا، از تابع `to_string` تعریف‌شده در تریت `ToString` استفاده می‌کنیم، که کتابخانهٔ استاندارد آن را برای هر typeای که `Display` را پیاده‌سازی می‌کند پیاده‌سازی کرده است.

یادآوری از بخش [«مقدارهای Enum»][enum-values] در فصل ۶ که نام هر variant enum که تعریف می‌کنیم همچنین یک initializer function می‌شود. می‌توانیم از این initializer functionها به‌عنوان اشاره‌گرهای تابع که closure traitها را پیاده‌سازی می‌کنند استفاده کنیم، به این معنی که می‌توانیم initializer functionها را به‌عنوان آرگومان برای متدهایی که کلوژر می‌پذیرند مشخص کنیم، همان‌طور که در Listing 20-31 دیده می‌شود.

<Listing number="20-31" caption="Using an enum initializer with the `map` method to create a `Status` instance from numbers">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-31/src/main.rs:here}}
```

</Listing>

اینجا، نمونه‌های `Status::Value` را با استفاده از هر مقدار `u32` در rangeای که `map` روی آن فراخوانی شده، با استفاده از initializer function مربوط به `Status::Value` ایجاد می‌کنیم. برخی افراد این style را ترجیح می‌دهند و برخی استفاده از کلوژرها را. آن‌ها به یک کد compile می‌شوند، پس هر styleای که برای شما شفاف‌تر است استفاده کنید.

<span id="returning-closures"></span>
### بازگرداندن کلوژرها

کلوژرها با traitها نمایش داده می‌شوند، به این معنی که نمی‌توانید کلوژرها را directly بازگردانید. در بیشتر caseهایی که ممکن است بخواهید traitی را بازگردانید، می‌توانید به جای آن از concrete typeای که trait را پیاده‌سازی می‌کند به‌عنوان مقدار بازگشتی تابع استفاده کنید. با این حال، معمولاً نمی‌توانید این کار را با کلوژرها انجام دهید چون آن‌ها concrete typeای که قابل بازگرداندن باشد ندارند؛ برای مثال، اگر کلوژر مقدارهایی از scope خود capture کند، اجازه ندارید اشاره‌گر تابع `fn` را به‌عنوان type بازگشتی استفاده کنید.

در عوض، معمولاً از syntax `impl Trait` که در فصل ۱۰ یاد گرفتیم استفاده می‌کنید. می‌توانید هر function typeای را بازگردانید، با استفاده از `Fn`، `FnOnce` و `FnMut`. برای مثال، کد در Listing 20-32 بدون مشکل compile می‌شود.

<Listing number="20-32" caption="Returning a closure from a function using the `impl Trait` syntax">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-32/src/lib.rs}}
```

</Listing>

با این حال، همان‌طور که در بخش [«استنباط و annotate کردن نوع‌های کلوژر»][closure-types] در فصل ۱۳ ذکر کردیم، هر کلوژر همچنین type متمایز خود را دارد. اگر نیاز دارید با چند تابع که signature یکسان اما implementationهای متفاوت دارند کار کنید، باید برای آن‌ها از trait object استفاده کنید. در نظر بگیرید وقتی کدی مانند کد نشان‌داده‌شده در Listing 20-33 می‌نویسید چه اتفاقی می‌افتد.

<Listing file-name="src/main.rs" number="20-33" caption="Creating a `Vec<T>` of closures defined by functions that return `impl Fn` types">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-33/src/main.rs}}
```

</Listing>

اینجا دو تابع داریم، `returns_closure` و `returns_initialized_closure`، که هر دو `impl Fn(i32) -> i32` برمی‌گردانند. توجه کنید که کلوژرهایی که برمی‌گردانند متفاوت هستند، حتی اگر type یکسانی را پیاده‌سازی می‌کنند. اگر سعی کنیم این را compile کنیم، راست به ما می‌گوید که کار نمی‌کند:

```text
{{#include ../listings/ch20-advanced-features/listing-20-33/output.txt}}
```

پیام خطا به ما می‌گوید هرگاه `impl Trait` را بازگردانیم، راست یک _opaque type_ (نوع کدر) منحصر به فرد می‌سازد، نوعی که نمی‌توانیم به جزئیات آنچه راست برای ما می‌سازد نگاه کنیم، و نمی‌توانیم typeای را که راست تولید می‌کند برای نوشتن خودمان حدس بزنیم. پس، حتی اگر این توابع کلوژرهایی را بازگردانند که trait یکسان، `Fn(i32) -> i32`، را پیاده‌سازی می‌کنند، opaque typeهایی که راست برای هر کدام تولید می‌کند متمایز هستند. (این شبیه نحوهٔ تولید typeهای concrete متفاوت توسط راست برای async blockهای متمایز حتی وقتی output type یکسان دارند است، همان‌طور که در [«نوع `Pin` و تریت `Unpin`»][future-types] در فصل ۱۷ دیدیم.) ما راه‌حلی برای این مشکل چند بار دیده‌ایم: می‌توانیم از trait object استفاده کنیم، همان‌طور که در Listing 20-34.

<Listing number="20-34" caption="Creating a `Vec<T>` of closures defined by functions that return `Box<dyn Fn>` so that they have the same type">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-34/src/main.rs:here}}
```

</Listing>

این کد بدون مشکل compile می‌شود. برای اطلاعات بیشتر دربارهٔ trait objectها، به بخش [«استفاده از Trait Objectها برای انتزاع روی behavior مشترک»][trait-objects] در فصل ۱۸ مراجعه کنید.

در ادامه، بیایید به ماکروها نگاه کنیم!

[advanced-traits]: ch20-02-advanced-traits.html#advanced-traits
[enum-values]: ch06-01-defining-an-enum.html#enum-values
[closure-types]: ch13-01-closures.html#closure-type-inference-and-annotation
[future-types]: ch17-03-more-futures.html
[trait-objects]: ch18-02-trait-objects.html
