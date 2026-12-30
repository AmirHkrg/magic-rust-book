## استفاده از نخ‌ها برای اجرای کد به‌طور همزمان

در بیشتر سیستم‌عامل‌های امروزی، کد یک برنامهٔ اجراشده در یک
_فرآیند_ اجرا می‌شود و سیستم‌عامل چندین فرآیند را همزمان مدیریت می‌کند.
درون یک برنامه، می‌توانید بخش‌های مستقلی داشته باشید که همزمان اجرا
می‌شوند. ویژگی‌هایی که این بخش‌های مستقل را اجرا می‌کنند _نخ_ نامیده
می‌شوند. برای مثال، یک وب‌سرور می‌تواند چندین نخ داشته باشد تا بتواند
همزمان به بیش از یک درخواست پاسخ دهد.

تقسیم محاسبات برنامهٔ شما به چندین نخ برای اجرای چندین کار همزمان
می‌تواند کارایی را بهبود دهد، اما پیچیدگی هم اضافه می‌کند. از آنجا که
نخ‌ها می‌توانند همزمان اجرا شوند، هیچ تضمین ذاتی دربارهٔ ترتیب اجرای
بخش‌های کد شما روی نخ‌های مختلف وجود ندارد. این می‌تواند به مشکلاتی
منجر شود، مانند:

- شرایط رقابتی (race condition)، که در آن نخ‌ها به داده یا منابع به
  ترتیبی ناسازگار دسترسی دارند
- بن‌بست (deadlock)، که در آن دو نخ منتظر یکدیگر هستند و هیچ‌کدام
  نمی‌توانند ادامه دهند
- باگ‌هایی که تنها در شرایط خاص رخ می‌دهند و بازتولید و رفع آن‌ها سخت
  است

راست تلاش می‌کند اثرات منفی استفاده از نخ‌ها را کاهش دهد، اما
برنامه‌نویسی در context چندنخی همچنان نیازمند تفکر دقیق و ساختار کدی
متفاوت از برنامه‌های تک‌نخی است.

زبان‌های برنامه‌نویسی نخ‌ها را به چند روش مختلف پیاده‌سازی می‌کنند و
بسیاری از سیستم‌عامل‌ها APIای فراهم می‌کنند که زبان برنامه‌نویسی
می‌تواند برای ایجاد نخ‌های جدید فراخوانی کند. کتابخانهٔ استاندارد راست
از مدل _1:1_ پیاده‌سازی نخ استفاده می‌کند، که در آن یک برنامه برای هر نخ
زبانی یک نخ سیستم‌عاملی استفاده می‌کند. crateهایی وجود دارند که مدل‌های
دیگری از threading را پیاده‌سازی می‌کنند که trade-offهای متفاوتی نسبت به
مدل 1:1 دارند. (سیستم async راست، که در فصل بعد خواهیم دید، رویکرد دیگری
به concurrency نیز فراهم می‌کند.)

### ایجاد یک نخ جدید با `spawn`

برای ایجاد یک نخ جدید، تابع `thread::spawn` را فراخوانی می‌کنیم و به آن
یک closure (در فصل ۱۳ دربارهٔ closureها صحبت کردیم) حاوی کدی که می‌خواهیم
در نخ جدید اجرا شود می‌دهیم. مثال در Listing 16-1 متنی را از یک نخ اصلی
و متن دیگری را از یک نخ جدید چاپ می‌کند.

<Listing number="16-1" file-name="src/main.rs" caption="Creating a new thread to print one thing while the main thread prints something else">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-01/src/main.rs}}
```

</Listing>

توجه داشته باشید وقتی نخ اصلی یک برنامهٔ راست به پایان می‌رسد، تمام نخ‌های
spawn شده، چه به اجرای خود پایان داده باشند چه نه، خاموش می‌شوند. خروجی
این برنامه ممکن است هر بار کمی متفاوت باشد، اما مشابه موارد زیر خواهد
بود:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
```

فراخوانی‌های `thread::sleep` یک نخ را مجبور می‌کنند اجرای خود را برای
مدت کوتاهی متوقف کند، که به نخ دیگر اجازهٔ اجرا می‌دهد. نخ‌ها احتمالاً
به نوبت اجرا می‌شوند، اما این تضمین نشده است: بستگی دارد سیستم‌عامل شما
نخ‌ها را چگونه schedule کند. در این اجرا، نخ اصلی ابتدا چاپ کرد، حتی
اگر دستور چاپ از نخ spawn شده در کد اول ظاهر شده باشد. و حتی اگر به نخ
spawn شده گفتیم تا وقتی `i` برابر `9` است چاپ کند، تنها تا `5` رسید
پیش از آنکه نخ اصلی خاموش شود.

اگر این کد را اجرا کنید و تنها خروجی از نخ اصلی را ببینید، یا هیچ
overlapی نبینید، تلاش کنید اعداد در بازه‌ها را افزایش دهید تا
فرصت‌های بیشتری برای سیستم‌عامل جهت جابه‌جایی بین نخ‌ها فراهم شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="waiting-for-all-threads-to-finish-using-join-handles"></a>

### انتظار برای پایان تمام نخ‌ها

کد در Listing 16-1 نه‌تنها در بیشتر مواقع نخ spawn شده را زودتر از موعد
متوقف می‌کند به دلیل پایان نخ اصلی، بلکه از آنجا که هیچ تضمینی دربارهٔ
ترتیب اجرای نخ‌ها وجود ندارد، نمی‌توانیم تضمین کنیم نخ spawn شده اصلاً
اجرا شود!

می‌توانیم مشکل عدم اجرای نخ spawn شده یا پایان زودرس آن را با ذخیرهٔ
مقدار بازگشتی `thread::spawn` در یک متغیر برطرف کنیم. نوع بازگشتی
`thread::spawn` برابر `JoinHandle<T>` است. یک `JoinHandle<T>` یک مقدار
owned است که وقتی متد `join` را روی آن فراخوانی کنیم، منتظر پایان نخ آن
می‌ماند. Listing 16-2 نشان می‌دهد چگونه `JoinHandle<T>` نخی را که در
Listing 16-1 ایجاد کردیم استفاده کنیم و `join` را فراخوانی کنیم تا
مطمئن شویم نخ spawn شده پیش از خروج `main` به پایان می‌رسد.

<Listing number="16-2" file-name="src/main.rs" caption="Saving a `JoinHandle<T>` from `thread::spawn` to guarantee the thread is run to completion">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-02/src/main.rs}}
```

</Listing>

فراخوانی `join` روی handle نخی را که هم‌اکنون در حال اجراست بلوک می‌کند
تا وقتی نخ نمایندگی‌شده توسط handle پایان یابد. _بلوک کردن_ یک نخ یعنی
آن نخ از انجام کار یا خروج جلوگیری می‌شود. از آنجا که فراخوانی `join`
را پس از حلقهٔ `for` نخ اصلی گذاشته‌ایم، اجرای Listing 16-2 باید خروجی
مشابه زیر تولید کند:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```

دو نخ همچنان به نوبت اجرا می‌شوند، اما نخ اصلی به دلیل فراخوانی
`handle.join()` منتظر می‌ماند و تا وقتی نخ spawn شده به پایان نرسد خارج
نمی‌شود.

اما ببینیم وقتی `handle.join()` را به جای آن پیش از حلقهٔ `for` در
`main` منتقل کنیم، همان‌طور که در زیر آمده، چه اتفاقی می‌افتد:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/no-listing-01-join-too-early/src/main.rs}}
```

</Listing>

نخ اصلی منتظر پایان نخ spawn شده می‌ماند و سپس حلقهٔ `for` خود را اجرا
می‌کند، بنابراین خروجی دیگر interleaved نخواهد بود، همان‌طور که در اینجا
نشان داده شده:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the spawned thread!
hi number 2 from the spawned thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 3 from the main thread!
hi number 4 from the main thread!
```

جزئیات کوچک، مانند جایی که `join` فراخوانی می‌شود، می‌تواند بر اینکه
آیا نخ‌های شما همزمان اجرا می‌شوند یا نه اثر بگذارد.

### استفاده از closureهای `move` با نخ‌ها

اغلب از کلمهٔ کلیدی `move` با closureهایی که به `thread::spawn` پاس
می‌دهیم استفاده می‌کنیم زیرا closure سپس ownership مقادیری را که از
محیط استفاده می‌کند به‌دست می‌آورد، بنابراین ownership آن مقادیر از یک
نخ به نخ دیگر منتقل می‌شود. در [«Capture کردن referenceها یا انتقال
ownership»][capture]<!-- ignore --> در فصل ۱۳، دربارهٔ `move` در context
closureها بحث کردیم. حال بیشتر روی تعامل بین `move` و `thread::spawn`
تمرکز می‌کنیم.

توجه داشته باشید در Listing 16-1 closureای که به `thread::spawn` پاس
می‌دهیم هیچ آرگومانی نمی‌گیرد: ما از هیچ داده‌ای از نخ اصلی در کد نخ
spawn شده استفاده نمی‌کنیم. برای استفاده از دادهٔ نخ اصلی در نخ spawn
شده، closure نخ spawn شده باید مقادیری را که نیاز دارد capture کند. Listing
16-3 تلاشی را برای ایجاد یک vector در نخ اصلی و استفاده از آن در نخ spawn
شده نشان می‌دهد. با این حال، هنوز کار نخواهد کرد، همان‌طور که در لحظه
خواهید دید.

<Listing number="16-3" file-name="src/main.rs" caption="Attempting to use a vector created by the main thread in another thread">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-03/src/main.rs}}
```

</Listing>

closure از `v` استفاده می‌کند، بنابراین `v` را capture می‌کند و بخشی از
محیط closure می‌شود. از آنجا که `thread::spawn` این closure را در یک
نخ جدید اجرا می‌کند، باید بتوانیم در آن نخ جدید به `v` دسترسی داشته
باشیم. اما وقتی این مثال را compile می‌کنیم، این خطا را دریافت می‌کنیم:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-03/output.txt}}
```

راست _استنباط می‌کند_ چگونه `v` را capture کند و از آنجا که `println!`
تنها به یک reference به `v` نیاز دارد، closure تلاش می‌کند `v` را borrow
کند. با این حال، مشکلی وجود دارد: راست نمی‌تواند بگوید نخ spawn شده
چقدر اجرا خواهد شد، بنابراین نمی‌داند آیا reference به `v` همیشه معتبر
خواهد بود یا نه.

Listing 16-4 سناریویی را نشان می‌دهد که احتمالاً reference به `v`
نامعتبر خواهد بود.

<Listing number="16-4" file-name="src/main.rs" caption="A thread with a closure that attempts to capture a reference to `v` from a main thread that drops `v`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-04/src/main.rs}}
```

</Listing>

اگر راست به ما اجازه می‌داد این کد را اجرا کنیم، احتمال داشت نخ spawn
شده بلافاصله در پس‌زمینه قرار گیرد بدون آنکه اصلاً اجرا شود. نخ spawn
شده درون خود referenceای به `v` دارد، اما نخ اصلی بلافاصله `v` را با
استفاده از تابع `drop` که در فصل ۱۵ بحث کردیم drop می‌کند. سپس، وقتی
نخ spawn شده شروع به اجرا می‌کند، `v` دیگر معتبر نیست، بنابراین reference
به آن نیز نامعتبر است. اوه نه!

برای رفع خطای کامپایل در Listing 16-3، می‌توانیم از توصیهٔ پیام خطا
استفاده کنیم:

<!-- manual-regeneration
after automatic regeneration, look at listings/ch16-fearless-concurrency/listing-16-03/output.txt and copy the relevant part
-->

```text
help: to force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
  |
6 |     let handle = thread::spawn(move || {
  |                                ++++
```

با افزودن کلمهٔ کلیدی `move` پیش از closure، closure را مجبور می‌کنیم
ownership مقادیری را که استفاده می‌کند به‌دست گیرد به‌جای اینکه به راست
اجازه دهیم استنباط کند باید مقادیر را borrow کند. تغییر Listing 16-3 که
در Listing 16-5 نشان داده شده compile می‌شود و همان‌طور که می‌خواهیم
اجرا می‌شود.

<Listing number="16-5" file-name="src/main.rs" caption="Using the `move` keyword to force a closure to take ownership of the values it uses">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-05/src/main.rs}}
```

</Listing>

ممکن است وسوسه شویم همین کار را برای رفع کد در Listing 16-4 که در آن
نخ اصلی `drop` را فراخوانی کرد با استفاده از یک move closure انجام دهیم.
با این حال، این رفع کار نخواهد کرد زیرا آنچه Listing 16-4 تلاش می‌کند
انجام دهد به دلیل دیگری مجاز نیست. اگر `move` را به closure اضافه کنیم،
`v` را به محیط closure move می‌کنیم و دیگر نمی‌توانیم در نخ اصلی `drop`
را روی آن فراخوانی کنیم. به جای آن این خطای کامپایلر را دریافت می‌کنیم:

```console
{{#include ../listings/ch16-fearless-concurrency/output-only-01-move-drop/output.txt}}
```

قوانین مالکیت راست دوباره ما را نجات دادند! ما از کد در Listing 16-3
خطا گرفتیم زیرا راست محافظه‌کارانه عمل می‌کرد و تنها `v` را برای نخ
borrow می‌کرد، که به این معنی بود نخ اصلی به‌طور نظری می‌توانست reference
نخ spawn شده را نامعتبر کند. با گفتن به راست که ownership `v` را به نخ
spawn شده move کند، تضمین می‌کنیم به راست که نخ اصلی دیگر از `v`
استفاده نخواهد کرد. اگر Listing 16-4 را به همین روش تغییر دهیم، سپس
هنگام تلاش برای استفاده از `v` در نخ اصلی قوانین مالکیت را نقض
می‌کنیم. کلمهٔ کلیدی `move` پیش‌فرض محافظه‌کارانهٔ راست مبنی بر borrowing
را override می‌کند؛ به ما اجازه نمی‌دهد قوانین مالکیت را نقض کنیم.

حال که دربارهٔ اینکه نخ چیست و متدهای فراهم‌شده توسط API نخ صحبت کردیم،
بیایید به چند سناریو نگاه کنیم که در آن می‌توانیم از نخ‌ها استفاده کنیم.

[capture]: ch13-01-closures.html#capturing-references-or-moving-ownership

Wait final line link. Keep as original. Good. Need ensure no extra. The file ends with link. Done.

But check "Thread" capitalization in output? The original had "Thread" maybe in text? no. Fine.

Let's verify line count and no accidental issues.<|end|><|start|><|start|>assistant to=bash<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="command">
cd /home/alireza/RustProjects/magic-rust-book && wc -l src/ch16-01-threads.md && grep -c "نخ" src/ch16-01-threads.md