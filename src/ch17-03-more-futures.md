<!-- Old headings. Do not remove or links may break. -->

<a id="yielding"></a>

<span id="yielding-control-to-the-runtime"></span>
### واگذاری کنترل به runtime

یادآوری از بخش [«اولین برنامهٔ Async ما»][async-program]<!-- ignore --> که در هر await point،
راست به runtime شانس می‌دهد task را pause کند و اگر فیوچری که await می‌شود آماده
نباشد به دیگری سوییچ کند. عکس این هم صادق است: راست فقط بلوک‌های async را
pause می‌کند و کنترل را به runtime در یک await point برمی‌گرداند. هر چیز بین
await pointها sync است.

یعنی اگر در یک بلوک async کار زیادی بدون await point انجام دهید، آن فیوچر
پیشرفت هر فیوچر دیگری را block می‌کند. گاهی این را _starving_ کردن فیوچرها
می‌نامند. در برخی موارد، ممکن است چندان مهم نباشد. اما اگر کار گران یا
long-running انجام می‌دهید، یا فیوچری دارید که بی‌نهایت کار خاصی را ادامه
می‌دهد، باید فکر کنید کنترل را چه وقت و کجا به runtime برگردانید.

بیایید یک عملیات long-running را شبیه‌سازی کنیم تا مشکل starvation را نشان
دهیم، سپس بررسی کنیم چگونه آن را حل کنیم. Listing 17-14 تابع `slow` را معرفی
می‌کند.

<Listing number="17-14" caption="استفاده از `thread::sleep` برای شبیه‌سازی عملیات‌های کند" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-14/src/main.rs:slow}}
```

</Listing>

این کد از `std::thread::sleep` به‌جای `trpl::sleep` استفاده می‌کند تا فراخوانی
`slow` thread جاری را برای تعدادی میلی‌ثانیه block کند. می‌توانیم از `slow` به‌عنوان
جایگزین عملیات‌های واقعی که هم long-running و هم blocking هستند استفاده کنیم.

در Listing 17-15، از `slow` برای شبیه‌سازی انجام این نوع کار CPU-bound در یک
جفت فیوچر استفاده می‌کنیم.

<Listing number="17-15" caption="فراخوانی تابع `slow` برای شبیه‌سازی عملیات‌های کند" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-15/src/main.rs:slow-futures}}
```

</Listing>

هر فیوچر کنترل را به runtime فقط _پس از_ انجام bunchی از عملیات کند
برمی‌گرداند. اگر این کد را اجرا کنید، این خروجی را خواهید دید:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-15/
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'a' ran for 10ms
'a' ran for 20ms
'b' started.
'b' ran for 75ms
'b' ran for 10ms
'b' ran for 15ms
'b' ran for 350ms
'a' finished.
```

همان‌طور که در Listing 17-5 که از `trpl::select` برای مسابقهٔ فیوچرهای fetch
کردن دو URL استفاده کردیم، `select` همچنان به محض اینکه `a` تمام می‌شود به پایان
می‌رسد. هیچ interleaving بین فراخوانی‌های `slow` در دو فیوچر وجود ندارد.
فیوچر `a` همهٔ کار خود را تا فراخوانی `trpl::sleep` await شده انجام می‌دهد،
سپس فیوچر `b` همهٔ کار خود را تا await شدن `trpl::sleep` خود انجام می‌دهد، و
در نهایت فیوچر `a` تکمیل می‌شود. برای اینکه هر دو فیوچر بتوانند بین taskهای
کند خود پیشرفت کنند، به await pointها نیاز داریم تا کنترل را به runtime
برگردانیم. یعنی به چیزی نیاز داریم که بتوانیم await کنیم!

می‌توانیم این واگذاری (handoff) را در Listing 17-15 هم ببینیم: اگر `trpl::sleep`
انتهای فیوچر `a` را حذف می‌کردیم، بدون اینکه فیوچر `b` _اصلاً_ اجرا شود تکمیل
می‌شد. بیایید `trpl::sleep` را به‌عنوان نقطهٔ شروع برای اجازه دادن به
عملیات‌ها برای واگذاری پیشرفت استفاده کنیم، همان‌طور که در Listing
17-16 نشان داده شده است.

<Listing number="17-16" caption="استفاده از `trpl::sleep` برای اجازه دادن به عملیات‌ها برای واگذاری پیشرفت" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-16/src/main.rs:here}}
```

</Listing>

ما فراخوانی‌های `trpl::sleep` با await pointها را بین هر فراخوانی `slow` اضافه
کرده‌ایم. اکنون کار دو فیوچر interleaved است:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-16
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'b' started.
'b' ran for 75ms
'a' ran for 10ms
'b' ran for 10ms
'a' ran for 20ms
'b' ran for 15ms
'a' finished.
```

فیوچر `a` هنوز کمی پیش از واگذاری کنترل به `b` اجرا می‌شود، زیرا پیش از هر
فراخوانی `trpl::sleep` `slow` را فراخوانی می‌کند، اما پس از آن فیوچرها هر بار
که یکی از آن‌ها به await point می‌رسد swap می‌شوند. در این مورد، این را پس از
هر فراخوانی `slow` انجام داده‌ایم، اما می‌توانیم کار را به هر شکلی که برای ما معنادارتر است break up کنیم.

با این حال ما واقعاً نمی‌خواهیم اینجا _sleep_ کنیم: می‌خواهیم تا جایی که
می‌توانیم سریع پیشرفت کنیم. فقط باید کنترل را به runtime برگردانیم. می‌توانیم
این کار را مستقیماً با تابع `trpl::yield_now` انجام دهیم. در Listing 17-17،
همهٔ آن فراخوانی‌های `trpl::sleep` را با `trpl::yield_now` جایگزین می‌کنیم.

<Listing number="17-17" caption="استفاده از `yield_now` برای اجازه دادن به عملیات‌ها برای واگذاری پیشرفت" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-17/src/main.rs:yields}}
```

</Listing>

این کد هم دربارهٔ intent واقعی واضح‌تر است و هم می‌تواند به‌طور قابل‌توجهی
سریع‌تر از استفاده از `sleep` باشد، زیرا timerهایی مانند timer مورد استفاده
توسط `sleep` اغلب محدودیت‌هایی روی granularity خود دارند. نسخهٔ `sleep` که ما
استفاده می‌کنیم، برای مثال، همیشه حداقل یک میلی‌ثانیه sleep می‌کند، حتی اگر
`Duration` یک نانوثانیه به آن پاس دهیم. دوباره، کامپیوترهای مدرن _سریع_ هستند:
می‌توانند در یک میلی‌ثانیه کار زیادی انجام دهند!

این یعنی async حتی برای taskهای compute-bound هم می‌تواند مفید باشد، بسته به
اینکه برنامهٔ شما چه کار دیگری انجام می‌دهد، زیرا یک ابزار مفید برای ساخت
ساختار روابط بین بخش‌های مختلف برنامه فراهم می‌کند (اما با هزینهٔ overhead
ماشین حالت async). این یک شکل از _cooperative multitasking_ است، که در آن هر
فیوچر قدرت تعیین زمان واگذاری کنترل از طریق await pointها را دارد. بنابراین
هر فیوچر همچنین مسئولیت اجتناب از block شدن برای مدت طولانی را دارد. در برخی
سیستم‌عامل‌های embedded مبتنی بر راست، این _تنها_ نوع multitasking است!

در کد دنیای واقعی، البته به‌ندرت function callها را با await pointها در هر خط
واگذار می‌کنید. اگرچه واگذاری کنترل به این روش نسبتاً ارزان است، اما رایگان
نیست. در بسیاری از موارد، تلاش برای break up کردن یک task compute-bound می‌تواند
آن را به‌طور قابل‌توجهی کندتر کند، پس گاهی برای _کارایی کلی_ بهتر است یک عملیات
کوتاه block شود. همیشه _اندازه‌گیری_ کنید تا ببینید bottleneckهای کارایی
واقعی کد شما کجا هستند. با این حال، dynamic زیربنایی را باید در ذهن داشته
باشید، اگر _انتظار_ داشتید کار به‌صورت concurrent اتفاق بیفتد اما در serial
پیش می‌رود!

<span id="building-our-own-async-abstractions"></span>
### ساخت انتزاع‌های async خودمان

همچنین می‌توانیم فیوچرها را با هم compose کنیم تا patternهای جدیدی بسازیم. برای
مثال، می‌توانیم یک تابع `timeout` را با async building blockهایی که از پیش
داریم بسازیم. وقتی تمام شد، نتیجه یک building block دیگر خواهد بود که
می‌توانستیم برای ساخت انتزاع‌های async بیشتر استفاده کنیم.

Listing 17-18 نشان می‌دهد چگونه انتظار داریم این `timeout` با یک فیوچر کند
کار کند.

<Listing number="17-18" caption="استفاده از `timeout` تصوری ما برای اجرای یک عملیات کند با یک time limit" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-18/src/main.rs:here}}
```

</Listing>

بیایید این را پیاده‌سازی کنیم! برای شروع، بیایید دربارهٔ API تابع `timeout`
فکر کنیم:

- باید خودش یک تابع async باشد تا بتوانیم آن را await کنیم.
- پارامتر اول آن باید یک فیوچر برای اجرا باشد. می‌توانیم آن را generic کنیم
  تا با هر فیوچری کار کند.
- پارامتر دوم حداکثر زمان انتظار خواهد بود. اگر از `Duration` استفاده کنیم،
  پاس دادن آن به `trpl::sleep` آسان خواهد بود.
- باید یک `Result` برگرداند. اگر فیوچر با موفقیت تکمیل شود، `Result` برابر
  `Ok` با مقدار تولیدشده توسط فیوچر خواهد بود. اگر timeout اول تمام شود،
  `Result` برابر `Err` با durationی که timeout برای آن منتظر ماند خواهد بود.

Listing 17-19 این declaration را نشان می‌دهد.

<!-- This is not tested because it intentionally does not compile. -->

<Listing number="17-19" caption="تعریف signature تابع `timeout`" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-19/src/main.rs:declaration}}
```

</Listing>

این goals ما را برای types برآورده می‌کند. حالا بیایید دربارهٔ _behavior_ که
نیاز داریم فکر کنیم: می‌خواهیم فیوچر پاس‌داده‌شده را در برابر duration مسابقه
دهیم. می‌توانیم از `trpl::sleep` برای ساختن یک timer future از duration
استفاده کنیم و از `trpl::select` برای اجرای آن timer با فیوچری که caller پاس
می‌دهد استفاده کنیم.

در Listing 17-20، `timeout` را با match کردن روی نتیجهٔ await کردن `trpl::select`
پیاده‌سازی می‌کنیم.

<Listing number="17-20" caption="تعریف `timeout` با `select` و `sleep`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-20/src/main.rs:implementation}}
```

</Listing>

پیاده‌سازی `trpl::select` منصفانه (fair) نیست: همیشه آرگومان‌ها را به ترتیبی
که پاس داده شده‌اند poll می‌کند (دیگر پیاده‌سازی‌های `select` به‌طور تصادفی
انتخاب می‌کنند کدام آرگومان را اول poll کنند). بنابراین، ما `future_to_try` را
ابتدا به `select` پاس می‌دهیم تا chance داشته باشد حتی اگر `max_time` duration
بسیار کوتاهی باشد تکمیل شود. اگر `future_to_try` اول تمام شود، `select` مقدار
`Left` را با خروجی `future_to_try` برمی‌گرداند. اگر `timer` اول تمام شود،
`select` مقدار `Right` را با خروجی timer که `()` است برمی‌گرداند.

اگر `future_to_try` موفق شود و `Left(output)` بگیریم، `Ok(output)` برمی‌گردانیم.
اگر timer sleep به‌جای آن elapse کند و `Right(())` بگیریم، `()` را با `_`
نادیده می‌گیریم و به‌جای آن `Err(max_time)` برمی‌گردانیم.

با این، یک `timeout` کارکردنی ساخته‌ایم که از دو async helper دیگر بنا شده
است. اگر کد خود را اجرا کنیم، حالت شکست را پس از timeout چاپ می‌کند:

```text
Failed after 2 seconds
```

از آنجا که فیوچرها با فیوچرهای دیگر compose می‌شوند، می‌توانید با استفاده از
async building blockهای کوچکتر ابزارهای بسیار powerful بسازید. برای مثال،
می‌توانید از همین رویکرد برای ترکیب timeoutها با retryها استفاده کنید، و به
نوبهٔ خود آن‌ها را با عملیات‌هایی مانند network callها (مانند آن‌هایی که در
Listing 17-5 بودند) استفاده کنید.

در practice، معمولاً مستقیماً با `async` و `await` کار می‌کنید، و secondarily با
توابعی مانند `select` و macroهایی مانند macro `join!` برای کنترل اینکه
فیوچرهای outermost چگونه اجرا می‌شوند.

ما اکنون چندین راه برای کار با multiple futures به‌طور همزمان را دیدیم. در
ادامه، بررسی می‌کنیم چگونه با multiple futures به‌صورت sequence در طول زمان با
_استریم‌ها_ کار کنیم.

[async-program]: ch17-01-futures-and-syntax.html#our-first-async-program