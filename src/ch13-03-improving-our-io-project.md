<span id="improving-our-io-project"></span>
## بهبود پروژهٔ I/O ما

با این دانش جدید دربارهٔ ایتریتورها، می‌توانیم پروژهٔ I/O فصل ۱۲ را با به‌کارگیری ایتریتورها بهبود دهیم تا جاهایی از کد شفاف‌تر و مختصرتر شوند. بیایید ببینیم ایتریتورها چگونه پیاده‌سازی تابع `Config::build` و تابع `search` را بهبود می‌دهند.

<span id="removing-a-clone-using-an-iterator"></span>
### حذف یک `clone` با استفاده از ایتریتور

در Listing 12-6، کدی افزودیم که یک slice از مقادیر `String` را می‌گرفت و یک نمونه از struct `Config` را با indexing در slice و clone کردن مقادیر ایجاد می‌کرد، تا struct `Config` صاحب آن مقادیر شود. در Listing 13-17، پیاده‌سازی تابع `Config::build` را همان‌طور که در Listing 12-23 بود بازتولید کرده‌ایم.

<Listing number="13-17" file-name="src/main.rs" caption="Reproduction of the `Config::build` function from Listing 12-23">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-23-reproduced/src/main.rs:ch13}}
```

</Listing>

در آن زمان گفتیم نگران فراخوانی‌های ناکارآمد `clone` نباشید چون در آینده آن‌ها را حذف خواهیم کرد. خب، آن زمان الان است!

به `clone` نیاز داشتیم چون یک slice با عناصر `String` در پارامتر `args` داشتیم، اما تابع `build` صاحب `args` نیست. برای برگرداندن مالکیت یک نمونهٔ `Config`، باید مقادیر فیلدهای `query` و `file_path` در `Config` را clone می‌کردیم تا نمونهٔ `Config` صاحب مقادیر خود شود.

با دانش جدیدمان دربارهٔ ایتریتورها، می‌توانیم تابع `build` را تغییر دهیم تا به جای borrowing یک slice، مالکیت یک ایتریتور را به‌عنوان آرگومان خود بگیرد. به جای کدی که طول slice را بررسی می‌کند و در مکان‌های خاص index می‌زند، از قابلیت‌های ایتریتور استفاده خواهیم کرد. این روشن می‌سازد که تابع `Config::build` چه کار می‌کند چون ایتریتور به مقادیر دسترسی خواهد داشت.

وقتی `Config::build` مالکیت ایتریتور را بگیرد و دیگر از عملیات indexing که borrow می‌کنند استفاده نکند، می‌توانیم مقادیر `String` را از ایتریتور به `Config` منتقل کنیم (move) به جای فراخوانی `clone` و انجام یک allocation جدید.

<span id="using-the-returned-iterator-directly"></span>
#### استفادهٔ مستقیم از ایتریتور برگردانده‌شده

فایل _src/main.rs_ پروژهٔ I/O خود را باز کنید که باید به این شکل باشد:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-24-reproduced/src/main.rs:ch13}}
```

ما ابتدا شروع تابع `main` را که در Listing 12-24 داشتیم به کد Listing 13-18 تغییر می‌دهیم که این بار از ایتریتور استفاده می‌کند. این کد تا وقتی `Config::build` را نیز به‌روزرسانی نکنیم compile نخواهد شد.

<Listing number="13-18" file-name="src/main.rs" caption="Passing the return value of `env::args` to `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-18/src/main.rs:here}}
```

</Listing>

تابع `env::args` یک ایتریتور برمی‌گرداند! به جای collect کردن مقادیر ایتریتور در یک vector و سپس پاس دادن یک slice به `Config::build`، حالا مالکیت ایتریتور برگردانده‌شده از `env::args` را مستقیماً به `Config::build` پاس می‌دهیم.

در مرحلهٔ بعد، باید تعریف `Config::build` را به‌روزرسانی کنیم. بیایید signature تابع `Config::build` را به شکل Listing 13-19 تغییر دهیم. این هنوز compile نخواهد شد چون باید بدنهٔ تابع را نیز به‌روزرسانی کنیم.

<Listing number="13-19" file-name="src/main.rs" caption="Updating the signature of `Config::build` to expect an iterator">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-19/src/main.rs:here}}
```

</Listing>

مستندات کتابخانهٔ استاندارد برای تابع `env::args` نشان می‌دهد که نوع ایتریتور برگردانده‌شده `std::env::Args` است و آن نوع trait `Iterator` را پیاده‌سازی می‌کند و مقادیر `String` برمی‌گرداند.

ما signature تابع `Config::build` را به‌روزرسانی کرده‌ایم تا پارامتر `args` یک نوع جنریک با trait boundهای `impl Iterator<Item = String>` به جای `&[String]` داشته باشد. این استفاده از syntax `impl Trait` که در بخش [«استفاده از تریت‌ها به‌عنوان پارامترها»][impl-trait]<!-- ignore --> فصل ۱۰ بحث کردیم یعنی `args` می‌تواند هر نوعی باشد که trait `Iterator` را پیاده‌سازی می‌کند و آیتم‌های `String` برمی‌گرداند.

چون مالکیت `args` را می‌گیریم و `args` را با iterate کردن روی آن تغییر خواهیم داد، می‌توانیم کلیدواژهٔ `mut` را به مشخصات پارامتر `args` اضافه کنیم تا آن را تغییرپذیر کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-iterator-trait-methods-instead-of-indexing"></a>

<span id="using-iterator-trait-methods"></span>
#### استفاده از متدهای trait `Iterator`

در مرحلهٔ بعد، بدنهٔ `Config::build` را fix می‌کنیم. چون `args` trait `Iterator` را پیاده‌سازی می‌کند، می‌دانیم که می‌توانیم متد `next` را روی آن فراخوانی کنیم! Listing 13-20 کد Listing 12-23 را به استفاده از متد `next` به‌روزرسانی می‌کند.

<Listing number="13-20" file-name="src/main.rs" caption="Changing the body of `Config::build` to use iterator methods">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-20/src/main.rs:here}}
```

</Listing>

به یاد داشته باشید که اولین مقدار در مقدار بازگشتی `env::args` نام برنامه است. ما می‌خواهیم آن را ignore کنیم و به مقدار بعدی برسیم، پس ابتدا `next` را فراخوانی می‌کنیم و با مقدار بازگشتی هیچ کاری نمی‌کنیم. سپس `next` را فراخوانی می‌کنیم تا مقداری که می‌خواهیم در فیلد `query` از `Config` قرار دهیم به دست آید. اگر `next` `Some` برگرداند، با یک `match` مقدار را extract می‌کنیم. اگر `None` برگرداند، یعنی آرگومان‌های کافی داده نشده‌اند و با یک مقدار `Err` early return می‌کنیم. همین کار را برای مقدار `file_path` نیز انجام می‌دهیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="making-code-clearer-with-iterator-adapters"></a>

<span id="clarifying-code-with-iterator-adapters"></span>
### شفاف‌سازی کد با iterator adapterها

می‌توانیم از ایتریتورها در تابع `search` در پروژهٔ I/O خود نیز استفاده کنیم که در Listing 13-21 همان‌طور که در Listing 12-19 بود بازتولید شده است.

<Listing number="13-21" file-name="src/lib.rs" caption="The implementation of the `search` function from Listing 12-19">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:ch13}}
```

</Listing>

می‌توانیم این کد را به شکل مختصرتری با متدهای iterator adapter بنویسیم. این کار همچنین به ما امکان می‌دهد از یک vector میانی تغییرپذیر `results` اجتناب کنیم. سبک برنامه‌نویسی functional ترجیح می‌دهد مقدار state تغییرپذیر را به حداقل برساند تا کد شفاف‌تر شود. حذف state تغییرپذیر ممکن است امکان یک بهبود future را فراهم کند تا searching به‌صورت parallel انجام شود چون نیازی به مدیریت دسترسی همزمان به vector `results` نخواهیم داشت. Listing 13-22 این تغییر را نشان می‌دهد.

<Listing number="13-22" file-name="src/lib.rs" caption="Using iterator adapter methods in the implementation of the `search` function">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-22/src/lib.rs:here}}
```

</Listing>

به یاد داشته باشید که هدف تابع `search` برگرداندن تمام خطوط در `contents` است که حاوی `query` هستند. شبیه به مثال `filter` در Listing 13-16، این کد از adapter `filter` برای نگه داشتن تنها خطوطی که `line.contains(query)` مقدار `true` برمی‌گرداند استفاده می‌کند. سپس خطوط match‌شده را با `collect` در یک vector دیگر جمع‌آوری می‌کنیم. بسیار ساده‌تر! در صورت تمایل، همین تغییر را برای استفاده از متدهای ایتریتور در تابع `search_case_insensitive` نیز اعمال کنید.

برای بهبود بیشتر، یک ایتریتور از تابع `search` برگردانید با حذف فراخوانی `collect` و تغییر نوع بازگشتی به `impl Iterator<Item = &'a str>` تا تابع به یک iterator adapter تبدیل شود. توجه داشته باشید که باید تست‌ها را نیز به‌روزرسانی کنید! با ابزار `minigrep` خود پیش و پس از این تغییر در یک فایل بزرگ جستجو کنید تا تفاوت در behavior را مشاهده کنید. پیش از این تغییر، برنامه تا وقتی تمام نتایج را collect نکرده باشد هیچ نتیجه‌ای چاپ نمی‌کند، اما پس از این تغییر، نتایج به محض یافته شدن هر خط match‌شده چاپ می‌شوند چون حلقهٔ `for` در تابع `run` می‌تواند از laziness ایتریتور بهره ببرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="choosing-between-loops-or-iterators"></a>

<span id="choosing-between-loops-and-iterators"></span>
### انتخاب بین حلقه‌ها و ایتریتورها

سؤال منطقی بعدی این است که در کد خود کدام style را انتخاب کنید و چرا: پیاده‌سازی اصلی در Listing 13-21 یا نسخهٔ استفاده از ایتریتورها در Listing 13-22 (با فرض اینکه پیش از برگرداندن ایتریتور، تمام نتایج را collect می‌کنیم). بیشتر برنامه‌نویسان راست ترجیح می‌دهند از style ایتریتور استفاده کنند. اوایل کار با آن کمی سخت‌تر است، اما وقتی حس adapterهای مختلف ایتریتور و آنچه را که انجام می‌دهند بگیرید، ایتریتورها می‌توانند درک آسان‌تری داشته باشند. به جای ور رفتن با بخش‌های مختلف حلقه و ساختن vectorهای جدید، کد روی هدف high-level حلقه تمرکز می‌کند. این برخی از کد common را abstract می‌کند تا دیدن مفاهیمی که برای این کد unique هستند، مانند شرط filtering که هر عنصر در ایتریتور باید از آن عبور کند، آسان‌تر شود.

اما آیا دو پیاده‌سازی واقعاً معادل هستند؟ فرض شهودی ممکن است این باشد که حلقهٔ سطح پایین‌تر سریع‌تر است. بیایید دربارهٔ performance صحبت کنیم.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
