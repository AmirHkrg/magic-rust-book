<!-- Old headings. Do not remove or links may break. -->

<a id="streams"></a>

<span id="streams-futures-in-sequence"></span>
## Streams: Futures in Sequence

یادآوری کنیم که چگونه پیشتر در این فصل در بخش
[«Message Passing»][17-02-messages]<!-- ignore --> از receiver کانال async خود
استفاده کردیم. متد async `recv` دنباله‌ای از itemها را در طول زمان تولید
می‌کند. این نمونه‌ای از یک pattern بسیار کلی‌تر به نام _stream_ است. بسیاری از
مفاهیم به‌طور طبیعی به‌صورت stream نمایش داده می‌شوند: itemهایی که در یک queue
در دسترس قرار می‌گیرند، chunkهای داده‌ای که به‌صورت تدریجی از filesystem وقتی
data set کامل برای حافظهٔ رایانه بسیار بزرگ است کشیده می‌شوند، یا داده‌ای که
در طول زمان از شبکه می‌رسد. از آنجا که streamها future هستند، می‌توانیم آن‌ها
را با هر نوع future دیگری استفاده کنیم و به شیوه‌های جالبی ترکیب‌شان کنیم.
برای مثال، می‌توانیم رویدادها را batch کنیم تا از فراخوانی بسیار زیاد شبکه
جلوگیری شود، روی دنباله‌های عملیات طولانی timeout بگذاریم، یا رویدادهای رابط
کاربری را throttle کنیم تا کار اضافی انجام نشود.

ما یک دنبالهٔ item را در فصل ۱۳ دیدیم، وقتی trait Iterator را در بخش
[«The Iterator Trait and the `next` Method»][iterator-trait]<!--
ignore --> بررسی کردیم، اما دو تفاوت میان iteratorها و receiver کانال async وجود
دارد. تفاوت اول زمان است: iteratorها همزمان (synchronous) هستند، در حالی که
receiver کانال ناهمگام (asynchronous) است. تفاوت دوم API است. وقتی مستقیماً با
`Iterator` کار می‌کنیم، متد همزمان `next` آن را فراخوانی می‌کنیم. با stream
`trpl::Receiver` به‌ویژه، در عوض متد async `recv` را فراخوانی کردیم. در غیر
این صورت، این APIها بسیار مشابه به نظر می‌رسند و این شباهت تصادفی نیست. یک
stream مانند یک iterator ناهمگام است. گرچه `trpl::Receiver` به‌طور خاص منتظر
دریافت پیام می‌ماند، API عمومی stream بسیار گسترده‌تر است: next item را به
همان روشی که `Iterator` انجام می‌دهد فراهم می‌کند، اما به‌صورت ناهمگام.

شباهت میان iteratorها و streamها در راست به این معناست که در واقع می‌توانیم
یک stream از هر iterator ایجاد کنیم. همان‌طور که با یک iterator، می‌توانیم با
یک stream با فراخوانی متد `next` آن و سپس await کردن خروجی کار کنیم، همان‌طور
که در Listing 17-21 آمده است، که هنوز compile نخواهد شد.

<Listing number="17-21" caption="ایجاد یک stream از یک iterator و چاپ مقادیر آن" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-21/src/main.rs:stream}}
```

</Listing>

با یک آرایهٔ از اعداد شروع می‌کنیم، آن را به یک iterator تبدیل می‌کنیم و سپس
`map` را روی آن فراخوانی می‌کنیم تا همهٔ مقادیر را دو برابر کنیم. سپس
iterator را با استفاده از تابع `trpl::stream_from_iter` به یک stream تبدیل
می‌کنیم. بعد، روی itemهای stream به‌صورتی که می‌رسند با یک `while let` loop
حلقه می‌زنیم.

متأسفانه، وقتی سعی می‌کنیم کد را اجرا کنیم، compile نمی‌شود و در عوض گزارش
می‌دهد که هیچ متد `next`ای در دسترس نیست:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-21
cargo build
copy only the error output
-->

```text
error[E0599]: no method named `next` found for struct `tokio_stream::iter::Iter` in the current scope
  --> src/main.rs:10:40
   |
10 |         while let Some(value) = stream.next().await {
   |                                        ^^^^
   |
   = help: items from traits can only be used if the trait is in scope
help: the following traits which provide `next` are implemented but not in scope; perhaps you want to import one of them
   |
1  + use crate::trpl::StreamExt;
   |
1  + use futures_util::stream::stream::StreamExt;
   |
1  + use std::iter::Iterator;
   |
1  + use std::str::pattern::Searcher;
   |
help: there is a method `try_next` with a similar name
   |
10 |         while let Some(value) = stream.try_next().await {
   |                                        ~~~~~~~~
```

همان‌طور که این خروجی توضیح می‌دهد، دلیل خطای کامپایلر این است که باید trait
درست را در scope داشته باشیم تا بتوانیم از متد `next` استفاده کنیم. با توجه به
بحث ما تاکنون، ممکن است به‌طور منطقی انتظار داشته باشید آن trait `Stream`
باشد، اما در واقع `StreamExt` است. کوتاه‌شدهٔ _extension_، `Ext` patternی
رایج در جامعهٔ راست برای گسترش یک trait با trait دیگر است.

trait `Stream` یک interface سطح پایین تعریف می‌کند که به‌طور مؤثر traitهای
`Iterator` و `Future` را ترکیب می‌کند. `StreamExt` مجموعهٔ APIهای سطح بالاتری
را روی `Stream` فراهم می‌کند، از جمله متد `next` و همچنین دیگر utility methodهای
مشابه آن‌هایی که trait `Iterator` فراهم می‌کند. `Stream` و `StreamExt` هنوز
بخشی از کتابخانهٔ استاندارد راست نیستند، اما بیشتر crateهای اکوسیستم از
تعریف‌های مشابهی استفاده می‌کنند.

رفع خطای کامپایلر اضافه کردن یک `use` statement برای `trpl::StreamExt` است،
همان‌طور که در Listing 17-22.

<Listing number="17-22" caption="استفادهٔ موفق از یک iterator به‌عنوان پایهٔ یک stream" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-22/src/main.rs:all}}
```

</Listing>

با کنار هم قرار دادن همهٔ این قطعات، این کد طوری که می‌خواهیم کار می‌کند! به
علاوه، حالا که `StreamExt` در scope است، می‌توانیم از همهٔ utility methodهای
آن استفاده کنیم، دقیقاً مانند iteratorها.

[17-02-messages]: ch17-02-concurrency-with-async.html#message-passing
[iterator-trait]: ch13-02-iterators.html#the-iterator-trait-and-the-next-method
