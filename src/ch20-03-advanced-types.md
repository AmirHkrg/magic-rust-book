<span id="advanced-types"></span>
## انواع پیشرفته

سیستم نوع راست برخی ویژگی‌ها دارد که تا اینجا ذکر کرده‌ایم اما هنوز
بحث نکرده‌ایم. با بحث دربارهٔ newtypeها به‌طور کلی آغاز می‌کنیم و
بررسی می‌کنیم که چرا آن‌ها به‌عنوان نوع مفید هستند. سپس به سمت type
aliasها می‌رویم، ویژگی‌ای شبیه به newtypeها اما با semanticهای کمی
متفاوت. همچنین دربارهٔ نوع `!` و نوع‌های دارای اندازهٔ پویا بحث
خواهیم کرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-for-type-safety-and-abstraction"></a>

<span id="type-safety-and-abstraction-with-the-newtype-pattern"></span>
### ایمنی نوع و abstraction با الگوی Newtype

این بخش فرض می‌کند بخش قبلی [«پیاده‌سازی تریت‌های خارجی با الگوی
Newtype»][newtype]<!-- ignore --> را خوانده‌اید. الگوی newtype همچنین
برای کارهایی beyond کارهایی که تا اینجا بحث کرده‌ایم مفید است، از
جمله enforce کردن static که مقدارها هرگز با یکدیگر confuse نشوند و
نشان دادن unitهای یک مقدار. مثالی از استفاده از newtypeها برای نشان
دادن unitها را در Listing 20-16 دیدید: به یاد داشته باشید که structهای
`Millimeters` و `Meters` مقدارهای `u32` را در یک newtype پیچیده
بودند. اگر تابعی با پارامتری از نوع `Millimeters` می‌نوشتیم، نمی‌توانستیم
برنامه‌ای کامپایل کنیم که تصادفی سعی کند آن تابع را با مقداری از نوع
`Meters` یا یک `u32` ساده فراخوانی کند.

همچنین می‌توانیم از الگوی newtype برای abstract کردن برخی از
implementation detailهای یک نوع استفاده کنیم: newtype می‌تواند یک API
عمومی expose کند که با API نوع داخلی private متفاوت است.

Newtypeها همچنین می‌توانند implementation داخلی را hide کنند. برای
مثال، می‌توانیم type `People` را فراهم کنیم که یک `HashMap<i32,
String>` را که ID یک شخص را در association با نام او ذخیره می‌کند
wrap می‌کند. کدی که از `People` استفاده می‌کند تنها با API عمومی که
فراهم می‌کنیم تعامل می‌کند، مانند متدی برای افزودن یک رشتهٔ نام به
collection `People`؛ آن کد نیاز ندارد بداند که internally یک ID از نوع
`i32` به نام‌ها assign می‌کنیم. الگوی newtype یک روش سبک برای دستیابی
به encapsulation به‌منظور hide کردن implementation detailها است که در
بخش [«Encapsulation that Hides Implementation
Details»][encapsulation-that-hides-implementation-details]<!-- ignore -->
در فصل ۱۸ دربارهٔ آن بحث کردیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-type-synonyms-with-type-aliases"></a>

<span id="type-synonyms-and-type-aliases"></span>
### synonymهای نوع و type aliasها

راست توانایی اعلان یک _type alias_ را فراهم می‌کند تا به یک نوع موجود
نام دیگری بدهید. برای این کار از کلیدواژهٔ `type` استفاده می‌کنیم.
برای مثال، می‌توانیم alias `Kilometers` را برای `i32` به این شکل
بسازیم:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:here}}
```

حال alias `Kilometers` یک _synonym_ برای `i32` است؛ unlike نوع‌های
`Millimeters` و `Meters` که در Listing 20-16 ایجاد کردیم، `Kilometers`
یک نوع جدید و مجزا نیست. مقدارهایی که type `Kilometers` دارند دقیقاً
مانند مقدارهایی از نوع `i32` تلقی می‌شوند:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:there}}
```

چون `Kilometers` و `i32` همان نوع هستند، می‌توانیم مقدارهای هر دو
نوع را با هم جمع کنیم و `Kilometers` valueها را به توابعی که پارامتر
`i32` می‌پذیرند پاس دهیم. با این حال، با استفاده از این روش،
type-checking benefitهایی که از الگوی newtype که پیش‌تر بحث کردیم
می‌گیریم را نداریم. به عبارت دیگر، اگر در جایی مقدارهای `Kilometers`
و `i32` را با هم confuse کنیم، کامپایلر خطایی به ما نمی‌دهد.

مهم‌ترین use case برای type synonymها کاهش تکرار است. برای مثال،
می‌توانیم type طولانی‌ای مثل این داشته باشیم:

```rust,ignore
Box<dyn Fn() + Send + 'static>
```

نوشتن این type طولانی در signatureهای توابع و به‌عنوان annotationهای
نوع در همهٔ code می‌تواند خسته‌کننده و error-prone باشد. تصور کنید
پروژه‌ای پر از کدی شبیه آنچه در Listing 20-25 است.

<Listing number="20-25" caption="Using a long type in many places">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-25/src/main.rs:here}}
```

</Listing>

یک type alias این کد را با کاهش تکرار manageableتر می‌کند. در
Listing 20-26، aliasی به نام `Thunk` برای type verbose معرفی کرده‌ایم
و می‌توانیم همهٔ استفاده‌ها از type را با alias کوتاه‌تر `Thunk`
جایگزین کنیم.

<Listing number="20-26" caption="Introducing a type alias, `Thunk`, to reduce repetition">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-26/src/main.rs:here}}
```

</Listing>

این کد بسیار آسان‌تر خوانده و نوشته می‌شود! انتخاب یک نام معنادار برای
type alias می‌تواند intent شما را نیز communicate کند (_thunk_ واژه‌ای
برای codeای است که بعدها evaluate می‌شود، پس نام مناسبی برای یک closure
است که ذخیره می‌شود).

Type aliasها همچنین معمولاً با type `Result<T, E>` برای کاهش تکرار
استفاده می‌شوند. توجه کنید به module `std::io` در کتابخانهٔ استاندارد.
عملیات‌های I/O اغلب یک `Result<T, E>` برمی‌گردانند تا situationهایی
که عملیات‌ها fail می‌شوند را handle کنند. این کتابخانه struct
`std::io::Error` دارد که همهٔ خطاهای I/O ممکن را نمایش می‌دهد. بسیاری
از توابع در `std::io` یک `Result<T, E>` برمی‌گردانند که `E` برابر
`std::io::Error` است، مانند این توابع در trait `Write`:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-05-write-trait/src/lib.rs}}
```

`Result<..., Error>` بسیار تکرار می‌شود. بنابراین، `std::io` این اعلان
type alias را دارد:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:here}}
```

چون این اعلان در module `std::io` است، می‌توانیم از alias کاملاً
qualified `std::io::Result<T>` استفاده کنیم؛ یعنی یک `Result<T, E>` که
`E` با `std::io::Error` پر شده است. Signatureهای توابع trait `Write`
در نهایت به این شکل به نظر می‌رسند:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:there}}
```

Type alias در دو روش کمک می‌کند: کد را آسان‌تر برای نوشتن می‌کند _و_
interfaceی consistent در سراسر `std::io` به ما می‌دهد. چون alias است،
فقط یک `Result<T, E>` دیگر است، که یعنی می‌توانیم هر متدی که روی
`Result<T, E>` کار می‌کند را با آن استفاده کنیم، و همچنین syntax
خاصی مانند operator `?`.

<span id="the-never-type-that-never-returns"></span>
### نوع Never که هرگز برنمی‌گردد

راست یک نوع خاص به نام `!` دارد که در لغت type theory با نام _empty
type_ شناخته می‌شود چون هیچ مقداری ندارد. ما ترجیح می‌دهیم آن را
_never type_ بنامیم چون در جایگاه return type قرار می‌گیرد وقتی تابعی
هرگز return نمی‌کند. اینجا یک مثال است:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-07-never-type/src/lib.rs:here}}
```

این کد این‌گونه خوانده می‌شود «تابع `bar` هرگز برنمی‌گردد.» توابعی
که never برنمی‌گردند _diverging function_ نامیده می‌شوند. نمی‌توانیم
مقدارهایی از نوع `!` بسازیم، پس `bar` هرگز نمی‌تواند return شود.

اما یک نوعی که هرگز نمی‌توانید از آن مقدار بسازید چه فایده‌ای دارد؟
کد از Listing 2-5، بخشی از بازی حدس عدد، را به یاد بیاورید؛ ما بخشی
از آن را اینجا در Listing 20-27 بازتولید کرده‌ایم.

<Listing number="20-27" caption="A `match` with an arm that ends in `continue`">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:ch19}}
```

</Listing>

در آن زمان، ما برخی detailها در این کد را skip کردیم. در بخش [«The
`match` Control Flow Construct»][the-match-control-flow-construct]<!--
ignore --> در فصل ۶، بحث کردیم که armهای `match` باید همگی یک type
return کنند. پس، برای مثال، کد زیر کار نمی‌کند:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-08-match-arms-different-types/src/main.rs:here}}
```

type `guess` در این کد باید integer _و_ string باشد، و راست نیاز دارد
`guess` تنها یک type داشته باشد. پس `continue` چه return می‌کند؟ چگونه
در Listing 20-27 مجاز بودیم از یک arm یک `u32` return کنیم و arm دیگر
که با `continue` پایان می‌یابد را داشته باشیم؟

همان‌طور که شاید حدس زده‌اید، `continue` مقدار `!` دارد. یعنی وقتی
راست type `guess` را محاسبه می‌کند، هر دو match arm را نگاه می‌کند،
سابق با مقدار `u32` و latter با مقدار `!`. چون `!` هرگز نمی‌تواند
مقداری داشته باشد، راست تصمیم می‌گیرد type `guess` برابر `u32` است.

روش formal توصیف این behavior این است که expressionهایی از نوع `!`
می‌توانند به هر type دیگری coerce شوند. ما مجاز هستیم این arm `match`
را با `continue` پایان دهیم چون `continue` مقداری return نمی‌کند؛
instead، control را به بالای loop برمی‌گرداند، پس در case `Err`، هرگز
مقداری به `guess` assign نمی‌کنیم.

Never type با macro `panic!` نیز مفید است. تابع `unwrap` را که روی
مقدارهای `Option<T>` فراخوانی می‌کنیم تا یک مقدار تولید کند یا panic
کند با این definition به یاد بیاورید:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-09-unwrap-definition/src/lib.rs:here}}
```

در این کد، همان چیزی اتفاق می‌افتد که در `match` در Listing 20-27:
راست می‌بیند `val` type `T` دارد و `panic!` type `!` دارد، پس نتیجهٔ
کل expression `match` برابر `T` است. این کد کار می‌کند چون `panic!`
مقداری تولید نمی‌کند؛ برنامه را پایان می‌دهد. در case `None`، valueای
از `unwrap` return نخواهیم کرد، پس این کد valid است.

یک final expression که type `!` دارد یک loop است:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-10-loop-returns-never/src/main.rs:here}}
```

اینجا loop هرگز پایان نمی‌یابد، پس `!` type expression است. با این
حال، اگر یک `break` include می‌کردیم، این گونه نمی‌بود چون loop وقتی
به `break` می‌رسید terminate می‌شد.

<span id="dynamically-sized-types-and-the-sized-trait"></span>
### نوع‌های دارای اندازهٔ پویا و trait `Sized`

راست نیاز دارد detailهای خاصی دربارهٔ typeهایش بداند، مانند چه مقدار
فضا باید برای یک مقدار از یک type خاص allocate شود. این یک گوشهٔ type
system آن را در ابتدا کمی confusing می‌کند: مفهوم _typeهای دارای
اندازهٔ پویا_. گاهی _DSTها_ یا _typeهای unsized_ نامیده می‌شوند، این
typeها به ما امکان می‌دهند codeای با استفاده از مقدارهایی بنویسیم که
size آن‌ها تنها at runtime قابل دانستن است.

بیایید به detailهای یک dynamically sized type به نام `str` بپردازیم،
که throughout book از آن استفاده کرده‌ایم. بله، نه `&str`، بلکه `str`
به خودی خود، یک DST است. در بسیاری از caseها، مانند ذخیرهٔ text
واردشده توسط user، نمی‌توانیم بدانیم string چقدر طولانی است تا
runtime. این یعنی نمی‌توانیم یک متغیر از نوع `str` بسازیم، و همچنین
نمی‌توانیم argumentی از نوع `str` بگیریم. کد زیر را در نظر بگیرید که
کار نمی‌کند:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-11-cant-create-str/src/main.rs:here}}
```

راست نیاز دارد بداند چقدر memory باید برای هر مقدار از یک type خاص
allocate کند، و همهٔ مقدارهای یک type باید از مقدار memory یکسانی
استفاده کنند. اگر راست به ما اجازه می‌داد این کد را بنویسیم، این دو
مقدار `str` باید از فضای یکسانی استفاده می‌کردند. اما طول‌های متفاوتی
دارند: `s1` به ۱۲ byte storage نیاز دارد و `s2` به ۱۵. به همین دلیل
ساختن یک متغیر که یک dynamically sized type را نگه دارد ممکن نیست.

پس چه کار می‌کنیم؟ در این case، answer را already می‌دانید: type
`s1` و `s2` را string slice (`&str`) می‌سازیم به جای `str`. Recall از
بخش [«String Slices»][string-slices]<!-- ignore --> در فصل ۴ که data
structure slice فقط starting position و length slice را ذخیره
می‌کند. پس، اگرچه `&T` یک مقدار single است که memory address جایی که
`T` قرار دارد را ذخیره می‌کند، یک string slice _دو_ مقدار است: address
`str` و length آن. بنابراین، می‌توانیم size یک string slice value را
at compile time بدانیم: دو برابر length یک `usize`. یعنی همیشه size یک
string slice را می‌دانیم، مهم نیست stringی که به آن refers چقدر
طولانی باشد. به‌طور کلی، این روشی است که dynamically sized typeها در
راست استفاده می‌شوند: آن‌ها یک bit اضافی metadata دارند که size
اطلاعات dynamic را ذخیره می‌کند. golden rule نوع‌های دارای اندازهٔ
پویا این است که باید همیشه مقدارهای typeهای دارای اندازهٔ پویا را
پشت یک pointer از نوعی قرار دهیم.

می‌توانیم `str` را با همهٔ pointerها combine کنیم: برای مثال،
`Box<str>` یا `Rc<str>`. در واقع، شما این را پیش‌تر دیده‌اید اما با
یک dynamically sized type متفاوت: traitها. هر trait یک dynamically sized
type است که می‌توان با استفاده از نام trait به آن refers کرد. در بخش
[«Using Trait Objects to Abstract over Shared
Behavior»][using-trait-objects-to-abstract-over-shared-behavior]<!-- ignore -->
در فصل ۱۸، ذکر کردیم که برای استفاده از traitها به‌عنوان trait object،
باید آن‌ها را پشت یک pointer قرار دهیم، مانند `&dyn Trait` یا `Box<dyn
Trait>` (`Rc<dyn Trait>` نیز کار می‌کند).

برای کار با DSTها، راست trait `Sized` را فراهم می‌کند تا تعیین کند آیا
size یک type at compile time شناخته‌شده است یا نه. این trait
به‌طور خودکار برای هر چیزی که size آن at compile time شناخته‌شده است
پیاده‌سازی می‌شود. علاوه بر این، راست implicitا یک bound روی `Sized`
به هر تابع جنریک اضافه می‌کند. یعنی یک تعریف تابع جنریک مثل این:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-12-generic-fn-definition/src/lib.rs}}
```

در واقع به‌گونه‌ای تلقی می‌شود که ما این را نوشته بودیم:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-13-generic-implicit-sized-bound/src/lib.rs}}
```

به‌طور پیش‌فرض، توابع جنریک تنها روی typeهایی کار می‌کنند که size
known at compile time دارند. با این حال، می‌توانید از syntax خاص زیر
برای relax کردن این restriction استفاده کنید:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-14-generic-maybe-sized/src/lib.rs}}
```

یک trait bound روی `?Sized` به این معنی است «`T` ممکن است `Sized`
باشد یا نباشد،» و این notation پیش‌فرض که typeهای جنریک باید size
known at compile time داشته باشند را override می‌کند. syntax `?Trait`
با این معنی تنها برای `Sized` در دسترس است، نه هر trait دیگری.

همچنین توجه کنید که type پارامتر `t` را از `T` به `&T` تغییر دادیم.
چون type ممکن است `Sized` نباشد، باید آن را پشت نوعی pointer استفاده
کنیم. در این case، یک reference انتخاب کرده‌ایم.

در ادامه، دربارهٔ توابع و closureها صحبت خواهیم کرد!

[encapsulation-that-hides-implementation-details]: ch18-01-what-is-oo.html#encapsulation-that-hides-implementation-details
[string-slices]: ch04-03-slices.html#string-slices
[the-match-control-flow-construct]: ch06-02-match.html#the-match-control-flow-construct
[using-trait-objects-to-abstract-over-shared-behavior]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
