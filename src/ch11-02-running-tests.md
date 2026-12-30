<span id="controlling-how-tests-are-run"></span>
## کنترل نحوهٔ اجرای تست‌ها

درست مانند اینکه `cargo run` کد شما را کامپایل و سپس binary حاصل را اجرا می‌کند، `cargo test` کد شما را در test mode کامپایل و binary test حاصل را اجرا می‌کند. behavior پیش‌فرض binary تولیدشده توسط `cargo test` اجرای تمام تست‌ها به‌طور parallel و capture کردن output تولیدشده در طول اجرای تست است که از نمایش output جلوگیری می‌کند و خواندن output مرتبط با نتایج تست را آسان‌تر می‌سازد. با این حال، می‌توانید گزینه‌های command line را برای تغییر این behavior پیش‌فرض مشخص کنید.

برخی گزینه‌های command line به `cargo test` می‌روند و برخی به binary test حاصل. برای جدا کردن این دو نوع آرگومان، آرگومان‌هایی که به `cargo test` می‌روند را پس از آن separator `--` و سپس آن‌هایی که به test binary می‌روند فهرست می‌کنید. اجرای `cargo test --help` گزینه‌هایی را که می‌توانید با `cargo test` استفاده کنید نمایش می‌دهد و اجرای `cargo test -- --help` گزینه‌هایی را که می‌توانید after separator استفاده کنید نمایش می‌دهد. این گزینه‌ها همچنین در [بخش “Tests” _The `rustc` Book_][tests] مستند شده‌اند.

[tests]: https://doc.rust-lang.org/rustc/tests/index.html

<span id="running-tests-in-parallel-or-consecutively"></span>
### اجرای تست‌ها به‌طور parallel یا متوالی

وقتی تست‌های متعددی اجرا می‌کنید، به‌طور پیش‌فرض آن‌ها با استفاده از threadها به‌طور parallel اجرا می‌شوند، به این معنی که سریع‌تر به پایان می‌رسند و feedback زودتر می‌گیرید. چون تست‌ها همزمان اجرا می‌شوند، باید مطمئن شوید تست‌های شما به یکدیگر یا به هر state مشترکی، از جمله environment مشترک مانند current working directory یا environment variableها وابسته نیستند.

برای مثال، فرض کنید هر تست شما کدی را اجرا می‌کند که فایلی روی disk به نام _test-output.txt_ ایجاد می‌کند و برخی داده را در آن فایل می‌نویسد. سپس هر تست دادهٔ در آن فایل را می‌خواند و assert می‌کند که فایل حاوی مقدار خاصی است که در هر تست متفاوت است. چون تست‌ها همزمان اجرا می‌شوند، یک تست ممکن است فایل را در فاصلهٔ بین نوشتن و خواندن فایل توسط تست دیگر overwrite کند. تست دوم سپس fail می‌شود، نه به این دلیل که کد incorrect است بلکه به این دلیل که تست‌ها هنگام اجرا به‌طور parallel در کار یکدیگر تداخل کرده‌اند. یک solution این است که مطمئن شوید هر تست به فایل متفاوتی می‌نویسد؛ solution دیگر اجرای تست‌ها یکی پس از دیگری است.

اگر نمی‌خواهید تست‌ها را به‌طور parallel اجرا کنید یا اگر کنترل fine-grainedتری روی تعداد threadهای استفاده‌شده می‌خواهید، می‌توانید flag `--test-threads` و تعداد threadهایی که می‌خواهید استفاده کنید را به test binary ارسال کنید. به مثال زیر توجه کنید:

```console
$ cargo test -- --test-threads=1
```

تعداد test threadها را به `1` تنظیم می‌کنیم و به برنامه می‌گوییم از هیچ parallelismی استفاده نکند. اجرای تست‌ها با یک thread طولانی‌تر از اجرای آن‌ها به‌طور parallel خواهد بود، اما تست‌ها اگر state مشترک داشته باشند در کار یکدیگر تداخل نمی‌کنند.

<span id="showing-function-output"></span>
### نمایش خروجی تابع

به‌طور پیش‌فرض، اگر تستی pass شود، کتابخانهٔ تست راست هر چیزی را که به standard output چاپ شده capture می‌کند. برای مثال، اگر در تست `println!` فراخوانی کنیم و تست pass شود، output `println!` را در terminal نمی‌بینیم؛ تنها خطی که نشان می‌دهد تست pass شده را می‌بینیم. اگر تستی fail شود، هر آنچه به standard output چاپ شده را به‌علاوهٔ بقیهٔ پیام failure می‌بینیم.

برای مثال، list 11-10 تابعی silly دارد که مقدار پارامتر خود را چاپ می‌کند و ۱۰ برمی‌گرداند، به‌علاوهٔ تستی که pass می‌شود و تستی که fail می‌شود.

<Listing number="11-10" file-name="src/lib.rs" caption="تست‌ها برای تابعی که `println!` را فراخوانی می‌کند">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-10/src/lib.rs}}
```

</Listing>

وقتی این تست‌ها را با `cargo test` اجرا می‌کنیم، output زیر را می‌بینیم:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-10/output.txt}}
```

توجه کنید در این output هیچ‌جا `I got the value 4` را که وقتی تست pass‌شده اجرا می‌شود چاپ می‌شود نمی‌بینیم. آن output capture شده است. output از تستی که fail شد، `I got the value 8`، در بخش خلاصهٔ test output ظاهر می‌شود که همچنین cause test failure را نشان می‌دهد.

اگر بخواهیم printed valueها را برای تست‌های passing نیز ببینیم، می‌توانیم به راست بگوییم output تست‌های successful را نیز با `--show-output` نمایش دهد:

```console
$ cargo test -- --show-output
```

وقتی تست‌های list 11-10 را دوباره با flag `--show-output` اجرا می‌کنیم، output زیر را می‌بینیم:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-01-show-output/output.txt}}
```

<span id="running-a-subset-of-tests-by-name"></span>
### اجرای زیرمجموعهٔ تست‌ها با نام

اجرای full test suite گاهی وقت‌گیر است. اگر روی کد در بخش خاصی کار می‌کنید، ممکن است بخواهید تنها تست‌های مربوط به آن کد را اجرا کنید. می‌توانید با پاس دادن `cargo test` نام یا نام‌های تست(های)ی که می‌خواهید اجرا کنید به‌عنوان آرگومان انتخاب کنید کدام تست‌ها اجرا شوند.

برای نشان دادن چگونگی اجرای زیرمجموعهٔ تست‌ها، اول سه تست برای تابع `add_two` خود ایجاد می‌کنیم، همان‌طور که در list 11-11 نشان داده شده، و انتخاب می‌کنیم کدام را اجرا کنیم.

<Listing number="11-11" file-name="src/lib.rs" caption="سه تست با سه نام متفاوت">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-11/src/lib.rs}}
```

</Listing>

اگر تست‌ها را بدون پاس دادن هیچ آرگومانی اجرا کنیم، همان‌طور که پیش‌تر دیدیم، تمام تست‌ها به‌طور parallel اجرا می‌شوند:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-11/output.txt}}
```

<span id="running-single-tests"></span>
#### اجرای تست‌های تکی

می‌توانیم نام هر تابع تست را به `cargo test` پاس دهیم تا تنها آن تست اجرا شود:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-02-single-test/output.txt}}
```

تنها تست با نام `one_hundred` اجرا شد؛ دو تست دیگر با آن نام match نکردند. خروجی تست به ما می‌گوید تست‌های بیشتری که اجرا نشدند داشتیم با نمایش `2 filtered out` در پایان.

نمی‌توانیم نام‌های چند تست را به این شکل مشخص کنیم؛ تنها اولین مقدار داده‌شده به `cargo test` استفاده می‌شود. اما راهی برای اجرای چند تست وجود دارد.

<span id="filtering-to-run-multiple-tests"></span>
#### فیلتر کردن برای اجرای چند تست

می‌توانیم بخشی از نام تست را مشخص کنیم و هر تستی که نامش با آن مقدار match شود اجرا خواهد شد. برای مثال، چون نام دو تست ما حاوی `add` است، می‌توانیم آن دو را با اجرای `cargo test add` اجرا کنیم:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-03-multiple-tests/output.txt}}
```

این دستور تمام تست‌هایی که `add` در نامشان دارند را اجرا کرد و تست `one_hundred` را filter کرد. همچنین توجه کنید ماژولی که تست در آن ظاهر می‌شود بخشی از نام تست می‌شود، بنابراین می‌توانیم تمام تست‌ها در ماژولی را با filter کردن روی نام ماژول اجرا کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-some-tests-unless-specifically-requested"></a>

<span id="ignoring-tests-unless-specifically-requested"></span>
### نادیده گرفتن تست‌ها مگر اینکه به‌طور خاص درخواست شوند

گاهی چند تست خاص می‌توانند برای اجرا بسیار time-consuming باشند، بنابراین ممکن است بخواهید آن‌ها را در بیشتر اجرای `cargo test` exclude کنید. به جای فهرست کردن به‌عنوان آرگومان تمام تست‌هایی که می‌خواهید اجرا کنید، می‌توانید تست‌های time-consuming را با استفاده از attribute `ignore` annotate کنید تا آن‌ها را exclude کنید، به این شکل:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/src/lib.rs:here}}
```

پس از `#[test]`، خط `#[ignore]` را به تستی که می‌خواهیم exclude کنیم اضافه می‌کنیم. حال وقتی تست‌های خود را اجرا می‌کنیم، `it_works` اجرا می‌شود اما `expensive_test` نه:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/output.txt}}
```

تابع `expensive_test` به‌عنوان `ignored` فهرست شده. اگر بخواهیم تنها تست‌های ignored را اجرا کنیم، می‌توانیم از `cargo test -- --ignored` استفاده کنیم:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-04-running-ignored/output.txt}}
```

با کنترل کردن کدام تست‌ها اجرا می‌شوند، می‌توانید مطمئن شوید نتایج `cargo test` شما به‌سرعت برگردانده می‌شوند. وقتی به نقطه‌ای می‌رسید که بررسی نتایج تست‌های `ignored` make sense می‌کند و وقت برای انتظار نتایج دارید، می‌توانید `cargo test -- --ignored` را به جای آن اجرا کنید. اگر بخواهید تمام تست‌ها را چه ignored چه نه اجرا کنید، می‌توانید `cargo test -- --include-ignored` را اجرا کنید.
