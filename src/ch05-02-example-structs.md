<span id="an-example-program-using-structs"></span>
## یک برنامهٔ نمونه با به‌کارگیری Structها

برای فهم اینکه چه وقت ممکن است بخواهیم structها را به‌کارگیری کنیم، بیایید برنامه‌ای بنویسیم که مساحت مستطیل را محاسبه می‌کند. ما با به‌کارگیری متغیرهای تکی شروع می‌کنیم و سپس برنامه را refactor می‌کنیم تا به جای آن از structها به‌کارگیری کنیم.

بیایید پروژهٔ باینری جدیدی با Cargo به نام _rectangles_ بسازیم که عرض و ارتفاع مستطیل را به پیکسل مشخص می‌کند و مساحت مستطیل را محاسبه می‌کند. list 5-8 برنامهٔ کوتاهی را با یک راه برای انجام دقیقاً همین کار در _src/main.rs_ پروژهٔ ما نشان می‌دهد.

<Listing number="5-8" file-name="src/main.rs" caption="محاسبهٔ مساحت مستطیل مشخص‌شده با متغیرهای جداگانهٔ عرض و ارتفاع">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:all}}
```

</Listing>

اکنون این برنامه را با `cargo run` اجرا کنید:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/output.txt}}
```

این کد با فراخوانی تابع `area` با هر بُعد موفق می‌شود مساحت مستطیل را بیابد، اما می‌توانیم کار بیشتری برای روشن و خوانا کردن این کد انجام دهیم.

مسئلهٔ این کد در signature تابع `area` مشهود است:

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:here}}
```

تابع `area` باید مساحت یک مستطیل را محاسبه کند، اما تابعی که نوشتیم دو پارامتر دارد و هیچ جایی در برنامهٔ ما روشن نیست که پارامترها مرتبط‌اند. خواندن و مدیریت آن خواناتر می‌شد اگر عرض و ارتفاع را گروه‌بندی می‌کردیم. ما از پیش یک راه برای انجام این کار در بخش [«نوع Tuple»][the-tuple-type]<!-- ignore --> در فصل ۳ بحث کرده‌ایم: با به‌کارگیری tupleها.

<span id="refactoring-with-tuples"></span>
### Refactor با Tupleها

list 5-9 نسخهٔ دیگری از برنامهٔ ما را که tupleها به‌کارگیری می‌کند نشان می‌دهد.

<Listing number="5-9" file-name="src/main.rs" caption="مشخص کردن عرض و ارتفاع مستطیل با tuple">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-09/src/main.rs}}
```

</Listing>

به یک شیوه، این برنامه بهتر است. tupleها به ما امکان می‌دهند کمی ساختار اضافه کنیم و اکنون فقط یک آرگومان پاس می‌دهیم. اما به شیوهٔ دیگر، این نسخه کمتر روشن است: tupleها عناصر خود را نام‌گذاری نمی‌کنند، بنابراین باید به بخش‌های tuple index بزنیم که محاسبهٔ ما را کمتر واضح می‌کند.

مخلوط کردن عرض و ارتفاع برای محاسبهٔ مساحت مهم نخواهد بود، اما اگر بخواهیم مستطیل را روی صفحه بکشیم مهم خواهد بود! باید به یاد داشته باشیم که `width` index `0` tuple است و `height` index `1`. این برای کسی دیگر که کد ما را به‌کارگیری می‌کند حتی سخت‌تر خواهد بود که بفهمد و به یاد داشته باشد. از آنجا که معنی دادهٔ خود را در کد خود منتقل نکرده‌ایم، اکنون معرفی خطا آسان‌تر است.

<!-- Old headings. Do not remove or links may break. -->

<a id="refactoring-with-structs-adding-more-meaning"></a>

<span id="refactoring-with-structs"></span>
### Refactor با Structها

ما از structها برای افزودن معنی با برچسب‌گذاری داده به‌کارگیری می‌کنیم. می‌توانیم tuple که به‌کارگیری می‌کنیم را به struct با نامی برای کل و همچنین نام‌هایی برای بخش‌ها تبدیل کنیم، همان‌طور که در list 5-10 نشان داده شده.

<Listing number="5-10" file-name="src/main.rs" caption="تعریف struct `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-10/src/main.rs}}
```

</Listing>

در اینجا structی به نام `Rectangle` تعریف کرده‌ایم. داخل آکولادها، fieldها را به‌عنوان `width` و `height` تعریف کردیم که هر دو نوع `u32` دارند. سپس، در `main`، نمونهٔ خاصی از `Rectangle` با عرض `30` و ارتفاع `50` ایجاد کردیم.

تابع `area` ما اکنون با یک پارامتر تعریف شده که آن را `rectangle` نامیده‌ایم و نوع آن borrow تغییرناپذیر نمونهٔ struct `Rectangle` است. همان‌طور که در فصل ۴ ذکر شد، می‌خواهیم struct را قرض بگیریم به جای گرفتن مالکیت آن. به این ترتیب، `main` مالکیت خود را حفظ می‌کند و می‌تواند به به‌کارگیری از `rect1` ادامه دهد که دلیل به‌کارگیری `&` در signature تابع و جایی که تابع را فراخوانی می‌کنیم است.

تابع `area` به fieldهای `width` و `height` نمونهٔ `Rectangle` دسترسی دارد (توجه کنید دسترسی به fieldهای نمونهٔ struct قرض‌گرفته‌شده مقدار fieldها را move نمی‌کند که به همین دلیل اغلب borrow structها را می‌بینید). signature تابع `area` ما اکنون دقیقاً آنچه منظور داریم را می‌گوید: محاسبهٔ مساحت `Rectangle` با به‌کارگیری fieldهای `width` و `height` آن. این منتقل می‌کند که width و height به هم مرتبط‌اند و نام‌های توصیفی به مقادیر می‌دهد به جای به‌کارگیری مقادیر index tuple `0` و `1`. این بردی برای روشنی است.

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-useful-functionality-with-derived-traits"></a>

<span id="adding-functionality-with-derived-traits"></span>
### افزودن عملکرد با Derived Traitها

مفید خواهد بود که بتوانیم نمونهٔ `Rectangle` را هنگام دیباگ برنامهٔ خود چاپ کنیم و مقادیر تمام fieldهای آن را ببینیم. list 5-11 تلاش می‌کند از ماکروی [`println!`][println]<!-- ignore --> همان‌طور که در فصل‌های پیشین به‌کارگیری کرده‌ایم استفاده کند. این کار نمی‌کند، با این حال.

<Listing number="5-11" file-name="src/main.rs" caption="تلاش برای چاپ نمونهٔ `Rectangle`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/src/main.rs}}
```

</Listing>

وقتی این کد را کامپایل می‌کنیم، خطایی با این پیام اصلی دریافت می‌کنیم:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:3}}
```

ماکروی `println!` می‌تواند انواع بسیاری از فرمت‌دهی را انجام دهد و به‌طور پیش‌فرض، آکولادها به `println!` می‌گویند از فرمت‌دهی به نام `Display` به‌کارگیری کند: خروجی مورد نظر برای مصرف مستقیم کاربر نهایی. انواع primitive که تا کنون دیده‌ایم `Display` را به‌طور پیش‌فرض پیاده‌سازی می‌کنند زیرا تنها یک راه برای نشان دادن `1` یا هر نوع primitive دیگر به کاربر وجود دارد. اما با structها، نحوهٔ فرمت‌دهی خروجی توسط `println!` کمتر روشن است زیرا احتمالات نمایش بیشتری وجود دارد: آیا می‌خواهید کاما داشته باشید یا نه؟ آیا می‌خواهید آکولادها را چاپ کنید؟ آیا باید تمام fieldها نشان داده شوند؟ به دلیل این ابهام، راست تلاش نمی‌کند حدس بزند چه می‌خواهیم و structها پیاده‌سازی `Display` فراهم‌شده برای به‌کارگیری با `println!` و placeholder `{}` ندارند.

اگر به خواندن خطاها ادامه دهیم، یادداشت مفیدی خواهیم یافت:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:9:10}}
```

بیایید امتحان کنیم! فراخوانی ماکروی `println!` اکنون به این شکل خواهد بود: `println!("rect1 is {rect1:?}");`. قرار دادن specifier `:?` داخل آکولادها به `println!` می‌گوید می‌خواهیم از فرمت خروجی به نام `Debug` به‌کارگیری کنیم. trait `Debug` به ما امکان می‌دهد struct خود را به شیوه‌ای که برای توسعه‌دهندگان مفید است چاپ کنیم تا بتوانیم مقدار آن را هنگام دیباگ کد خود ببینیم.

کد را با این تغییر کامپایل کنید. حیف! همچنان خطایی دریافت می‌کنیم:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:3}}
```

اما دوباره، کامپایلر یادداشت مفیدی می‌دهد:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:9:10}}
```

راست _عملکردی_ برای چاپ اطلاعات دیباگ شامل می‌کند، اما باید به‌طور صریح opt in کنیم تا آن عملکرد را برای struct خود در دسترس قرار دهیم. برای انجام این کار، attribute بیرونی `#[derive(Debug)]` را دقیقاً پیش از تعریف struct اضافه می‌کنیم، همان‌طور که در list 5-12 نشان داده شده.

<Listing number="5-12" file-name="src/main.rs" caption="افزودن attribute برای derive کردن trait `Debug` و چاپ نمونهٔ `Rectangle` با به‌کارگیری debug formatting">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/src/main.rs}}
```

</Listing>

اکنون وقتی برنامه را اجرا می‌کنیم، هیچ خطایی دریافت نمی‌کنیم و خروجی زیر را خواهیم دید:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/output.txt}}
```

عالی! زیباترین خروجی نیست، اما مقادیر تمام fieldها را برای این نمونه نشان می‌دهد که قطعاً هنگام دیباگ کمک خواهد کرد. وقتی structهای بزرگ‌تر داریم، مفید است خروجی‌ای کمی آسان‌تر برای خواندن داشته باشیم؛ در آن موارد می‌توانیم به جای `{:?}` از `{:#?}` در رشتهٔ `println!` به‌کارگیری کنیم. در این مثال، به‌کارگیری سبک `{:#?}` خروجی زیر را تولید می‌کند:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-02-pretty-debug/output.txt}}
```

راه دیگر برای چاپ مقدار با به‌کارگیری فرمت `Debug` به‌کارگیری ماکروی [`dbg!`][dbg]<!-- ignore --> است که مالکیت یک عبارت را می‌گیرد (برخلاف `println!` که reference می‌گیرد)، فایل و شمارهٔ خط جایی که آن فراخوانی ماکروی `dbg!` در کد شما رخ می‌دهد را همراه با مقدار نتیجهٔ آن عبارت چاپ می‌کند و مالکیت مقدار را برمی‌گرداند.

> نکته: فراخوانی ماکروی `dbg!` در stream کنسول خطای استاندارد (`stderr`) چاپ می‌کند، برخلاف `println!` که در stream خروجی استاندارد کنسول (`stdout`) چاپ می‌کند. ما در بخش [«هدایت خطاها به خطای استاندارد» در فصل ۱۲][err]<!-- ignore --> بیشتر دربارهٔ `stderr` و `stdout` صحبت خواهیم کرد.

در اینجا مثالی که ما به مقداری که به field `width` انتساب داده می‌شود علاقه‌مندیم، همچنین مقدار کل struct در `rect1`:

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/src/main.rs}}
```

می‌توانیم `dbg!` را دور عبارت `30 * scale` قرار دهیم و از آنجا که `dbg!` مالکیت مقدار عبارت را برمی‌گرداند، field `width` همان مقداری را خواهد گرفت که اگر فراخوانی `dbg!` آنجا نبود. نمی‌خواهیم `dbg!` مالکیت `rect1` را بگیرد، بنابراین در فراخوانی بعدی از reference به `rect1` به‌کارگیری می‌کنیم. خروجی این مثال به این شکل خواهد بود:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/output.txt}}
```

می‌توانیم ببینیم اولین بخش خروجی از _src/main.rs_ خط ۱۰ آمد که در حال دیباگ عبارت `30 * scale` هستیم و مقدار نتیجهٔ آن `60` است (فرمت‌دهی `Debug` پیاده‌سازی‌شده برای integerها تنها مقدار آن‌ها را چاپ می‌کند). فراخوانی `dbg!` در خط ۱۴ _src/main.rs_ مقدار `&rect1` را چاپ می‌کند که struct `Rectangle` است. این خروجی از فرمت‌دهی pretty `Debug` نوع `Rectangle` به‌کارگیری می‌کند. ماکروی `dbg!` می‌تواند هنگام تلاش برای فهمیدن اینکه کد شما چه می‌کند بسیار مفید باشد!

علاوه بر trait `Debug`، راست تعدادی trait برای به‌کارگیری با attribute `derive` فراهم کرده که می‌تواند رفتار مفیدی به انواع سفارشی ما اضافه کند. آن traitها و رفتارهایشان در [پیوست C][app-c]<!-- ignore --> فهرست شده‌اند. ما در فصل ۱۰ پوشش خواهیم داد چگونه این traitها را با رفتار سفارشی پیاده‌سازی کنیم و همچنین چگونه traitهای خود را بسازیم. attributeهای دیگری نیز علاوه بر `derive` وجود دارند؛ برای اطلاعات بیشتر، به [بخش «Attributeها» در Rust Reference][attributes] مراجعه کنید.

تابع `area` ما بسیار خاص است: فقط مساحت مستطیل‌ها را محاسبه می‌کند. مفید خواهد بود که این رفتار را بیشتر به struct `Rectangle` خود متصل کنیم زیرا با هیچ نوع دیگری کار نمی‌کند. بیایید ببینیم چگونه می‌توانیم این کد را با تبدیل تابع `area` به method `area` تعریف‌شده روی نوع `Rectangle` خود refactor کنیم.

[the-tuple-type]: ch03-02-data-types.html#the-tuple-type
[app-c]: appendix-03-derivable-traits.md
[println]: ../std/macro.println.html
[dbg]: ../std/macro.dbg.html
[err]: ch12-06-writing-to-stderr-instead-of-stdout.html
[attributes]: ../reference/attributes.html