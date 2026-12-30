<span id="unrecoverable-errors-with-panic"></span>
## خطاهای unrecoverable با `panic!`

گاهی اتفاقات بدی در کد شما رخ می‌دهد و هیچ کاری نمی‌توانید دربارهٔ آن بکنید. در این موارد، راست ماکرو `panic!` دارد. دو راه برای ایجاد panic در عمل وجود دارد: با انجام actionی که باعث panic کد ما می‌شود (مانند دسترسی به آرایه فراتر از انتها) یا با فراخوانی صریح ماکرو `panic!`. در هر دو مورد، panicی در برنامهٔ ما ایجاد می‌کنیم. به‌طور پیش‌فرض، این panicها پیام شکست را چاپ می‌کنند، unwind می‌کنند، stack را پاک‌سازی می‌کنند و خارج می‌شوند. از طریق environment variable، همچنین می‌توانید راست را وادار کنید call stack را هنگام panic نمایش دهد تا ردیابی منبع panic آسان‌تر شود.

<span id="unwinding-the-stack-or-aborting-in-response-to-a-panic"></span>
> ### unwind کردن stack یا abort کردن در پاسخ به panic
>
> به‌طور پیش‌فرض، وقتی panic رخ می‌دهد، برنامه شروع به _unwind_ کردن می‌کند، به این معنی که راست به عقب در stack بالا می‌رود و داده را از هر تابعی که مواجه می‌شود پاک‌سازی می‌کند. با این حال، بالا رفتن و پاک‌سازی کار زیادی است. بنابراین راست به شما اجازه می‌دهد جایگزین فوری _aborting_ را انتخاب کنید که برنامه را بدون پاک‌سازی خاتمه می‌دهد.
>
> حافظه‌ای که برنامه استفاده می‌کرد سپس باید توسط سیستم‌عامل پاک‌سازی شود. اگر در پروژهٔ خود نیاز دارید binary حاصل را تا حد ممکن کوچک کنید، می‌توانید از unwind به aborting upon panic با افزودن `panic = 'abort'` به بخش‌های `[profile]` مناسب در فایل _Cargo.toml_ خود سوییچ کنید. برای مثال، اگر می‌خواهید در release mode upon panic abort کنید، این را اضافه کنید:
>
> ```toml
> [profile.release]
> panic = 'abort'
> ```

بیایید تلاش کنیم `panic!` را در برنامهٔ ساده‌ای فراخوانی کنیم:

<Listing file-name="src/main.rs">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-01-panic/src/main.rs}}
```

</Listing>

هنگام اجرای برنامه، چیزی شبیه این خواهید دید:

```console
{{#include ../listings/ch09-error-handling/no-listing-01-panic/output.txt}}
```

فراخوانی `panic!` باعث پیام خطای موجود در دو خط آخر می‌شود. خط اول پیام panic ما و محل آن در source code ما را نشان می‌دهد: _src/main.rs:2:5_ به این معنی است که خط دوم، کاراکتر پنجم فایل _src/main.rs_ ما است.

در این مورد، خط نشان داده‌شده بخشی از کد ما است و اگر به آن خط برویم، ماکرو `panic!` را می‌بینیم. در موارد دیگر، فراخوانی `panic!` ممکن است در کدی باشد که کد ما فراخوانی می‌کند و filename و line number گزارش‌شده توسط پیام خطا کد کسی دیگر خواهد بود که ماکرو `panic!` در آن فراخوانی شده، نه خط کد ما که در نهایت به فراخوانی `panic!` منجر شد.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-a-panic-backtrace"></a>

ما می‌توانیم از backtrace توابعی که فراخوانی `panic!` از آن‌ها آمده استفاده کنیم تا بخشی از کد ما که مشکل ایجاد می‌کند را بیابیم. برای فهم چگونگی استفاده از `panic!` backtrace، بیایید به مثال دیگری نگاه کنیم و ببینیم وقتی فراخوانی `panic!` از library به دلیل bug در کد ما می‌آید (نه از کد ما که مستقیماً ماکرو را فراخوانی می‌کند) چگونه است. list 9-1 کدی دارد که تلاش می‌کند به index در vector فراتر از محدودهٔ indexهای معتبر دسترسی یابد.

<Listing number="9-1" file-name="src/main.rs" caption="تلاش برای دسترسی به عنصری فراتر از انتهای vector، که باعث فراخوانی `panic!` می‌شود">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-01/src/main.rs}}
```

</Listing>

در اینجا، ما تلاش می‌کنیم به صدمین عنصر vector خود دسترسی یابیم (که در index 99 است زیرا indexing از صفر شروع می‌شود)، اما vector تنها سه عنصر دارد. در این وضعیت، راست panic می‌کند. استفاده از `[]` supposed to عنصری را برگرداند، اما اگر index نامعتبری پاس دهید، هیچ عنصری وجود ندارد که راست بتواند اینجا برگرداند که درست باشد.

در C، تلاش برای خواندن فراتر از انتهای ساختار داده behavior undefined است. ممکن است هر آنچه در location حافظه‌ای که به آن عنصر در ساختار داده مربوط می‌شود بگیرید، حتی اگر حافظه به آن ساختار تعلق نداشته باشد. این _buffer overread_ نامیده می‌شود و می‌تواند منجر به security vulnerability شود اگر attacker بتواند index را به گونه‌ای manipulate کند که داده‌ای را که نباید بتواند بخواند و پس از ساختار داده ذخیره شده را بخواند.

برای محافظت برنامهٔ شما از این نوع vulnerability، اگر تلاش کنید عنصری را در indexای که وجود ندارد بخوانید، راست execution را متوقف می‌کند و از ادامهٔ کار خودداری می‌کند. بیایید امتحان کنیم و ببینیم:

```console
{{#include ../listings/ch09-error-handling/listing-09-01/output.txt}}
```

این خطا به خط ۴ _main.rs_ ما اشاره می‌کند که در آن تلاش می‌کنیم به index 99 vector در `v` دسترسی یابیم.

خط `note:` به ما می‌گوید می‌توانیم environment variable `RUST_BACKTRACE` را برای گرفتن backtrace exactly what happened to cause the error تنظیم کنیم. _backtrace_ فهرستی از تمام توابعی است که برای رسیدن به این نقطه فراخوانی شده‌اند. Backtraceها در راست مانند دیگر زبان‌ها کار می‌کنند: کلید خواندن backtrace شروع از بالا و خواندن تا وقتی که فایل‌هایی که خود نوشته‌اید را ببینید. آن نقطه جایی است که مشکل originated. خطوط بالای آن نقطه کدی هستند که کد شما فراخوانی کرده؛ خطوط پایین کدی هستند که کد شما را فراخوانی کرده‌اند. این خطوط قبل و بعد ممکن است شامل core Rust code، standard library code یا crateهایی که استفاده می‌کنید باشند. بیایید تلاش کنیم backtrace را با تنظیم environment variable `RUST_BACKTRACE` به هر مقداری جز `0` بگیریم. list 9-2 خروجی مشابه چیزی که خواهید دید را نشان می‌دهد.

<!-- manual-regeneration
cd listings/ch09-error-handling/listing-09-01
RUST_BACKTRACE=1 cargo run
copy the backtrace output below
check the backtrace number mentioned in the text below the listing
-->

<Listing number="9-2" caption="backtrace تولیدشده توسط فراخوانی `panic!` نمایش داده‌شده هنگامی که environment variable `RUST_BACKTRACE` تنظیم شده است">

```console
$ RUST_BACKTRACE=1 cargo run
thread 'main' panicked at src/main.rs:4:6:
index out of bounds: the len is 3 but the index is 99
stack backtrace:
   0: rust_begin_unwind
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/std/src/panicking.rs:692:5
   1: core::panicking::panic_fmt
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:75:14
   2: core::panicking::panic_bounds_check
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:273:5
   3: <usize as core::slice::index::SliceIndex<[T]>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:274:10
   4: core::slice::index::<impl core::ops::index::Index<I> for [T]>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:16:9
   5: <alloc::vec::Vec<T,A> as core::ops::index::Index<I>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/alloc/src/vec/mod.rs:3361:9
   6: panic::main
             at ./src/main.rs:4:6
   7: core::ops::function::FnOnce::call_once
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/ops/function.rs:250:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```

</Listing>

That’s a lot of output! خروجی دقیقی که می‌بینید ممکن است بسته به سیستم‌عامل و نسخهٔ راست متفاوت باشد. برای گرفتن backtrace با این اطلاعات، debug symbolها باید enabled باشند. Debug symbolها به‌طور پیش‌فرض هنگام استفاده از `cargo build` یا `cargo run` بدون flag `--release` enabled هستند، همان‌طور که اینجا داریم.

در خروجی list 9-2، خط ۶ backtrace به خط در پروژهٔ ما که مشکل ایجاد می‌کند اشاره می‌کند: خط ۴ _src/main.rs_. اگر نمی‌خواهیم برنامهٔ ما panic کند، باید تحقیق خود را از location اشاره‌شده توسط اولین خطی که فایلی که خود نوشته‌ایم را ذکر می‌کند شروع کنیم. در list 9-1، جایی که deliberateاً کدی نوشتیم که panic می‌کند، راه حل panic نوشتن کدی نیست که عنصری فراتر از محدودهٔ indexهای vector درخواست کند. وقتی کد شما در آینده panic می‌کند، باید بفهمید کد چه actionی را با چه مقدارهایی انجام می‌دهد که باعث panic می‌شود و کد به جای آن باید چه کاری انجام دهد.

ما به `panic!` و زمانی که باید و نباید از `panic!` برای مدیریت شرایط خطا استفاده کنیم در بخش [«`panic!` یا Not `panic!`»][to-panic-or-not-to-panic]<!-- ignore --> بعداً در این فصل بازمی‌گردیم. در ادامه، نگاه می‌کنیم چگونه از خطا با استفاده از `Result` recover کنیم.

[to-panic-or-not-to-panic]: ch09-03-to-panic-or-not-to-panic.html#to-panic-or-not-to-panic
