<span id="validating-references-with-lifetimes"></span>
## اعتبارسنجی referenceها با طول عمرها

طول عمرها (lifetime) نوع دیگری از جنریک هستند که قبلاً استفاده کرده‌ایم. به جای تضمین اینکه نوع behavior مورد نظر ما را دارد، طول عمرها تضمین می‌کنند referenceها تا زمانی که به آن‌ها نیاز داریم valid بمانند.

یک جزئیات که در بخش [«referenceها و قرض‌گیری»][references-and-borrowing]<!-- ignore --> فصل ۴ بحث نکردیم این است که هر reference در راست طول عمری دارد که scopeای است که در آن reference valid است. بیشتر وقت‌ها، طول عمرها implicit و inferred هستند، درست مانند اینکه بیشتر وقت‌ها انواع inferred هستند. ما تنها وقتی required به annotate کردن انواع هستیم که چند نوع ممکن باشد. به شکل مشابه، باید طول عمرها را وقتی annotate کنیم که طول عمر referenceها ممکن است به چند شکل متفاوت مرتبط باشند. راست از ما می‌خواهد این relationships را با استفاده از generic lifetime parameterها annotate کنیم تا تضمین کند referenceهای واقعی استفاده‌شده در runtime قطعاً valid خواهند بود.

annotate کردن طول عمرها حتی مفهومی نیست که بیشتر زبان‌های برنامه‌نویسی دیگر داشته باشند، بنابراین این موضوع unfamiliar خواهد بود. اگرچه در این فصل طول عمرها را به‌طور کامل پوشش نمی‌دهیم، common wayهایی که ممکن است syntax طول عمر را مواجه شوید را بحث می‌کنیم تا با مفهوم comfortable شوید.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-dangling-references-with-lifetimes"></a>

<span id="dangling-references"></span>
### referenceهای dangling

هدف اصلی طول عمرها جلوگیری از dangling referenceهاست که اگر اجازهٔ وجود داشتن داشتند، برنامه را وادار می‌کردند به داده‌ای غیر از دادهٔ مورد نظر اشاره کند. برنامهٔ list 10-16 را در نظر بگیرید که scope بیرونی و scope داخلی دارد.

<Listing number="10-16" caption="تلاش برای استفاده از referenceای که مقدار آن از scope خارج شده">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/src/main.rs}}
```

</Listing>

> نکته: مثال‌های listهای 10-16، 10-17 و 10-23 متغیرهایی را بدون مقدار اولیه اعلان می‌کنند، بنابراین نام متغیر در scope بیرونی وجود دارد. در نگاه اول، این ممکن است در conflict با اینکه راست مقدار null ندارد به نظر برسد. با این حال، اگر تلاش کنیم متغیری را پیش از دادن مقدار به آن استفاده کنیم، خطای compile-time می‌گیریم که indeed نشان می‌دهد راست اجازهٔ مقدار null را نمی‌دهد.

scope بیرونی متغیری به نام `r` بدون مقدار اولیه اعلان می‌کند و scope داخلی متغیری به نام `x` با مقدار اولیهٔ `5` اعلان می‌کند. داخل scope داخلی، تلاش می‌کنیم مقدار `r` را به‌عنوان reference به `x` تنظیم کنیم. سپس scope داخلی پایان می‌یابد و تلاش می‌کنیم مقدار در `r` را چاپ کنیم. این کد کامپایل نمی‌شود، زیرا مقداری که `r` به آن اشاره می‌کند پیش از تلاش ما برای استفاده از آن از scope خارج شده. این پیام خطا:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/output.txt}}
```

پیام خطا بیان می‌کند متغیر `x` “does not live long enough.” دلیل این است که `x` وقتی scope داخلی در خط ۷ پایان می‌یابد از scope خارج می‌شود. اما `r` همچنان برای scope بیرونی valid است؛ چون scope آن بزرگ‌تر است، می‌گوییم “lives longer.” اگر راست اجازه می‌داد این کد کار کند، `r` به حافظه‌ای اشاره می‌کرد که هنگام خروج `x` از scope deallocate شده و هر کاری که با `r` تلاش می‌کردیم به‌درستی کار نمی‌کرد. پس راست چگونه تعیین می‌کند این کد invalid است؟ از borrow checker استفاده می‌کند.

<span id="the-borrow-checker"></span>
### Borrow Checker

کامپایلر راست _borrow checker_ دارد که scopeها را مقایسه می‌کند تا تعیین کند آیا تمام borrowها valid هستند. list 10-17 همان کد list 10-16 را با annotationهای نشان‌دهندهٔ طول عمر متغیرها نشان می‌دهد.

<Listing number="10-17" caption="annotationهای طول عمر `r` و `x`، به ترتیب نام‌گذاری‌شده `'a` و `'b`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-17/src/main.rs}}
```

</Listing>

در اینجا، طول عمر `r` را با `'a` و طول عمر `x` را با `'b` annotate کرده‌ایم. همان‌طور که می‌بینید، بلوک داخلی `'b` بسیار کوچک‌تر از بلوک طول عمر بیرونی `'a` است. در زمان کامپایل، راست اندازهٔ دو طول عمر را مقایسه می‌کند و می‌بیند `r` طول عمر `'a` دارد اما به حافظه‌ای با طول عمر `'b` اشاره می‌کند. برنامه reject می‌شود زیرا `'b` کوتاه‌تر از `'a` است: subject reference به اندازهٔ خود reference عمر نمی‌کند.

list 10-18 کد را fix می‌کند تا dangling reference نداشته باشد و بدون error کامپایل شود.

<Listing number="10-18" caption="reference معتبر زیرا داده طول عمر بلندتری از reference دارد">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-18/src/main.rs}}
```

</Listing>

در اینجا، `x` طول عمر `'b` دارد که در این مورد بزرگ‌تر از `'a` است. این به این معنی است `r` می‌تواند به `x` اشاره کند زیرا راست می‌داند reference در `r` همیشه وقتی `x` valid است valid خواهد بود.

حال که می‌دانید طول عمر referenceها کجا هستند و راست چگونه طول عمرها را تحلیل می‌کند تا تضمین کند referenceها همیشه valid خواهند بود، بیایید generic lifetimeها را در پارامترها و return valueهای تابع بررسی کنیم.

<span id="generic-lifetimes-in-functions"></span>
### طول عمرهای جنریک در توابع

تابعی می‌نویسیم که longer از دو string slice را برمی‌گرداند. این تابع دو string slice می‌گیرد و یک string slice برمی‌گرداند. پس از پیاده‌سازی تابع `longest`، کد list 10-19 باید `The longest string is abcd` را چاپ کند.

<Listing number="10-19" file-name="src/main.rs" caption="تابع `main` که `longest` را برای یافتن longer از دو string slice فراخوانی می‌کند">

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-19/src/main.rs}}
```

</Listing>

توجه کنید می‌خواهیم تابع string sliceها را بگیرد که reference هستند، به جای stringها، زیرا نمی‌خواهیم تابع `longest` ownership پارامترهای خود را بگیرد. [«String Sliceها به‌عنوان پارامتر»][string-slices-as-parameters]<!-- ignore --> در فصل ۴ را برای بحث بیشتر دربارهٔ اینکه چرا پارامترهایی که در list 10-19 استفاده می‌کنیم همان‌هایی هستند که می‌خواهیم ببینید.

اگر تلاش کنیم تابع `longest` را همان‌طور که در list 10-20 نشان داده شده پیاده‌سازی کنیم، کامپایل نمی‌شود.

<Listing number="10-20" file-name="src/main.rs" caption="پیاده‌سازی `longest` که longer از دو string slice را برمی‌گرداند اما هنوز کامپایل نمی‌شود">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/src/main.rs:here}}
```

</Listing>

در عوض، خطای زیر را می‌گیریم که دربارهٔ طول عمرها صحبت می‌کند:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/output.txt}}
```

help text آشکار می‌کند return type نیاز به generic lifetime parameter روی خود دارد زیرا راست نمی‌تواند بگوید آیا reference برگشتی به `x` یا `y` اشاره می‌کند. در واقع، ما هم نمی‌دانیم، زیرا بلوک `if` در بدنهٔ این تابع reference به `x` و بلوک `else` reference به `y` برمی‌گرداند!

وقتی این تابع را تعریف می‌کنیم، مقادیر concreteای که به این تابع پاس داده می‌شوند را نمی‌دانیم، بنابراین نمی‌دانیم آیا case `if` یا case `else` اجرا می‌شود. همچنین concrete lifetimeهای referenceهایی که پاس داده می‌شوند را نمی‌دانیم، بنابراین نمی‌توانیم scopeها را همان‌طور که در listهای 10-17 و 10-18 انجام دادیم بررسی کنیم تا تعیین کنیم آیا reference برگشتی همیشه valid خواهد بود. borrow checker هم نمی‌تواند این را تعیین کند، زیرا نمی‌داند طول عمرهای `x` و `y` چگونه با طول عمر return value مرتبط‌اند. برای رفع این خطا، generic lifetime parameterهایی اضافه می‌کنیم که relationship بین referenceها را تعریف می‌کنند تا borrow checker بتواند analysis خود را انجام دهد.

<span id="lifetime-annotation-syntax"></span>
### syntax annotation طول عمر

annotationهای طول عمر lifetime هیچ referenceای را تغییر نمی‌دهند. در عوض، relationship طول عمر چند reference را به یکدیگر بدون تأثیر بر طول عمرها توصیف می‌کنند. دقیقاً مانند اینکه توابع می‌توانند هر نوعی را وقتی signature type parameter جنریک مشخص می‌کند بپذیرند، توابع می‌توانند referenceهایی با هر طول عمر را با مشخص کردن generic lifetime parameter بپذیرند.

annotationهای طول عمر syntax کمی unusual دارند: نام‌های lifetime parameterها باید با apostrophe (`'`) شروع شوند و معمولاً همه lowercase و بسیار کوتاه هستند، مانند انواع جنریک. بیشتر مردم از نام `'a` برای اولین lifetime annotation استفاده می‌کنند. ما lifetime parameter annotationها را after `&` reference قرار می‌دهیم و از space برای جدا کردن annotation از type reference استفاده می‌کنیم.

در اینجا چند مثال—reference به `i32` بدون lifetime parameter، reference به `i32` که lifetime parameter به نام `'a` دارد و mutable reference به `i32` که نیز lifetime `'a` دارد:

```rust,ignore
&i32        // a reference
&'a i32     // a reference with an explicit lifetime
&'a mut i32 // a mutable reference with an explicit lifetime
```

یک lifetime annotation به‌تنهایی چندان معنی ندارد، زیرا annotationها meant to به راست بگویند چگونه generic lifetime parameterهای چند reference به یکدیگر مرتبط‌اند. بیایید بررسی کنیم چگونه lifetime annotationها در context تابع `longest` به یکدیگر مرتبط‌اند.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-function-signatures"></a>

<span id="in-function-signatures"></span>
### در signatureهای تابع

برای استفاده از lifetime annotationها در signatureهای تابع، باید generic lifetime parameterها را inside angle bracketها بین نام تابع و parameter list اعلان کنیم، دقیقاً مانند آنچه برای generic type parameterها انجام دادیم.

می‌خواهیم signature constraint زیر را بیان کند: reference برگشتی تا زمانی که هر دو پارامتر valid هستند valid خواهد بود. این relationship بین lifetimeهای پارامترها و return value است. lifetime را `'a` نام‌گذاری می‌کنیم و سپس آن را به هر reference اضافه می‌کنیم، همان‌طور که در list 10-21 نشان داده شده.

<Listing number="10-21" file-name="src/main.rs" caption="تعریف `longest` که مشخص می‌کند تمام referenceها در signature باید lifetime یکسان `'a` داشته باشند">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-21/src/main.rs:here}}
```

</Listing>

این کد باید کامپایل شود و وقتی با تابع `main` list 10-19 استفاده شود نتیجهٔ مورد نظر را تولید کند.

signature تابع اکنون به راست می‌گوید برای lifetimeی به نام `'a`، تابع دو پارامتر می‌گیرد که هر دو string sliceهایی هستند که حداقل به اندازهٔ lifetime `'a` عمر می‌کنند. signature تابع همچنین به راست می‌گوید string slice برگشتی از تابع حداقل به اندازهٔ lifetime `'a` عمر خواهد کرد. در practice، به این معنی است که lifetime reference برگشتی توسط تابع `longest` برابر smaller از lifetimeهای مقادیری است که آرگومان‌های تابع به آن‌ها اشاره می‌کنند. این relationshipها همان چیزی است که می‌خواهیم راست هنگام تحلیل این کد استفاده کند.

به یاد داشته باشید، وقتی lifetime parameterها را در این signature تابع مشخص می‌کنیم، lifetime هیچ مقدار پاس‌داده‌شده یا برگشتی را تغییر نمی‌دهیم. در عوض، مشخص می‌کنیم borrow checker باید هر مقداری را که این constraintها را رعایت نمی‌کند reject کند. توجه کنید تابع `longest` نیازی ندارد exactly بداند `x` و `y` چقدر عمر می‌کنند، تنها اینکه scopeای می‌تواند برای `'a` substitute شود که این signature را satisfy می‌کند.

وقتی referenceهای concrete را به `longest` پاس می‌دهیم، concrete lifetimeی که برای `'a` substitute می‌شود بخشی از scope `x` است که با scope `y` overlap دارد. به عبارت دیگر، generic lifetime `'a` concrete lifetimeای خواهد گرفت که برابر smaller از lifetimeهای `x` و `y` است. چون reference برگشتی را با همان lifetime parameter `'a` annotate کرده‌ایم، reference برگشتی نیز به اندازهٔ smaller از lifetimeهای `x` و `y` valid خواهد بود.

بیایید نگاه کنیم چگونه lifetime annotationها تابع `longest` را با پاس دادن referenceهایی که concrete lifetimeهای متفاوت دارند محدود می‌کنند. list 10-22 مثال ساده‌ای است.

<Listing number="10-22" file-name="src/main.rs" caption="استفاده از `longest` با referenceهایی به مقادیر `String` که concrete lifetimeهای متفاوت دارند">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-22/src/main.rs:here}}
```

</Listing>

در این مثال، `string1` تا پایان scope بیرونی valid است، `string2` تا پایان scope داخلی valid است و `result` به چیزی اشاره می‌کند که تا پایان scope داخلی valid است. این کد را اجرا کنید و خواهید دید borrow checker آن را approve می‌کند؛ کامپایل می‌شود و `The longest string is long string is long` را چاپ می‌کند.

در ادامه، مثالی را امتحان می‌کنیم که نشان می‌دهد lifetime reference در `result` باید smaller lifetime از دو آرگومان باشد. declaration متغیر `result` را به خارج از scope داخلی منتقل می‌کنیم اما assignment مقدار به متغیر `result` را داخل scope با `string2` باقی می‌گذاریم. سپس `println!` که از `result` استفاده می‌کند را به خارج از scope داخلی، پس از پایان scope داخلی، منتقل می‌کنیم. کد list 10-23 کامپایل نمی‌شود.

<Listing number="10-23" file-name="src/main.rs" caption="تلاش برای استفاده از `result` پس از خروج `string2` از scope">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/src/main.rs:here}}
```

</Listing>

وقتی تلاش می‌کنیم این کد را کامپایل کنیم، این خطا را می‌گیریم:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/output.txt}}
```

خطا نشان می‌دهد که برای `result` valid بودن برای statement `println!`، `string2` باید تا پایان scope بیرونی valid باشد. راست این را می‌داند زیرا lifetime پارامترهای تابع و return value را با همان lifetime parameter `'a` annotate کرده‌ایم.

به‌عنوان انسان، می‌توانیم این کد را نگاه کنیم و ببینیم `string1` longer از `string2` است و بنابراین `result` reference به `string1` خواهد داشت. چون `string1` هنوز از scope خارج نشده، reference به `string1` همچنان برای statement `println!` valid خواهد بود. با این حال، کامپایلر این را نمی‌بیند. ما به راست گفته‌ایم که lifetime reference برگشتی توسط تابع `longest` برابر smaller از lifetimeهای referenceهای پاس‌داده‌شده است. بنابراین borrow checker کد list 10-23 را به‌عنوان possibly داشتن reference نامعتبر reject می‌کند.

بیشتر experimentها را طراحی کنید که مقادیر و lifetimeهای referenceهای پاس‌داده‌شده به تابع `longest` و نحوهٔ استفاده از reference برگشتی را vary می‌کنند. hypothesis بسازید دربارهٔ اینکه آیا experimentهای شما borrow checker را pass می‌کنند یا نه پیش از کامپایل؛ سپس بررسی کنید آیا حق با شما بود!

<!-- Old headings. Do not remove or links may break. -->

<a id="thinking-in-terms-of-lifetimes"></a>

<span id="relationships"></span>
### relationshipها

شیوهٔ مشخص کردن lifetime parameterها بستگی به آنچه تابع شما انجام می‌دهد دارد. برای مثال، اگر implementation تابع `longest` را تغییر دهیم تا همیشه اولین پارامتر را به جای longest string slice برگرداند، نیازی نداشتیم lifetime را روی پارامتر `y` مشخص کنیم. کد زیر کامپایل می‌شود:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-08-only-one-reference-with-lifetime/src/main.rs:here}}
```

</Listing>

ما lifetime parameter `'a` را برای پارامتر `x` و return type مشخص کرده‌ایم، اما نه برای پارامتر `y`، زیرا lifetime `y` هیچ relationship با lifetime `x` یا return value ندارد.

وقتی referenceای را از تابع برمی‌گردانید، lifetime parameter برای return type باید با lifetime parameter یکی از پارامترها match کند. اگر reference برگشتی به هیچ‌یک از پارامترها اشاره نمی‌کند، باید به مقداری اشاره کند که درون این تابع ایجاد شده. با این حال، این dangling reference خواهد بود زیرا مقدار در پایان تابع از scope خارج می‌شود. این attempted implementation تابع `longest` که کامپایل نمی‌شود را در نظر بگیرید:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/src/main.rs:here}}
```

</Listing>

در اینجا، حتی اگر lifetime parameter `'a` را برای return type مشخص کرده‌ایم، این implementation به دلیل اینکه return value lifetime به lifetime پارامترها به هیچ وجه مرتبط نیست کامپایل نمی‌شود. این پیام خطایی است که می‌گیریم:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/output.txt}}
```

مشکل این است که `result` در پایان تابع `longest` از scope خارج می‌شود و پاک‌سازی می‌شود. ما همچنین تلاش می‌کنیم reference به `result` را از تابع برگردانیم. هیچ راهی برای مشخص کردن lifetime parameterهایی که dangling reference را تغییر دهند وجود ندارد و راست اجازهٔ ایجاد dangling reference را نمی‌دهد. در این مورد، بهترین fix برگرداندن owned data type به جای reference خواهد بود تا تابع فراخواننده responsibility پاک‌سازی مقدار را بر عهده بگیرد.

در نهایت، syntax طول عمر دربارهٔ اتصال lifetimeهای پارامترها و return valueهای توابع است. وقتی متصل شدند، راست اطلاعات کافی برای اجازه دادن به عملیات memory-safe و رد کردن عملیاتی که dangling pointer ایجاد می‌کند یا به نحو دیگری memory safety را نقض می‌کند دارد.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-struct-definitions"></a>

<span id="in-struct-definitions"></span>
### در تعاریف struct

تا اینجا، structهایی که تعریف کرده‌ایم همگی انواع owned را نگه می‌دارند. می‌توانیم structها را تعریف کنیم تا referenceها را نگه‌دارند، اما در آن مورد، باید lifetime annotation را روی هر reference در تعریف struct اضافه کنیم. list 10-24 structی به نام `ImportantExcerpt` دارد که string slice را نگه می‌دارد.

<Listing number="10-24" file-name="src/main.rs" caption="struct که reference را نگه می‌دارد و نیاز به lifetime annotation دارد">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-24/src/main.rs}}
```

</Listing>

این struct یک field به نام `part` دارد که string slice را نگه می‌دارد که reference است. مانند انواع دادهٔ جنریک، نام generic lifetime parameter را داخل angle bracketها after نام struct اعلان می‌کنیم تا بتوانیم از lifetime parameter در بدنهٔ تعریف struct استفاده کنیم. این annotation به این معنی است که نمونهٔ `ImportantExcerpt` نمی‌تواند بیشتر از referenceای که در field `part` خود نگه می‌دارد عمر کند.

تابع `main` در اینجا نمونهٔ `ImportantExcerpt` ایجاد می‌کند که reference به اولین جملهٔ `String` متعلق به متغیر `novel` را نگه می‌دارد. دادهٔ در `novel` پیش از ایجاد نمونهٔ `ImportantExcerpt` وجود دارد. علاوه بر این، `novel` تا بعد از خروج `ImportantExcerpt` از scope خارج نمی‌شود، بنابراین reference در نمونهٔ `ImportantExcerpt` valid است.

<span id="lifetime-elision"></span>
### Lifetime Elision

یاد گرفته‌اید که هر reference طول عمری دارد و باید lifetime parameterها را برای توابع یا structهایی که از referenceها استفاده می‌کنند مشخص کنید. با این حال، تابعی در list 4-9 داشتیم که بدون lifetime annotation کامپایل شد، همان‌طور که دوباره در list 10-25 نشان داده شده.

<Listing number="10-25" file-name="src/lib.rs" caption="تابعی که در list 4-9 تعریف کردیم و بدون lifetime annotation کامپایل شد، حتی اگر پارامتر و return type reference باشند">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-25/src/main.rs:here}}
```

</Listing>

دلیل اینکه این تابع بدون lifetime annotation کامپایل می‌شود تاریخی است: در نسخه‌های اولیه (pre-1.0) راست، این کد کامپایل نمی‌شد، زیرا هر reference نیاز به explicit lifetime داشت. در آن زمان، signature تابع به این شکل نوشته می‌شد:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

پس از نوشتن بسیار کد راست، تیم راست بیافتند که برنامه‌نویسان راست annotationهای lifetime یکسان را بارها و بارها در situationهای خاص وارد می‌کردند. این situationها predictable بودند و از چند pattern deterministic پیروی می‌کردند. توسعه‌دهندگان این patternها را در کد کامپایلر برنامه‌نویسی کردند تا borrow checker بتواند lifetimeها را در این situationها infer کند و نیاز به annotationهای explicit نباشد.

این بخش از تاریخ راست relevant است زیرا ممکن است patternهای deterministic بیشتری emerge شوند و به کامپایلر اضافه شوند. در آینده، حتی annotationهای lifetime کمتری ممکن است required باشند.

patternهای برنامه‌نویسی‌شده در analysis راست referenceها _lifetime elision ruleها_ نامیده می‌شوند. این‌ها ruleهایی برای برنامه‌نویسان برای پیروی نیستند؛ آن‌ها مجموعه‌ای از caseهای خاص هستند که کامپایلر در نظر می‌گیرد و اگر کد شما با این caseها match شود، نیازی به نوشتن lifetimeها به‌طور explicit ندارید.

ruleهای elision inference کامل فراهم نمی‌کنند. اگر پس از اعمال ruleها توسط راست همچنان ambiguity دربارهٔ lifetime referenceها وجود داشته باشد، کامپایلر lifetime باقی‌ماندهٔ referenceها را حدس نمی‌زند. به جای حدس، کامپایلر خطایی می‌دهد که می‌توانید با افزودن lifetime annotationها resolve کنید.

lifetimeها روی پارامترهای تابع یا متد _input lifetime_ نامیده می‌شوند و lifetimeها روی return valueها _output lifetime_ نامیده می‌شوند.

کامپایلر از سه rule برای figure out کردن lifetimeهای referenceها وقتی annotationهای explicit وجود ندارد استفاده می‌کند. rule اول به input lifetimeها اعمال می‌شود و rule دوم و سوم به output lifetimeها. اگر کامپایلر به پایان سه rule برسد و همچنان referenceهایی باشند که نتواند lifetime آن‌ها را figure out کند، کامپایلر با خطا متوقف می‌شود. این ruleها به تعریف‌های `fn` و همچنین بلوک‌های `impl` اعمال می‌شوند.

rule اول این است که کامپایلر lifetime parameter را به هر پارامتری که reference است assign می‌کند. به عبارت دیگر، تابعی با یک پارامتر یک lifetime parameter می‌گیرد: `fn foo<'a>(x: &'a i32)`؛ تابعی با دو پارامتر دو lifetime parameter جداگانه می‌گیرد: `fn foo<'a, 'b>(x: &'a i32, y: &'b i32)`؛ و همین‌طور.

rule دوم این است که اگر exactly یک input lifetime parameter وجود داشته باشد، آن lifetime به تمام output lifetime parameterها assign می‌شود: `fn foo<'a>(x: &'a i32) -> &'a i32`.

rule سوم این است که اگر چند input lifetime parameter وجود داشته باشد، اما یکی از آن‌ها `&self` یا `&mut self` باشد چون این متد است، lifetime `self` به تمام output lifetime parameterها assign می‌شود. این rule سوم متد‌ها را بسیار خواناتر و نوشتنشان را آسان‌تر می‌کند زیرا symbolهای کمتری necessary هستند.

بیایید pretend کنیم کامپایلر هستیم. این ruleها را برای figure out کردن lifetimeهای referenceها در signature تابع `first_word` در list 10-25 اعمال می‌کنیم. signature بدون هیچ lifetime مرتبط با referenceها شروع می‌شود:

```rust,ignore
fn first_word(s: &str) -> &str {
```

سپس کامپایلر rule اول را اعمال می‌کند که مشخص می‌کند هر پارامتر lifetime خود را می‌گیرد. ما آن را معمولاً `'a` می‌نامیم، بنابراین اکنون signature به این شکل است:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &str {
```

rule دوم اعمال می‌شود زیرا exactly یک input lifetime وجود دارد. rule دوم مشخص می‌کند که lifetime یک پارامتر input به output lifetime assign می‌شود، بنابراین signature اکنون به این شکل است:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

حال تمام referenceها در این signature تابع lifetime دارند و کامپایلر می‌تواند analysis خود را بدون نیاز به برنامه‌نویس برای annotate کردن lifetimeها در این signature تابع ادامه دهد.

بیایید به مثال دیگری نگاه کنیم، این بار با استفاده از تابع `longest` که هنگام شروع کار با آن در list 10-20 هیچ lifetime parameter نداشت:

```rust,ignore
fn longest(x: &str, y: &str) -> &str {
```

rule اول را اعمال می‌کنیم: هر پارامتر lifetime خود را می‌گیرد. این بار دو پارامتر به جای یکی داریم، بنابراین دو lifetime داریم:

```rust,ignore
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

می‌بینید که rule دوم اعمال نمی‌شود، زیرا بیش از یک input lifetime وجود دارد. rule سوم هم اعمال نمی‌شود، زیرا `longest` تابع است نه متد، بنابراین هیچ‌یک از پارامترها `self` نیستند. پس از کار با هر سه rule، همچنان نتوانسته‌ایم بفهمیم return type lifetime چیست. این دلیل خطایی است که هنگام تلاش برای کامپایل کد list 10-20 گرفتیم: کامپایلر ruleهای elision را طی کرد اما همچنان نتوانست تمام lifetimeهای referenceها در signature را figure out کند.

چون rule سوم واقعاً تنها در method signatureها اعمال می‌شود، lifetimeها را در آن context در ادامه بررسی می‌کنیم تا ببینیم چرا rule سوم به این معنی است که اغلب نیازی به annotate کردن lifetimeها در method signatureها نداریم.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-method-definitions"></a>

<span id="in-method-definitions"></span>
### در تعاریف متد

وقتی متدها را روی struct با lifetimeها پیاده‌سازی می‌کنیم، از همان syntax generic type parameterها استفاده می‌کنیم، همان‌طور که در list 10-11 نشان داده شده. جایی که lifetime parameterها را اعلان و استفاده می‌کنیم بستگی به این دارد که آیا آن‌ها با fieldهای struct مرتبط‌اند یا با پارامترها و return valueهای متد.

نام‌های lifetime برای fieldهای struct همیشه باید after `impl` keyword اعلان شوند و سپس after نام struct استفاده شوند زیرا آن lifetimeها بخشی از type struct هستند.

در method signatureها داخل بلوک `impl`، referenceها ممکن است به lifetime referenceهای در fieldهای struct tied باشند یا مستقل باشند. علاوه بر این، lifetime elision ruleها اغلب به این معنی هستند که lifetime annotationها در method signatureها necessary نیستند. بیایید چند مثال با استفاده از struct به نام `ImportantExcerpt` که در list 10-24 تعریف کردیم بررسی کنیم.

اول، متدی به نام `level` استفاده می‌کنیم که تنها پارامتر آن reference به `self` است و return value آن `i32` است که reference به هیچ چیز نیست:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:1st}}
```

lifetime parameter declaration after `impl` و استفادهٔ آن after نام type required است، اما به دلیل rule اول elision، نیازی به annotate کردن lifetime reference به `self` نداریم.

در اینجا مثالی که rule سوم lifetime elision اعمال می‌شود:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:3rd}}
```

دو input lifetime وجود دارد، بنابراین راست rule اول elision را اعمال می‌کند و به هر دو `&self` و `announcement` lifetime خود را می‌دهد. سپس، چون یکی از پارامترها `&self` است، return type lifetime `&self` را می‌گیرد و تمام lifetimeها accounted for شده‌اند.

<span id="the-static-lifetime"></span>
### Static Lifetime

یک lifetime خاص که باید بحث کنیم `'static` است که denote می‌کند reference affected _می‌تواند_ برای entire duration برنامه عمر کند. تمام string literalها lifetime `'static` دارند که می‌توانیم به این شکل annotate کنیم:

```rust
let s: &'static str = "I have a static lifetime.";
```

متن این string directly در binary برنامه ذخیره می‌شود که همیشه available است. بنابراین، lifetime تمام string literalها `'static` است.

ممکن است در پیام‌های خطا suggestionهایی برای استفاده از lifetime `'static` ببینید. اما پیش از مشخص کردن `'static` به‌عنوان lifetime برای reference، فکر کنید آیا reference شما actually entire lifetime برنامهٔ شما عمر می‌کند و آیا می‌خواهید این‌طور باشد. بیشتر وقت‌ها، پیام خطایی که lifetime `'static` را suggest می‌کند نتیجهٔ تلاش برای ایجاد dangling reference یا mismatch lifetimeهای available است. در چنین مواردی، solution fix کردن آن problemهاست، نه مشخص کردن lifetime `'static`.

<!-- Old headings. Do not remove or links may break. -->

<a id="generic-type-parameters-trait-bounds-and-lifetimes-together"></a>

<span id="generic-type-parameters-trait-bounds-and-lifetimes"></span>
## Generic Type Parameterها، Trait Boundها و طول عمرها با هم

بیایید briefly syntax مشخص کردن generic type parameterها، trait boundها و lifetimeها را all in one function بررسی کنیم!

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-11-generics-traits-and-lifetimes/src/main.rs:here}}
```

این تابع `longest` از list 10-21 است که longer از دو string slice را برمی‌گرداند. اما حالا پارامتر اضافی به نام `ann` از نوع جنریک `T` دارد که می‌تواند با هر نوعی که صفت `Display` را پیاده‌سازی می‌کند پر شود همان‌طور که توسط `where` clause مشخص شده. این پارامتر اضافی با استفاده از `{}` چاپ می‌شود، که دلیل necessary بودن trait bound `Display` است. چون lifetimeها نوعی از جنریک هستند، اعلان lifetime parameter `'a` و type parameter جنریک `T` در یک list داخل angle bracketها after نام تابع می‌روند.

<span id="summary"></span>
## خلاصه

ما در این فصل بسیار پوشش دادیم! حال که دربارهٔ generic type parameterها، صفت‌ها و trait boundها و generic lifetime parameterها می‌دانید، آمادهٔ نوشتن کد بدون تکرار هستید که در situationهای بسیار متفاوت کار می‌کند. generic type parameterها به شما امکان می‌دهند کد را روی انواع متفاوت apply کنید. صفت‌ها و trait boundها تضمین می‌کنند که حتی اگر انواع جنریک باشند، behaviorی را که کد نیاز دارد خواهند داشت. یاد گرفتید چگونه از lifetime annotationها استفاده کنید تا این کد flexible هیچ dangling reference نداشته باشد. و تمام این analysis در compile time اتفاق می‌افتد که بر performance runtime تأثیر نمی‌گذارد!

باور کنید یا نه، بسیار بیشتر برای یادگیری دربارهٔ موضوعاتی که در این فصل بحث کردیم وجود دارد: فصل ۱۸ trait objectها را که راه دیگری برای استفاده از صفت‌ها هستند بحث می‌کند. همچنین scenarioهای پیچیده‌تری با lifetime annotationها وجود دارند که تنها در scenarioهای بسیار پیشرفته نیاز خواهید داشت؛ برای آن‌ها باید [Rust Reference][reference] را بخوانید. اما در ادامه، یاد می‌گیرید چگونه در راست تست بنویسید تا مطمئن شوید کد شما به شکلی که باید کار می‌کند.

[references-and-borrowing]: ch04-02-references-and-borrowing.html#references-and-borrowing
[string-slices-as-parameters]: ch04-03-slices.html#string-slices-as-parameters
[reference]: ../reference/trait-bounds.html
