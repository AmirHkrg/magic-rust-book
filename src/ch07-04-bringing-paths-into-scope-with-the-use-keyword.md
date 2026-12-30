<span id="bringing-paths-into-scope-with-the-use-keyword"></span>
## آوردن pathها به scope با کلیدواژهٔ `use`

نوشتن pathهای کامل برای فراخوانی توابع می‌تواند ناخوشایند و تکراری به نظر برسد. در list 7-7، چه path مطلق را انتخاب کرده باشیم چه نسبی برای تابع `add_to_waitlist`، هر بار که می‌خواستیم `add_to_waitlist` را فراخوانی کنیم باید `front_of_house` و `hosting` را نیز مشخص می‌کردیم. خوشبختانه راهی برای ساده‌سازی این فرآیند وجود دارد: می‌توانیم یک بار با کلیدواژهٔ `use` میانبری به path ایجاد کنیم و سپس در همهٔ جاهای دیگر در scope از نام کوتاه‌تر استفاده کنیم.

در list 7-11، ماژول `crate::front_of_house::hosting` را به scope تابع `eat_at_restaurant` می‌آوریم تا فقط `hosting::add_to_waitlist` را مشخص کنیم برای فراخوانی تابع `add_to_waitlist` در `eat_at_restaurant`.

<Listing number="7-11" file-name="src/lib.rs" caption="آوردن یک ماژول به scope با `use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-11/src/lib.rs}}
```

</Listing>

افزودن `use` و path در scope شبیه ایجاد symbolic link در سیستم فایل است. با افزودن `use crate::front_of_house::hosting` در ریشهٔ کریت، `hosting` اکنون نامی معتبر در آن scope است، درست مثل اینکه ماژول `hosting` در ریشهٔ کریت تعریف شده باشد. pathهای آورده‌شده به scope با `use` نیز مانند هر path دیگر حریم خصوصی را بررسی می‌کنند.

توجه کنید `use` تنها میانبر را برای scope خاصی که `use` در آن رخ می‌دهد ایجاد می‌کند. list 7-12 تابع `eat_at_restaurant` را به ماژول فرزند جدیدی به نام `customer` منتقل می‌کند که سپس scope متفاوتی از دستور `use` است، بنابراین بدنهٔ تابع کامپایل نمی‌شود.

<Listing number="7-12" file-name="src/lib.rs" caption="دستور `use` تنها در scopeای که در آن است اعمال می‌شود.">

```rust,noplayground,test_harness,does_not_compile,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-12/src/lib.rs}}
```

</Listing>

خطای کامپایلر نشان می‌دهد که میانبر دیگر درون ماژول `customer` اعمال نمی‌شود:

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-12/output.txt}}
```

توجه کنید همچنین هشداری وجود دارد که `use` دیگر در scope خود استفاده نمی‌شود! برای رفع این مشکل، `use` را نیز به ماژول `customer` منتقل کنید، یا میانبر را در ماژول والد با `super::hosting` درون ماژول فرزند `customer` اشاره کنید.

<span id="creating-idiomatic-use-paths"></span>
### ایجاد pathهای `use` اصطلاحی

در list 7-11، ممکن است تعجب کرده باشید چرا `use crate::front_of_house::hosting` را مشخص کردیم و سپس در `eat_at_restaurant` `hosting::add_to_waitlist` را فراخوانی کردیم، به جای اینکه path `use` را تا تابع `add_to_waitlist` کامل مشخص کنیم تا همان نتیجه حاصل شود، همان‌طور که در list 7-13.

<Listing number="7-13" file-name="src/lib.rs" caption="آوردن تابع `add_to_waitlist` به scope با `use`، که غیراصطلاحی است">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-13/src/lib.rs}}
```

</Listing>

اگرچه هم list 7-11 و هم list 7-13 همان کار را انجام می‌دهند، list 7-11 راه اصطلاحی برای آوردن تابع به scope با `use` است. آوردن ماژول والد تابع به scope با `use` به این معنی است که باید ماژول والد را هنگام فراخوانی تابع مشخص کنیم. مشخص کردن ماژول والد هنگام فراخوانی تابع روشن می‌سازد که تابع به‌صورت محلی تعریف نشده است در حالی که تکرار path کامل را به حداقل می‌رساند. کد list 7-13 دربارهٔ اینکه `add_to_waitlist` کجا تعریف شده مبهم است.

از سوی دیگر، هنگام آوردن structs، enums و آیتم‌های دیگر با `use`، اصطلاحی است که path کامل مشخص شود. list 7-14 راه اصطلاحی برای آوردن struct `HashMap` کتابخانهٔ استاندارد به scope یک binary crate را نشان می‌دهد.

<Listing number="7-14" file-name="src/main.rs" caption="آوردن `HashMap` به scope به شیوهٔ اصطلاحی">

```rust
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-14/src/main.rs}}
```

</Listing>

دلیل قوی پشت این idiom وجود ندارد: صرفاً قراردادی است که شکل گرفته و مردم به خواندن و نوشتن کد راست به این شکل عادت کرده‌اند.

استثنا از این idiom وقتی است که دو آیتم با نام یکسان را با دستورات `use` به scope می‌آوریم، زیرا راست این را اجازه نمی‌دهد. list 7-15 نشان می‌دهد چگونه دو نوع `Result` را که نام یکسان اما ماژول‌های والد متفاوت دارند به scope بیاوریم و چگونه به آن‌ها اشاره کنیم.

<Listing number="7-15" file-name="src/lib.rs" caption="آوردن دو نوع با نام یکسان به یک scope مستلزم استفاده از ماژول‌های والد آن‌هاست.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-15/src/lib.rs:here}}
```

</Listing>

همان‌طور که می‌بینید، استفاده از ماژول‌های والد دو نوع `Result` را از هم متمایز می‌کند. اگر به جای آن `use std::fmt::Result` و `use std::io::Result` را مشخص می‌کردیم، دو نوع `Result` در یک scope داشتیم و راست نمی‌دانست هنگام استفاده از `Result` کدام را منظور داریم.

<span id="providing-new-names-with-the-as-keyword"></span>
### فراهم کردن نام‌های جدید با کلیدواژهٔ `as`

راه‌حل دیگر برای مشکل آوردن دو نوع با نام یکسان به یک scope با `use`: پس از path، می‌توانیم `as` و یک نام محلی جدید، یا _alias_، برای نوع مشخص کنیم. list 7-16 راه دیگری برای نوشتن کد list 7-15 با تغییر نام یکی از دو نوع `Result` با استفاده از `as` نشان می‌دهد.

<Listing number="7-16" file-name="src/lib.rs" caption="تغییر نام یک نوع هنگام آوردن آن به scope با کلیدواژهٔ `as`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-16/src/lib.rs:here}}
```

</Listing>

در دومین دستور `use`، نام جدید `IoResult` را برای نوع `std::io::Result` انتخاب کردیم که با `Result` از `std::fmt` که نیز به scope آورده‌ایم تعارض نخواهد داشت. list 7-15 و list 7-16 هر دو اصطلاحی در نظر گرفته می‌شوند، بنابراین انتخاب با شماست!

<span id="re-exporting-names-with-pub-use"></span>
### Re-export کردن نام‌ها با `pub use`

هنگامی که نامی را با کلیدواژهٔ `use` به scope می‌آوریم، نام در scopeای که به آن import کرده‌ایم خصوصی است. برای فعال کردن کد خارج از آن scope برای اشاره به آن نام گویی در آن scope تعریف شده، می‌توانیم `pub` و `use` را ترکیب کنیم. این تکنیک _re-exporting_ نامیده می‌شود زیرا ما آیتمی را به scope می‌آوریم اما آن آیتم را نیز برای دیگران در دسترس قرار می‌دهیم تا به scope خود بیاورند.

list 7-17 کد list 7-11 را نشان می‌دهد که `use` در ماژول ریشه به `pub use` تغییر یافته.

<Listing number="7-17" file-name="src/lib.rs" caption="در دسترس قرار دادن نام برای هر کدی برای استفاده از scope جدید با `pub use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-17/src/lib.rs}}
```

</Listing>

پیش از این تغییر، کد خارجی باید تابع `add_to_waitlist` را با استفاده از path `restaurant::front_of_house::hosting::add_to_waitlist()` فراخوانی می‌کرد، که همچنین مستلزم عمومی بودن ماژول `front_of_house` بود. اکنون که این `pub use` ماژول `hosting` را از ماژول ریشه re-export کرده، کد خارجی می‌تواند به جای آن از path `restaurant::hosting::add_to_waitlist()` استفاده کند.

Re-exporting وقتی مفید است که ساختار داخلی کد شما با نحوهٔ فکر کردن برنامه‌نویسانی که کد شما را فراخوانی می‌کنند دربارهٔ domain متفاوت باشد. برای مثال، در این استعارهٔ رستوران، افرادی که رستوران را اداره می‌کنند دربارهٔ «جلوی خانه» و «پشت خانه» فکر می‌کنند. اما مشتریانی که از رستوران بازدید می‌کنند احتمالاً بخش‌های رستوران را به این اصطلاحات فکر نمی‌کنند. با `pub use`، می‌توانیم کد خود را با یک ساختار بنویسیم اما ساختار متفاوتی expose کنیم. این کار library ما را برای برنامه‌نویسانی که روی library کار می‌کنند و برنامه‌نویسانی که library را فراخوانی می‌کنند خوب سازمان‌دهی شده می‌کند. مثال دیگری از `pub use` و تأثیر آن بر مستندات crate شما را در [«Export کردن public API راحت»][ch14-pub-use]<!-- ignore --> در فصل ۱۴ بررسی خواهیم کرد.

<span id="using-external-packages"></span>
### استفاده از بسته‌های خارجی

در فصل ۲، پروژهٔ بازی حدس عدد را برنامه‌نویسی کردیم که از بستهٔ خارجی به نام `rand` برای دریافت اعداد تصادفی استفاده می‌کرد. برای استفاده از `rand` در پروژهٔ خود، این خط را به _Cargo.toml_ اضافه کردیم:

<!-- When updating the version of `rand` used, also update the version of `rand` used in these files so they all match:

* ch01-01-installation.md
* ch02-00-guessing-game-tutorial.md
* ch14-03-cargo-workspaces.md
-->

<Listing file-name="Cargo.toml">

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:9:}}
```

</Listing>

افزودن `rand` به‌عنوان وابستگی در _Cargo.toml_ به Cargo می‌گوید بستهٔ `rand` و هر وابستگی را از [crates.io](https://crates.io/) دانلود کند و `rand` را در پروژهٔ ما در دسترس قرار دهد.

سپس، برای آوردن تعاریف `rand` به scope بستهٔ خود، خط `use`ای افزودیم که با نام crate، `rand`، شروع می‌شد و آیتم‌هایی را که می‌خواستیم به scope بیاوریم فهرست می‌کرد. یادآوری کنیم که در [«تولید یک عدد تصادفی»][rand]<!-- ignore --> در فصل ۲، آیتم‌ها را در ماژول `rand::prelude` به scope آوردیم و تابع `rand::rng` را فراخوانی کردیم:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:ch07-04}}
```

اعضای جامعهٔ راست بسته‌های بسیاری را در [crates.io](https://crates.io/) در دسترس قرار داده‌اند و pull کردن هر یک از آن‌ها به بستهٔ شما شامل همین گام‌هاست: فهرست کردن آن‌ها در فایل _Cargo.toml_ بستهٔ خود و استفاده از `use` برای آوردن آیتم‌ها از crateهای آن‌ها به scope.

توجه کنید کتابخانهٔ استاندارد `std` نیز crateای است که خارج از بستهٔ ما است. از آنجا که کتابخانهٔ استاندارد همراه زبان راست منتشر می‌شود، نیازی نیست _Cargo.toml_ را برای شامل کردن `std` تغییر دهیم. اما باید با `use` به آن اشاره کنیم تا آیتم‌ها را از آنجا به scope بستهٔ خود بیاوریم. برای مثال، با `HashMap` از این خط استفاده می‌کنیم:

```rust
use std::collections::HashMap;
```

این path مطلقی است که با `std`، نام crate کتابخانهٔ استاندارد، شروع می‌شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-nested-paths-to-clean-up-large-use-lists"></a>

<span id="using-nested-paths-to-clean-up-use-lists"></span>
### استفاده از pathهای تو در تو برای پاک‌سازی لیست‌های `use` بزرگ

اگر چند آیتم تعریف‌شده در یک crate یا یک ماژول را استفاده می‌کنیم، فهرست کردن هر آیتم در خط خود می‌تواند فضای عمودی زیادی در فایل‌های ما بگیرد. برای مثال، این دو دستور `use` که در بازی حدس عدد در list 2-4 داشتیم آیتم‌ها را از `std` به scope می‌آورند:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-01-use-std-unnested/src/main.rs:here}}
```

</Listing>

در عوض، می‌توانیم از pathهای تو در تو استفاده کنیم تا همان آیتم‌ها را در یک خط به scope بیاوریم. این کار را با مشخص کردن بخش مشترک path، پس از آن دو دو‌نقطه و سپس آکولادهایی حول لیست بخش‌های path که متفاوت‌اند انجام می‌دهیم، همان‌طور که در list 7-18 نشان داده شده.

<Listing number="7-18" file-name="src/main.rs" caption="مشخص کردن path تو در تو برای آوردن چند آیتم با prefix یکسان به scope">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-18/src/main.rs:here}}
```

</Listing>

در برنامه‌های بزرگتر، آوردن بسیاری از آیتم‌ها به scope از یک crate یا ماژول با استفاده از pathهای تو در تو می‌تواند تعداد دستورات `use` جداگانهٔ مورد نیاز را به‌شدت کاهش دهد!

می‌توانیم از path تو در تو در هر سطحی در path استفاده کنیم، که وقتی دو دستور `use` را ترکیب می‌کنیم که subpath مشترک دارند مفید است. برای مثال، list 7-19 دو دستور `use` نشان می‌دهد: یکی که `std::io` را به scope می‌آورد و یکی که `std::io::Write` را به scope می‌آورد.

<Listing number="7-19" file-name="src/lib.rs" caption="دو دستور `use` که یکی subpath دیگری است">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-19/src/lib.rs}}
```

</Listing>

بخش مشترک این دو path `std::io` است و آن کامل‌ترین path اول است. برای merge کردن این دو path به یک دستور `use`، می‌توانیم از `self` در path تو در تو استفاده کنیم، همان‌طور که در list 7-20 نشان داده شده.

<Listing number="7-20" file-name="src/lib.rs" caption="ترکیب pathهای list 7-19 به یک دستور `use`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-20/src/lib.rs}}
```

</Listing>

این خط `std::io` و `std::io::Write` را به scope می‌آورد.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-glob-operator"></a>

<span id="importing-items-with-the-glob-operator"></span>
### Import کردن آیتم‌ها با عملگر glob

اگر بخواهیم _تمام_ آیتم‌های عمومی تعریف‌شده در یک path را به scope بیاوریم، می‌توانیم آن path را پس از آن عملگر glob `*` مشخص کنیم:

```rust
use std::collections::*;
```

این دستور `use` تمام آیتم‌های عمومی تعریف‌شده در `std::collections` را به scope فعلی می‌آورد. هنگام استفاده از عملگر glob مراقب باشید! Glob می‌تواند تشخیص اینکه چه نام‌هایی در scope هستند و نام استفاده‌شده در برنامهٔ شما کجا تعریف شده را دشوار کند. علاوه بر این، اگر وابستگی تعاریف خود را تغییر دهد، آنچه import کرده‌اید نیز تغییر می‌کند، که هنگام upgrade وابستگی ممکن است منجر به خطاهای کامپایلر شود اگر وابستگی تعریفی با همان نام تعریف شما در همان scope اضافه کند.

عملگر glob اغلب هنگام تست استفاده می‌شود تا همه چیز تحت تست به ماژول `tests` آورده شود؛ در [«چگونه تست بنویسیم»][writing-tests]<!-- ignore --> در فصل ۱۱ دربارهٔ آن صحبت خواهیم کرد. عملگر glob گاهی نیز به‌عنوان بخشی از pattern prelude استفاده می‌شود: [مستندات کتابخانهٔ استاندارد](../std/prelude/index.html#other-preludes)<!-- ignore --> را برای اطلاعات بیشتر دربارهٔ آن pattern ببینید.

[ch14-pub-use]: ch14-02-publishing-to-crates-io.html#exporting-a-convenient-public-api
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
[writing-tests]: ch11-01-writing-tests.html#how-to-write-tests
