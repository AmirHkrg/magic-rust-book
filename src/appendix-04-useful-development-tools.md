<span id="appendix-d-useful-development-tools"></span>
## پیوست D: ابزارهای مفید توسعه

در این پیوست، دربارهٔ برخی ابزارهای مفید توسعه که پروژهٔ راست فراهم می‌کند صحبت می‌کنیم. به قالب‌بندی خودکار، راه‌های سریع اعمال اصلاحات هشدارها، یک linter، و یکپارچه‌سازی با IDEها می‌پردازیم.

<span id="automatic-formatting-with-rustfmt"></span>
### قالب‌بندی خودکار با `rustfmt`

ابزار `rustfmt` کد شما را بر اساس سبک کد جامعه قالب‌بندی می‌کند. بسیاری از پروژه‌های مشارکتی از `rustfmt` استفاده می‌کنند تا از بحث دربارهٔ اینکه هنگام نوشتن راست از کدام سبک استفاده شود جلوگیری کنند: همه کد خود را با این ابزار قالب‌بندی می‌کنند.

نصب‌های راست به‌طور پیش‌فرض شامل `rustfmt` هستند، بنابراین باید برنامه‌های `rustfmt` و `cargo-fmt` را از پیش روی سیستم خود داشته باشید. این دو دستور مشابه `rustc` و `cargo` هستند به این معنا که `rustfmt` کنترل دقیق‌تری فراهم می‌کند و `cargo-fmt` قراردادهای پروژه‌ای را که از Cargo استفاده می‌کند درک می‌کند. برای قالب‌بندی هر پروژهٔ Cargo، موارد زیر را وارد کنید:

```console
$ cargo fmt
```

اجرای این دستور همهٔ کد راست در crate جاری را قالب‌بندی مجدد می‌کند. این دستور باید فقط سبک کد را تغییر دهد، نه معانی کد را. برای اطلاعات بیشتر دربارهٔ `rustfmt`، به [مستندات آن][rustfmt] مراجعه کنید.

<span id="fix-your-code-with-rustfix"></span>
### اصلاح کد با `rustfix`

ابزار `rustfix` همراه نصب‌های راست ارائه می‌شود و می‌تواند به‌طور خودکار هشدارهای کامپایلر را که راه روشنی برای اصلاح مشکل دارند — که احتمالاً همان چیزی است که می‌خواهید — اصلاح کند. احتمالاً پیش از این هشدارهای کامپایلر را دیده‌اید. برای مثال، این کد را در نظر بگیرید:

<span class="filename">Filename: src/main.rs</span>

```rust
fn main() {
    let mut x = 42;
    println!("{x}");
}
```

در اینجا، متغیر `x` را به‌صورت تغییرپذیر تعریف می‌کنیم، اما هرگز آن را تغییر نمی‌دهیم. راست ما را دربارهٔ آن هشدار می‌دهد:

```console
$ cargo build
   Compiling myprogram v0.1.0 (file:///projects/myprogram)
warning: variable does not need to be mutable
 --> src/main.rs:2:9
  |
2 |     let mut x = 0;
  |         ----^
  |         |
  |         help: remove this `mut`
  |
  = note: `#[warn(unused_mut)]` on by default
```

هشدار پیشنهاد می‌کند کلیدواژهٔ `mut` را حذف کنیم. می‌توانیم به‌طور خودکار آن پیشنهاد را با استفاده از ابزار `rustfix` با اجرای دستور `cargo fix` اعمال کنیم:

```console
$ cargo fix
    Checking myprogram v0.1.0 (file:///projects/myprogram)
      Fixing src/main.rs (1 fix)
    Finished dev [unoptimized + debuginfo] target(s) in 0.59s
```

وقتی دوباره به _src/main.rs_ نگاه می‌کنیم، خواهیم دید که `cargo fix` کد را تغییر داده است:

<span class="filename">Filename: src/main.rs</span>

```rust
fn main() {
    let x = 42;
    println!("{x}");
}
```

متغیر `x` اکنون تغییرناپذیر است و هشدار دیگر ظاهر نمی‌شود.

همچنین می‌توانید از دستور `cargo fix` برای انتقال کد خود بین نسخه‌های مختلف راست (editions) استفاده کنید. نسخه‌ها در [پیوست E][editions]<!--
ignore --> پوشش داده شده‌اند.

<span id="more-lints-with-clippy"></span>
### linterهای بیشتر با Clippy

ابزار Clippy مجموعه‌ای از lintها برای تحلیل کد شماست تا بتوانید اشتباهات رایج را بگیرید و کد راست خود را بهبود دهید. Clippy همراه نصب‌های استاندارد راست ارائه می‌شود.

برای اجرای lintهای Clippy روی هر پروژهٔ Cargo، موارد زیر را وارد کنید:

```console
$ cargo clippy
```

برای مثال، فرض کنید برنامه‌ای می‌نویسید که از تقریبی از یک ثابت ریاضی، مانند pi، استفاده می‌کند، همان‌طور که این برنامه می‌کند:

<Listing file-name="src/main.rs">

```rust
fn main() {
    let x = 3.1415;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

</Listing>

اجرای `cargo clippy` روی این پروژه این خطا را نتیجه می‌دهد:

```text
error: approximate value of `f{32, 64}::consts::PI` found
 --> src/main.rs:2:13
  |
2 |     let x = 3.1415;
  |             ^^^^^^
  |
  = note: `#[deny(clippy::approx_constant)]` on by default
  = help: consider using the constant directly
  = help: for further information visit https://rust-lang.github.io/rust-clippy/master/index.html#approx_constant
```

این خطا به شما می‌گوید که راست از پیش ثابت `PI` دقیق‌تری تعریف کرده است، و برنامهٔ شما اگر از آن ثابت استفاده کند صحیح‌تر خواهد بود. سپس کد خود را تغییر می‌دهید تا از ثابت `PI` استفاده کند.

کد زیر هیچ خطایی یا هشداری از Clippy تولید نمی‌کند:

<Listing file-name="src/main.rs">

```rust
fn main() {
    let x = std::f64::consts::PI;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

</Listing>

برای اطلاعات بیشتر دربارهٔ Clippy، به [مستندات آن][clippy] مراجعه کنید.

<span id="ide-integration-using-rust-analyzer"></span>
### یکپارچه‌سازی با IDE با استفاده از `rust-analyzer`

برای کمک به یکپارچه‌سازی با IDE، جامعهٔ راست استفاده از [`rust-analyzer`][rust-analyzer]<!-- ignore --> را توصیه می‌کند. این ابزار مجموعه‌ای از ابزارهای متمرکز بر کامپایلر است که [Language Server Protocol][lsp]<!--
ignore --> را صحبت می‌کنند، که مشخصه‌ای برای ارتباط IDEها و زبان‌های برنامه‌نویسی با یکدیگر است. کلاینت‌های مختلف می‌توانند از `rust-analyzer` استفاده کنند، مانند [پلاگین Rust analyzer برای Visual Studio Code][vscode].

برای دستورالعمل‌های نصب به صفحهٔ [خانه][rust-analyzer]<!-- ignore --> پروژهٔ `rust-analyzer` مراجعه کنید، سپس پشتیبانی language server را در IDE خاص خود نصب کنید. IDE شما قابلیت‌هایی مانند تکمیل خودکار، پرش به تعریف، و خطاهای درون‌خطی را به دست خواهد آورد.

[rustfmt]: https://github.com/rust-lang/rustfmt
[editions]: appendix-05-editions.md
[clippy]: https://github.com/rust-lang/rust-clippy
[rust-analyzer]: https://rust-analyzer.github.io
[lsp]: http://langserver.org/
[vscode]: https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer
