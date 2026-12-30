<span id="storing-keys-with-associated-values-in-hash-maps"></span>
## ذخیرهٔ کلیدها با مقادیر مرتبط در hash mapها

آخرین کالکشن رایج ما hash map است. نوع `HashMap<K, V>` یک mapping از کلیدهای نوع `K` به مقادیر نوع `V` را با استفاده از _hashing function_ ذخیره می‌کند که تعیین می‌کند چگونه این کلیدها و مقادیر را در حافظه قرار دهد. بسیاری از زبان‌های برنامه‌نویسی از این نوع ساختار داده پشتیبانی می‌کنند، اما اغلب با نام‌های متفاوتی، مانند _hash_، _map_، _object_، _hash table_، _dictionary_ یا _associative array_، فقط برای نام بردن چند مورد.

Hash mapها وقتی مفیدند که بخواهید داده را نه با استفاده از index، همان‌طور که با vectorها می‌توانید، بلکه با استفاده از کلیدی از هر نوع جستجو کنید. برای مثال، در یک بازی، می‌توانید score هر تیم را در hash mapی نگه‌دارید که در آن هر کلید نام یک تیم و مقادیر score هر تیم است. با داشتن نام تیم، می‌توانید score آن را بازیابی کنید.

ما در این بخش API پایهٔ hash mapها را پوشش می‌دهیم، اما goodies بسیار بیشتری در توابع تعریف‌شده روی `HashMap<K, V>` توسط کتابخانهٔ استاندارد پنهان‌اند. همان‌طور که همیشه، برای اطلاعات بیشتر مستندات کتابخانهٔ استاندارد را بررسی کنید.

<span id="creating-a-new-hash-map"></span>
### ایجاد یک hash map جدید

یک راه برای ایجاد hash map خالی استفاده از `new` و افزودن عناصر با `insert` است. در list 8-20، ما score دو تیم را که نام‌هایشان _Blue_ و _Yellow_ است ردیابی می‌کنیم. تیم Blue با ۱۰ امتیاز شروع می‌کند و تیم Yellow با ۵۰.

<Listing number="8-20" caption="ایجاد یک hash map جدید و insert کردن برخی کلیدها و مقادیر">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-20/src/main.rs:here}}
```

</Listing>

توجه کنید باید ابتدا `HashMap` را از بخش collections کتابخانهٔ استاندارد `use` کنیم. از سه کالکشن رایج ما، این یکی کمترین استفاده را دارد، بنابراین در ویژگی‌هایی که به‌طور خودکار به scope در prelude آورده می‌شوند شامل نمی‌شود. Hash mapها همچنین پشتیبانی کمتری از کتابخانهٔ استاندارد دارند؛ برای مثال، هیچ ماکروی built-in برای ساختن آن‌ها وجود ندارد.

درست مانند vectorها، hash mapها دادهٔ خود را روی heap ذخیره می‌کنند. این `HashMap` کلیدهایی از نوع `String` و مقادیری از نوع `i32` دارد. مانند vectorها، hash mapها homogeneous هستند: تمام کلیدها باید یک نوع داشته باشند و تمام مقادیر باید یک نوع داشته باشند.

<span id="accessing-values-in-a-hash-map"></span>
### دسترسی به مقادیر در hash map

می‌توانیم مقداری را از hash map بگیریم با فراهم کردن کلید آن به متد `get`، همان‌طور که در list 8-21 نشان داده شده.

<Listing number="8-21" caption="دسترسی به score تیم Blue ذخیره‌شده در hash map">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-21/src/main.rs:here}}
```

</Listing>

در اینجا، `score` مقداری را خواهد داشت که با تیم Blue associate شده و نتیجه `10` خواهد بود. متد `get` `Option<&V>` برمی‌گرداند؛ اگر مقداری برای آن کلید در hash map نباشد، `get` `None` برمی‌گرداند. این برنامه `Option` را با فراخوانی `copied` برای گرفتن `Option<i32>` به جای `Option<&i32>` و سپس `unwrap_or` برای تنظیم `score` به صفر اگر `scores` ورودی برای کلید نداشته باشد مدیریت می‌کند.

می‌توانیم روی هر جفت key-value در hash map به شیوه‌ای مشابه با vectorها، با استفاده از حلقهٔ `for` پیمایش کنیم:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-03-iterate-over-hashmap/src/main.rs:here}}
```

این کد هر جفت را به ترتیب arbitrary چاپ می‌کند:

```text
Yellow: 50
Blue: 10
```

<!-- Old headings. Do not remove or links may break. -->

<a id="hash-maps-and-ownership"></a>

<span id="managing-ownership-in-hash-maps"></span>
### مدیریت مالکیت در hash mapها

برای انواعی که trait `Copy` را پیاده‌سازی می‌کنند، مانند `i32`، مقادیر به hash map copy می‌شوند. برای مقادیر owned مانند `String`، مقادیر moved خواهند شد و hash map مالک آن مقادیر می‌شود، همان‌طور که در list 8-22 نشان داده شده.

<Listing number="8-22" caption="نشان دادن اینکه کلیدها و مقادیر پس از insert شدن مالک آن‌ها hash map است">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-22/src/main.rs:here}}
```

</Listing>

ما پس از moved شدن آن‌ها به hash map با فراخوانی `insert` نمی‌توانیم از متغیرهای `field_name` و `field_value` استفاده کنیم.

اگر referenceهایی به مقادیر را در hash map insert کنیم، مقادیر به hash map moved نمی‌شوند. مقادیری که referenceها به آن‌ها اشاره می‌کنند باید حداقل به اندازهٔ معتبر بودن hash map معتبر باشند. دربارهٔ این مسائل در [«اعتبارسنجی referenceها با lifetimeها»][validating-references-with-lifetimes]<!-- ignore --> در فصل ۱۰ بیشتر صحبت خواهیم کرد.

<span id="updating-a-hash-map"></span>
### به‌روزرسانی یک hash map

اگرچه تعداد جفت‌های key-value قابل رشد است، هر کلید unique تنها می‌تواند یک مقدار در یک زمان associate شده داشته باشد (اما نه vice versa: برای مثال، هم تیم Blue و هم تیم Yellow می‌توانند مقدار `10` را در hash map `scores` ذخیره کنند).

وقتی می‌خواهید دادهٔ hash map را تغییر دهید، باید تصمیم بگیرید چگونه caseای را که کلیدی از قبل مقداری assign شده دارد مدیریت کنید. می‌توانید مقدار قدیمی را با مقدار جدید جایگزین کنید، کاملاً مقدار قدیمی را نادیده بگیرید. می‌توانید مقدار قدیمی را نگه‌دارید و مقدار جدید را نادیده بگیرید، تنها اگر کلید از قبل مقداری _نداشته باشد_ مقدار جدید را اضافه کنید. یا می‌توانید مقدار قدیمی و مقدار جدید را ترکیب کنید. بیایید نگاه کنیم چگونه هر یک را انجام دهیم!

<span id="overwriting-a-value"></span>
#### بازنویسی یک مقدار

اگر کلید و مقداری را در hash map insert کنیم و سپس همان کلید را با مقدار متفاوتی insert کنیم، مقدار associate‌شده با آن کلید جایگزین می‌شود. حتی اگر کد list 8-23 دو بار `insert` را فراخوانی کند، hash map تنها یک جفت key-value خواهد داشت زیرا ما مقدار کلید تیم Blue را هر دو بار insert می‌کنیم.

<Listing number="8-23" caption="جایگزینی مقدار ذخیره‌شده با کلید خاص">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-23/src/main.rs:here}}
```

</Listing>

این کد `{"Blue": 25}` را چاپ می‌کند. مقدار اصلی `10` بازنویسی شده است.

<!-- Old headings. Do not remove or links may break. -->

<a id="only-inserting-a-value-if-the-key-has-no-value"></a>

<span id="adding-a-key-and-value-only-if-a-key-isnt-present"></span>
#### افزودن کلید و مقدار تنها اگر کلید حضور نداشته باشد

رایج است که بررسی کنیم آیا کلید خاصی از قبل در hash map با مقدار وجود دارد و سپس actionهای زیر را انجام دهیم: اگر کلید از قبل در hash map وجود داشته باشد، مقدار موجود باید همان‌طور که هست بماند؛ اگر کلید وجود نداشته باشد، آن را insert کنید و مقداری برای آن.

Hash mapها API خاصی برای این به نام `entry` دارند که کلیدی را که می‌خواهید بررسی کنید به‌عنوان پارامتر می‌گیرد. مقدار برگشتی متد `entry` enumی به نام `Entry` است که مقداری را نمایندگی می‌کند که ممکن است وجود داشته باشد یا نه. فرض کنید می‌خواهیم بررسی کنیم آیا کلید تیم Yellow مقداری associate شده دارد. اگر ندارد، می‌خواهیم مقدار `50` را insert کنیم و همین برای تیم Blue. با استفاده از API `entry`، کد به شکل list 8-24 است.

<Listing number="8-24" caption="استفاده از متد `entry` برای insert تنها اگر کلید از قبل مقداری نداشته باشد">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-24/src/main.rs:here}}
```

</Listing>

متد `or_insert` روی `Entry` تعریف شده تا reference mutable به مقدار کلید متناظر `Entry` را اگر آن کلید وجود داشته باشد برگرداند و اگر نه، پارامتر را به‌عنوان مقدار جدید برای این کلید insert کند و reference mutable به مقدار جدید را برگرداند. این تکنیک بسیار تمیزتر از نوشتن منطق خودمان است و علاوه بر این، با borrow checker بهتر کار می‌کند.

اجرای کد list 8-24 `{"Yellow": 50, "Blue": 10}` را چاپ می‌کند. اولین فراخوانی `entry` کلید تیم Yellow را با مقدار `50` insert می‌کند زیرا تیم Yellow از قبل مقداری نداشت. دومین فراخوانی `entry` hash map را تغییر نمی‌دهد، زیرا تیم Blue از قبل مقدار `10` را داشت.

<span id="updating-a-value-based-on-the-old-value"></span>
#### به‌روزرسانی مقدار بر اساس مقدار قدیمی

use case رایج دیگر hash mapها جستجوی مقدار کلید و سپس به‌روزرسانی آن بر اساس مقدار قدیمی است. برای مثال، list 8-25 کدی نشان می‌دهد که تعداد دفعات ظاهر شدن هر واژه را در متنی می‌شمارد. ما از hash map با واژه‌ها به‌عنوان کلیدها استفاده می‌کنیم و مقدار را increment می‌کنیم تا تعداد دفعات دیدن آن واژه را ردیابی کنیم. اگر اولین باری است که واژه‌ای را می‌بینیم، ابتدا مقدار `0` را insert می‌کنیم.

<Listing number="8-25" caption="شمارش تکرار واژه‌ها با استفاده از hash map که واژه‌ها و شمارش‌ها را ذخیره می‌کند">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-25/src/main.rs:here}}
```

</Listing>

این کد `{"world": 2, "hello": 1, "wonderful": 1}` را چاپ می‌کند. ممکن است همان جفت‌های key-value را به ترتیب متفاوتی چاپ شده ببینید: به یاد داشته باشید از [«دسترسی به مقادیر در hash map»][access]<!-- ignore --> که پیمایش روی hash map به ترتیب arbitrary رخ می‌دهد.

متد `split_whitespace` ایتریتوری روی subsliceها برمی‌گرداند که با whitespace از مقدار در `text` جدا شده‌اند. متد `or_insert` reference mutable (`&mut V`) به مقدار کلید مشخص‌شده برمی‌گرداند. در اینجا، آن reference mutable را در متغیر `count` ذخیره می‌کنیم، بنابراین برای assign کردن به آن مقدار، ابتدا باید `count` را با استفاده از asterisk (`*`) dereference کنیم. reference mutable در پایان حلقهٔ `for` از scope خارج می‌شود، بنابراین تمام این تغییرات امن و مجاز توسط قواعد قرض‌گیری هستند.

<span id="hashing-functions"></span>
### توابع hashing

به‌طور پیش‌فرض، `HashMap` از تابع hashing به نام _SipHash_ استفاده می‌کند که می‌تواند مقاومت در برابر حملات denial-of-service (DoS) شامل hash tableها[^siphash]<!-- ignore --> فراهم کند. این سریع‌ترین الگوریتم hashing موجود نیست، اما trade-off برای امنیت بهتر که با افت عملکرد همراه است ارزشش را دارد. اگر کد خود را profile کنید و بیابید تابع hashing پیش‌فرض برای اهداف شما خیلی کند است، می‌توانید به تابع دیگری سوییچ کنید با مشخص کردن hasher متفاوت. یک _hasher_ نوعی است که trait `BuildHasher` را پیاده‌سازی می‌کند. دربارهٔ traitها و نحوهٔ پیاده‌سازی آن‌ها در [فصل ۱۰][traits]<!-- ignore --> صحبت خواهیم کرد. لزوماً نیاز نیست hasher خود را از scratch پیاده‌سازی کنید؛ [crates.io](https://crates.io/)<!-- ignore --> کتابخانه‌هایی دارد که توسط دیگر کاربران راست به اشتراک گذاشته شده‌اند و hasherهایی فراهم می‌کنند که بسیاری از الگوریتم‌های hashing رایج را پیاده‌سازی می‌کنند.

[^siphash]: [https://en.wikipedia.org/wiki/SipHash](https://en.wikipedia.org/wiki/SipHash)

<span id="summary"></span>
## خلاصه

Vectorها، stringها و hash mapها مقدار زیادی از عملکرد ضروری در برنامه‌ها را فراهم می‌کنند وقتی نیاز دارید داده را ذخیره، دسترسی و تغییر دهید. در اینجا چند تمرین هستند که اکنون باید بتوانید حل کنید:

1. با داشتن فهرستی از integerها، با استفاده از vector median (وقتی مرتب شده، مقدار در موقعیت میانی) و mode (مقداری که بیشترین تکرار را دارد؛ hash map اینجا مفید خواهد بود) فهرست را برگردانید.
1. stringها را به Pig Latin تبدیل کنید. اولین صامت هر واژه به انتهای واژه منتقل می‌شود و _ay_ اضافه می‌شود، بنابراین _first_ به _irst-fay_ تبدیل می‌شود. واژه‌هایی که با صدا (vowel) شروع می‌شوند به جای آن _hay_ به انتها اضافه می‌کنند (_apple_ به _apple-hay_ تبدیل می‌شود). جزئیات دربارهٔ UTF-8 encoding را به یاد داشته باشید!
1. با استفاده از hash map و vectorها، رابط متنی‌ای ایجاد کنید که به کاربر امکان دهد نام کارمندان را به یک department در یک شرکت اضافه کند؛ برای مثال، “Add Sally to Engineering” یا “Add Amir to Sales.” سپس، به کاربر امکان دهید فهرستی از همهٔ افراد در یک department یا همهٔ افراد در شرکت به ترتیب department، مرتب‌شده به ترتیب الفبایی بازیابی کند.

مستندات API کتابخانهٔ استاندارد متدهایی را که vectorها، stringها و hash mapها دارند توضیح می‌دهد که برای این تمرین‌ها مفید خواهند بود!

ما در حال ورود به برنامه‌های پیچیده‌تری هستیم که در آن‌ها عملیات می‌توانند شکست بخورند، بنابراین زمان مناسبی برای بحث دربارهٔ مدیریت خطا است. آن را بعد انجام خواهیم داد!

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[access]: #accessing-values-in-a-hash-map
[traits]: ch10-02-traits.html
