<!-- Old headings. Do not remove or links may break. -->

<a id="traits-defining-shared-behavior"></a>

<span id="defining-shared-behavior-with-traits"></span>
## تعریف behavior مشترک با صفت‌ها (trait)

_صفت_ (trait) functionalityای را که نوع خاصی دارد و می‌تواند با دیگر انواع به اشتراک بگذارد تعریف می‌کند. می‌توانیم از صفت‌ها برای تعریف behavior مشترک به شیوهٔ abstract استفاده کنیم. می‌توانیم از _trait boundها_ استفاده کنیم تا مشخص کنیم نوع جنریک می‌تواند هر نوعی باشد که behavior خاصی دارد.

> نکته: صفت‌ها شبیه ویژگی‌ای هستند که اغلب در دیگر زبان‌ها _interface_ نامیده می‌شود، اگرچه با برخی تفاوت‌ها.

<span id="defining-a-trait"></span>
### تعریف یک صفت

behavior یک نوع شامل متدهایی است که می‌توانیم روی آن نوع فراخوانی کنیم. انواع مختلف behavior یکسانی را به اشتراک می‌گذارند اگر بتوانیم همان متدها را روی تمام آن انواع فراخوانی کنیم. تعریف صفت راهی برای گروه‌بندی signature های متد با هم برای تعریف مجموعه‌ای از behaviorهای لازم برای accomplish کردن purpose خاصی است.

برای مثال، فرض کنید چند struct داریم که انواع و مقدارهای متفاوتی از متن را نگه می‌دارند: struct `NewsArticle` که خبری را که در location خاصی ثبت شده نگه می‌دارد و `SocialPost` که می‌تواند حداکثر ۲۸۰ کاراکتر به‌علاوهٔ metadata که نشان می‌دهد پست جدید، repost یا reply به پست دیگر بوده را داشته باشد.

می‌خواهیم library crate به نام `aggregator` ایجاد کنیم که بتواند خلاصه‌های دادهٔ که ممکن است در نمونهٔ `NewsArticle` یا `SocialPost` ذخیره شده باشند را نمایش دهد. برای انجام این کار، نیاز به خلاصه‌ای از هر نوع داریم و آن خلاصه را با فراخوانی متد `summarize` روی نمونه درخواست می‌کنیم. list 10-12 تعریف صفت public `Summary` را نشان می‌دهد که این behavior را بیان می‌کند.

<Listing number="10-12" file-name="src/lib.rs" caption="صفت `Summary` که شامل behavior فراهم‌شده توسط متد `summarize` است">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-12/src/lib.rs}}
```

</Listing>

در اینجا، صفتی را با کلیدواژهٔ `trait` و سپس نام صفت، که در این مورد `Summary` است، اعلان می‌کنیم. همچنین صفت را به‌عنوان `pub` اعلان می‌کنیم تا crateهایی که به این crate وابسته‌اند بتوانند از این صفت نیز استفاده کنند، همان‌طور که در چند مثال آینده خواهیم دید. داخل آکولادها، signature های متدی را که behavior انواع پیاده‌سازی‌کنندهٔ این صفت را توصیف می‌کنند اعلان می‌کنیم که در این مورد `fn summarize(&self) -> String` است.

پس از signature متد، به جای فراهم کردن implementation درون آکولادها، از semicolon استفاده می‌کنیم. هر نوعی که این صفت را پیاده‌سازی می‌کند باید behavior سفارشی خود را برای بدنهٔ متد فراهم کند. کامپایلر enforce می‌کند هر نوعی که صفت `Summary` دارد متد `summarize` را با این signature exactly تعریف کرده باشد.

صفت می‌تواند چند متد در بدنهٔ خود داشته باشد: signature های متد یکی در هر خط فهرست می‌شوند و هر خط با semicolon پایان می‌یابد.

<span id="implementing-a-trait-on-a-type"></span>
### پیاده‌سازی صفت روی نوع

حال که signature های مورد نظر متدهای صفت `Summary` را تعریف کردیم، می‌توانیم آن را روی انواع در media aggregator ما پیاده‌سازی کنیم. list 10-13 پیاده‌سازی صفت `Summary` روی struct `NewsArticle` را نشان می‌دهد که از headline، author و location برای ایجاد return value `summarize` استفاده می‌کند. برای struct `SocialPost`، `summarize` را به‌عنوان username و سپس کل متن پست تعریف می‌کنیم، با فرض اینکه محتوای پست قبلاً به ۲۸۰ کاراکتر محدود شده است.

<Listing number="10-13" file-name="src/lib.rs" caption="پیاده‌سازی صفت `Summary` روی انواع `NewsArticle` و `SocialPost`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-13/src/lib.rs:here}}
```

</Listing>

پیاده‌سازی صفت روی نوع شبیه پیاده‌سازی متدهای معمولی است. تفاوت این است که after `impl`، نام صفتی را که می‌خواهیم پیاده‌سازی کنیم قرار می‌دهیم، سپس از کلیدواژهٔ `for` استفاده می‌کنیم و سپس نام نوعی که می‌خواهیم صفت را برای آن پیاده‌سازی کنیم را مشخص می‌کنیم. داخل بلوک `impl`، signature های متدی را که تعریف صفت مشخص کرده قرار می‌دهیم. به جای افزودن semicolon after هر signature، از آکولادها استفاده می‌کنیم و بدنهٔ متد را با behavior خاصی که می‌خواهیم متدهای صفت برای آن نوع خاص داشته باشند پر می‌کنیم.

حال که library صفت `Summary` را روی `NewsArticle` و `SocialPost` پیاده‌سازی کرده، کاربران crate می‌توانند متدهای صفت را روی نمونه‌های `NewsArticle` و `SocialPost` به همان شکلی که متدهای معمولی را فراخوانی می‌کنند فراخوانی کنند. تنها تفاوت این است که کاربر باید صفت را به‌علاوهٔ انواع به scope بیاورد. در اینجا مثالی از نحوهٔ استفادهٔ یک binary crate از library crate `aggregator` ما:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-01-calling-trait-method/src/main.rs}}
```

این کد `1 new post: horse_ebooks: of course, as you probably already know, people` را چاپ می‌کند.

crateهای دیگری که به crate `aggregator` وابسته‌اند همچنین می‌توانند صفت `Summary` را به scope بیاورند تا `Summary` را روی انواع خود پیاده‌سازی کنند. یک محدودیت برای توجه این است که می‌توانیم صفتی را روی نوعی تنها اگر یا صفت یا نوع، یا هر دو، local به crate ما باشند پیاده‌سازی کنیم. برای مثال، می‌توانیم صفت‌های کتابخانهٔ استاندارد مانند `Display` را روی نوع سفارشی مانند `SocialPost` به‌عنوان بخشی از functionality crate `aggregator` ما پیاده‌سازی کنیم زیرا نوع `SocialPost` local به crate `aggregator` ما است. همچنین می‌توانیم `Summary` را روی `Vec<T>` در crate `aggregator` ما پیاده‌سازی کنیم زیرا صفت `Summary` local به crate `aggregator` ما است.

اما نمی‌توانیم صفت‌های خارجی را روی انواع خارجی پیاده‌سازی کنیم. برای مثال، نمی‌توانیم صفت `Display` را روی `Vec<T>` در crate `aggregator` ما پیاده‌سازی کنیم، زیرا هم `Display` و هم `Vec<T>` در کتابخانهٔ استاندارد تعریف شده‌اند و local به crate `aggregator` ما نیستند. این محدودیت بخشی از propertyای به نام _coherence_ است و به‌طور خاص _orphan rule_، که به این نام نامیده می‌شود زیرا parent type حضور ندارد. این rule تضمین می‌کند که کد دیگران نمی‌تواند کد شما را break کند و vice versa. بدون این rule، دو crate می‌توانستند همان صفت را برای همان نوع پیاده‌سازی کنند و راست نمی‌دانست کدام پیاده‌سازی را استفاده کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-implementations"></a>

<span id="using-default-implementations"></span>
### استفاده از پیاده‌سازی‌های پیش‌فرض

گاهی مفید است behavior پیش‌فرض برای برخی یا همهٔ متدهای صفت داشته باشیم به جای required کردن پیاده‌سازی برای همهٔ متدها روی هر نوع. سپس، هنگام پیاده‌سازی صفت روی نوع خاص، می‌توانیم behavior پیش‌فرض هر متد را keep یا override کنیم.

در list 10-14، ما string پیش‌فرض برای متد `summarize` صفت `Summary` مشخص می‌کنیم به جای فقط تعریف signature متد، همان‌طور که در list 10-12 انجام دادیم.

<Listing number="10-14" file-name="src/lib.rs" caption="تعریف صفت `Summary` با پیاده‌سازی پیش‌فرض متد `summarize`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-14/src/lib.rs:here}}
```

</Listing>

برای استفاده از پیاده‌سازی پیش‌فرض برای خلاصه‌سازی نمونه‌های `NewsArticle`، بلوک `impl` خالی با `impl Summary for NewsArticle {}` مشخص می‌کنیم.

حتی اگر دیگر متد `summarize` را directly روی `NewsArticle` تعریف نمی‌کنیم، پیاده‌سازی پیش‌فرض فراهم کرده‌ایم و مشخص کرده‌ایم که `NewsArticle` صفت `Summary` را پیاده‌سازی می‌کند. در نتیجه، همچنان می‌توانیم متد `summarize` را روی نمونهٔ `NewsArticle` فراخوانی کنیم، به این شکل:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-02-calling-default-impl/src/main.rs:here}}
```

این کد `New article available! (Read more...)` را چاپ می‌کند.

ایجاد پیاده‌سازی پیش‌فرض نیازی ندارد چیزی را دربارهٔ پیاده‌سازی `Summary` روی `SocialPost` در list 10-13 تغییر دهیم. دلیل این است که syntax برای override کردن پیاده‌سازی پیش‌فرض همان syntax برای پیاده‌سازی متد صفتی است که پیاده‌سازی پیش‌فرض ندارد.

پیاده‌سازی‌های پیش‌فرض می‌توانند متدهای دیگر در همان صفت را فراخوانی کنند، حتی اگر آن متدهای دیگر پیاده‌سازی پیش‌فرض نداشته باشند. به این ترتیب، صفت می‌تواند functionality بسیار مفیدی فراهم کند و تنها require کند پیاده‌سازندگان بخش کوچکی از آن را مشخص کنند. برای مثال، می‌توانیم صفت `Summary` را تعریف کنیم تا متد `summarize_author` داشته باشد که پیاده‌سازی آن required است و سپس متد `summarize` را تعریف کنیم که پیاده‌سازی پیش‌فرضی دارد که `summarize_author` را فراخوانی می‌کند:

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:here}}
```

برای استفاده از این نسخهٔ `Summary`، تنها نیاز داریم `summarize_author` را هنگام پیاده‌سازی صفت روی نوع تعریف کنیم:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:impl}}
```

پس از تعریف `summarize_author`، می‌توانیم `summarize` را روی نمونه‌های struct `SocialPost` فراخوانی کنیم و پیاده‌سازی پیش‌فرض `summarize` تعریف `summarize_author` را که فراهم کرده‌ایم فراخوانی می‌کند. چون `summarize_author` را پیاده‌سازی کرده‌ایم، صفت `Summary` به ما behavior متد `summarize` را بدون نیاز به نوشتن کد بیشتر داده است. اینجا به چه شکل است:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/main.rs:here}}
```

این کد `1 new post: (Read more from @horse_ebooks...)` را چاپ می‌کند.

توجه کنید امکان ندارد پیاده‌سازی پیش‌فرض را از پیاده‌سازی override کنندهٔ همان متد فراخوانی کنید.

<!-- Old headings. Do not remove or links may break. -->

<a id="traits-as-parameters"></a>

<span id="using-traits-as-parameters"></span>
### استفاده از صفت‌ها به‌عنوان پارامتر

حال که می‌دانید چگونه صفت‌ها را تعریف و پیاده‌سازی کنید، می‌توانیم بررسی کنیم چگونه از صفت‌ها برای تعریف توابعی که انواع بسیار متفاوت را می‌پذیرند استفاده کنیم. ما از صفت `Summary` که روی انواع `NewsArticle` و `SocialPost` در list 10-13 پیاده‌سازی کردیم استفاده می‌کنیم تا تابع `notify` را تعریف کنیم که متد `summarize` را روی پارامتر `item` خود فراخوانی می‌کند که از نوعی است که صفت `Summary` را پیاده‌سازی می‌کند. برای انجام این کار، از syntax `impl Trait` استفاده می‌کنیم، به این شکل:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-04-traits-as-parameters/src/lib.rs:here}}
```

به جای نوع concrete برای پارامتر `item`، کلیدواژهٔ `impl` و نام صفت را مشخص می‌کنیم. این پارامتر هر نوعی را که صفت مشخص‌شده را پیاده‌سازی می‌کند می‌پذیرد. در بدنهٔ `notify`، می‌توانیم هر متدی را روی `item` که از صفت `Summary` می‌آید، مانند `summarize`، فراخوانی کنیم. می‌توانیم `notify` را فراخوانی کنیم و هر نمونهٔ `NewsArticle` یا `SocialPost` را پاس دهیم. کدی که تابع را با هر نوع دیگری، مانند `String` یا `i32`، فراخوانی کند کامپایل نمی‌شود، زیرا آن انواع `Summary` را پیاده‌سازی نمی‌کنند.

<!-- Old headings. Do not remove or links may break. -->

<a id="fixing-the-largest-function-with-trait-bounds"></a>

<span id="trait-bound-syntax"></span>
#### syntax trait bound

syntax `impl Trait` برای caseهای straightforward کار می‌کند اما در واقع syntax sugar برای فرم طولانی‌تری به نام _trait bound_ است؛ به این شکل:

```rust,ignore
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

این فرم طولانی‌تر معادل مثال بخش قبل است اما verboseتر است. ما trait boundها را با اعلان type parameter جنریک after colon و داخل angle bracketها قرار می‌دهیم.

syntax `impl Trait` راحت و کد را در caseهای ساده conciseتر می‌سازد، در حالی که syntax کامل trait bound می‌تواند در caseهای دیگر complexity بیشتری را بیان کند. برای مثال، می‌توانیم دو پارامتر داشته باشیم که `Summary` را پیاده‌سازی می‌کنند. انجام این کار با syntax `impl Trait` به این شکل است:

```rust,ignore
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

استفاده از `impl Trait` مناسب است اگر بخواهیم این تابع به `item1` و `item2` اجازه دهد انواع متفاوت داشته باشند (تا جایی که هر دو نوع `Summary` را پیاده‌سازی کنند). اگر بخواهیم هر دو پارامتر را به داشتن نوع یکسان force کنیم، با این حال، باید از trait bound استفاده کنیم، به این شکل:

```rust,ignore
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

type جنریک `T` مشخص‌شده به‌عنوان نوع پارامترهای `item1` و `item2` تابع را محدود می‌کند تا concrete type مقدار پاس‌داده‌شده به‌عنوان آرگومان برای `item1` و `item2` یکسان باشد.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-multiple-trait-bounds-with-the--syntax"></a>

<span id="multiple-trait-bounds-with-the--syntax"></span>
#### چند trait bound با syntax `+`

همچنین می‌توانیم بیش از یک trait bound مشخص کنیم. فرض کنید می‌خواستیم `notify` علاوه بر `summarize` از display formatting نیز روی `item` استفاده کند: در تعریف `notify` مشخص می‌کنیم که `item` باید هم `Display` و هم `Summary` را پیاده‌سازی کند. می‌توانیم این کار را با syntax `+` انجام دهیم:

```rust,ignore
pub fn notify(item: &(impl Summary + Display)) {
```

syntax `+` همچنین با trait boundها روی انواع جنریک معتبر است:

```rust,ignore
pub fn notify<T: Summary + Display>(item: &T) {
```

با دو trait bound مشخص‌شده، بدنهٔ `notify` می‌تواند `summarize` را فراخوانی کند و از `{}` برای format کردن `item` استفاده کند.

<span id="clearer-trait-bounds-with-where-clauses"></span>
#### trait boundهای clearتر با `where` clauseها

استفاده از trait boundهای بسیار معایبی دارد. هر جنریک trait boundهای خود را دارد، بنابراین توابع با چند type parameter جنریک می‌توانند اطلاعات trait bound بسیاری بین نام تابع و parameter list آن داشته باشند که signature تابع را سخت‌خوان می‌کند. به این دلیل، راست syntax جایگزین برای مشخص کردن trait boundها داخل `where` clause after signature تابع دارد. بنابراین، به جای نوشتن این:

```rust,ignore
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

می‌توانیم از `where` clause استفاده کنیم، به این شکل:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-07-where-clause/src/lib.rs:here}}
```

signature این تابع کمتر cluttered است: نام تابع، parameter list و return type نزدیک به هم هستند، شبیه تابعی بدون trait boundهای بسیار.

<span id="returning-types-that-implement-traits"></span>
### برگرداندن انواعی که صفت‌ها را پیاده‌سازی می‌کنند

همچنین می‌توانیم از syntax `impl Trait` در موقعیت return برای برگرداندن مقداری از نوعی که صفتی را پیاده‌سازی می‌کند استفاده کنیم، به این شکل:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-05-returning-impl-trait/src/lib.rs:here}}
```

با استفاده از `impl Summary` برای return type، مشخص می‌کنیم که تابع `returns_summarizable` نوعی را که صفت `Summary` را پیاده‌سازی می‌کند برمی‌گرداند بدون نام بردن نوع concrete. در این مورد، `returns_summarizable` `SocialPost` برمی‌گرداند، اما کدی که این تابع را فراخوانی می‌کند نیازی ندارد این را بداند.

توانایی مشخص کردن return type تنها با صفتی که پیاده‌سازی می‌کند به‌ویژه در context closureها و iteratorها مفید است که در فصل ۱۳ پوشش می‌دهیم. Closureها و iteratorها انواعی ایجاد می‌کنند که تنها کامپایلر می‌داند یا انواعی که بسیار طولانی برای مشخص کردن هستند. syntax `impl Trait` به شما امکان می‌دهد concise مشخص کنید که تابعی نوعی را که صفت `Iterator` را پیاده‌سازی می‌کند برمی‌گرداند بدون نیاز به نوشتن نوع بسیار طولانی.

با این حال، فقط می‌توانید `impl Trait` را وقتی یک نوع واحد برمی‌گردانید استفاده کنید. برای مثال، این کد که یا `NewsArticle` یا `SocialPost` با return type مشخص‌شده به‌عنوان `impl Summary` را برمی‌گرداند کار نمی‌کند:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-06-impl-trait-returns-one-type/src/lib.rs:here}}
```

برگرداندن یا `NewsArticle` یا `SocialPost` به دلیل محدودیت‌هایی دربارهٔ نحوهٔ پیاده‌سازی syntax `impl Trait` در کامپایلر مجاز نیست. در [«استفاده از Trait Objectها برای Abstract کردن روی Behavior مشترک»][trait-objects]<!-- ignore --> در فصل ۱۸ نحوهٔ نوشتن تابعی با این behavior را پوشش خواهیم داد.

<span id="using-trait-bounds-to-conditionally-implement-methods"></span>
### استفاده از trait boundها برای پیاده‌سازی شرطی متدها

با استفاده از trait bound با بلوک `impl` که از type parameterهای جنریک استفاده می‌کند، می‌توانیم متدها را به‌طور شرطی برای انواعی که صفت‌های مشخص‌شده را پیاده‌سازی می‌کنند implement کنیم. برای مثال، نوع `Pair<T>` در list 10-15 همیشه متد `new` را پیاده‌سازی می‌کند تا نمونهٔ جدیدی از `Pair<T>` برگرداند (یادآوری کنید از بخش [«Method Syntax»][methods]<!-- ignore --> فصل ۵ که `Self` type alias برای نوع بلوک `impl` است که در این مورد `Pair<T>` است). اما در بلوک `impl` بعدی، `Pair<T>` تنها وقتی متد `cmp_display` را پیاده‌سازی می‌کند که نوع داخلی آن `T` صفت `PartialOrd` که comparison را فعال می‌کند _و_ صفت `Display` که printing را فعال می‌کند را پیاده‌سازی کند.

<Listing number="10-15" file-name="src/lib.rs" caption="پیاده‌سازی شرطی متدها روی نوع جنریک بسته به trait boundها">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-15/src/lib.rs}}
```

</Listing>

همچنین می‌توانیم صفتی را برای هر نوعی که صفت دیگری را پیاده‌سازی می‌کند به‌طور شرطی پیاده‌سازی کنیم. پیاده‌سازی‌های صفت روی هر نوعی که trait boundها را برآورده می‌کند _blanket implementation_ نامیده می‌شوند و به‌طور گسترده در کتابخانهٔ استاندارد راست استفاده می‌شوند. برای مثال، کتابخانهٔ استاندارد صفت `ToString` را روی هر نوعی که صفت `Display` را پیاده‌سازی می‌کند پیاده‌سازی می‌کند. بلوک `impl` در کتابخانهٔ استاندارد شبیه این کد است:

```rust,ignore
impl<T: Display> ToString for T {
    // --snip--
}
```

چون کتابخانهٔ استاندارد این blanket implementation را دارد، می‌توانیم متد `to_string` تعریف‌شده توسط صفت `ToString` را روی هر نوعی که صفت `Display` را پیاده‌سازی می‌کند فراخوانی کنیم. برای مثال، می‌توانیم integerها را به مقادیر `String` متناظرشان تبدیل کنیم زیرا integerها `Display` را پیاده‌سازی می‌کنند:

```rust
let s = 3.to_string();
```

Blanket implementationها در مستندات صفت در بخش “Implementors” ظاهر می‌شوند.

صفت‌ها و trait boundها به ما امکان می‌دهند کدی بنویسیم که از type parameterهای جنریک برای کاهش تکرار استفاده می‌کند اما همچنین به کامپایلر مشخص می‌کند که می‌خواهیم نوع جنریک behavior خاصی داشته باشد. کامپایلر سپس می‌تواند از اطلاعات trait bound برای بررسی اینکه تمام انواع concrete استفاده‌شده با کد ما behavior صحیح را فراهم می‌کنند استفاده کند. در زبان‌های dynamically typed، وقتی متدی را روی نوعی که آن متد را تعریف نکرده فراخوانی می‌کردیم در runtime خطا می‌گرفتیم. اما راست این خطاها را به compile time منتقل می‌کند تا ما مجبور شویم problemها را پیش از اینکه کد ما حتی بتواند اجرا شود fix کنیم. علاوه بر این، نیازی نیست کدی بنویسیم که behavior را در runtime بررسی کند، زیرا already در compile time بررسی کرده‌ایم. انجام این کار performance را بدون نیاز به صرف‌نظر کردن از flexibility جنریک‌ها بهبود می‌بخشد.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[methods]: ch05-03-method-syntax.html#method-syntax
