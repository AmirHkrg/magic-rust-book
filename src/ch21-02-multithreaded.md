<!-- Old headings. Do not remove or links may break. -->

<a id="turning-our-single-threaded-server-into-a-multithreaded-server"></a>
<a id="from-single-threaded-to-multithreaded-server"></a>

<span id="from-a-single-threaded-to-a-multithreaded-server"></span>
## از یک سرور تک‌نخی به یک سرور چندنخی

در حال حاضر، سرور هر درخواست را به ترتیب پردازش می‌کند، به این معنا که تا
پردازش اولین اتصال تمام نشود، اتصال دوم را پردازش نمی‌کند. اگر سرور
درخواست‌های بیشتر و بیشتری دریافت کند، این اجرای سریالی کمتر و کمتر بهینه
خواهد بود. اگر سرور درخواستی دریافت کند که پردازش آن طولانی باشد،
درخواست‌های بعدی باید تا پایان درخواست طولانی صبر کنند، حتی اگر درخواست‌های
جدید بتوانند به سرعت پردازش شوند. باید این را رفع کنیم، اما اول نگاهی به
مشکل در عمل می‌اندازیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="simulating-a-slow-request-in-the-current-server-implementation"></a>

<span id="simulating-a-slow-request"></span>
### شبیه‌سازی یک درخواست کند

نگاهی می‌اندازیم به چگونگی تأثیر یک درخواست با پردازش کند بر دیگر
درخواست‌های ارسال‌شده به پیاده‌سازی فعلی سرورمان. Listing 21-10 مدیریت یک
درخواست به _/sleep_ را پیاده‌سازی می‌کند با یک پاسخ کند شبیه‌سازی‌شده که
باعث می‌شود سرور پنج ثانیه پیش از پاسخ دادن sleep کند.

<Listing number="21-10" file-name="src/main.rs" caption="شبیه‌سازی یک درخواست کند با sleep کردن به مدت پنج ثانیه">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-10/src/main.rs:here}}
```

</Listing>

ما اکنون از `if` به `match` تغییر داده‌ایم چون سه حالت داریم. باید به‌طور
صریح روی یک slice از `request_line` match کنیم تا با مقادیر رشته‌ای literal
pattern-match کنیم؛ `match` به‌طور خودکار referencing و dereferencing انجام
نمی‌دهد، مثل آنچه متد equality انجام می‌دهد.

اولین arm همان بلوک `if` از Listing 21-9 است. دومین arm با یک درخواست به
_/sleep_ تطبیق می‌خورد. وقتی آن درخواست دریافت شود، سرور پنج ثانیه sleep
می‌کند پیش از رندر کردن صفحهٔ HTML موفق. سومین arm همان بلوک `else` از
Listing 21-9 است.

می‌بینید سرور ما چقدر ابتدایی است: کتابخانه‌های واقعی تشخیص چندین درخواست را
به شکلی بسیار کم‌حرف‌تر مدیریت می‌کنند!

سرور را با `cargo run` شروع کنید. سپس دو پنجرهٔ مرورگر باز کنید: یکی برای
_http://127.0.0.1:7878_ و دیگری برای _http://127.0.0.1:7878/sleep_. اگر URI
_/ باقی صفحه را چند بار وارد کنید، همان‌طور که پیش‌تر، پاسخ سریع را خواهید
دید. اما اگر _/sleep_ را وارد کنید و سپس _/_ را بارگذاری کنید، خواهید دید
که _/_ تا وقتی `sleep` پنج ثانیهٔ کامل خود را sleep کرده بارگذاری نمی‌شود.

چندین تکنیک وجود دارد که می‌توانیم برای جلوگیری از تجمع درخواست‌ها پشت یک
درخواست کند استفاده کنیم، از جمله استفاده از async همان‌طور که در فصل ۱۷
انجام دادیم؛ آنچه ما پیاده‌سازی می‌کنیم یک thread pool است.

<span id="improving-throughput-with-a-thread-pool"></span>
### بهبود توان عملیاتی با یک Thread Pool

یک _thread pool_ گروهی از نخ‌های spawn‌شده است که آماده و منتظر مدیریت یک task
هستند. وقتی برنامه یک task جدید دریافت می‌کند، یکی از نخ‌های موجود در pool را
به task اختصاص می‌دهد و آن نخ task را پردازش می‌کند. نخ‌های باقی‌مانده در pool
برای مدیریت هر task دیگری که در حال پردازش task اول توسط اولین نخ به دست
می‌رسد در دسترس هستند. وقتی اولین نخ پردازش task خود را تمام کرد، به pool
نخ‌های idle بازمی‌گردد و آمادهٔ مدیریت یک task جدید است. یک thread pool به
شما امکان می‌دهد اتصال‌ها را به‌طور همزمان پردازش کنید و توان عملیاتی سرور
خود را افزایش دهید.

ما تعداد نخ‌ها در pool را به یک عدد کوچک محدود می‌کنیم تا از حملات DoS در
امان باشیم؛ اگر برنامهٔ ما برای هر درخواستی که می‌رسد یک نخ جدید می‌ساخت،
کسی که ۱۰ میلیون درخواست به سرور ما می‌فرستاد می‌توانست با استفاده از تمام
منابع سرور ما و متوقف کردن پردازش درخواست‌ها ویرانی به بار آورد.

به‌جای spawn کردن نخ‌های نامحدود، پس، ما یک تعداد ثابت نخ خواهیم داشت که در
pool منتظرند. درخواست‌هایی که می‌رسند برای پردازش به pool فرستاده می‌شوند.
Pool یک صف از درخواست‌های ورودی نگه می‌دارد. هر یک از نخ‌های موجود در pool یک
درخواست را از این صف pop می‌کند، درخواست را مدیریت می‌کند و سپس درخواست دیگری
از صف می‌خواهد. با این طراحی، می‌توانیم تا _`N`_ درخواست را به‌طور همزمان
پردازش کنیم، که _`N`_ تعداد نخ‌هاست. اگر هر نخ به یک درخواست طولانی پاسخ
دهد، درخواست‌های بعدی همچنان می‌توانند در صف تجمع کنند، اما تعداد درخواست‌های
طولانی را که می‌توانیم پیش از رسیدن به آن نقطه مدیریت کنیم افزایش داده‌ایم.

این تکنیک تنها یکی از راه‌های بسیاری برای بهبود توان عملیاتی یک وب‌سرور است.
گزینه‌های دیگری که می‌توانید بررسی کنید مدل fork/join، مدل تک‌نخی async I/O و
مدل چندنخی async I/O هستند. اگر به این موضوع علاقه‌مندید، می‌توانید بیشتر
دربارهٔ راه‌حل‌های دیگر بخوانید و تلاش کنید آن‌ها را پیاده‌سازی کنید؛ با یک
زبان سطح پایین مانند راست، تمام این گزینه‌ها ممکن هستند.

پیش از آنکه پیاده‌سازی thread pool را آغاز کنیم، بیایید دربارهٔ نحوهٔ استفاده
از pool صحبت کنیم. وقتی می‌خواهید کدی را طراحی کنید، اول نوشتن رابط کلاینت
می‌تواند طراحی شما را هدایت کند. API کد را به‌گونه‌ای که می‌خواهید آن را
فراخوانی کنید ساختار دهید؛ سپس functionality را درون آن ساختار پیاده‌سازی
کنید به‌جای آنکه functionality را پیاده‌سازی کنید و سپس API عمومی را طراحی
کنید.

مشابه آنچه در پروژهٔ فصل ۱۲ از توسعهٔ تست‌محور (test-driven) استفاده کردیم،
در اینجا از توسعهٔ کامپایلرمحور (compiler-driven) استفاده خواهیم کرد. کدی را
که توابع مطلوب را فراخوانی می‌کند می‌نویسیم و سپس به خطاهای کامپایلر نگاه
می‌کنیم تا تعیین کنیم در مرحلهٔ بعد چه چیزی را باید تغییر دهیم تا کد کار
کند. پیش از انجام آن، اما، تکنیکی را که قرار نیست استفاده کنیم به‌عنوان نقطهٔ
شروع بررسی می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="code-structure-if-we-could-spawn-a-thread-for-each-request"></a>

<span id="spawning-a-thread-for-each-request"></span>
#### spawn کردن یک نخ برای هر درخواست

اول، بیایید بررسی کنیم کد ما در صورتی که برای هر اتصال یک نخ جدید می‌ساخت
چگونه به نظر می‌رسید. همان‌طور که پیش‌تر اشاره شد، این طرح نهایی ما نیست به
دلیل مشکلات spawn کردن تعداد نامحدود نخ، اما یک نقطهٔ شروع برای داشتن اول یک
سرور چندنخی کارکرده است. سپس thread pool را به‌عنوان یک بهبود اضافه می‌کنیم و
مقایسهٔ دو راه‌حل آسان‌تر خواهد بود.

Listing 21-11 تغییرات لازم روی `main` را برای spawn کردن یک نخ جدید برای
مدیریت هر stream درون حلقهٔ `for` نشان می‌دهد.

<Listing number="21-11" file-name="src/main.rs" caption="spawn کردن یک نخ جدید برای هر stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-11/src/main.rs:here}}
```

</Listing>

همان‌طور که در فصل ۱۶ آموختید، `thread::spawn` یک نخ جدید می‌سازد و سپس کد
درون closure را در نخ جدید اجرا می‌کند. اگر این کد را اجرا کنید و _/sleep_ را
در مرورگر خود بارگذاری کنید، سپس _/_ را در دو تب دیگر مرورگر، خواهید دید که
درخواست‌های _/_ نیازی ندارند منتظر پایان _/sleep_ بمانند. با این حال، همان‌طور
که اشاره کردیم، در نهایت سیستم را تحت فشار قرار خواهد داد زیرا نخ‌های جدید
بدون هیچ محدودیتی می‌سازید.

همچنین ممکن است به یاد داشته باشید از فصل ۱۷ که این دقیقاً همان موقعیتی است
که در آن async و await واقعاً می‌درخشند! این را در ذهن داشته باشید وقتی thread
pool را می‌سازیم و فکر می‌کنیم چگونه چیزها با async متفاوت یا مشابه خواهند
بود.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-similar-interface-for-a-finite-number-of-threads"></a>

<span id="creating-a-finite-number-of-threads"></span>
#### ساخت تعداد محدودی نخ

می‌خواهیم thread pool ما به شکلی مشابه و آشنا کار کند تا تعویض از نخ‌ها به
thread pool تغییرات بزرگی در کدی که از API ما استفاده می‌کند نخواهد. Listing
21-12 رابط فرضی برای struct `ThreadPool` را نشان می‌دهد که می‌خواهیم به‌جای
`thread::spawn` استفاده کنیم.

<Listing number="21-12" file-name="src/main.rs" caption="رابط ایده‌آل `ThreadPool` ما">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-12/src/main.rs:here}}
```

</Listing>

ما از `ThreadPool::new` برای ساخت یک thread pool جدید با تعداد قابل پیکربندی
نخ، در اینجا چهار، استفاده می‌کنیم. سپس در حلقهٔ `for`، `pool.execute` رابطی
مشابه `thread::spawn` دارد به این صورت که یک closure می‌گیرد که pool باید آن را
برای هر stream اجرا کند. باید `pool.execute` را پیاده‌سازی کنیم تا closure را
بگیرد و آن را به یک نخ در pool برای اجرا بدهد. این کد هنوز کامپایل نمی‌شود،
اما آن را امتحان می‌کنیم تا کامپایلر ما را در نحوهٔ رفع آن هدایت کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="building-the-threadpool-struct-using-compiler-driven-development"></a>

<span id="building-threadpool-using-compiler-driven-development"></span>
#### ساخت `ThreadPool` با استفاده از توسعهٔ کامپایلرمحور

تغییرات Listing 21-12 را در _src/main.rs_ اعمال کنید و سپس بیایید از خطاهای
کامپایلر از `cargo check` برای هدایت توسعهٔ خود استفاده کنیم. این اولین خطایی
است که می‌گیریم:

```console
{{#include ../listings/ch21-web-server/listing-21-12/output.txt}}
```

عالی! این خطا به ما می‌گوید که به یک نوع یا ماژول `ThreadPool` نیاز داریم، پس
همین حالا یکی می‌سازیم. پیاده‌سازی `ThreadPool` ما مستقل از نوع کاری است که
وب‌سرور ما انجام می‌دهد. پس crate `hello` را از یک binary crate به یک library
crate تغییر می‌دهیم تا پیاده‌سازی `ThreadPool` را در آن نگه داریم. پس از
تغییر به library crate، می‌توانیم از کتابخانهٔ thread pool جداگانه برای هر کاری
که می‌خواهیم با یک thread pool انجام دهیم استفاده کنیم، نه فقط برای پاسخ به
درخواست‌های وب.

یک فایل _src/lib.rs_ بسازید که شامل موارد زیر است، که ساده‌ترین تعریف یک
struct `ThreadPool` است که فعلاً می‌توانیم داشته باشیم:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/lib.rs}}
```

</Listing>


سپس فایل _main.rs_ را ویرایش کنید تا `ThreadPool` را از library crate به scope
بیاورید با اضافه کردن کد زیر به بالای _src/main.rs_:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/main.rs:here}}
```

</Listing>

این کد هنوز کار نمی‌کند، اما دوباره آن را بررسی می‌کنیم تا خطای بعدی‌ای که
باید رفع کنیم را بگیریم:

```console
{{#include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/output.txt}}
```

این خطا نشان می‌دهد که در مرحلهٔ بعد باید یک associated function به نام `new`
برای `ThreadPool` بسازیم. همچنین می‌دانیم `new` باید یک پارامتر داشته باشد که
بتواند `4` را به‌عنوان آرگومان بپذیرد و باید یک نمونهٔ `ThreadPool`
برگرداند. ساده‌ترین تابع `new` را که این ویژگی‌ها را دارد پیاده‌سازی می‌کنیم:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/src/lib.rs}}
```

</Listing>

ما `usize` را به‌عنوان نوع پارامتر `size` انتخاب کردیم چون می‌دانیم یک تعداد
منفی نخ هیچ معنایی ندارد. همچنین می‌دانیم این `4` را به‌عنوان تعداد عناصر
در یک collection از نخ‌ها استفاده خواهیم کرد، که همان هدف نوع `usize` است،
همان‌طور که در بخش [«Integer Types»][integer-types]<!-- ignore --> در فصل ۳
بحث شد.

کد را دوباره بررسی می‌کنیم:

```console
{{#include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/output.txt}}
```

اکنون خطا به این دلیل رخ می‌دهد که ما متد `execute` روی `ThreadPool` نداریم.
به یاد داشته باشید از بخش [«Creating a Finite Number of
Threads»](#creating-a-finite-number-of-threads)<!-- ignore --> که تصمیم گرفتیم
thread pool ما رابطی مشابه `thread::spawn` داشته باشد. علاوه بر آن، متد
`execute` را پیاده‌سازی خواهیم کرد تا closureای را که به آن داده می‌شود بگیرد
و آن را به یک نخ idle در pool برای اجرا بدهد.

ما متد `execute` را روی `ThreadPool` تعریف می‌کنیم تا یک closure را به‌عنوان
پارامتر بگیرد. به یاد داشته باشید از بخش [«Moving Captured Values Out of
Closures»][moving-out-of-closures]<!-- ignore --> در فصل ۱۳ که می‌توانیم
closureها را به‌عنوان پارامتر با سه trait مختلف بگیریم: `Fn`، `FnMut` و
`FnOnce`. باید تصمیم بگیریم کدام نوع closure را در اینجا استفاده کنیم. می‌دانیم
در نهایت کاری مشابه پیاده‌سازی استاندارد `thread::spawn` انجام خواهیم داد، پس
می‌توانیم نگاه کنیم که signature `thread::spawn` چه boundهایی روی پارامتر خود
دارد. مستندات به ما موارد زیر را نشان می‌دهد:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

پارامتر نوع `F` همانی است که در اینجا به آن توجه داریم؛ پارامتر نوع `T` به
مقدار بازگشتی مربوط است و ما به آن کاری نداریم. می‌بینیم `spawn` از `FnOnce`
به‌عنوان trait bound روی `F` استفاده می‌کند. احتمالاً ما هم همین را می‌خواهیم،
زیرا در نهایت آرگومانی را که در `execute` می‌گیریم به `spawn` می‌دهیم. می‌توانیم
بیشتر مطمئن باشیم که `FnOnce` همان traitی است که می‌خواهیم زیرا نخ برای اجرای
یک درخواست closure آن درخواست را تنها یک بار اجرا می‌کند، که با `Once` در
`FnOnce` تطابق دارد.

پارامتر نوع `F` همچنین trait bound `Send` و lifetime bound `'static` دارد،
که در موقعیت ما مفیدند: به `Send` برای انتقال closure از یک نخ به نخ دیگر نیاز
داریم و به `'static` چون نمی‌دانیم نخ چقدر طول می‌کشد تا closure را اجرا کند.
بیایید یک متد `execute` روی `ThreadPool` بسازیم که یک پارامتر generic از نوع
`F` با این boundها بگیرد:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-03-define-execute/src/lib.rs:here}}
```

</Listing>

ما همچنان `()` را پس از `FnOnce` استفاده می‌کنیم چون این `FnOnce` یک closure
را نشان می‌دهد که هیچ پارامتری نمی‌گیرد و نوع unit `()` را برمی‌گرداند. درست
مثل تعریف‌های تابع، نوع بازگشتی می‌تواند از signature حذف شود، اما حتی اگر
هیچ پارامتری نداشته باشیم، همچنان به پرانتزها نیاز داریم.

باز هم این ساده‌ترین پیاده‌سازی متد `execute` است: هیچ کاری نمی‌کند، اما ما
تنها تلاش می‌کنیم کد کامپایل شود. دوباره بررسی می‌کنیم:

```console
{{#include ../listings/ch21-web-server/no-listing-03-define-execute/output.txt}}
```

کامپایل می‌شود! اما توجه داشته باشید اگر `cargo run` را امتحان کنید و در
مرورگر درخواستی بفرستید، خطاهایی را در مرورگر می‌بینید که در ابتدای فصل دیدیم.
کتابخانهٔ ما هنوز closureای را که به `execute` پاس داده می‌شود فراخوانی
نمی‌کند!

> نکته: یک ضرب‌المثل که دربارهٔ زبان‌هایی با کامپایلرهای سختگیر، مانند
> Haskell و راست، ممکن است بشنوید این است: «اگر کد کامپایل شود، کار می‌کند.»
> اما این ضرب‌المثل به‌طور جهانی درست نیست. پروژهٔ ما کامپایل می‌شود، اما
> عملاً هیچ کاری نمی‌کند! اگر یک پروژهٔ واقعی و کامل می‌ساختیم، این زمان
> خوبی برای شروع نوشتن unit testها بود تا بررسی کنیم کد هم کامپایل می‌شود و هم
> رفتاری را که می‌خواهیم دارد.
>
> در نظر داشته باشید: در اینجا اگر قرار بود به‌جای یک closure یک future را اجرا کنیم چه
> چیزی متفاوت می‌بود؟

<span id="validating-the-number-of-threads-in-new"></span>
#### اعتبارسنجی تعداد نخ‌ها در `new`

ما کاری با پارامترهای `new` و `execute` انجام نمی‌دهیم. بیایید بدنهٔ این
توابع را با رفتاری که می‌خواهیم پیاده‌سازی کنیم. برای شروع، به `new`
فکر کنیم. پیش‌تر برای پارامتر `size` یک نوع unsigned انتخاب کردیم چون یک pool
با تعداد منفی نخ هیچ معنایی ندارد. با این حال، یک pool با صفر نخ نیز هیچ
معنایی ندارد، ولی صفر یک `usize` معتبر است. کدی اضافه می‌کنیم که پیش از
برگرداندن یک نمونهٔ `ThreadPool` بررسی کند `size` بزرگ‌تر از صفر است و اگر
صفر دریافت کند برنامه را با استفاده از ماکرو `assert!` panic می‌کند،
همان‌طور که در Listing 21-13 نشان داده شده است.

<Listing number="21-13" file-name="src/lib.rs" caption="پیاده‌سازی `ThreadPool::new` به‌طوری که اگر `size` صفر باشد panic کند">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-13/src/lib.rs:here}}
```

</Listing>

ما همچنین برای `ThreadPool` خود با doc commentها مستندات اضافه کرده‌ایم.
توجه داشته باشید که مستندات خوب را با اضافه کردن بخشی که موقعیت‌هایی را که
تابع ما ممکن است در آن‌ها panic کند برجسته می‌کند دنبال کرده‌ایم، همان‌طور که
در فصل ۱۴ بحث شد. `cargo doc --open` را اجرا کنید و روی struct `ThreadPool`
کلیک کنید تا ببینید مستندات تولیدشده برای `new` چگونه به نظر می‌رسد!

به‌جای اضافه کردن ماکرو `assert!` به این شکل، می‌توانستیم `new` را به `build`
تغییر دهیم و یک `Result` برگردانیم همان‌طور که با `Config::build` در پروژهٔ
I/O در Listing 12-9 انجام دادیم. اما در این مورد تصمیم گرفته‌ایم تلاش برای
ساخت یک thread pool بدون هیچ نخی باید یک خطای غیرقابل بازیابی باشد. اگر
احساس ماجراجویی می‌کنید، تلاش کنید تابعی به نام `build` با signature زیر
بنویسید تا با تابع `new` مقایسه کنید:

```rust,ignore
pub fn build(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

<span id="creating-space-to-store-the-threads"></span>
#### ساخت فضایی برای نگه‌داری نخ‌ها

اکنون که راهی برای دانستن اینکه تعداد معتبر نخ برای نگه‌داری در pool داریم،
می‌توانیم آن نخ‌ها را بسازیم و پیش از برگرداندن struct آن‌ها را در
`ThreadPool` ذخیره کنیم. اما چگونه یک نخ را «ذخیره» کنیم؟ بیایید یک بار
دیگر به signature `thread::spawn` نگاه کنیم:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

تابع `spawn` یک `JoinHandle<T>` برمی‌گرداند، که `T` نوعی است که closure آن را
برمی‌گرداند. بیایید `JoinHandle` را هم استفاده کنیم و ببینیم چه می‌شود. در
مورد ما، closureهایی که به thread pool می‌دهیم اتصال را مدیریت می‌کنند و
چیزی برنمی‌گردانند، پس `T` نوع unit `()` خواهد بود.

کد در Listing 21-14 کامپایل می‌شود، اما هنوز هیچ نخی نمی‌سازد. ما تعریف
`ThreadPool` را تغییر داده‌ایم تا یک vector از نمونه‌های
`thread::JoinHandle<()>` نگه دارد، vector را با ظرفیت `size` مقداردهی اولیه
کرده‌ایم، یک حلقهٔ `for` تنظیم کرده‌ایم که کدی را برای ساخت نخ‌ها اجرا
می‌کند و یک نمونهٔ `ThreadPool` که آن‌ها را در خود دارد برگردانده‌ایم.

<Listing number="21-14" file-name="src/lib.rs" caption="ساخت یک vector برای `ThreadPool` جهت نگه‌داری نخ‌ها">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-14/src/lib.rs:here}}
```

</Listing>

ما `std::thread` را در library crate به scope آورده‌ایم چون از
`thread::JoinHandle` به‌عنوان نوع آیتم‌های vector در `ThreadPool` استفاده
می‌کنیم.

وقتی یک size معتبر دریافت می‌شود، `ThreadPool` ما یک vector جدید می‌سازد که
می‌تواند `size` آیتم نگه دارد. تابع `with_capacity` همان کار `Vec::new` را
انجام می‌دهد اما با یک تفاوت مهم: فضای vector را از پیش تخصیص می‌دهد. از آنجا
که می‌دانیم باید `size` عنصر را در vector ذخیره کنیم، انجام این تخصیص از پیش
کمی کارآمدتر از استفادهٔ `Vec::new` است که هنگام درج عناصر خودش را resize
می‌کند.

وقتی دوباره `cargo check` را اجرا کنید، باید موفق شود.

<!-- Old headings. Do not remove or links may break. -->
<a id ="a-worker-struct-responsible-for-sending-code-from-the-threadpool-to-a-thread"></a>

<span id="sending-code-from-the-threadpool-to-a-thread"></span>
#### فرستادن کد از `ThreadPool` به یک نخ

ما یک comment در حلقهٔ `for` در Listing 21-14 دربارهٔ ساخت نخ‌ها گذاشتیم.
اینجا بررسی می‌کنیم چگونه واقعاً نخ‌ها را می‌سازیم. کتابخانهٔ استاندارد
`thread::spawn` را به‌عنوان راهی برای ساخت نخ‌ها فراهم می‌کند و `thread::spawn`
انتظار دارد کدی را که نخ باید به‌محض ساخته شدن اجرا کند بگیرد. با این حال، در
مورد ما، می‌خواهیم نخ‌ها را بسازیم و آن‌ها را _منتظر_ کدی کنیم که بعداً
می‌فرستیم. پیاده‌سازی نخ‌های کتابخانهٔ استاندارد هیچ راهی برای این کار
ندارد؛ باید آن را به‌صورت دستی پیاده‌سازی کنیم.

این رفتار را با معرفی یک ساختار دادهٔ جدید بین `ThreadPool` و نخ‌ها که این
رفتار جدید را مدیریت می‌کند پیاده‌سازی می‌کنیم. این ساختار داده را
_Worker_ می‌نامیم، که یک اصطلاح رایج در پیاده‌سازی‌های pooling است. `Worker`
کدی را که باید اجرا شود برمی‌دارد و آن را در نخ خود اجرا می‌کند.

به مردمی که در آشپزخانهٔ یک رستوران کار می‌کنند فکر کنید: Workerها منتظر
می‌مانند تا سفارش‌ها از مشتریان برسد و سپس مسئول برداشتن آن سفارش‌ها و انجام
آن‌ها هستند.

به‌جای نگه‌داری یک vector از نمونه‌های `JoinHandle<()>` در thread pool،
نمونه‌های struct `Worker` را نگه می‌داریم. هر `Worker` یک نمونهٔ
`JoinHandle<()>` را نگه می‌دارد. سپس یک متد روی `Worker` پیاده‌سازی می‌کنیم که
یک closure از کد برای اجرا می‌گیرد و آن را به نخ در حال اجرا می‌فرستد. همچنین
به هر `Worker` یک `id` می‌دهیم تا بتوانیم بین نمونه‌های مختلف `Worker` در pool
هنگام logging یا debugging تمایز قائل شویم.

این فرایند جدیدی است که وقتی یک `ThreadPool` می‌سازیم رخ می‌دهد. کدی که
closure را به نخ می‌فرستد را پس از اینکه `Worker` را به این شکل تنظیم کردیم
پیاده‌سازی خواهیم کرد:

1. یک struct `Worker` تعریف کنید که یک `id` و یک `JoinHandle<()>` نگه دارد.
2. `ThreadPool` را تغییر دهید تا یک vector از نمونه‌های `Worker` نگه دارد.
3. یک تابع `Worker::new` تعریف کنید که یک عدد `id` بگیرد و یک نمونهٔ `Worker`
   برگرداند که `id` و یک نخ spawn‌شده با یک closure خالی را نگه دارد.
4. در `ThreadPool::new`، از شمارندهٔ حلقهٔ `for` برای تولید یک `id` استفاده
   کنید، یک `Worker` جدید با آن `id` بسازید و `Worker` را در vector ذخیره کنید.

اگر برای چالش آماده‌اید، تلاش کنید پیش از نگاه کردن به کد در Listing 21-15
این تغییرات را خودتان پیاده‌سازی کنید.

آماده‌اید؟ اینجا Listing 21-15 است با یک راه برای انجام تغییرات گفته‌شده.

<Listing number="21-15" file-name="src/lib.rs" caption="تغییر `ThreadPool` برای نگه‌داری نمونه‌های `Worker` به‌جای نگه‌داری مستقیم نخ‌ها">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-15/src/lib.rs:here}}
```

</Listing>

ما نام فیلد `ThreadPool` را از `threads` به `workers` تغییر داده‌ایم چون اکنون
به‌جای نمونه‌های `JoinHandle<()>` نمونه‌های `Worker` نگه می‌دارد. از
شمارندهٔ حلقهٔ `for` به‌عنوان آرگومان به `Worker::new` استفاده می‌کنیم و هر
`Worker` جدید را در vectorی به نام `workers` ذخیره می‌کنیم.

کد خارجی (مانند سرور ما در _src/main.rs_) نیازی ندارد جزئیات پیاده‌سازی
استفاده از struct `Worker` درون `ThreadPool` را بداند، پس struct `Worker` و
تابع `new` آن را private می‌کنیم. تابع `Worker::new` از `id`ای که به آن
می‌دهیم استفاده می‌کند و یک نمونهٔ `JoinHandle<()>` را نگه می‌دارد که با
spawn کردن یک نخ جدید با استفاده از یک closure خالی ساخته شده است.

> نکته: اگر سیستم‌عامل نتواند یک نخ بسازد چون منابع سیستم کافی نیستند،
> `thread::spawn` panic خواهد کرد. این باعث panic شدن کل سرور ما می‌شود، حتی
> اگر ساخت برخی نخ‌ها موفق باشد. برای سادگی، این رفتار خوب است، اما در یک
> پیاده‌سازی thread pool تولیدی، احتمالاً می‌خواهید از
> [`std::thread::Builder`][builder]<!-- ignore --> و متد
> [`spawn`][builder-spawn]<!-- ignore --> آن که یک `Result` برمی‌گرداند
> استفاده کنید.

این کد کامپایل می‌شود و تعداد نمونه‌های `Worker` را که به‌عنوان آرگومان به
`ThreadPool::new` داده‌ایم ذخیره می‌کند. اما ما _هنوز_ closureای را که در
`execute` دریافت می‌کنیم پردازش نمی‌کنیم. بیایید در مرحلهٔ بعد ببینیم چگونه
این کار را انجام دهیم.

<span id="sending-requests-to-threads-via-channels"></span>
#### فرستادن درخواست‌ها به نخ‌ها از طریق Channelها

مشکل بعدی این است که closureهای داده‌شده به `thread::spawn` عملاً هیچ کاری
نمی‌کنند. در حال حاضر، closureای را که می‌خواهیم اجرا کنیم در متد `execute`
دریافت می‌کنیم. اما باید به `thread::spawn` یک closure برای اجرا بدهیم وقتی
هر `Worker` را در طول ساخت `ThreadPool` می‌سازیم.

می‌خواهیم structهای `Worker` که ساختیم کد برای اجرا را از یک صف در
`ThreadPool` بگیرند و آن کد را به نخ خود برای اجرا بفرستند.

channelهایی که در فصل ۱۶ آموختیم—راهی ساده برای ارتباط بین دو نخ—برای این
مورد استفاده کاملاً مناسب خواهند بود. از یک channel به‌عنوان صف jobها استفاده
می‌کنیم و `execute` یک job را از `ThreadPool` به نمونه‌های `Worker` می‌فرستد،
که job را به نخ خود می‌فرستد. این طرح است:

1. `ThreadPool` یک channel می‌سازد و sender آن را نگه می‌دارد.
2. هر `Worker` receiver را نگه می‌دارد.
3. یک struct جدید `Job` می‌سازیم که closureهایی را که می‌خواهیم از طریق
   channel بفرستیم نگه می‌دارد.
4. متد `execute` jobی را که می‌خواهد اجرا کند از طریق sender می‌فرستد.
5. در نخ خود، `Worker` روی receiver خود loop می‌زند و closureهای هر jobی را که
   دریافت می‌کند اجرا می‌کند.

بیایید با ساخت یک channel در `ThreadPool::new` و نگه‌داری sender در نمونهٔ
`ThreadPool` شروع کنیم، همان‌طور که در Listing 21-16 نشان داده شده است. struct
`Job` فعلاً چیزی نگه نمی‌دارد اما نوع آیتمی خواهد بود که از طریق channel
می‌فرستیم.

<Listing number="21-16" file-name="src/lib.rs" caption="تغییر `ThreadPool` برای ذخیرهٔ sender یک channel که نمونه‌های `Job` را منتقل می‌کند">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-16/src/lib.rs:here}}
```

</Listing>

در `ThreadPool::new` channel جدید خود را می‌سازیم و pool sender را نگه می‌دارد.
این کد با موفقیت کامپایل می‌شود.

بیایید تلاش کنیم یک receiver از channel را به هر `Worker` پاس دهیم وقتی pool
channel را می‌سازد. می‌دانیم می‌خواهیم از receiver در نخی که نمونه‌های
`Worker` spawn می‌کنند استفاده کنیم، پس به پارامتر `receiver` در closure
اشاره می‌کنیم. کد در Listing 21-17 کاملاً هنوز کامپایل نمی‌شود.

<Listing number="21-17" file-name="src/lib.rs" caption="پاس دادن receiver به هر `Worker`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-17/src/lib.rs:here}}
```

</Listing>

ما تغییرات کوچک و سرراستی انجام داده‌ایم: receiver را به `Worker::new` پاس
می‌دهیم و سپس درون closure از آن استفاده می‌کنیم.

وقتی تلاش می‌کنیم این کد را بررسی کنیم، این خطا را می‌گیریم:

```console
{{#include ../listings/ch21-web-server/listing-21-17/output.txt}}
```

کد تلاش می‌کند `receiver` را به چندین نمونهٔ `Worker` پاس دهد. این کار
نمی‌کند، همان‌طور که از فصل ۱۶ به یاد دارید: پیاده‌سازی channelی که راست
فراهم می‌کند چند _producer_، تک _consumer_ است. این به این معناست که نمی‌توانیم
صرفاً consumer end channel را clone کنیم تا این کد را رفع کنیم. همچنین
نمی‌خواهیم یک پیام را چند بار به چند consumer بفرستیم؛ می‌خواهیم یک لیست
پیام با چندین نمونهٔ `Worker` داشته باشیم به‌طوری که هر پیام یک بار پردازش
شود.

علاوه بر این، برداشتن یک job از صف channel شامل mutate کردن `receiver` است، پس
نخ‌ها به راهی ایمن برای اشتراک‌گذاری و تغییر `receiver` نیاز دارند؛ در غیر
این صورت ممکن است race conditionها (همان‌طور که در فصل ۱۶ پوشش داده شد) به
وجود آیند.

smart pointerهای thread-safe را که در فصل ۱۶ بحث شدند به یاد داشته باشید: برای
اشتراک‌گذاری ownership بین چندین نخ و اجازه دادن به نخ‌ها برای mutate کردن
مقدار، باید از `Arc<Mutex<T>>` استفاده کنیم. نوع `Arc` به چندین نمونهٔ
`Worker` اجازه می‌دهد receiver را own کنند و `Mutex` تضمین می‌کند که تنها یک
`Worker` در یک زمان jobی از receiver می‌گیرد. Listing 21-18 تغییراتی را که
نیاز داریم نشان می‌دهد.

<Listing number="21-18" file-name="src/lib.rs" caption="اشتراک‌گذاری receiver بین نمونه‌های `Worker` با استفاده از `Arc` و `Mutex`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-18/src/lib.rs:here}}
```

</Listing>

در `ThreadPool::new` receiver را در یک `Arc` و یک `Mutex` قرار می‌دهیم. برای
هر `Worker` جدید، `Arc` را clone می‌کنیم تا reference count را افزایش دهیم
تا نمونه‌های `Worker` بتوانند ownership receiver را به اشتراک بگذارند.

با این تغییرات، کد کامپایل می‌شود! ما داریم پیشرفت می‌کنیم!

<span id="implementing-the-execute-method"></span>
#### پیاده‌سازی متد `execute`

بیایید بالاخره متد `execute` را روی `ThreadPool` پیاده‌سازی کنیم. همچنین
`Job` را از یک struct به یک type alias برای یک trait object تغییر می‌دهیم که
نوع closureای را که `execute` دریافت می‌کند نگه می‌دارد. همان‌طور که در بخش
[«Type Synonyms and Type Aliases»][type-aliases]<!-- ignore --> در فصل ۲۰ بحث
شد، type aliasها به ما اجازه می‌دهند انواع طولانی را برای سهولت استفاده کوتاه‌تر
کنیم. Listing 21-19 را ببینید.

<Listing number="21-19" file-name="src/lib.rs" caption="ساخت یک type alias به نام `Job` برای یک `Box` که هر closure را نگه می‌دارد و سپس فرستادن job از طریق channel">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-19/src/lib.rs:here}}
```

</Listing>

پس از ساخت یک نمونهٔ `Job` جدید با استفاده از closureای که در `execute`
دریافت می‌کنیم، آن job را از طریق انتهای ارسال channel می‌فرستیم. ما `unwrap`
را روی `send` فراخوانی می‌کنیم برای حالتی که ارسال شکست بخورد. این ممکن است
رخ دهد مثلاً اگر تمام نخ‌های ما را از اجرا متوقف کنیم، به این معنا که
انتهای دریافت دیگر پیام‌های جدید دریافت نمی‌کند. در حال حاضر، نمی‌توانیم
نخ‌های خود را از اجرا متوقف کنیم: نخ‌های ما تا وقتی pool وجود دارد به اجرا
ادامه می‌دهند. دلیل استفاده از `unwrap` این است که می‌دانیم حالت شکست رخ
نمی‌دهد، اما کامپایلر این را نمی‌داند.

اما هنوز کاملاً تمام نشده! در `Worker`، closureای که به `thread::spawn` پاس
داده می‌شود همچنان تنها به انتهای دریافت channel _اشاره_ می‌کند. به‌جای آن،
باید closure برای همیشه loop بزند، از انتهای دریافت channel یک job بخواهد و
job را هنگامی که یکی دریافت می‌کند اجرا کند. بیایید تغییر نشان‌داده‌شده در
Listing 21-20 را روی `Worker::new` اعمال کنیم.

<Listing number="21-20" file-name="src/lib.rs" caption="دریافت و اجرای jobها در نخ نمونهٔ `Worker`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-20/src/lib.rs:here}}
```

</Listing>

اینجا اول `lock` را روی `receiver` فراخوانی می‌کنیم تا mutex را به‌دست آوریم
و سپس `unwrap` را برای panic کردن روی هر خطایی فراخوانی می‌کنیم. به‌دست آوردن
یک lock ممکن است شکست بخورد اگر mutex در وضعیت _poisoned_ باشد، که می‌تواند
رخ دهد اگر نخ دیگری در حالی که lock را نگه داشته بود panic کرده باشد به‌جای
رها کردن lock. در این وضعیت، فراخوانی `unwrap` برای اینکه این نخ panic کند
عمل صحیح است. آزادانه این `unwrap` را به یک `expect` با یک پیام خطای معنادار
برای خودتان تغییر دهید.

اگر lock روی mutex را به‌دست آوریم، `recv` را برای دریافت یک `Job` از channel
فراخوانی می‌کنیم. یک `unwrap` نهایی نیز از روی هر خطایی اینجا عبور می‌کند،
که ممکن است رخ دهد اگر نخی که sender را نگه داشته بود خاموش شده باشد، مشابه
آنچه متد `send` وقتی receiver خاموش می‌شود یک `Err` برمی‌گرداند.

فراخوانی `recv` بلوک می‌کند، پس اگر هنوز jobی نباشد، نخ فعلی منتظر می‌ماند
تا یک job در دسترس شود. `Mutex<T>` تضمین می‌کند که تنها یک نخ `Worker` در یک
زمان تلاش می‌کند یک job درخواست کند.

thread pool ما اکنون در وضعیت کارکرده است! یک `cargo run` به آن بدهید و چند
درخواست بفرستید:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-20
cargo run
make some requests to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field `workers` is never read
 --> src/lib.rs:7:5
  |
6 | pub struct ThreadPool {
  |            ---------- field in this struct
7 |     workers: Vec<Worker>,
  |     ^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: fields `id` and `thread` are never read
  --> src/lib.rs:48:5
   |
47 | struct Worker {
   |        ------ fields in this struct
48 |     id: usize,
   |     ^^
49 |     thread: thread::JoinHandle<()>,
   |     ^^^^^^

warning: `hello` (lib) generated 2 warnings
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4.91s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

موفقیت! اکنون یک thread pool داریم که اتصال‌ها را به‌طور asynchronous اجرا
می‌کند. هرگز بیش از چهار نخ ساخته نمی‌شود، پس سیستم ما تحت فشار قرار
نمی‌گیرد اگر سرور درخواست‌های بسیاری دریافت کند. اگر یک درخواست به _/sleep_
بفرستیم، سرور قادر خواهد بود دیگر درخواست‌ها را با داشتن نخ دیگری برای اجرای
آن‌ها پاسخ دهد.

> نکته: اگر _/sleep_ را در چندین پنجرهٔ مرورگر به‌طور همزمان باز کنید، ممکن
> است آن‌ها یکی پس از دیگری در فواصل پنج‌ثانیه‌ای بارگذاری شوند. برخی
> مرورگرهای وب چندین نمونهٔ از همان درخواست را به دلایل caching به‌طور سریالی
> اجرا می‌کنند. این محدودیت توسط وب‌سرور ما ایجاد نمی‌شود.

این زمان خوبی برای توقف و تفکر دربارهٔ این است که کد در Listingهای 21-18،
21-19 و 21-20 اگر به‌جای یک closure برای کاری که باید انجام شود از futureها
استفاده می‌کردیم چگونه متفاوت می‌بود. چه انواعی تغییر می‌کردند؟ signatureهای
متد چگونه متفاوت می‌شدند، اگر اصلاً؟ کدام بخش‌های کد یکسان می‌ماندند؟

پس از یادگیری حلقهٔ `while let` در فصل ۱۷ و فصل ۱۹، ممکن است تعجب کنید چرا
کد نخ `Worker` را همان‌طور که در Listing 21-21 نشان داده شده ننوشتیم.

<Listing number="21-21" file-name="src/lib.rs" caption="یک پیاده‌سازی جایگزین `Worker::new` با استفاده از `while let`">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-21/src/lib.rs:here}}
```

</Listing>

این کد کامپایل و اجرا می‌شود اما رفتار نخی مطلوب را به دست نمی‌دهد: یک
درخواست کند همچنان باعث می‌شود دیگر درخواست‌ها برای پردازش صبر کنند. دلیل
کمی ظریف است: struct `Mutex` هیچ متد `unlock` عمومی ندارد چون ownership lock
بر اساس lifetime `MutexGuard<T>` درون `LockResult<MutexGuard<T>>`ای که متد
`lock` برمی‌گرداند قرار دارد. در زمان کامپایل، borrow checker می‌تواند قانون
را enforce کند که یک منبع محافظت‌شده توسط یک `Mutex` نمی‌تواند بدون نگه داشتن
lock دسترسی پیدا کند. با این حال، این پیاده‌سازی همچنین می‌تواند باعث شود
lock طولانی‌تر از قصد نگه داشته شود اگر به lifetime `MutexGuard<T>` توجه
نکنیم.

کد در Listing 21-20 که از `let job =
receiver.lock().unwrap().recv().unwrap();` استفاده می‌کند کار می‌کند چون با
`let`، هر مقدار موقتی استفاده‌شده در expression سمت راست علامت مساوی بلافاصله
پس از پایان دستور `let` drop می‌شود. با این حال، `while let` (و `if let` و
`match`) مقادیر موقتی را تا پایان بلوک مرتبط drop نمی‌کنند. در Listing 21-21
lock برای مدت فراخوانی `job()` نگه داشته می‌شود، به این معنا که دیگر نمونه‌های
`Worker` نمی‌توانند job دریافت کنند.

[type-aliases]: ch20-03-advanced-types.html#type-synonyms-and-type-aliases
[integer-types]: ch03-02-data-types.html#integer-types
[moving-out-of-closures]: ch13-01-closures.html#moving-captured-values-out-of-closures
[builder]: ../std/thread/struct.Builder.html
[builder-spawn]: ../std/thread/struct.Builder.html#method.spawn
