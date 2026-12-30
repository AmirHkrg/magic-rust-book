<!-- Old headings. Do not remove or links may break. -->

<a id="using-message-passing-to-transfer-data-between-threads"></a>

<span id="transfer-data-between-threads-with-message-passing"></span>
## انتقال داده بین threadها با ارسال پیام

یکی از رویکردهای روزافزون برای تضمین همزمانی ایمن، ارسال پیام (message passing) است، که در آن threadها یا actorها با فرستادن پیام‌هایی که حاوی داده هستند با هم ارتباط برقرار می‌کنند. این ایده را می‌توان در شعاری از [مستندات زبان Go](https://golang.org/doc/effective_go.html#concurrency) دید:
«با اشتراک‌گذاری حافظه ارتباط برقرار نکنید؛ بلکه با ارتباط، حافظه را به اشتراک بگذارید.»

برای دستیابی به همزمانی مبتنی بر ارسال پیام، کتابخانهٔ استاندارد راست پیاده‌سازی channelها را فراهم می‌کند. یک _channel_ مفهومی کلی در برنامه‌نویسی است که داده از یک thread به thread دیگر فرستاده می‌شود.

می‌توانید یک channel در برنامه‌نویسی را مانند یک مسیر آب جهت‌دار، مانند جوی یا رودخانه، تصور کنید. اگر چیزی مانند یک اردک لاستیکی را در رودخانه بیندازید، آن به سمت پایین‌دست تا انتهای مسیر آب حرکت خواهد کرد.

یک channel دو نیمه دارد: یک transmitter و یک receiver. نیمهٔ transmitter بالادستی است که اردک لاستیکی را در رودخانه می‌اندازید، و نیمهٔ receiver جایی است که اردک لاستیکی در پایین‌دست به آن می‌رسد. یک بخش از کد شما متدهای transmitter را با داده‌ای که می‌خواهید بفرستید فرامی‌خواند، و بخش دیگر انتهای receiver را برای پیام‌های رسیده بررسی می‌کند. یک channel وقتی _بسته_ (closed) محسوب می‌شود که یا transmitter یا receiver آن drop شده باشد.

در اینجا، به برنامه‌ای خواهیم رسید که یک thread مقادیر را تولید می‌کند و آن‌ها را از طریق یک channel می‌فرستد، و thread دیگری مقادیر را دریافت کرده و چاپ می‌کند. ما مقادیر ساده را بین threadها با استفاده از یک channel ارسال خواهیم کرد تا این ویژگی را نشان دهیم. هنگامی که با این تکنیک آشنا شدید، می‌توانید از channelها برای هر threadی که نیاز به ارتباط با thread دیگر دارد استفاده کنید، مانند یک سیستم گفتگو (chat) یا سیستمی که در آن threadهای بسیاری بخش‌هایی از یک محاسبه را انجام می‌دهند و بخش‌ها را به یک thread می‌فرستند که نتایج را جمع‌آوری می‌کند.

ابتدا، در Listing 16-6، یک channel می‌سازیم اما کاری با آن انجام نمی‌دهیم. توجه داشته باشید که این کد هنوز کامپایل نمی‌شود، زیرا راست نمی‌تواند بگوید چه نوع مقادیری را می‌خواهیم از طریق channel بفرستیم.

<Listing number="16-6" file-name="src/main.rs" caption="ساخت یک channel و اختصاص دو نیمهٔ آن به `tx` و `rx`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-06/src/main.rs}}
```

</Listing>

یک channel جدید با استفاده از تابع `mpsc::channel` می‌سازیم؛ `mpsc` مخفف _multiple producer, single consumer_ است. به‌طور خلاصه، شیوه‌ای که کتابخانهٔ استاندارد راست channelها را پیاده‌سازی می‌کند به این معنی است که یک channel می‌تواند چندین _انتهای ارسال_ (sending end) داشته باشد که مقادیر تولید می‌کنند، اما تنها یک _انتهای دریافت_ (receiving end) که آن مقادیر را مصرف می‌کند. تصور کنید چندین جریان با هم در یک رودخانهٔ بزرگ جمع می‌شوند: هر چیزی که از هر یک از جریان‌ها فرستاده شود در نهایت در یک رودخانه در انتها قرار می‌گیرد. فعلاً با یک تولیدکننده شروع می‌کنیم، اما وقتی این مثال را به کار انداختیم تولیدکنندگان متعددی اضافه خواهیم کرد.

تابع `mpsc::channel` یک tuple برمی‌گرداند که عنصر اول آن انتهای ارسال—transmitter—و عنصر دوم آن انتهای دریافت—receiver—است. اختصارات `tx` و `rx` به‌طور سنتی در بسیاری از حوزه‌ها به‌ترتیب برای _transmitter_ و _receiver_ استفاده می‌شوند، پس ما متغیرهایمان را به همین نام‌ها می‌گذاریم تا هر انتها را نشان دهیم. ما از یک دستور `let` با یک pattern استفاده می‌کنیم که tuple را تجزیه می‌کند (destructure); استفاده از patternها در دستورهای `let` و تجزیه را در فصل ۱۹ بحث خواهیم کرد. فعلاً بدانید که استفاده از دستور `let` به این شکل رویکردی راحت برای استخراج بخش‌های tuple برگردانده‌شده توسط `mpsc::channel` است.

بیایید انتهای ارسال را به یک thread spawn‌شده منتقل کنیم و آن را واداریم یک رشته بفرستد تا thread spawn‌شده با thread اصلی ارتباط برقرار کند، همان‌طور که در Listing 16-7 نشان داده شده. این مانند انداختن یک اردک لاستیکی در رودخانه در بالادست یا فرستادن یک پیام گفتگو از یک thread به thread دیگر است.

<Listing number="16-7" file-name="src/main.rs" caption='انتقال `tx` به یک thread spawn‌شده و فرستادن `"hi"`'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-07/src/main.rs}}
```

</Listing>

باز هم از `thread::spawn` برای ساخت thread جدید استفاده می‌کنیم و سپس از `move` برای منتقل کردن `tx` به closure استفاده می‌کنیم تا thread spawn‌شده صاحب `tx` شود. thread spawn‌شده برای اینکه بتواند پیام‌ها را از طریق channel بفرستد باید صاحب transmitter باشد.

transmitter متدی به نام `send` دارد که مقداری را که می‌خواهیم بفرستیم می‌پذیرد. متد `send` یک نوع `Result<T, E>` برمی‌گرداند، بنابراین اگر receiver پیش‌تر drop شده باشد و جایی برای فرستادن مقدار وجود نداشته باشد، عملیات ارسال خطا برمی‌گرداند. در این مثال ما برای panic کردن در صورت خطا `unwrap` را فرامی‌خوانیم. اما در یک برنامهٔ واقعی باید آن را به‌درستی مدیریت کنیم: برای مرور راهبردهای مدیریت صحیح خطا به فصل ۹ برگردید.

در Listing 16-8، مقدار را از receiver در thread اصلی می‌گیریم. این مانند بیرون آوردن اردک لاستیکی از آب در انتهای رودخانه یا دریافت یک پیام گفتگو است.

<Listing number="16-8" file-name="src/main.rs" caption='دریافت مقدار `"hi"` در thread اصلی و چاپ آن'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-08/src/main.rs}}
```

</Listing>

receiver دو متد مفید دارد: `recv` و `try_recv`. ما از `recv` استفاده می‌کنیم که مخفف _receive_ است، و اجرای thread اصلی را block می‌کند و منتظر می‌ماند تا مقداری از طریق channel فرستاده شود. وقتی مقداری فرستاده شد، `recv` آن را در یک `Result<T, E>` برمی‌گرداند. وقتی transmitter بسته شود، `recv` یک خطا برمی‌گرداند تا نشان دهد دیگر مقداری نخواهد آمد.

متد `try_recv` block نمی‌کند، بلکه بلافاصله یک `Result<T, E>` برمی‌گرداند: یک مقدار `Ok` حاوی پیام اگر پیامی موجود باشد، و یک مقدار `Err` اگر در این لحظه پیامی موجود نباشد. استفاده از `try_recv` وقتی مفید است که این thread کار دیگری هم برای انجام دادن در حین انتظار برای پیام‌ها داشته باشد: می‌توانیم یک حلقه بنویسیم که هر از گاهی `try_recv` را فرامی‌خواند، اگر پیامی موجود بود آن را مدیریت می‌کند، و در غیر این صورت مدت کوتاهی کار دیگری انجام می‌دهد و سپس دوباره بررسی می‌کند.

ما در این مثال برای سادگی از `recv` استفاده کرده‌ایم؛ ما کار دیگری برای thread اصلی نداریم جز انتظار برای پیام‌ها، بنابراین block کردن thread اصلی مناسب است.

وقتی کد در Listing 16-8 را اجرا کنیم، مقدار چاپ‌شده از thread اصلی را خواهیم دید:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
```

عالی!

<!-- Old headings. Do not remove or links may break. -->

<a id="channels-and-ownership-transference"></a>

<span id="transferring-ownership-through-channels"></span>
### انتقال مالکیت از طریق channelها

قواعد مالکیت نقش حیاتی در ارسال پیام ایفا می‌کنند، زیرا به شما کمک می‌کنند کد ایمن و همزمان بنویسید. جلوگیری از خطاها در برنامه‌نویسی همزمان، مزیت فکر کردن به مالکیت در سراسر برنامه‌های راست شماست. بیایید آزمایشی انجام دهیم تا نشان دهیم channelها و مالکیت چگونه با هم کار می‌کنند تا از مشکلات جلوگیری کنند: تلاش خواهیم کرد از مقدار `val` در thread spawn‌شده _پس از_ اینکه آن را از طریق channel فرستادیم استفاده کنیم. کد در Listing 16-9 را کامپایل کنید تا ببینید چرا این کد مجاز نیست.

<Listing number="16-9" file-name="src/main.rs" caption="تلاش برای استفاده از `val` پس از فرستادنش از طریق channel">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-09/src/main.rs}}
```

</Listing>

در اینجا، تلاش می‌کنیم `val` را پس از فرستادنش از طریق `tx.send` چاپ کنیم. اجازه دادن به این کار ایدهٔ بدی خواهد بود: وقتی مقدار به thread دیگر فرستاده شده، آن thread می‌تواند آن را پیش از اینکه ما بار دیگر تلاش کنیم از مقدار استفاده کنیم تغییر دهد یا drop کند. به‌طور بالقوه، تغییرات thread دیگر می‌تواند به دلیل دادهٔ ناسازگار یا ناموجود باعث خطا یا نتایج غیرمنتظره شود. با این حال، راست اگر تلاش کنیم کد در Listing 16-9 را کامپایل کنیم به ما خطا می‌دهد:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-09/output.txt}}
```

اشتباه همزمانی ما باعث یک خطای زمان کامپایل شده است. تابع `send` مالکیت پارامتر خود را می‌گیرد، و وقتی مقدار move می‌شود receiver مالکیت آن را می‌گیرد. این ما را از استفادهٔ تصادفی از مقدار پس از فرستادنش بازمی‌دارد؛ سیستم مالکیت بررسی می‌کند که همه‌چیز درست است.

<!-- Old headings. Do not remove or links may break. -->

<a id="sending-multiple-values-and-seeing-the-receiver-waiting"></a>

<span id="sending-multiple-values"></span>
### ارسال چندین مقدار

کد در Listing 16-8 کامپایل و اجرا شد، اما به‌وضوح نشان نداد که دو thread جداگانه از طریق channel با هم صحبت می‌کنند.

در Listing 16-10، تغییراتی انجام داده‌ایم که ثابت می‌کند کد در Listing 16-8 به‌طور همزمان اجرا می‌شود: thread spawn‌شده اکنون چندین پیام خواهد فرستاد و بین هر پیام یک ثانیه مکث می‌کند.

<Listing number="16-10" file-name="src/main.rs" caption="فرستادن چندین پیام و مکث بین هر کدام">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-10/src/main.rs}}
```

</Listing>

این بار، thread spawn‌شده یک vector از رشته‌ها دارد که می‌خواهیم به thread اصلی بفرستیم. ما روی آن‌ها iterate می‌کنیم، هر کدام را جداگانه می‌فرستیم، و بین هر کدام با فراخوانی تابع `thread::sleep` با یک مقدار `Duration` یک‌ثانیه‌ای مکث می‌کنیم.

در thread اصلی، دیگر متد `recv` را به‌طور صریح فرامی‌خوانیم: به‌جای آن، `rx` را به‌عنوان یک iterator در نظر می‌گیریم. برای هر مقدار دریافت‌شده آن را چاپ می‌کنیم. وقتی channel بسته شود، iteration پایان می‌یابد.

وقتی کد در Listing 16-10 را اجرا کنید، باید خروجی زیر را با یک مکث یک‌ثانیه‌ای بین هر خط ببینید:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: from
Got: the
Got: thread
```

از آنجا که ما هیچ کدی که در حلقهٔ `for` در thread اصلی مکث یا تأخیر ایجاد کند نداریم، می‌توانیم بگوییم thread اصلی در انتظار دریافت مقادیر از thread spawn‌شده است.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-multiple-producers-by-cloning-the-transmitter"></a>

<span id="creating-multiple-producers"></span>
### ایجاد چندین تولیدکننده

پیش‌تر گفتیم `mpsc` مخفف _multiple producer, single consumer_ است. بیایید از `mpsc` استفاده کنیم و کد در Listing 16-10 را گسترش دهیم تا چندین thread بسازیم که همگی مقادیر را به یک receiver می‌فرستند. می‌توانیم این کار را با clone کردن transmitter انجام دهیم، همان‌طور که در Listing 16-11 نشان داده شده.

<Listing number="16-11" file-name="src/main.rs" caption="فرستادن چندین پیام از چندین تولیدکننده">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-11/src/main.rs:here}}
```

</Listing>

این بار، پیش از ساخت اولین thread spawn‌شده، `clone` را روی transmitter فرامی‌خوانیم. این به ما یک transmitter جدید می‌دهد که می‌توانیم به اولین thread spawn‌شده بدهیم. transmitter اصلی را به دومین thread spawn‌شده می‌دهیم. این به ما دو thread می‌دهد که هر کدام پیام‌های متفاوتی را به یک receiver می‌فرستند.

وقتی کد را اجرا کنید، خروجی شما باید شبیه به این باشد:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you
```

ممکن است مقادیر را به ترتیب دیگری ببینید، بسته به سیستم شما. این همان چیزی است که همزمانی را هم جالب و هم دشوار می‌کند. اگر با `thread::sleep` آزمایش کنید و مقادیر مختلفی را در threadهای مختلف به آن بدهید، هر اجرا نامعین‌تر خواهد بود و هر بار خروجی متفاوتی تولید می‌کند.

اکنون که دیدیم channelها چگونه کار می‌کنند، بیایید به روش دیگری از همزمانی نگاه کنیم.
