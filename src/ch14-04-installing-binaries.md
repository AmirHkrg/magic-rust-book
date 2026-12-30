<!-- Old headings. Do not remove or links may break. -->

<a id="installing-binaries-from-cratesio-with-cargo-install"></a>

<span id="installing-binaries-with-cargo-install"></span>
## نصب باینری‌ها با `cargo install`

دستور `cargo install` به شما امکان می‌دهد باینری کریت‌ها را به صورت محلی نصب و استفاده کنید. این قرار نیست جایگزین بسته‌های سیستم شود؛ هدف آن راهی راحت برای توسعه‌دهندگان راست است تا ابزارهایی را که دیگران روی [crates.io](https://crates.io/)<!-- ignore --> به اشتراک گذاشته‌اند نصب کنند. توجه کنید فقط می‌توانید بسته‌هایی را نصب کنید که _binary target_ دارند. یک _binary target_ برنامهٔ قابل اجرایی است که اگر کریت فایل _src/main.rs_ یا فایل دیگری که به عنوان باینری مشخص شده داشته باشد ایجاد می‌شود، در مقابل _library target_ که خودش به تنهایی قابل اجرا نیست اما برای گنجاندن در برنامه‌های دیگر مناسب است. معمولاً کریت‌ها در فایل README خود اطلاعاتی دارند دربارهٔ اینکه آیا یک کریت کتابخانه است، _binary target_ دارد، یا هر دو.

تمام باینری‌های نصب‌شده با `cargo install` در پوشهٔ _bin_ ریشهٔ نصب ذخیره می‌شوند. اگر راست را با _rustup.rs_ نصب کرده‌اید و هیچ پیکربندی سفارشی ندارید، این پوشه *$HOME/.cargo/bin* خواهد بود. اطمینان حاصل کنید این پوشه در `$PATH` شما قرار دارد تا بتوانید برنامه‌هایی را که با `cargo install` نصب کرده‌اید اجرا کنید.

برای مثال، در فصل ۱۲ اشاره کردیم که پیاده‌سازی راستی ابزار `grep` به نام `ripgrep` برای جستجوی فایل‌ها وجود دارد. برای نصب `ripgrep` می‌توانیم موارد زیر را اجرا کنیم:

<!-- manual-regeneration
cargo install something you don't have, copy relevant output below
-->

```console
$ cargo install ripgrep
    Updating crates.io index
  Downloaded ripgrep v14.1.1
  Downloaded 1 crate (213.6 KB) in 0.40s
  Installing ripgrep v14.1.1
--snip--
   Compiling grep v0.3.2
    Finished `release` profile [optimized + debuginfo] target(s) in 6.73s
  Installing ~/.cargo/bin/rg
   Installed package `ripgrep v14.1.1` (executable `rg`)
```

دومین خط از آخر خروجی محل و نام باینری نصب‌شده را نشان می‌دهد که در مورد `ripgrep` برابر `rg` است. تا زمانی که پوشهٔ نصب در `$PATH` شما باشد، همان‌طور که پیش‌تر گفته شد، می‌توانید سپس `rg --help` را اجرا کنید و شروع به استفاده از ابزاری سریع‌تر و بیشتر راستی برای جستجوی فایل‌ها کنید!
