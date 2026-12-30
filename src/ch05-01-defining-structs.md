<span id="defining-and-instantiating-structs"></span>
## تعریف و نمونه‌سازی Structها

Structها شبیه tupleها هستند، که در بخش [«نوع Tuple»][tuples]<!-- ignore --> بحث شدند، در اینکه هر دو چندین مقدار مرتبط را نگه می‌دارند. مانند tupleها، بخش‌های یک struct می‌توانند انواع متفاوتی داشته باشند. برخلاف tupleها، در struct شما هر بخش داده را نام‌گذاری می‌کنید تا روشن باشد مقادیر چه معنایی دارند. افزودن این نام‌ها به این معنی است که structها از tupleها انعطاف‌پذیرترند: نیازی ندارید به ترتیب داده برای مشخص یا دسترسی به مقادیر یک نمونه تکیه کنید.

برای تعریف struct، کلیدواژهٔ `struct` را وارد می‌کنیم و کل struct را نام‌گذاری می‌کنیم. نام struct باید اهمیت بخش‌های داده‌ای که گروه‌بندی می‌شوند را توصیف کند. سپس، داخل آکولادها، نام‌ها و انواع بخش‌های داده را تعریف می‌کنیم که آن‌ها را _field_ می‌نامیم. برای مثال، list 5-1 structی را نشان می‌دهد که اطلاعات دربارهٔ حساب کاربری ذخیره می‌کند.

<Listing number="5-1" file-name="src/main.rs" caption="تعریف struct `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

</Listing>

برای استفاده struct پس از تعریف آن، _نمونه_ای از آن struct با مشخص کردن مقادیر مشخص برای هر field ایجاد می‌کنیم. نمونه را با بیان نام struct و سپس افزودن آکولادهای حاوی جفت‌های _`key: value`_ ایجاد می‌کنیم که keyها نام fieldها و valueها داده‌ای هستند که می‌خواهیم در آن fieldها ذخیره کنیم. نیازی نیست fieldها را به همان ترتیبی که در struct اعلان کردیم مشخص کنیم. به عبارت دیگر، تعریف struct مانند template کلی برای نوع است و نمونه‌ها آن template را با دادهٔ خاص پر می‌کنند تا مقادیری از نوع بسازند. برای مثال، می‌توانیم کاربر خاصی را همان‌طور که در list 5-2 نشان داده شده اعلان کنیم.

<Listing number="5-2" file-name="src/main.rs" caption="ایجاد نمونهٔ struct `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-02/src/main.rs:here}}
```

</Listing>

برای گرفتن مقدار خاصی از struct، از dot notation استفاده می‌کنیم. برای مثال، برای دسترسی به آدرس ایمیل این کاربر، `user1.email` استفاده می‌کنیم. اگر نمونه mutable باشد، می‌توانیم مقداری را با استفاده dot notation و انتساب به field خاص تغییر دهیم. list 5-3 نشان می‌دهد چگونه مقدار در field `email` نمونهٔ mutable `User` را تغییر دهیم.

<Listing number="5-3" file-name="src/main.rs" caption="تغییر مقدار در field `email` نمونهٔ `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-03/src/main.rs:here}}
```

</Listing>

توجه کنید که کل نمونه باید mutable باشد؛ راست به ما اجازه نمی‌دهد تنها fieldهای خاصی را mutable علامت‌گذاری کنیم. مانند هر عبارتی، می‌توانیم نمونهٔ جدید struct را به‌عنوان آخرین عبارت در بدنهٔ تابع بسازیم تا آن نمونهٔ جدید را به‌طور ضمنی برگردانیم.

list 5-4 تابع `build_user` را نشان می‌دهد که نمونهٔ `User` را با email و username داده‌شده برمی‌گرداند. field `active` مقدار `true` و `sign_in_count` مقدار `1` می‌گیرد.

<Listing number="5-4" file-name="src/main.rs" caption="تابع `build_user` که email و username می‌گیرد و نمونهٔ `User` برمی‌گرداند">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

</Listing>

منطقی است که پارامترهای تابع را با همان نام fieldهای struct نام‌گذاری کنیم، اما تکرار نام fieldها و متغیرهای `email` و `username` کمی tedious است. اگر struct fieldهای بیشتری داشت، تکرار هر نام حتی آزاردهنده‌تر می‌شد. خوشبختانه، shorthand راحتی وجود دارد!

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

<span id="using-the-field-init-shorthand"></span>
### استفاده Field Init Shorthand

از آنجا که نام‌های پارامتر و نام‌های field struct دقیقاً در list 5-4 یکسان هستند، می‌توانیم از syntax _field init shorthand_ برای بازنویسی `build_user` استفاده کنیم تا دقیقاً همان رفتار را داشته باشد اما بدون تکرار `username` و `email`، همان‌طور که در list 5-5 نشان داده شده.

<Listing number="5-5" file-name="src/main.rs" caption="تابع `build_user` که field init shorthand استفاده می‌کند زیرا پارامترهای `username` و `email` همان نام fieldهای struct را دارند">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

</Listing>

در اینجا ما نمونهٔ جدیدی از struct `User` ایجاد می‌کنیم که fieldی به نام `email` دارد. می‌خواهیم مقدار field `email` را برابر مقدار پارامتر `email` تابع `build_user` قرار دهیم. از آنجا که field `email` و پارامتر `email` نام یکسان دارند، تنها نیاز داریم `email` بنویسیم به جای `email: email`.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-instances-from-other-instances-with-struct-update-syntax"></a>

<span id="creating-instances-with-struct-update-syntax"></span>
### ایجاد نمونه‌ها با Struct Update Syntax

اغلب مفید است که نمونهٔ جدیدی از struct بسازیم که بیشتر مقادیر را از نمونهٔ دیگری از همان نوع شامل شود، اما برخی را تغییر دهد. می‌توانید این کار را با struct update syntax انجام دهید.

اول، در list 5-6 نشان می‌دهیم چگونه نمونهٔ جدید `User` را در `user2` به روش عادی، بدون update syntax، ایجاد کنیم. مقدار جدیدی برای `email` تنظیم می‌کنیم اما در غیر این صورت از همان مقادیر `user1` که در list 5-2 ایجاد کردیم استفاده می‌کنیم.

<Listing number="5-6" file-name="src/main.rs" caption="ایجاد نمونهٔ جدید `User` با استفاده تمام مقادیر به جز یکی از `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-06/src/main.rs:here}}
```

</Listing>

با استفاده struct update syntax، می‌توانیم همان اثر را با کد کمتر به دست آوریم، همان‌طور که در list 5-7 نشان داده شده. syntax `..` مشخص می‌کند که fieldهای باقی‌مانده که به‌طور صریح تنظیم نشده‌اند باید همان مقدار fieldهای نمونهٔ داده‌شده را داشته باشند.

<Listing number="5-7" file-name="src/main.rs" caption="استفاده struct update syntax برای تنظیم مقدار جدید `email` برای نمونهٔ `User` اما استفاده بقیهٔ مقادیر از `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

</Listing>

کد list 5-7 همچنین نمونه‌ای در `user2` ایجاد می‌کند که مقدار متفاوتی برای `email` دارد اما مقادیر یکسانی برای fieldهای `username`، `active` و `sign_in_count` از `user1`. `..user1` باید آخر بیاید تا مشخص کند هر field باقی‌مانده باید مقدار خود را از field مربوطه در `user1` بگیرد، اما می‌توانیم مقادیری را برای هر تعداد field که می‌خواهیم در هر ترتیبی مشخص کنیم، صرف‌نظر از ترتیب fieldها در تعریف struct.

توجه کنید که struct update syntax از `=` مانند assignment استفاده می‌کند؛ این به این دلیل است که داده را move می‌کند، همان‌طور که در بخش [«متغیرها و داده که با Move تعامل می‌کنند»][move]<!-- ignore --> دیدیم. در این مثال، پس از ایجاد `user2` دیگر نمی‌توانیم از `user1` استفاده کنیم زیرا `String` در field `username` `user1` به `user2` move شد. اگر `user2` مقادیر `String` جدیدی برای هر دو `email` و `username` می‌دادیم و بنابراین تنها مقادیر `active` و `sign_in_count` را از `user1` استفاده می‌کردیم، آنگاه `user1` پس از ایجاد `user2` همچنان معتبر می‌بود. هر دو `active` و `sign_in_count` انواعی هستند که trait `Copy` را پیاده‌سازی می‌کنند، بنابراین رفتاری که در بخش [«دادهٔ فقط Stack: Copy»][copy]<!-- ignore --> بحث کردیم اعمال می‌شود. ما همچنین می‌توانیم هنوز در این مثال از `user1.email` استفاده کنیم، زیرا مقدار آن از `user1` move نشد.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-tuple-structs-without-named-fields-to-create-different-types"></a>

<span id="creating-different-types-with-tuple-structs"></span>
### ایجاد انواع مختلف با Tuple Structها

راست همچنین structهایی را پشتیبانی می‌کند که شبیه tupleها به نظر می‌رسند، به نام _tuple struct_ها. tuple structها معنای اضافی‌ای که نام struct فراهم می‌کند را دارند اما نام‌هایی مرتبط با fieldهای خود ندارند؛ در عوض، فقط انواع fieldها را دارند. tuple structها مفید هستند وقتی می‌خواهید کل tuple را نام‌گذاری کنید و tuple را نوعی متفاوت از tupleهای دیگر بسازید و وقتی نام‌گذاری هر field مانند struct عادی verbose یا redundant خواهد بود.

برای تعریف tuple struct، با کلیدواژهٔ `struct` و نام struct شروع می‌کنید و به دنبال آن انواع در tuple. برای مثال، در اینجا دو tuple struct به نام `Color` و `Point` را تعریف و استفاده می‌کنیم:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-01-tuple-structs/src/main.rs}}
```

</Listing>

توجه کنید مقادیر `black` و `origin` انواع متفاوتی هستند زیرا نمونه‌هایی از tuple structهای متفاوت‌اند. هر struct که تعریف می‌کنید نوع خودش است، حتی اگر fieldها در struct انواع یکسانی داشته باشند. برای مثال، تابعی که پارامتری از نوع `Color` می‌گیرد نمی‌تواند `Point` را به‌عنوان آرگومان بگیرد، حتی با اینکه هر دو نوع از سه مقدار `i32` تشکیل شده‌اند. در غیر این صورت، نمونه‌های tuple struct شبیه tupleها هستند در اینکه می‌توانید آن‌ها را به بخش‌های فردیشان destructure کنید و می‌توانید از `.` به دنبال index برای دسترسی به مقدار فردی استفاده کنید. برخلاف tupleها، tuple structها نیاز دارند نام نوع struct را هنگام destructure کردن آن‌ها بیان کنید. برای مثال، می‌نوشتیم `let Point(x, y, z) = origin;` تا مقادیر در نقطهٔ `origin` را به متغیرهایی به نام `x`، `y` و `z` destructure کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="unit-like-structs-without-any-fields"></a>

<span id="defining-unit-like-structs"></span>
### تعریف Unit-Like Structها

همچنین می‌توانید structهایی تعریف کنید که هیچ fieldی ندارند! این‌ها _unit-like struct_ها نامیده می‌شوند زیرا شبیه `()`، نوع unit که در بخش [«نوع Tuple»][tuples]<!-- ignore --> ذکر کردیم، رفتار می‌کنند. unit-like structها می‌توانند مفید باشند وقتی نیاز دارید traitی را روی نوعی پیاده‌سازی کنید اما هیچ داده‌ای ندارید که بخواهید در خود نوع ذخیره کنید. ما در فصل ۱۰ traitها را بررسی خواهیم کرد. در اینجا مثالی از اعلان و نمونه‌سازی unit struct به نام `AlwaysEqual`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-04-unit-like-structs/src/main.rs}}
```

</Listing>

برای تعریف `AlwaysEqual`، از کلیدواژهٔ `struct`، نام مورد نظر و سپس semicolon استفاده می‌کنیم. نیازی به آکولاد یا پرانتز نیست! سپس می‌توانیم نمونهٔ `AlwaysEqual` را در متغیر `subject` به شیوهٔ مشابه بگیریم: با استفاده نامی که تعریف کردیم، بدون آکولاد یا پرانتز. تصور کنید بعداً رفتاری برای این نوع پیاده‌سازی خواهیم کرد که هر نمونهٔ `AlwaysEqual` همیشه با هر نمونهٔ هر نوع دیگری برابر است، شاید برای داشتن نتیجهٔ شناخته‌شده برای اهداف تست. ما به هیچ داده‌ای برای پیاده‌سازی آن رفتار نیاز نداریم! در فصل ۱۰ خواهید دید چگونه traitها را تعریف و روی هر نوع، از جمله unit-like structها، پیاده‌سازی کنید.

<span id="ownership-of-struct-data"></span>
> ### مالکیت دادهٔ Struct
>
> در تعریف struct `User` در list 5-1، ما از نوع owned `String` استفاده کردیم به جای نوع `&str` string slice. این انتخاب عمدی است زیرا می‌خواهیم هر نمونهٔ این struct تمام دادهٔ خود را مالک باشد و آن داده تا وقتی کل struct معتبر است معتبر بماند.
>
> همچنین ممکن است structها reference به داده‌ای که توسط چیز دیگری مالک است ذخیره کنند، اما برای این کار نیاز به استفاده _lifetimeها_ است، ویژگی راست که در فصل ۱۰ بررسی خواهیم کرد. lifetimeها تضمین می‌کنند که دادهٔ مرجع‌داده‌شده توسط struct تا وقتی struct معتبر است معتبر بماند. فرض کنید تلاش می‌کنید reference را در struct بدون مشخص کردن lifetimeها ذخیره کنید، مانند زیر در *src/main.rs*؛ این کار نمی‌کند:
>
> <Listing file-name="src/main.rs">
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore,does_not_compile
> struct User {
>     active: bool,
>     username: &str,
>     email: &str,
>     sign_in_count: u64,
> }
>
> fn main() {
>     let user1 = User {
>         active: true,
>         username: "someusername123",
>         email: "someone@example.com",
>         sign_in_count: 1,
>     };
> }
> ```
>
> </Listing>
>
> کامپایلر شکایت می‌کند که به lifetime specifier نیاز دارد:
>
> ```console
> $ cargo run
>    Compiling structs v0.1.0 (file:///projects/structs)
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:3:15
>   |
> 3 |     username: &str,
>   |               ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 ~     username: &'a str,
>   |
>
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:4:12
>   |
> 4 |     email: &str,
>   |            ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 |     username: &str,
> 4 ~     email: &'a str,
>   |
>
> For more information about this error, try `rustc --explain E0106`.
> error: could not compile `structs` (bin "structs") due to 2 previous errors
> ```
>
> در فصل ۱۰، بررسی خواهیم کرد چگونه این خطاها را رفع کنید تا بتوانید referenceها را در structها ذخیره کنید، اما فعلاً، ما خطاهایی مانند این را با استفاده انواع owned مانند `String` به جای referenceهایی مانند `&str` رفع می‌کنیم.

<!-- manual-regeneration
for the error above
after running update-rustc.sh:
pbcopy < listings/ch05-using-structs-to-structure-related-data/no-listing-02-reference-in-struct/output.txt
paste above
add `> ` before every line -->

[tuples]: ch03-02-data-types.html#the-tuple-type
[move]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move
[copy]: ch04-01-what-is-ownership.html#stack-only-data-copy