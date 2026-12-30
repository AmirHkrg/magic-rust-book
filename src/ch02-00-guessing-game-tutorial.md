<span id="programming-a-guessing-game"></span>
# برنامه‌نویسی یک بازی حدس عدد

بیایید با کار روی یک پروژهٔ عملی با هم وارد راست شویم! این فصل با نشان دادن نحوهٔ استفاده از آن‌ها در یک برنامهٔ واقعی، شما را با چند مفهوم رایج راست آشنا می‌کند. شما دربارهٔ `let`، `match`، متدها، توابع associated، crateهای خارجی و موارد دیگر یاد خواهید گرفت! در فصل‌های بعدی، این ایده‌ها را با جزئیات بیشتری بررسی می‌کنیم. در این فصل، فقط مبانی را تمرین می‌کنید.

ما یک مسئلهٔ کلاسیک برنامه‌نویسی برای تازه‌کاران را پیاده‌سازی می‌کنیم: بازی حدس عدد. نحوهٔ کار آن این است: برنامه یک عدد صحیح تصادفی بین ۱ تا ۱۰۰ تولید می‌کند. سپس از بازیکن می‌خواهد حدسی وارد کند. پس از وارد کردن حدس، برنامه نشان می‌دهد آیا حدس خیلی کم یا خیلی زیاد است. اگر حدس درست باشد، بازی پیام تبریک چاپ می‌کند و خارج می‌شود.

<span id="setting-up-a-new-project"></span>
## راه‌اندازی پروژهٔ جدید

برای راه‌اندازی پروژهٔ جدید، به پوشهٔ _projects_ که در فصل ۱ ساختید بروید و پروژهٔ جدیدی با Cargo بسازید، مانند:

```console
$ cargo new guessing_game
$ cd guessing_game
```

دستور اول، `cargo new`، نام پروژه (`guessing_game`) را به‌عنوان اولین آرگومان می‌گیرد. دستور دوم به پوشهٔ پروژهٔ جدید تغییر مسیر می‌دهد.

فایل تولیدشدهٔ _Cargo.toml_ را ببینید:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial
rm -rf no-listing-01-cargo-new
cargo new no-listing-01-cargo-new --name guessing_game
cd no-listing-01-cargo-new
cargo run > output.txt 2>&1
cd ../../..
-->

<span class="filename">Filename: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/Cargo.toml}}
```

همان‌طور که در فصل ۱ دیدید، `cargo new` یک برنامهٔ «درود، دنیا!» برای شما تولید می‌کند. فایل _src/main.rs_ را بررسی کنید:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/src/main.rs}}
```

اکنون بیایید این برنامهٔ «درود، دنیا!» را در یک گام کامپایل کرده و اجرا کنیم با دستور `cargo run`:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/output.txt}}
```

دستور `run` وقتی نیاز دارید به‌سرعت روی پروژه تکرار کنید مفید است، همان‌طور که در این بازی انجام می‌دهیم، هر تکرار را پیش از رفتن به بعدی به‌سرعت تست می‌کنیم.

فایل _src/main.rs_ را دوباره باز کنید. تمام کد را در این فایل خواهید نوشت.

<span id="processing-a-guess"></span>
## پردازش یک حدس

اولین بخش برنامهٔ بازی حدس عدد از کاربر ورودی می‌گیرد، آن ورودی را پردازش می‌کند و بررسی می‌کند که ورودی در فرم مورد انتظار باشد. برای شروع، به بازیکن اجازه می‌دهیم حدسی وارد کند. کد list 2-1 را در _src/main.rs_ وارد کنید.

<Listing number="2-1" file-name="src/main.rs" caption="کدی که حدس را از کاربر می‌گیرد و چاپ می‌کند">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:all}}
```

</Listing>

این کد اطلاعات زیادی دارد، پس بیایید خط به خط بررسی کنیم. برای گرفتن ورودی کاربر و سپس چاپ نتیجه به‌عنوان خروجی، باید کتابخانهٔ ورودی/خروجی `io` را به scope بیاوریم. کتابخانهٔ `io` از کتابخانهٔ استاندارد، `std`، می‌آید:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:io}}
```

به‌طور پیش‌فرض، راست مجموعه‌ای از آیتم‌ها را که در کتابخانهٔ استاندارد تعریف شده‌اند به scope هر برنامه می‌آورد. این مجموعه _prelude_ نامیده می‌شود و می‌توانید همهٔ آن را در [مستندات کتابخانهٔ استاندارد][prelude] ببینید.

اگر نوعی که می‌خواهید استفاده کنید در prelude نباشد، باید آن نوع را به‌طور صریح با دستور `use` به scope بیاورید. استفاده از کتابخانهٔ `std::io` ویژگی‌های مفید بسیاری فراهم می‌کند، از جمله توانایی پذیرش ورودی کاربر.

همان‌طور که در فصل ۱ دیدید، تابع `main` نقطهٔ ورود به برنامه است:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:main}}
```

فرمت `fn` یک تابع جدید اعلان می‌کند؛ پرانتزها، `()`، نشان می‌دهند هیچ پارامتری ندارد؛ و آکولاد، `{`، بدنهٔ تابع را شروع می‌کند.

همان‌طور که در فصل ۱ نیز یاد گرفتید، `println!` یک ماکرو است که رشته‌ای را روی صفحه چاپ می‌کند:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print}}
```

این کد یک prompt چاپ می‌کند که بیان می‌کند بازی چیست و از کاربر ورودی می‌خواهد.

<span id="storing-values-with-variables"></span>
### ذخیرهٔ مقادیر با متغیرها

سپس یک _متغیر_ برای ذخیرهٔ ورودی کاربر ایجاد می‌کنیم، مانند:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:string}}
```

اکنون برنامه جالب‌تر می‌شود! در این خط کوچک اتفاقات زیادی می‌افتد. ما از دستور `let` برای ایجاد متغیر استفاده می‌کنیم. مثال دیگر:

```rust,ignore
let apples = 5;
```

این خط متغیری به نام `apples` ایجاد می‌کند و آن را به مقدار `5` متصل می‌کند. در راست، متغیرها به‌طور پیش‌فرض immutable هستند، به این معنی که وقتی یک بار مقداری به متغیر دادید، مقدار تغییر نمی‌کند. ما این مفهوم را با جزئیات در بخش [«متغیرها و تغییرپذیری»][variables-and-mutability]<!-- ignore --> در فصل ۳ بررسی خواهیم کرد. برای تغییرپذیر کردن یک متغیر، `mut` را پیش از نام متغیر اضافه می‌کنیم:

```rust,ignore
let apples = 5; // immutable
let mut bananas = 5; // mutable
```

> نکته: فرمت `//` یک کامنت را شروع می‌کند که تا پایان خط ادامه دارد. راست همه چیز را در کامنت‌ها نادیده می‌گیرد. ما در [فصل ۳][comments]<!-- ignore --> کامنت‌ها را با جزئیات بیشتری بررسی خواهیم کرد.

بازگشت به برنامهٔ بازی حدس عدد، اکنون می‌دانید که `let mut guess` یک متغیر تغییرپذیر به نام `guess` معرفی می‌کند. علامت مساوی (`=`) به راست می‌گوید که می‌خواهیم چیزی را به متغیر متصل کنیم. در سمت راست مساوی مقداری است که `guess` به آن متصل می‌شود، که نتیجهٔ فراخوانی `String::new` است، تابعی که نمونهٔ جدیدی از `String` برمی‌گرداند. [`String`][string]<!-- ignore --> نوع رشته‌ای است که کتابخانهٔ استاندارد فراهم می‌کند و یک تکهٔ متن رشدپذیر و UTF-8 encoded است.

فرمت `::` در خط `::new` نشان می‌دهد که `new` یک تابع associated از نوع `String` است. یک _تابع associated_ تابعی است که روی یک نوع پیاده‌سازی شده، در این مورد `String`. این تابع `new` یک رشتهٔ جدید و خالی ایجاد می‌کند. تابع `new` را روی بسیاری از انواع خواهید یافت زیرا نام رایجی برای تابعی است که مقدار جدیدی از چیزی می‌سازد.

به‌طور کامل، خط `let mut guess = String::new();` یک متغیر تغییرپذیر ایجاد کرده که در حال حاضر به یک نمونهٔ جدید و خالی از `String` متصل است. نفس‌گیر بود!

<span id="receiving-user-input"></span>
### دریافت ورودی کاربر

به یاد دارید که با `use std::io;` در خط اول برنامه عملکرد ورودی/خروجی را از کتابخانهٔ استاندارد گنجاندیم. اکنون تابع `stdin` را از ماژول `io` فراخوانی می‌کنیم که به ما امکان مدیریت ورودی کاربر را می‌دهد:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:read}}
```

اگر ماژول `io` را با `use std::io;` در ابتدای برنامه import نکرده بودیم، می‌توانستیم همچنان تابع را با نوشتن فراخوانی تابع به صورت `std::io::stdin` استفاده کنیم. تابع `stdin` نمونه‌ای از [`std::io::Stdin`][iostdin]<!-- ignore --> برمی‌گرداند که نوعی است که handle به ورودی استاندارد ترمینال شما را نمایندگی می‌کند.

سپس، خط `.read_line(&mut guess)` متد [`read_line`][read_line]<!-- ignore --> را روی handle ورودی استاندارد فراخوانی می‌کند تا ورودی را از کاربر بگیرد. ما همچنین `&mut guess` را به‌عنوان آرگومان به `read_line` پاس می‌دهیم تا به آن بگوییم در چه رشته‌ای ورودی کاربر را ذخیره کند. کل کار `read_line` این است که هر آنچه کاربر در ورودی استاندارد تایپ می‌کند بگیرد و آن را به یک رشته اضافه کند (بدون بازنویسی محتوای آن)، بنابراین ما آن رشته را به‌عنوان آرگومان پاس می‌دهیم. آرگومان رشته باید تغییرپذیر باشد تا متد بتواند محتوای رشته را تغییر دهد.

`&` نشان می‌دهد که این آرگومان یک _reference_ است که راهی به شما می‌دهد تا چند بخش از کد شما به یک تکهٔ داده دسترسی داشته باشند بدون نیاز به کپی کردن آن داده در حافظه چند بار. referenceها ویژگی پیچیده‌ای هستند و یکی از مزایای اصلی راست این است که چقدر امن و آسان استفاده از referenceها. نیازی نیست جزئیات زیادی از آن‌ها را برای تمام کردن این برنامه بدانید. فعلاً، تنها چیزی که باید بدانید این است که، مانند متغیرها، referenceها به‌طور پیش‌فرض immutable هستند. از این رو باید `&mut guess` به جای `&guess` بنویسید تا آن را تغییرپذیر کنید. (فصل ۴ referenceها را کامل‌تر توضیح می‌دهد.)

<!-- Old headings. Do not remove or links may break. -->

<a id="handling-potential-failure-with-the-result-type"></a>

<span id="handling-potential-failure-with-result"></span>
### مدیریت شکست احتمالی با نوع `Result`

هنوز روی این خط کد کار می‌کنیم. اکنون در حال بحث دربارهٔ سومین خط متن هستیم، اما توجه کنید که هنوز بخشی از یک خط منطقی کد واحد است. بخش بعدی این متد است:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:expect}}
```

می‌توانستیم این کد را این‌گونه بنویسیم:

```rust,ignore
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

اما یک خط بلند خواندن را دشوار می‌کند، بنابراین بهتر است آن را تقسیم کنیم. اغلب عاقلانه است که newline و whitespace دیگری برای کمک به شکستن خطوط بلند هنگام فراخوانی متد با فرمت `.method_name()` معرفی کنید. اکنون بیایید بحث کنیم که این خط چه می‌کند.

همان‌طور که پیش‌تر ذکر شد، `read_line` هر آنچه کاربر وارد می‌کند در رشتهٔ که به آن پاس دادیم می‌گذارد، اما همچنین مقدار `Result` برمی‌گرداند. [`Result`][result]<!-- ignore --> یک [_enumeration_][enums]<!-- ignore --> است، که اغلب _enum_ نامیده می‌شود، نوعی که می‌تواند در یکی از چند حالت ممکن باشد. ما به هر حالت ممکن _variant_ می‌گوییم.

[فصل ۶][enums]<!-- ignore --> enumها را با جزئیات بیشتری پوشش می‌دهد. هدف این نوع‌های `Result` کدگذاری اطلاعات مدیریت خطا است.

variantهای `Result` `Ok` و `Err` هستند. variant `Ok` نشان می‌دهد عملیات موفق بوده و مقدار تولیدشدهٔ موفق را در خود دارد. variant `Err` به این معنی است که عملیات شکست خورده و اطلاعاتی دربارهٔ اینکه چگونه یا چرا شکست خورده در خود دارد.

مقادیر از نوع `Result`، مانند مقادیر از هر نوع دیگر، متدهایی روی خود دارند. نمونهٔ `Result` متدی به نام [`expect`][expect]<!-- ignore --> دارد که می‌توانید فراخوانی کنید. اگر این نمونهٔ `Result` مقدار `Err` باشد، `expect` باعث می‌شود برنامه crash کند و پیامی را که به‌عنوان آرگومان به `expect` پاس داده‌اید نمایش دهد. اگر متد `read_line` `Err` برگرداند، احتمالاً نتیجهٔ خطایی از سیستم‌عامل زیرین است. اگر این نمونهٔ `Result` مقدار `Ok` باشد، `expect` مقدار بازگشتی را که `Ok` در خود دارد می‌گیرد و فقط آن را به شما برمی‌گرداند تا بتوانید استفاده کنید. در این مورد، آن مقدار تعداد بایت‌های ورودی کاربر است.

اگر `expect` را فراخوانی نکنید، برنامه کامپایل می‌شود، اما یک هشدار دریافت می‌کنید:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-02-without-expect/output.txt}}
```

راست هشدار می‌دهد که از مقدار `Result` برگردانده‌شده از `read_line` استفاده نکرده‌اید، که نشان می‌دهد برنامه خطای احتمالی را مدیریت نکرده است.

راه درست برای حذف هشدار واقعاً نوشتن کد مدیریت خطا است، اما در مورد ما فقط می‌خواهیم این برنامه هنگام بروز مشکل crash کند، بنابراین می‌توانیم از `expect` استفاده کنیم. بازیابی از خطاها را در [فصل ۹][recover]<!-- ignore --> یاد خواهید گرفت.

<span id="printing-values-with-println-placeholders"></span>
### چاپ مقادیر با placeholderهای `println!`

به جز آکولاد بسته، تنها یک خط دیگر برای بحث در کد تا کنون وجود دارد:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print_guess}}
```

این خط رشته‌ای را که اکنون حاوی ورودی کاربر است چاپ می‌کند. مجموعهٔ آکولادها `{}` یک placeholder است: `{}` را مانند انبرک‌های کوچک خرچنگ تصور کنید که مقداری را در جای خود نگه می‌دارند. هنگام چاپ مقدار یک متغیر، نام متغیر می‌تواند داخل آکولادها قرار گیرد. هنگام چاپ نتیجهٔ ارزیابی یک عبارت، آکولادهای خالی را در رشتهٔ فرمت قرار دهید، سپس پس از رشتهٔ فرمت با یک لیست جداشده با کاما از عبارات برای چاپ در هر placeholder آکولاد خالی به همان ترتیب ادامه دهید. چاپ یک متغیر و نتیجهٔ یک عبارت در یک فراخوانی `println!` به این شکل خواهد بود:

```rust
let x = 5;
let y = 10;

println!("x = {x} and y + 2 = {}", y + 2);
```

این کد `x = 5 and y + 2 = 12` را چاپ می‌کند.

<span id="testing-the-first-part"></span>
### تست اولین بخش

بیایید اولین بخش بازی حدس عدد را تست کنیم. آن را با `cargo run` اجرا کنید:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-01/
cargo clean
cargo run
input 6 -->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.44s
     Running `target/debug/guessing_game`
Guess the number!
Please input your guess.
6
You guessed: 6
```

در این نقطه، اولین بخش بازی تمام شده است: ما ورودی را از صفحه‌کلید می‌گیریم و سپس آن را چاپ می‌کنیم.

<span id="generating-a-secret-number"></span>
## تولید یک عدد مخفی

سپس باید یک عدد مخفی تولید کنیم که کاربر تلاش کند حدس بزند. عدد مخفی باید هر بار متفاوت باشد تا بازی بیش از یک بار بازی کردن لذت‌بخش باشد. ما از عدد تصادفی بین ۱ تا ۱۰۰ استفاده می‌کنیم تا بازی خیلی سخت نباشد. راست هنوز عملکرد عدد تصادفی را در کتابخانهٔ استاندارد خود شامل نمی‌شود. با این حال، تیم راست یک [`rand` crate][randcrate] با چنین عملکردی فراهم می‌کند.

<!-- Old headings. Do not remove or links may break. -->
<a id="using-a-crate-to-get-more-functionality"></a>

<span id="increasing-functionality-with-a-crate"></span>
### افزایش عملکرد با یک crate

به یاد دارید که crate مجموعه‌ای از فایل‌های کد منبع راست است. پروژه‌ای که ساخته‌ایم یک binary crate است که یک اجرایی است. crate `rand` یک library crate است که حاوی کدی است که برای استفاده در برنامه‌های دیگر در نظر گرفته شده و نمی‌تواند به‌تنهایی اجرا شود.

هماهنگی crateهای خارجی توسط Cargo جایی است که Cargo واقعاً می‌درخشد. پیش از اینکه بتوانیم کدی بنویسیم که از `rand` استفاده کند، باید فایل _Cargo.toml_ را تغییر دهیم تا crate `rand` را به‌عنوان وابستگی شامل کنیم. اکنون آن فایل را باز کنید و خط زیر را به پایین، زیر عنوان بخش `[dependencies]` که Cargo برای شما ایجاد کرده، اضافه کنید. مراقب باشید `rand` را دقیقاً همان‌طور که اینجا نشان داده‌ایم با این شمارهٔ نسخه مشخص کنید، یا مثال‌های کد در این آموزش ممکن است کار نکنند:

<!-- When updating the version of `rand` used, also update the version of `rand` used in these files so they all match:

* ch01-01-installation.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">Filename: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:8:}}
```

در فایل _Cargo.toml_، همه چیزی که پس از یک عنوان می‌آید بخشی از آن بخش است که تا زمانی که بخش دیگری شروع شود ادامه دارد. در `[dependencies]`، به Cargo می‌گویید پروژهٔ شما به کدام crateهای خارجی وابسته است و کدام نسخه‌های آن crateها را نیاز دارید. در این مورد، crate `rand` را با مشخص‌کنندهٔ نسخهٔ semantic `0.10.1` مشخص می‌کنیم. Cargo [Semantic Versioning][semver]<!-- ignore --> (که گاهی _SemVer_ نامیده می‌شود) را می‌فهمد که استانداردی برای نوشتن شمارهٔ نسخه‌هاست. مشخص‌کنندهٔ `0.10.1` در واقع مختصر `^0.10.1` است که به معنی هر نسخه‌ای است که حداقل 0.10.1 باشد اما کمتر از 0.11.0.

Cargo این نسخه‌ها را دارای API عمومی سازگار با نسخهٔ 0.10.1 در نظر می‌گیرد و این مشخصات تضمین می‌کند که آخرین patch release را دریافت خواهید کرد که همچنان با کد در این فصل کامپایل می‌شود. هر نسخهٔ 0.11.0 یا بالاتر تضمین نمی‌شود که همان API را داشته باشد که مثال‌های زیر استفاده می‌کنند.

اکنون، بدون تغییر هیچ کدی، بیایید پروژه را build کنیم، همان‌طور که در list 2-2 نشان داده شده.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
rm Cargo.lock
cargo clean
cargo build -->

<Listing number="2-2" caption="خروجی اجرای `cargo build` پس از افزودن crate `rand` به‌عنوان وابستگی">

```console
$ cargo build
    Updating crates.io index
     Locking 8 packages to latest Rust 1.96.0 compatible versions
  Downloaded rand_core v0.10.1
  Downloaded chacha20 v0.10.1
  Downloaded rand v0.10.1
  Downloaded 3 crates (162.9KiB) in 0.59s
   Compiling libc v0.2.186
   Compiling rand_core v0.10.1
   Compiling getrandom v0.4.3
   Compiling cfg-if v1.0.4
   Compiling chacha20 v0.10.1
   Compiling rand v0.10.1
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.03s
```

</Listing>

ممکن است شمارهٔ نسخه‌های متفاوتی (اما همگی سازگار با کد، به لطف SemVer!) و خطوط متفاوتی (بسته به سیستم‌عامل) ببینید و خطوط ممکن است به ترتیب متفاوتی باشند.

وقتی وابستگی خارجی شامل می‌شود، Cargo آخرین نسخهٔ همه چیزی را که آن وابستگی نیاز دارد از _registry_ می‌گیرد که کپی‌ای از دادهٔ [Crates.io][cratesio] است. Crates.io جایی است که مردم در اکوسیستم راست پروژه‌های متن‌باز راست خود را برای استفادهٔ دیگران منتشر می‌کنند.

پس از به‌روزرسانی registry، Cargo بخش `[dependencies]` را بررسی می‌کند و هر crate که فهرست شده اما هنوز دانلود نشده را دانلود می‌کند. در این مورد، اگرچه ما فقط `rand` را به‌عنوان وابستگی فهرست کردیم، Cargo همچنین crateهای دیگری را که `rand` برای کار کردن به آن‌ها وابسته است گرفت. پس از دانلود crateها، راست آن‌ها را کامپایل کرده و سپس پروژه را با وابستگی‌های در دسترس کامپایل می‌کند.

اگر بلافاصله `cargo build` را دوباره بدون هیچ تغییری اجرا کنید، هیچ خروجی‌ای جز خط `Finished` نخواهید دید. Cargo می‌داند که قبلاً وابستگی‌ها را دانلود و کامپایل کرده و شما چیزی در فایل _Cargo.toml_ خود دربارهٔ آن‌ها تغییر نداده‌اید. Cargo همچنین می‌داند که شما چیزی در کد خود تغییر نداده‌اید، بنابراین آن را هم دوباره کامپایل نمی‌کند. با هیچ کاری برای انجام، به سادگی خارج می‌شود.

اگر فایل _src/main.rs_ را باز کنید، تغییری جزئی ایجاد کنید، ذخیره کنید و دوباره build کنید، تنها دو خط خروجی خواهید دید:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
touch src/main.rs
cargo build -->

```console
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
```

این خطوط نشان می‌دهند که Cargo تنها build را با تغییر جزئی شما در فایل _src/main.rs_ به‌روزرسانی می‌کند. وابستگی‌های شما تغییر نکرده‌اند، بنابراین Cargo می‌داند می‌تواند از آنچه قبلاً برای آن‌ها دانلود و کامپایل کرده دوباره استفاده کند.

<!-- Old headings. Do not remove or links may break. -->
<a id="ensuring-reproducible-builds-with-the-cargo-lock-file"></a>

<span id="ensuring-reproducible-builds"></span>
#### تضمین buildهای reproducible

Cargo مکانیزمی دارد که تضمین می‌کند بتوانید هر بار که شما یا هر کس دیگری کد شما را build می‌کند همان artifact را بازسازی کنید: Cargo تنها از نسخه‌های وابستگی‌هایی که مشخص کرده‌اید استفاده می‌کند تا وقتی که خلافش را نشان دهید. برای مثال، فرض کنید هفتهٔ بعد نسخهٔ 0.10.2 crate `rand` منتشر شود و آن نسخه شامل یک bug fix مهم باشد، اما همچنین یک regression داشته باشد که کد شما را بشکند. برای مدیریت این، راست اولین بار که `cargo build` را اجرا می‌کنید فایل _Cargo.lock_ را ایجاد می‌کند، بنابراین اکنون این را در پوشهٔ _guessing_game_ داریم.

وقتی پروژه‌ای را برای اولین بار build می‌کنید، Cargo تمام نسخه‌های وابستگی‌ها که با معیارها مطابقت دارند را تعیین می‌کند و سپس آن‌ها را در فایل _Cargo.lock_ می‌نویسد. وقتی پروژهٔ خود را در آینده build می‌کنید، Cargo خواهد دید که فایل _Cargo.lock_ وجود دارد و به جای انجام تمام کار تعیین نسخه‌ها دوباره از نسخه‌های مشخص‌شدهٔ آنجا استفاده می‌کند. این به شما امکان می‌دهد build reproducible به‌طور خودکار داشته باشید. به عبارت دیگر، پروژهٔ شما روی 0.10.1 باقی می‌ماند تا وقتی که به‌طور صریح upgrade کنید، به لطف فایل _Cargo.lock_. از آنجا که فایل _Cargo.lock_ برای buildهای reproducible مهم است، اغلب همراه با بقیهٔ کد پروژهٔ شما به source control commit می‌شود.

<span id="updating-a-crate-to-get-a-new-version"></span>
#### به‌روزرسانی یک crate برای دریافت نسخهٔ جدید

وقتی _می‌خواهید_ یک crate را به‌روزرسانی کنید، Cargo دستور `update` را فراهم می‌کند که فایل _Cargo.lock_ را نادیده می‌گیرد و تمام آخرین نسخه‌هایی که با مشخصات شما در _Cargo.toml_ مطابقت دارند را تعیین می‌کند. Cargo سپس آن نسخه‌ها را در فایل _Cargo.lock_ می‌نویسد. در غیر این صورت، به‌طور پیش‌فرض، Cargo تنها به دنبال نسخه‌های بزرگ‌تر از 0.10.1 و کوچک‌تر از 0.11.0 می‌گردد. اگر crate `rand` دو نسخهٔ جدید 0.10.2 و 0.999.0 منتشر کرده باشد، اگر `cargo update` را اجرا کنید این را خواهید دید:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
cargo update
assuming there is a new version of rand; otherwise use another update
as a guide to creating the hypothetical output shown here -->

```console
$ cargo update
    Updating crates.io index
     Locking 1 package to latest Rust 1.96.0 compatible version
    Updating rand v0.10.1 -> v0.10.2 (available: v0.999.0)
```

Cargo انتشار 0.999.0 را نادیده می‌گیرد. در این نقطه، همچنین تغییری در فایل _Cargo.lock_ خود خواهید دید که نشان می‌دهد نسخهٔ crate `rand` که اکنون استفاده می‌کنید 0.10.2 است. برای استفاده از نسخهٔ 0.999.0 `rand` یا هر نسخه‌ای در سری 0.999._x_، باید فایل _Cargo.toml_ را به جای آن به این شکل به‌روزرسانی کنید (در واقع این تغییر را انجام ندهید زیرا مثال‌های زیر فرض می‌کنند شما از `rand` 0.10 استفاده می‌کنید):

```toml
[dependencies]
rand = "0.999.0"
```

دفعهٔ بعد که `cargo build` را اجرا کنید، Cargo registry crateهای موجود را به‌روزرسانی می‌کند و نیازمندی‌های `rand` شما را طبق نسخهٔ جدیدی که مشخص کرده‌اید دوباره ارزیابی می‌کند.

چیزهای بسیار بیشتری برای گفتن دربارهٔ [Cargo][doccargo]<!-- ignore --> و [اکوسیستم آن][doccratesio]<!-- ignore --> وجود دارد که در فصل ۱۴ بررسی خواهیم کرد، اما فعلاً، این همهٔ چیزی است که باید بدانید. Cargo استفادهٔ مجدد از کتابخانه‌ها را بسیار آسان می‌کند، بنابراین راستی‌ها قادرند پروژه‌های کوچک‌تری بنویسند که از تعدادی بسته اسمبل شده‌اند.

<span id="generating-a-random-number"></span>
### تولید یک عدد تصادفی

بیایید شروع به استفاده از `rand` برای تولید عددی برای حدس زدن کنیم. گام بعدی به‌روزرسانی _src/main.rs_ است، همان‌طور که در list 2-3 نشان داده شده.

<Listing number="2-3" file-name="src/main.rs" caption="افزودن کد برای تولید عدد تصادفی">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:all}}
```

</Listing>

اول، خط `use rand::prelude::*;` را اضافه می‌کنیم. ماژول `prelude` رایج‌ترین بخش‌های crate `rand` را در خود دارد و `use` آن آیتم‌ها را در scope برنامهٔ ما در دسترس قرار می‌دهد.

سپس دو خط در میانه اضافه می‌کنیم. در خط اول، تابع `rand::rng` را فراخوانی می‌کنیم که generator عدد تصادفی خاصی را که استفاده خواهیم کرد به ما می‌دهد: یکی که محلی برای thread فعلی اجرای است و توسط سیستم‌عامل seed شده است. سپس متد `random_range` را روی generator عدد تصادفی فراخوانی می‌کنیم. این متد توسط trait `RngExt` که بخشی از ماژول `rand::prelude` است و با دستور `use rand::prelude::*;` به scope آوردیم تعریف شده است. متد `random_range` یک عبارت range را به‌عنوان آرگومان می‌گیرد و عدد تصادفی‌ای در آن range تولید می‌کند. نوع عبارت range که اینجا استفاده می‌کنیم فرم `start..=end` دارد و روی حدود پایین و بالا inclusive است، بنابراین باید `1..=100` مشخص کنیم تا عددی بین ۱ و ۱۰۰ درخواست کنیم.

> نکته: شما به‌طور خودکار نمی‌دانید چه چیزی را باید به scope بیاورید و کدام متدها و توابع را از یک crate فراخوانی کنید، بنابراین هر crate مستنداتی با دستورالعمل استفاده دارد. یک ویژگی جالب دیگر Cargo این است که اجرای دستور `cargo doc --open` مستندات فراهم‌شده توسط تمام وابستگی‌های شما را به‌صورت محلی build کرده و در مرورگر باز می‌کند. اگر به عملکرد دیگری در crate `rand` علاقه‌مندید، برای مثال، `cargo doc --open` را اجرا کنید و `rand` را در sidebar سمت چپ کلیک کنید.

خط جدید دوم عدد مخفی را چاپ می‌کند. این هنگام توسعهٔ برنامه برای تست آن مفید است، اما از نسخهٔ نهایی حذفش خواهیم کرد. بازی چندان بازی نیست اگر برنامه پاسخ را به محض شروع چاپ کند!

برنامه را چند بار اجرا کنید:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-03/
cargo run
4
cargo run
5
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4

$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

باید اعداد تصادفی متفاوتی بگیرید و همه باید اعدادی بین ۱ و ۱۰۰ باشند. اگر هشدار دریافت کردید، نادیده گرفتن آن‌ها امن است. اگر خطا دریافت کردید، لطفاً بررسی کنید که `rand = "0.10.1"` را در *Cargo.toml* خود دارید زیرا نسخه‌های آیندهٔ `rand` ممکن است API متفاوتی داشته باشند، اما هر نسخهٔ سری `0.10` باید با کد در این فصل کار کند.

<span id="comparing-the-guess-to-the-secret-number"></span>
## مقایسهٔ حدس با عدد مخفی

اکنون که ورودی کاربر و یک عدد تصادفی داریم، می‌توانیم آن‌ها را مقایسه کنیم. آن گام در list 2-4 نشان داده شده است. توجه کنید این کد هنوز کامپایل نمی‌شود، همان‌طور که توضیح خواهیم داد.

<Listing number="2-4" file-name="src/main.rs" caption="مدیریت مقادیر بازگشتی ممکن از مقایسهٔ دو عدد">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

اول، دستور `use` دیگری اضافه می‌کنیم که نوعی به نام `std::cmp::Ordering` را از کتابخانهٔ استاندارد به scope می‌آورد. نوع `Ordering` یک enum دیگر است و variantهای `Less`، `Greater` و `Equal` را دارد. این سه نتیجهٔ ممکن هنگام مقایسهٔ دو مقدار هستند.

سپس پنج خط جدید به پایین اضافه می‌کنیم که از نوع `Ordering` استفاده می‌کنند. متد `cmp` دو مقدار را مقایسه می‌کند و می‌تواند روی هر چیزی که قابل مقایسه باشد فراخوانی شود. reference به هر آنچه می‌خواهید با آن مقایسه کنید را می‌گیرد: در اینجا `guess` را با `secret_number` مقایسه می‌کند. سپس variantی از enum `Ordering` را که با دستور `use` به scope آوردیم برمی‌گرداند. ما از عبارت [`match`][match]<!-- ignore --> برای تصمیم‌گیری دربارهٔ اینکه چه کاری در ادامه انجام دهیم بر اساس اینکه کدام variant `Ordering` از فراخوانی `cmp` با مقادیر `guess` و `secret_number` برگشت داده شده استفاده می‌کنیم.

یک عبارت `match` از _armها_ تشکیل شده است. یک arm شامل یک _pattern_ برای تطبیق با آن و کدی که باید هنگام تطبیق مقدار داده‌شده به `match` با pattern آن arm اجرا شود تشکیل شده است. راست مقدار داده‌شده به `match` را می‌گیرد و هر pattern arm را به ترتیب بررسی می‌کند. patternها و construct `match` ویژگی‌های قدرتمند راست هستند: آن‌ها به شما امکان می‌دهند طیف وسیعی از وضعیت‌هایی را که کد شما ممکن است با آن‌ها مواجه شود بیان کنید و تضمین می‌کنند که همهٔ آن‌ها را مدیریت می‌کنید. این ویژگی‌ها به ترتیب در فصل ۶ و فصل ۱۹ با جزئیات پوشش داده خواهند شد.

بیایید مثالی را با عبارت `match` که اینجا استفاده می‌کنیم بررسی کنیم. فرض کنید کاربر ۵۰ حدس زده و عدد مخفی تولیدشدهٔ تصادفی این بار ۳۸ است.

وقتی کد ۵۰ را با ۳۸ مقایسه می‌کند، متد `cmp` `Ordering::Greater` را برمی‌گرداند زیرا ۵۰ بزرگ‌تر از ۳۸ است. عبارت `match` مقدار `Ordering::Greater` را می‌گیرد و شروع به بررسی pattern هر arm می‌کند. pattern اولین arm، `Ordering::Less` را بررسی می‌کند و می‌بیند که مقدار `Ordering::Greater` با `Ordering::Less` تطبیق ندارد، بنابراین کد در آن arm را نادیده می‌گیرد و به arm بعدی می‌رود. pattern arm بعدی `Ordering::Greater` است که _با_ `Ordering::Greater` تطبیق دارد! کد associated در آن arm اجرا می‌شود و `Too big!` را روی صفحه چاپ می‌کند. عبارت `match` پس از اولین تطبیق موفق پایان می‌یابد، بنابراین در این سناریو arm آخر را بررسی نمی‌کند.

اما کد در list 2-4 هنوز کامپایل نمی‌شود. بیایید آن را امتحان کنیم:

<!--
The error numbers in this output should be that of the code **WITHOUT** the
anchor or snip comments
-->

```console
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-04/output.txt}}
```

هستهٔ خطا بیان می‌کند که _mismatched types_ وجود دارد. راست سیستم نوعی قوی و static دارد. با این حال، type inference نیز دارد. وقتی `let mut guess = String::new()` نوشتیم، راست توانست استنباط کند که `guess` باید `String` باشد و ما را مجبور نکرد نوع را بنویسیم. `secret_number`، از سوی دیگر، یک نوع عددی است. چند نوع عددی راست می‌توانند مقداری بین ۱ و ۱۰۰ داشته باشند: `i32`، عدد ۳۲-بیتی؛ `u32`، عدد ۳۲-بیتی بدون علامت؛ `i64`، عدد ۶۴-بیتی؛ و دیگران. مگر اینکه خلافش مشخص شود، راست به‌طور پیش‌فرض `i32` استفاده می‌کند که نوع `secret_number` است مگر اینکه اطلاعات نوعی دیگری اضافه کنید که باعث شود راست نوع عددی متفاوتی استنباط کند. دلیل خطا این است که راست نمی‌تواند یک string و یک نوع عددی را مقایسه کند.

در نهایت، می‌خواهیم `String` که برنامه به‌عنوان ورودی می‌خواند را به یک نوع عددی تبدیل کنیم تا بتوانیم آن را به‌طور عددی با عدد مخفی مقایسه کنیم. ما این کار را با افزودن این خط به بدنهٔ تابع `main` انجام می‌دهیم:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/src/main.rs:here}}
```

خط این است:

```rust,ignore
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

ما متغیری به نام `guess` ایجاد می‌کنیم. اما صبر کنید، آیا برنامه از پیش متغیری به نام `guess` ندارد؟ دارد، اما به‌طور مفید راست به ما اجازه می‌دهد مقدار پیشین `guess` را با مقدار جدید shadow کنیم. _Shadowing_ به ما امکان می‌دهد نام متغیر `guess` را دوباره استفاده کنیم به جای اجبار به ایجاد دو متغیر منحصربه‌فرد، مانند `guess_str` و `guess`، برای مثال. ما این را با جزئیات بیشتر در [فصل ۳][shadowing]<!-- ignore --> پوشش خواهیم داد، اما فعلاً بدانید که این ویژگی اغلب هنگامی که می‌خواهید مقداری را از یک نوع به نوع دیگر تبدیل کنید استفاده می‌شود.

ما این متغیر جدید را به عبارت `guess.trim().parse()` متصل می‌کنیم. `guess` در عبارت به متغیر اصلی `guess` اشاره دارد که ورودی را به‌عنوان string در خود داشت. متد `trim` روی نمونهٔ `String` هر whitespace در ابتدا و انتها را حذف می‌کند، که باید پیش از تبدیل string به `u32` انجام دهیم که تنها می‌تواند دادهٔ عددی داشته باشد. کاربر باید <kbd>enter</kbd> را فشار دهد تا `read_line` را راضی کند و حدس خود را وارد کند، که کاراکتر newline را به string اضافه می‌کند. برای مثال، اگر کاربر <kbd>5</kbd> را تایپ کند و <kbd>enter</kbd> را فشار دهد، `guess` به این شکل خواهد بود: `5\n`. `\n` newline را نمایندگی می‌کند. (روی Windows، فشار دادن <kbd>enter</kbd> carriage return و newline، `\r\n`، تولید می‌کند.) متد `trim` `\n` یا `\r\n` را حذف می‌کند و فقط `5` باقی می‌ماند.

متد [`parse` روی stringها][parse]<!-- ignore --> یک string را به نوع دیگری تبدیل می‌کند. در اینجا، ما از آن برای تبدیل از string به عدد استفاده می‌کنیم. باید به راست بگوییم دقیقاً کدام نوع عددی را می‌خواهیم با استفاده از `let guess: u32`. دونقطه (`:`) پس از `guess` به راست می‌گوید که نوع متغیر را annotate خواهیم کرد. راست چند نوع عددی built-in دارد؛ `u32` که اینجا دیده می‌شود یک integer ۳۲-بیتی بدون علامت است. انتخاب خوبی به‌عنوان پیش‌فرض برای عدد مثبت کوچک است. انواع عددی دیگر را در [فصل ۳][integers]<!-- ignore --> یاد خواهید گرفت.

علاوه بر این، annotate `u32` در این برنامهٔ مثال و مقایسه با `secret_number` به این معنی است که راست استنباط خواهد کرد که `secret_number` نیز باید `u32` باشد. بنابراین، اکنون مقایسه بین دو مقدار از همان نوع خواهد بود!

متد `parse` تنها روی کاراکترهایی کار می‌کند که به‌طور منطقی قابل تبدیل به اعداد باشند و بنابراین می‌تواند به‌راحتی باعث خطا شود. اگر، برای مثال، string حاوی `A👍%` باشد، هیچ راهی برای تبدیل آن به عدد وجود نخواهد داشت. از آنجا که ممکن است شکست بخورد، متد `parse` نوع `Result` برمی‌گرداند، مانند متد `read_line` (که پیش‌تر در [«مدیریت شکست احتمالی با نوع `Result`»](#handling-potential-failure-with-result)<!-- ignore --> بحث شد). ما با این `Result` همان‌طور برخورد می‌کنیم با استفادهٔ دوباره از متد `expect`. اگر `parse` variant `Err` `Result` را به دلیل ناتوانی در ایجاد عدد از string برگرداند، فراخوانی `expect` باعث crash بازی می‌شود و پیامی را که به آن داده‌ایم چاپ می‌کند. اگر `parse` بتواند string را به عدد به‌طور موفقیت‌آمیزی تبدیل کند، variant `Ok` `Result` را برمی‌گرداند و `expect` عددی را که از مقدار `Ok` می‌خواهیم برمی‌گرداند.

بیایید برنامه را اکنون اجرا کنیم:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/
touch src/main.rs
cargo run
  76
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
  76
You guessed: 76
Too big!
```

عالی! حتی با وجود اینکه فاصله پیش از حدس اضافه شده بود، برنامه همچنان متوجه شد که کاربر ۷۶ حدس زده است. برنامه را چند بار اجرا کنید تا رفتار متفاوت با ورودی‌های متفاوت را تأیید کنید: عدد را به‌درستی حدس بزنید، عددی خیلی بزرگ حدس بزنید و عددی خیلی کوچک حدس بزنید.

ما بیشتر بازی را کار کرده‌ایم، اما کاربر می‌تواند تنها یک حدس بزند. بیایید آن را با افزودن یک حلقه تغییر دهیم!

<span id="allowing-multiple-guesses-with-looping"></span>
## اجازهٔ چند حدس با حلقه

کلیدواژهٔ `loop` یک حلقهٔ بی‌نهایت ایجاد می‌کند. ما یک حلقه اضافه می‌کنیم تا به کاربران شانس بیشتری برای حدس زدن عدد بدهیم:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

همان‌طور که می‌بینید، ما همه چیز را از prompt ورودی حدس به داخل حلقه منتقل کرده‌ایم. مراقب باشید خطوط داخل حلقه را چهار فاصلهٔ دیگر indent کنید و برنامه را دوباره اجرا کنید. برنامه اکنون برای همیشه حدس دیگری می‌خواهد، که در واقع مشکل جدیدی معرفی می‌کند. به نظر نمی‌رسد کاربر بتواند خارج شود!

کاربر همیشه می‌تواند برنامه را با استفاده از میانبر صفحه‌کلید <kbd>ctrl</kbd>-<kbd>C</kbd> متوقف کند. اما راه دیگری برای فرار از این هیولای سیری‌ناپذیر وجود دارد، همان‌طور که در بحث `parse` در [«مقایسهٔ حدس با عدد مخفی»](#comparing-the-guess-to-the-secret-number)<!-- ignore --> ذکر شد: اگر کاربر پاسخی غیرعددی وارد کند، برنامه crash خواهد کرد. ما می‌توانیم از این برای اجازه دادن به کاربر برای خروج استفاده کنیم، همان‌طور که اینجا نشان داده شده:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-04-looping/
touch src/main.rs
cargo run
(too small guess)
(too big guess)
(correct guess)
quit
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 59
Please input your guess.
45
You guessed: 45
Too small!
Please input your guess.
60
You guessed: 60
Too big!
Please input your guess.
59
You guessed: 59
You win!
Please input your guess.
quit

thread 'main' (6694925) panicked at src/main.rs:28:47:
Please type a number!: ParseIntError { kind: InvalidDigit }
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

تایپ کردن `quit` بازی را ترک می‌کند، اما همان‌طور که متوجه خواهید شد، هر ورودی غیرعددی دیگر نیز همین کار را می‌کند. این suboptimal است، به کمترین بیان؛ ما می‌خواهیم بازی وقتی عدد درست حدس زده شد نیز متوقف شود.

<span id="quitting-after-a-correct-guess"></span>
### خروج پس از حدس درست

بیایید بازی را طوری برنامه‌نویسی کنیم که هنگام برد کاربر خارج شود با افزودن دستور `break`:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

افزودن خط `break` پس از `You win!` باعث می‌شود برنامه از حلقه هنگامی که کاربر عدد مخفی را به‌درستی حدس می‌زند خارج شود. خروج از حلقه همچنین به معنی خروج از برنامه است، زیرا حلقه آخرین بخش `main` است.

<span id="handling-invalid-input"></span>
### مدیریت ورودی نامعتبر

برای اصلاح بیشتر رفتار بازی، به جای crash کردن برنامه هنگامی که کاربر ورودی غیرعددی می‌دهد، بیایید بازی را طوری کنیم که ورودی غیرعددی را نادیده بگیرد تا کاربر بتواند به حدس زدن ادامه دهد. ما می‌توانیم این کار را با تغییر خطی که `guess` را از `String` به `u32` تبدیل می‌کند انجام دهیم، همان‌طور که در list 2-5 نشان داده شده.

<Listing number="2-5" file-name="src/main.rs" caption="نادیده گرفتن حدس غیرعددی و درخواست حدس دیگر به جای crash کردن برنامه">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

ما از فراخوانی `expect` به عبارت `match` برای حرکت از crash روی خطا به مدیریت خطا تغییر می‌دهیم. به یاد دارید که `parse` نوع `Result` برمی‌گرداند و `Result` enumی است که variantهای `Ok` و `Err` را دارد. ما در اینجا از عبارت `match` استفاده می‌کنیم، همان‌طور که با نتیجهٔ `Ordering` متد `cmp` انجام دادیم.

اگر `parse` بتواند string را به‌طور موفقیت‌آمیزی به عدد تبدیل کند، variant `Ok` را که حاوی عدد حاصل است برمی‌گرداند. آن مقدار `Ok` با pattern اولین arm تطبیق دارد و عبارت `match` فقط مقدار `num` را که `parse` تولید کرده و داخل مقدار `Ok` گذاشته برمی‌گرداند. آن عدد دقیقاً جایی که در متغیر جدید `guess` که ایجاد می‌کنیم می‌خواهیم قرار می‌گیرد.

اگر `parse` _نتواند_ string را به عدد تبدیل کند، variant `Err` را که حاوی اطلاعات بیشتری دربارهٔ خطا است برمی‌گرداند. مقدار `Err` با pattern `Ok(num)` در اولین arm `match` تطبیق ندارد، اما با pattern `Err(_)` در دومین arm تطبیق دارد. underscore، `_`، یک مقدار catch-all است؛ در این مثال، ما می‌گوییم می‌خواهیم با همهٔ مقادیر `Err`، صرف‌نظر از اطلاعاتی که در خود دارند، تطبیق دهیم. بنابراین، برنامه دومین arm کد، `continue`، را اجرا می‌کند که به برنامه می‌گوید به تکرار بعدی `loop` بروید و حدس دیگری بخواهید. بنابراین، به‌طور مؤثر، برنامه تمام خطاهایی را که `parse` ممکن است با آن‌ها مواجه شود نادیده می‌گیرد!

اکنون همه چیز در برنامه باید همان‌طور که انتظار می‌رود کار کند. بیایید آن را امتحان کنیم:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-05/
cargo run
(too small guess)
(too big guess)
foo
(correct guess)
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

عالی! با یک tweak جزئی نهایی، بازی حدس عدد را به پایان می‌رسانیم. به یاد دارید که برنامه همچنان عدد مخفی را چاپ می‌کند. آن برای تست خوب کار می‌کرد، اما بازی را خراب می‌کند. بیایید `println!` که عدد مخفی را خروجی می‌دهد حذف کنیم. list 2-6 کد نهایی را نشان می‌دهد.

<Listing number="2-6" file-name="src/main.rs" caption="کد کامل بازی حدس عدد">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

در این نقطه، شما با موفقیت بازی حدس عدد را ساخته‌اید. تبریک!

<span id="summary"></span>
## خلاصه

این پروژه راهی عملی برای معرفی چند مفهوم جدید راست بود: `let`، `match`، توابع، استفاده از crateهای خارجی و موارد دیگر. در چند فصل آینده، این مفاهیم را با جزئیات بیشتری بررسی خواهیم کرد. فصل ۳ مفاهیمی را پوشش می‌دهد که بیشتر زبان‌های برنامه‌نویسی دارند، مانند متغیرها، انواع داده و توابع، و نشان می‌دهد چگونه آن‌ها را در راست استفاده کنید. فصل ۴ مالکیت را کاوش می‌کند، ویژگی‌ای که راست را از زبان‌های دیگر متفاوت می‌کند. فصل ۵ structها و نحوهٔ متد را بررسی می‌کند و فصل ۶ توضیح می‌دهد enumها چگونه کار می‌کنند.

[prelude]: ../std/prelude/index.html
[variables-and-mutability]: ch03-01-variables-and-mutability.html#variables-and-mutability
[comments]: ch03-04-comments.html
[string]: ../std/string/struct.String.html
[iostdin]: ../std/io/struct.Stdin.html
[read_line]: ../std/io/struct.Stdin.html#method.read_line
[result]: ../std/result/enum.Result.html
[enums]: ch06-00-enums.html
[expect]: ../std/result/enum.Result.html#method.expect
[recover]: ch09-02-recoverable-errors-with-result.html
[randcrate]: https://crates.io/crates/rand
[semver]: http://semver.org
[cratesio]: https://crates.io/
[doccargo]: https://doc.rust-lang.org/cargo/
[doccratesio]: https://doc.rust-lang.org/cargo/reference/publishing.html
[match]: ch06-02-match.html
[shadowing]: ch03-01-variables-and-mutability.html#shadowing
[parse]: ../std/primitive.str.html#method.parse
[integers]: ch03-02-data-types.html#integer-types
