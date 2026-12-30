<span id="graceful-shutdown-and-cleanup"></span>
## خاموشی نرم و پاک‌سازی

کد در Listing 21-20 همان‌طور که قصد داشتیم به‌طور asynchronous به درخواست‌ها پاسخ
می‌دهد با استفاده از یک thread pool. هشدارهایی دربارهٔ فیلدهای `workers`، `id` و
`thread` دریافت می‌کنیم که به شکل مستقیم استفاده نمی‌شوند و به ما یادآوری
می‌کنند که هنوز چیزی را پاک‌سازی نمی‌کنیم. وقتی از روش کمتر زیبای
<kbd>ctrl</kbd>-<kbd>C</kbd> برای متوقف کردن نخ اصلی استفاده می‌کنیم، تمام
نخ‌های دیگر نیز بلافاصله متوقف می‌شوند، حتی اگر در میانهٔ پاسخ دادن به یک
درخواست باشند.

پس، در مرحلهٔ بعد، trait `Drop` را پیاده‌سازی می‌کنیم تا `join` را روی هر یک
از نخ‌های موجود در pool فراخوانی کند تا بتوانند پیش از بسته شدن درخواست‌هایی
را که در حال پردازش آن‌ها هستند به پایان برسانند. سپس راهی پیاده‌سازی می‌کنیم
تا به نخ‌ها بگوییم باید پذیرش درخواست‌های جدید را متوقف کنند و خاموش شوند. برای
دیدن این کد در عمل، سرورمان را تغییر می‌دهیم تا فقط دو درخواست را بپذیرد پیش
از اینکه به‌صورت نرم thread pool خود را خاموش کند.

یک نکته که هنگام پیشرفت باید به آن توجه کنید: هیچ‌یک از این موارد روی
بخش‌های کدی که اجرای closureها را مدیریت می‌کنند تأثیر نمی‌گذارد، پس اگر از یک
thread pool برای یک async runtime استفاده می‌کردیم همهٔ این موارد همان می‌ماند.

<span id="implementing-the-drop-trait-on-threadpool"></span>
### پیاده‌سازی trait `Drop` روی `ThreadPool`

بیایید با پیاده‌سازی `Drop` روی thread pool خود شروع کنیم. وقتی pool drop
می‌شود، نخ‌های ما همگی باید join شوند تا مطمئن شویم کار خود را تمام می‌کنند.
Listing 21-22 اولین تلاش برای پیاده‌سازی `Drop` را نشان می‌دهد؛ این کد هنوز
کاملاً کار نمی‌کند.

<Listing number="21-22" file-name="src/lib.rs" caption="join کردن هر نخ هنگامی که thread pool از scope خارج می‌شود">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-22/src/lib.rs:here}}
```

</Listing>

اول، روی هر یک از `workers`های thread pool loop می‌زنیم. از `&mut` استفاده
می‌کنیم چون `self` یک mutable reference است و ما همچنین نیاز داریم `worker` را
mutate کنیم. برای هر `worker`، پیامی چاپ می‌کنیم که می‌گوید این نمونهٔ خاص
`Worker` در حال خاموش شدن است و سپس `join` را روی نخ نمونهٔ `Worker` فراخوانی
می‌کنیم. اگر فراخوانی `join` شکست بخورد، از `unwrap` استفاده می‌کنیم تا راست
panic کند و به یک خاموشی غیرنرم وارد شود.

این خطایی است که هنگام کامپایل این کد دریافت می‌کنیم:

```console
{{#include ../listings/ch21-web-server/listing-21-22/output.txt}}
```

خطا به ما می‌گوید نمی‌توانیم `join` را فراخوانی کنیم چون تنها یک mutable borrow
از هر `worker` داریم و `join` ownership آرگومان خود را می‌گیرد. برای حل این
مشکل، باید نخ را از نمونهٔ `Worker`ای که صاحب `thread` است بیرون بکشیم تا
`join` بتواند نخ را consume کند. یک راه این است که همان رویکردی را که در
Listing 18-15 استفاده کردیم به کار بگیریم. اگر `Worker` یک
`Option<thread::JoinHandle<()>>` نگه می‌داشت، می‌توانستیم متد `take` را روی
`Option` فراخوانی کنیم تا مقدار را از variant `Some` بیرون بکشیم و در جای آن یک
variant `None` بگذاریم. به عبارت دیگر، یک `Worker` که در حال اجرا است variant
`Some` را در `thread` خواهد داشت و وقتی می‌خواستیم یک `Worker` را پاک‌سازی
کنیم `Some` را با `None` جایگزین می‌کردیم تا `Worker` نخی برای اجرا نداشته
باشد.

با این حال، _تنها_ زمانی که این مورد پیش می‌آید وقتی است که `Worker` را drop
می‌کنیم. در عوض، باید با یک `Option<thread::JoinHandle<()>>` هر جا که به
`worker.thread` دسترسی پیدا می‌کنیم سر و کار داشته باشیم. راست مصطلح بسیار از
`Option` استفاده می‌کند، اما وقتی می‌بینید که چیزی را که می‌دانید همیشه موجود
است در یک `Option` به‌عنوان یک workaround این‌گونه wrap می‌کنید، ایدهٔ خوبی است
که به دنبال رویکردهای جایگزین بگردید تا کد شما تمیزتر و کمتر مستعد خطا شود.

در این مورد، یک جایگزین بهتر وجود دارد: متد `Vec::drain`. این متد یک پارامتر
range می‌پذیرد تا مشخص کند کدام آیتم‌ها را از vector حذف کند و یک iterator از
آن آیتم‌ها برمی‌گرداند. دادن syntax range `..` همهٔ مقدارها را از vector حذف
خواهد کرد.

پس، باید پیاده‌سازی `drop` برای `ThreadPool` را به این صورت به‌روز کنیم:

<Listing file-name="src/lib.rs">

```rust
{{#rustdoc_include ../listings/ch21-web-server/no-listing-04-update-drop-definition/src/lib.rs:here}}
```

</Listing>

این خطای کامپایلر را برطرف می‌کند و نیاز به هیچ تغییر دیگری در کد ما ندارد.
توجه داشته باشید که چون drop می‌تواند هنگام panic کردن فراخوانی شود، unwrap نیز
می‌تواند panic کند و باعث یک double panic شود که بلافاصله برنامه را crash می‌کند
و هر پاک‌سازی در حال انجام را پایان می‌دهد. این برای یک برنامهٔ نمونه خوب است،
اما برای کد production توصیه نمی‌شود.

<span id="signaling-to-the-threads-to-stop-listening-for-jobs"></span>
### ارسال سیگنال به نخ‌ها برای توقف گوش دادن به jobها

با تمام تغییراتی که انجام داده‌ایم، کد ما بدون هیچ هشداری کامپایل می‌شود. با
این حال، خبر بد این است که این کد هنوز به شکلی که می‌خواهیم کار نمی‌کند. کلید
در منطق closureهایی است که نخ‌های نمونه‌های `Worker` اجرا می‌کنند: در حال حاضر
`join` را فراخوانی می‌کنیم، اما این کار نخ‌ها را خاموش نمی‌کند چون آن‌ها برای
همیشه `loop` می‌زنند به دنبال jobها. اگر بخواهیم `ThreadPool` خود را با
پیاده‌سازی فعلی `drop` drop کنیم، نخ اصلی برای همیشه بلوک می‌شود و منتظر می‌ماند
تا اولین نخ تمام شود.

برای رفع این مشکل، به یک تغییر در پیاده‌سازی `drop` برای `ThreadPool` و سپس یک
تغییر در حلقهٔ `Worker` نیاز داریم.

اول، پیاده‌سازی `drop` برای `ThreadPool` را تغییر می‌دهیم تا به‌طور صریح `sender`
را پیش از منتظر ماندن برای تمام شدن نخ‌ها drop کند. Listing 21-23 تغییرات
`ThreadPool` را برای drop صریح `sender` نشان می‌دهد. برخلاف نخ، اینجا _نیاز_
داریم از یک `Option` استفاده کنیم تا بتوانیم `sender` را از `ThreadPool` با
`Option::take` بیرون بکشیم.

<Listing number="21-23" file-name="src/lib.rs" caption="drop صریح `sender` پیش از join کردن نخ‌های `Worker`">

```rust,noplayground,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-23/src/lib.rs:here}}
```

</Listing>

drop کردن `sender` channel را می‌بندد، به این معنا که دیگر پیامی فرستاده نخواهد
شد. وقتی این اتفاق می‌افتد، تمام فراخوانی‌های `recv`ای که نمونه‌های `Worker` در
حلقهٔ بی‌پایان انجام می‌دهند یک error برمی‌گردانند. در Listing 21-24، حلقهٔ
`Worker` را تغییر می‌دهیم تا در آن حالت به‌صورت نرم از حلقه خارج شود، به این
معنا که نخ‌ها وقتی پیاده‌سازی `drop` برای `ThreadPool` روی آن‌ها `join` فراخوانی
می‌کند تمام می‌شوند.

<Listing number="21-24" file-name="src/lib.rs" caption="خروج صریح از حلقه وقتی `recv` یک error برمی‌گرداند">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-24/src/lib.rs:here}}
```

</Listing>

برای دیدن این کد در عمل، بیایید `main` را تغییر دهیم تا فقط دو درخواست را
پیش از خاموش کردن نرم سرور بپذیرد، همان‌طور که در Listing 21-25 نشان داده
شده است.

<Listing number="21-25" file-name="src/main.rs" caption="خاموش کردن سرور پس از پاسخ به دو درخواست با خروج از حلقه">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/listing-21-25/src/main.rs:here}}
```

</Listing>

شما نمی‌خواهید یک وب‌سرور دنیای واقعی پس از پاسخ به تنها دو درخواست خاموش شود.
این کد تنها نشان می‌دهد که خاموشی نرم و پاک‌سازی در وضعیت کارکرده است.

متد `take` در trait `Iterator` تعریف شده است و iteration را به حداکثر دو آیتم
محدود می‌کند. `ThreadPool` در انتهای `main` از scope خارج می‌شود و پیاده‌سازی
`drop` اجرا می‌شود.

سرور را با `cargo run` شروع کنید و سه درخواست بسازید. درخواست سوم باید خطا
بدهد و در ترمینال خود باید خروجی‌ای شبیه به این ببینید:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-25
cargo run
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
third request will error because server will have shut down
copy output below
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
     Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.41s
      Running `target/debug/hello`
Worker 0 got a job; executing.
Shutting down.
Shutting down worker 0
Worker 3 got a job; executing.
Worker 1 disconnected; shutting down.
Worker 2 disconnected; shutting down.
Worker 3 disconnected; shutting down.
Worker 0 disconnected; shutting down.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

ممکن است ترتیب متفاوتی از IDهای `Worker` و پیام‌های چاپ‌شده ببینید. ما
می‌توانیم ببینیم این کد چگونه کار می‌کند از پیام‌ها: نمونه‌های `Worker` 0 و 3
دو درخواست اول را دریافت کردند. سرور پس از دومین اتصال پذیرش اتصالات را متوقف
کرد و پیاده‌سازی `Drop` روی `ThreadPool` پیش از آنکه `Worker 3` حتی job خود را
شروع کند اجرا می‌شود. drop کردن `sender` تمام نمونه‌های `Worker` را disconnect
می‌کند و به آن‌ها می‌گوید خاموش شوند. هر نمونهٔ `Worker` پیامی هنگام
disconnect چاپ می‌کند و سپس thread pool `join` را برای منتظر ماندن برای تمام شدن
هر نخ `Worker` فراخوانی می‌کند.

به یک جنبهٔ جالب از این اجرای خاص توجه کنید: `ThreadPool` `sender` را drop کرد و
پیش از آنکه هر `Worker` خطایی دریافت کند، ما تلاش کردیم `Worker 0` را join
کنیم. `Worker 0` هنوز از `recv` خطایی دریافت نکرده بود، پس نخ اصلی بلوک شد و
منتظر ماند تا `Worker 0` تمام شود. در این بین، `Worker 3` یک job دریافت کرد و
سپس تمام نخ‌ها خطایی دریافت کردند. وقتی `Worker 0` تمام شد، نخ اصلی منتظر
باقیماندهٔ نمونه‌های `Worker` ماند تا تمام شوند. در آن نقطه، آن‌ها همگی از
حلقه‌های خود خارج شده و متوقف شده بودند.

تبریک! ما اکنون پروژهٔ خود را کامل کرده‌ایم؛ یک وب‌سرور ساده داریم که از یک
thread pool برای پاسخ به درخواست‌ها به‌طور asynchronous استفاده می‌کند. ما قادر
هستیم خاموشی نرم سرور را انجام دهیم که تمام نخ‌های موجود در pool را پاک‌سازی
می‌کند.

کد کامل برای مرجع در اینجا است:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/main.rs}}
```

</Listing>

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/lib.rs}}
```

</Listing>

ما می‌توانستیم کار بیشتری انجام دهیم! اگر می‌خواهید این پروژه را بیشتر بهبود
دهید، این ایده‌ها را داریم:

- مستندات بیشتر به `ThreadPool` و متدهای عمومی آن اضافه کنید.
- تست‌هایی از functionality کتابخانه بنویسید.
- فراخوانی‌های `unwrap` را به مدیریت خطای robustتر تغییر دهید.
- از `ThreadPool` برای انجام taskی غیر از پاسخ به درخواست‌های وب استفاده کنید.
- یک crate thread pool را روی [crates.io](https://crates.io/) پیدا کنید و با
  استفاده از آن crate یک وب‌سرور مشابه پیاده‌سازی کنید. سپس API و robustness آن
  را با thread poolای که خودمان پیاده‌سازی کردیم مقایسه کنید.

<span id="summary"></span>
## خلاصه

آفرین! شما به انتهای کتاب رسیدید! می‌خواهیم از شما برای همراهی در این تور راست
تشکر کنیم. شما اکنون آمادهٔ پیاده‌سازی پروژه‌های راست خود و کمک به پروژه‌های
دیگران هستید. به یاد داشته باشید یک جامعهٔ پذیرنده از دیگر Rustaceanها وجود
دارد که دوست دارند در هر چالشی که در سفر راست خود با آن مواجه می‌شوید به شما
کمک کنند.
