<span id="cargo-workspaces"></span>
## فضاهای کاری Cargo

در فصل ۱۲، بسته‌ای ساختیم که شامل یک کریت باینری و یک کریت کتابخانه‌ای بود. با توسعهٔ پروژهٔ شما، ممکن است متوجه شوید کریت کتابخانه‌ای همچنان بزرگ‌تر می‌شود و بخواهید بستهٔ خود را بیشتر به چند کریت کتابخانه‌ای تقسیم کنید. Cargo قابلیتی به نام _workspace_ (فضای کاری) ارائه می‌دهد که می‌تواند مدیریت چندین بستهٔ مرتبط را که هم‌زمان توسعه می‌یابند تسهیل کند.

<span id="creating-a-workspace"></span>
### ساختن یک فضای کاری

یک _workspace_ (فضای کاری) مجموعه‌ای از بسته‌هاست که _Cargo.lock_ و دایرکتوری خروجی را به اشتراک می‌گذارند. بیایید پروژه‌ای با استفاده از یک فضای کاری بسازیم—کدی ساده استفاده می‌کنیم تا بتوانیم روی ساختار فضای کاری تمرکز کنیم. ساختاردهی یک فضای کاری روش‌های گوناگونی دارد، بنابراین فقط یکی از روش‌های رایج را نشان می‌دهیم. فضای کاری ما شامل یک باینری و دو کتابخانه خواهد بود. باینری، که قابلیت اصلی را فراهم می‌کند، به دو کتابخانه وابسته خواهد بود. یک کتابخانه تابع `add_one` و دیگری تابع `add_two` را فراهم می‌کند. این سه کریت بخشی از یک فضای کاری واحد خواهند بود. با ایجاد دایرکتوری جدیدی برای فضای کاری شروع می‌کنیم:

```console
$ mkdir add
$ cd add
```

سپس، در دایرکتوری _add_، فایل _Cargo.toml_ را ایجاد می‌کنیم که کل فضای کاری را پیکربندی می‌کند. این فایل بخش `[package]` نخواهد داشت. در عوض، با بخش `[workspace]` آغاز می‌شود که به ما اجازه می‌دهد اعضا را به فضای کاری اضافه کنیم. همچنین تأکید می‌کنیم از جدیدترین و بهترین الگوریتم resolver Cargo در فضای کاری خود استفاده کنیم با تنظیم مقدار `resolver` به `"3"`:

<span class="filename">Filename: Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-01-workspace/add/Cargo.toml}}
```

سپس، کریت باینری `adder` را با اجرای `cargo new` در داخل دایرکتوری _add_ ایجاد می‌کنیم:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-01-adder-crate/add
remove `members = ["adder"]` from Cargo.toml
rm -rf adder
cargo new adder
copy output below
-->

```console
$ cargo new adder
     Created binary (application) `adder` package
      Adding `adder` as member of workspace at `file:///projects/add`
```

اجرای `cargo new` داخل یک فضای کاری، بستهٔ تازه ایجادشده را به‌طور خودکار به کلید `members` در تعریف `[workspace]` در فایل _Cargo.toml_ فضای کاری اضافه می‌کند، مانند این:

```toml
{{#include ../listings/ch14-more-about-cargo/output-only-01-adder-crate/add/Cargo.toml}}
```

در این مرحله، می‌توانیم فضای کاری را با اجرای `cargo build` بسازیم. فایل‌های در دایرکتوری _add_ شما باید چنین باشند:

```text
├── Cargo.lock
├── Cargo.toml
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

فضای کاری یک دایرکتوری _target_ در بالاترین سطح دارد که artifactهای کامپایل‌شده در آن قرار می‌گیرند؛ بستهٔ `adder` دایرکتوری _target_ مخصوص خود را ندارد. حتی اگر `cargo build` را از داخل دایرکتوری _adder_ اجرا کنیم، artifactهای کامپایل‌شده همچنان در _add/target_ قرار می‌گیرند نه _add/adder/target_. Cargo دایرکتوری _target_ را در یک فضای کاری به این شکل ساختار می‌دهد زیرا کریت‌های یک فضای کاری قرار است به یکدیگر وابسته باشند. اگر هر کریت دایرکتوری _target_ خود را داشت، هر کریت باید هر یک از دیگر کریت‌های فضای کاری را بازکامپایل می‌کرد تا artifactها را در دایرکتوری _target_ خود قرار دهد. با اشتراک‌گذاری یک دایرکتوری _target_ واحد، کریت‌ها می‌توانند از بازساخت‌های غیرضروری اجتناب کنند.

<span id="creating-the-second-package-in-the-workspace"></span>
### ساختن دومین بسته در فضای کاری

سپس، بیایید یک بستهٔ عضو دیگر در فضای کاری ایجاد کنیم و آن را `add_one` بنامیم. یک کریت کتابخانه‌ای جدید به نام `add_one` تولید کنید:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-02-add-one/add
remove `"add_one"` from `members` list in Cargo.toml
rm -rf add_one
cargo new add_one --lib
copy output below
-->

```console
$ cargo new add_one --lib
     Created library `add_one` package
      Adding `add_one` as member of workspace at `file:///projects/add`
```

فایل _Cargo.toml_ بالاترین سطح اکنون مسیر _add_one_ را در فهرست `members` شامل می‌شود:

<span class="filename">Filename: Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/Cargo.toml}}
```

دایرکتوری _add_ شما اکنون باید این دایرکتوری‌ها و فایل‌ها را داشته باشد:

```text
├── Cargo.lock
├── Cargo.toml
├── add_one
│   ├── Cargo.toml
│   └── src
│       └── lib.rs
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

در فایل _add_one/src/lib.rs_، بیایید تابع `add_one` را اضافه کنیم:

<span class="filename">Filename: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/add_one/src/lib.rs}}
```

اکنون می‌توانیم بستهٔ `adder` همراه باینری خود را به بستهٔ `add_one` که کتابخانهٔ ما را دارد وابسته کنیم. ابتدا باید یک وابستگی مسیری (path dependency) به `add_one` به فایل _adder/Cargo.toml_ اضافه کنیم.

<span class="filename">Filename: adder/Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/adder/Cargo.toml:6:7}}
```

Cargo فرض نمی‌کند کریت‌های یک فضای کاری به یکدیگر وابسته‌اند، بنابراین باید روابط وابستگی را به‌صراحت مشخص کنیم.

سپس، بیایید از تابع `add_one` (از کریت `add_one`) در کریت `adder` استفاده کنیم. فایل _adder/src/main.rs_ را باز کنید و تابع `main` را تغییر دهید تا تابع `add_one` را فراخوانی کند، همان‌طور که در Listing 14-7 آمده است.

<Listing number="14-7" file-name="adder/src/main.rs" caption="استفاده از کریت کتابخانه‌ای `add_one` از کریت `adder`">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-07/add/adder/src/main.rs}}
```

</Listing>

بیایید فضای کاری را با اجرای `cargo build` در دایرکتوری بالاترین سطح _add_ بسازیم!

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-07/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.22s
```

برای اجرای کریت باینری از دایرکتوری _add_، می‌توانیم با استفاده از آرگومان `-p` و نام بسته همراه `cargo run` مشخص کنیم کدام بسته از فضای کاری را اجرا کنیم:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-07/add
cargo run -p adder
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo run -p adder
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/adder`
Hello, world! 10 plus one is 11!
```

این کد در _adder/src/main.rs_ را اجرا می‌کند که به کریت `add_one` وابسته است.

<!-- Old headings. Do not remove or links may break. -->

<a id="depending-on-an-external-package-in-a-workspace"></a>

<span id="depending-on-an-external-package"></span>
### وابستگی به یک بستهٔ خارجی

توجه کنید فضای کاری تنها یک فایل _Cargo.lock_ در بالاترین سطح دارد، به جای داشتن یک _Cargo.lock_ در دایرکتوری هر کریت. این تضمین می‌کند همهٔ کریت‌ها از یک نسخه از همهٔ وابستگی‌ها استفاده می‌کنند. اگر بستهٔ `rand` را به فایل‌های _adder/Cargo.toml_ و _add_one/Cargo.toml_ اضافه کنیم، Cargo هر دو را به یک نسخه از `rand` تبدیل می‌کند و آن را در _Cargo.lock_ یکتا ثبت می‌کند. اینکه همهٔ کریت‌های فضای کاری از وابستگی‌های یکسان استفاده کنند یعنی کریت‌ها همیشه با یکدیگر سازگار خواهند بود. بیایید بستهٔ `rand` را به بخش `[dependencies]` در فایل _add_one/Cargo.toml_ اضافه کنیم تا بتوانیم از کریت `rand` در کریت `add_one` استفاده کنیم:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch02-00-guessing-game-tutorial.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
-->

<span class="filename">Filename: add_one/Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add/add_one/Cargo.toml:6:7}}
```

اکنون می‌توانیم `use rand;` را به فایل _add_one/src/lib.rs_ اضافه کنیم، و ساخت کل فضای کاری با اجرای `cargo build` در دایرکتوری _add_ کریت `rand` را واکشی و کامپایل می‌کند. یک هشدار دریافت خواهیم کرد زیرا به `rand` که به scope آوردیم ارجاعی نمی‌دهیم:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
    Updating crates.io index
  Downloaded rand v0.10.1
   --snip--
   Compiling rand v0.10.1
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
warning: unused import: `rand`
 --> add_one/src/lib.rs:1:5
  |
1 | use rand;
  |     ^^^^
  |
  = note: `#[warn(unused_imports)]` (part of `#[warn(unused)]`) on by default

warning: `add_one` (lib) generated 1 warning (run `cargo fix --lib -p add_one` to apply 1 suggestion)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.95s
```

فایل _Cargo.lock_ بالاترین سطح اکنون اطلاعاتی دربارهٔ وابستگی `add_one` به `rand` دارد. با این حال، حتی اگر `rand` جایی در فضای کاری استفاده شده باشد، نمی‌توانیم در دیگر کریت‌های فضای کاری از آن استفاده کنیم مگر اینکه `rand` را به فایل‌های _Cargo.toml_ آن‌ها نیز اضافه کنیم. برای مثال، اگر `use rand;` را به فایل _adder/src/main.rs_ برای بستهٔ `adder` اضافه کنیم، خطایی دریافت می‌کنیم:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-03-use-rand/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
  --snip--
   Compiling adder v0.1.0 (file:///projects/add/adder)
error[E0432]: unresolved import `rand`
 --> adder/src/main.rs:2:5
  |
2 | use rand;
  |     ^^^^ no external crate `rand`
```

برای رفع این مشکل، فایل _Cargo.toml_ بستهٔ `adder` را ویرایش کنید و نشان دهید `rand` وابستگی آن نیز هست. ساخت بستهٔ `adder`، `rand` را به فهرست وابستگی‌های `adder` در _Cargo.lock_ اضافه می‌کند، اما هیچ نسخهٔ اضافی از `rand` دانلود نمی‌شود. Cargo تضمین می‌کند هر کریت در هر بستهٔ فضای کاری که از بستهٔ `rand` استفاده می‌کند، همان نسخه را استفاده کند تا زمانی که نسخه‌های سازگاری از `rand` را مشخص کنند، که در فضا صرفه‌جویی می‌کند و تضمین می‌کند کریت‌های فضای کاری با یکدیگر سازگار باشند.

اگر کریت‌های فضای کاری نسخه‌های ناسازگاری از یک وابستگی یکسان را مشخص کنند، Cargo هر یک را تبدیل می‌کند اما همچنان سعی می‌کند کمترین تعداد نسخه‌ها را تبدیل کند.

<span id="adding-a-test-to-a-workspace"></span>
### افزودن یک آزمون به یک فضای کاری

برای بهبودی دیگر، بیایید آزمونی برای تابع `add_one::add_one` در داخل کریت `add_one` اضافه کنیم:

<span class="filename">Filename: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add/add_one/src/lib.rs}}
```

اکنون `cargo test` را در دایرکتوری بالاترین سطح _add_ اجرا کنید. اجرای `cargo test` در یک فضای کاری با این ساختار، آزمون‌های همهٔ کریت‌های فضای کاری را اجرا می‌کند:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add
cargo test
copy output below; the output updating script doesn't handle subdirectories in
paths properly
-->

```console
$ cargo test
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.20s
     Running unittests src/lib.rs (target/debug/deps/add_one-93c49ee75dc46543)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running unittests src/main.rs (target/debug/deps/adder-3a47283c568d2b6a)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

اولین بخش خروجی نشان می‌دهد آزمون `it_works` در کریت `add_one` پاس شد. بخش بعدی نشان می‌دهد صفر آزمون در کریت `adder` یافت شد، و سپس آخرین بخش نشان می‌دهد صفر آزمون مستندات در کریت `add_one` یافت شد.

همچنین می‌توانیم آزمون‌های یک کریت خاص را در یک فضای کاری از دایرکتوری بالاترین سطح با استفاده از فلگ `-p` و مشخص کردن نام کریتی که می‌خواهیم آزمایش کنیم اجرا کنیم:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add
cargo test -p add_one
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo test -p add_one
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running unittests src/lib.rs (target/debug/deps/add_one-93c49ee75dc46543)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

این خروجی نشان می‌دهد `cargo test` تنها آزمون‌های کریت `add_one` را اجرا کرد و آزمون‌های کریت `adder` را اجرا نکرد.

اگر کریت‌های فضای کاری را در [crates.io](https://crates.io/)<!-- ignore --> منتشر کنید، هر کریت در فضای کاری باید به‌طور جداگانه منتشر شود. مانند `cargo test`، می‌توانیم یک کریت خاص را در فضای کاری خود با استفاده از فلگ `-p` و مشخص کردن نام کریتی که می‌خواهیم منتشر کنیم منتشر کنیم.

برای تمرین بیشتر، یک کریت `add_two` را به این فضای کاری به شکلی مشابه کریت `add_one` اضافه کنید!

با رشد پروژهٔ شما، استفاده از یک فضای کاری را در نظر بگیرید: این امکان را فراهم می‌کند که با مؤلفه‌های کوچک‌تر و قابل‌درک‌تر کار کنید تا یک تودهٔ بزرگ کد. علاوه بر این، نگه‌داشتن کریت‌ها در یک فضای کاری می‌تواند هماهنگی بین کریت‌ها را آسان‌تر کند اگر اغلب هم‌زمان تغییر می‌کنند.
