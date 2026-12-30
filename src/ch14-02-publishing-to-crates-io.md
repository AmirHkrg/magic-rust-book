<span id="publishing-a-crate-to-cratesio"></span>
## انتشار یک کریت در Crates.io

ما بسته‌ها را از [crates.io](https://crates.io/)<!-- ignore --> به‌عنوان وابستگی‌های پروژهٔ خود استفاده کرده‌ایم، اما می‌توانید با انتشار بسته‌های خود نیز کد خود را با دیگران به اشتراک بگذارید. رجیستری کریت در [crates.io](https://crates.io/)<!-- ignore --> کد منبع بسته‌های شما را توزیع می‌کند، بنابراین بیشتر میزبان کدهایی است که متن‌باز هستند.

راست و Cargo ویژگی‌هایی دارند که انتشار بستهٔ شما را برای دیگران آسان‌تر می‌کنند تا آن را بیابند و استفاده کنند. ما برخی از این ویژگی‌ها را در ادامه بررسی می‌کنیم و سپس توضیح می‌دهیم چگونه یک بسته را منتشر کنید.

<span id="making-useful-documentation-comments"></span>
### نوشتن documentation commentهای مفید

مستندسازی دقیق بسته‌های شما به دیگر کاربران کمک می‌کند بدانند چگونه و چه زمانی از آن‌ها استفاده کنند، بنابراین ارزش دارد زمانی صرف نوشتن مستندات کنید. در فصل ۳، بحث کردیم چگونه با استفاده از دو slash، `//`، کد راست را کامنت کنیم. راست همچنین نوع خاصی از کامنت برای مستندسازی دارد، که به‌طور مناسب _documentation comment_ نامیده می‌شود و مستندات HTML تولید می‌کند. HTML محتوای documentation commentها را برای آیتم‌های public API نمایش می‌دهد که برای برنامه‌نویسانی که می‌خواهند بدانند چگونه از کریت شما _استفاده_ کنند در نظر گرفته شده است، نه اینکه کریت شما چگونه _پیاده‌سازی_ شده است.

documentation commentها از سه slash، `///`، به جای دو slash استفاده می‌کنند و از notation Markdown برای فرمت‌دهی متن پشتیبانی می‌کنند. documentation commentها را دقیقاً قبل از آیتمی که مستند می‌کنند قرار دهید. Listing 14-1 documentation commentهایی برای تابع `add_one` در کریتی به نام `my_crate` نشان می‌دهد.

<Listing number="14-1" file-name="src/lib.rs" caption="یک documentation comment برای یک تابع">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-01/src/lib.rs}}
```

</Listing>

در اینجا، توضیحی دربارهٔ آنچه تابع `add_one` انجام می‌دهد می‌دهیم، بخشی را با عنوان `Examples` شروع می‌کنیم و سپس کدی فراهم می‌کنیم که نشان می‌دهد چگونه از تابع `add_one` استفاده کنید. می‌توانیم مستندات HTML را از این documentation comment با اجرای `cargo doc` تولید کنیم. این دستور ابزار `rustdoc` را که همراه با راست توزیع می‌شود اجرا می‌کند و مستندات HTML تولیدشده را در پوشهٔ _target/doc_ قرار می‌دهد.

برای راحتی، اجرای `cargo doc --open` مستندات HTML برای کریت فعلی شما (و همچنین مستندات تمام وابستگی‌های کریت شما) را build می‌کند و نتیجه را در مرورگر وب باز می‌کند. به تابع `add_one` navigate کنید و خواهید دید متن در documentation commentها چگونه render می‌شود، همان‌طور که در شکل 14-1 نشان داده شده است.

<img alt="Rendered HTML documentation for the `add_one` function of `my_crate`" src="img/trpl14-01.png" class="center" />

<span class="caption">شکل 14-1: مستندات HTML برای تابع `add_one`</span>

<span id="commonly-used-sections"></span>
#### بخش‌های رایج استفاده‌شده

ما از عنوان Markdown `# Examples` در Listing 14-1 استفاده کردیم تا بخشی در HTML با عنوان “Examples” ایجاد کنیم. در اینجا برخی دیگر از بخش‌هایی که نویسندگان کریت معمولاً در مستندات خود استفاده می‌کنند آمده است:

- **Panics**: این‌ها سناریوهایی هستند که در آن‌ها تابع مستندشده ممکن است panic کند. فراخوانندگان تابع که نمی‌خواهند برنامه‌هایشان panic کند باید اطمینان حاصل کنند که تابع را در این situationها فراخوانی نمی‌کنند.
- **Errors**: اگر تابع `Result` برمی‌گرداند، توضیح دادن kindهای خطاهایی که ممکن است رخ دهند و conditionهایی که ممکن است باعث برگرداندن آن خطاها شوند می‌تواند برای فراخوانندگان مفید باشد تا بتوانند کدی بنویسند که kindهای مختلف خطا را به شیوه‌های متفاوت مدیریت کند.
- **Safety**: اگر تابع `unsafe` است که فراخوانی شود (ما در فصل ۲۰ دربارهٔ unsafety بحث می‌کنیم)، باید بخشی وجود داشته باشد که توضیح دهد چرا تابع unsafe است و invariantهایی را که تابع انتظار دارد فراخوانندگان رعایت کنند پوشش دهد.

بیشتر documentation commentها نیازی به همهٔ این بخش‌ها ندارند، اما این یک checklist خوب است تا شما را به یاد aspectsهایی از کد شما بیندازد که کاربران علاقه‌مند خواهند بود بدانند.

<span id="documentation-comments-as-tests"></span>
#### Documentation Comments as Tests

افزودن code blockهای example در documentation commentهای شما می‌تواند نحوهٔ استفاده از library شما را نشان دهد و یک bonus اضافی نیز دارد: اجرای `cargo test` code exampleهای در مستندات شما را به‌عنوان تست اجرا می‌کند! چیزی بهتر از مستندات با exampleها وجود ندارد. اما چیزی بدتر از exampleهایی که کار نمی‌کنند وجود ندارد زیرا کد از زمان نوشتن مستندات تغییر کرده است. اگر `cargo test` را با مستندات تابع `add_one` از Listing 14-1 اجرا کنیم، بخشی در نتایج تست خواهیم دید که به این شکل است:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-01/
cargo test
copy just the doc-tests section below
-->

```text
   Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.27s
```

حال، اگر یا تابع یا example را تغییر دهیم به گونه‌ای که `assert_eq!` در example panic کند و `cargo test` را دوباره اجرا کنیم، خواهیم دید که doc testها تشخیص می‌دهند example و کد از هم out of sync هستند!

<!-- Old headings. Do not remove or links may break. -->

<a id="commenting-contained-items"></a>

<span id="contained-item-comments"></span>
#### Contained Item Comments

سبک doc comment `//!` مستندات را به آیتمی که *حاوی* کامنت‌ها است اضافه می‌کند به جای آیتم‌هایی که *دنبال* کامنت‌ها می‌آیند. ما معمولاً از این doc commentها داخل فایل ریشهٔ کریت (_src/lib.rs_ به‌طور قراردادی) یا داخل یک ماژول برای مستندسازی کل کریت یا ماژول استفاده می‌کنیم.

برای مثال، برای افزودن مستنداتی که هدف کریت `my_crate` که حاوی تابع `add_one` است را توضیح می‌دهد، documentation commentهایی که با `//!` شروع می‌شوند به ابتدای فایل _src/lib.rs_ اضافه می‌کنیم، همان‌طور که در Listing 14-2 نشان داده شده است.

<Listing number="14-2" file-name="src/lib.rs" caption="مستندات کل کریت `my_crate`">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-02/src/lib.rs:here}}
```

</Listing>

توجه کنید هیچ کدی پس از آخرین خطی که با `//!` شروع می‌شود وجود ندارد. چون کامنت‌ها را با `//!` به جای `///` شروع کردیم، ما در حال مستندسازی آیتمی هستیم که این کامنت را *حاوی* می‌کند به جای آیتمی که *دنبال* این کامنت می‌آید. در این مورد، آن آیتم فایل _src/lib.rs_ است که ریشهٔ کریت است. این کامنت‌ها کل کریت را توضیح می‌دهند.

وقتی `cargo doc --open` را اجرا می‌کنیم، این کامنت‌ها در صفحهٔ اول مستندات `my_crate` بالای فهرست آیتم‌های public کریت نمایش داده می‌شوند، همان‌طور که در شکل 14-2 نشان داده شده است.

documentation commentهای داخل آیتم‌ها برای توضیح کریت‌ها و ماژول‌ها به‌ویژه مفید هستند. از آن‌ها برای توضیح هدف کلی container استفاده کنید تا به کاربران خود کمک کنید سازمان‌دهی کریت را بفهمند.

<img alt="Rendered HTML documentation with a comment for the crate as a whole" src="img/trpl14-02.png" class="center" />

<span class="caption">شکل 14-2: مستندات renderشدهٔ `my_crate`، شامل کامنتی که کل کریت را توضیح می‌دهد</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="exporting-a-convenient-public-api-with-pub-use"></a>

<span id="exporting-a-convenient-public-api"></span>
### Export کردن public API راحت

ساختار public API شما یکی از ملاحظات اصلی هنگام انتشار یک کریت است. افرادی که از کریت شما استفاده می‌کنند با ساختار آن به اندازهٔ شما آشنا نیستند و اگر کریت شما hierarchy ماژول بزرگی داشته باشد ممکن است در یافتن بخش‌هایی که می‌خواهند استفاده کنند دچار مشکل شوند.

در فصل ۷، بحث کردیم چگونه با استفاده از کلیدواژهٔ `pub` آیتم‌ها را public کنیم و چگونه با کلیدواژهٔ `use` آیتم‌ها را به scope بیاوریم. با این حال، ساختاری که هنگام توسعهٔ یک کریت برای شما منطقی است ممکن است برای کاربران شما خیلی راحت نباشد. ممکن است بخواهید structهای خود را در hierarchyای با چند سطح سازمان‌دهی کنید، اما سپس افرادی که می‌خواهند از typeای که deep در hierarchy تعریف کرده‌اید استفاده کنند ممکن است در یافتن اینکه آن type وجود دارد دچار مشکل شوند. آن‌ها ممکن است همچنین از اینکه باید `use my_crate::some_module::another_module::UsefulType;` وارد کنند به جای `use my_crate::UsefulType;` annoyed شوند.

خبر خوب این است که اگر ساختار _راحت_ نباشد برای دیگران که از library دیگری استفاده می‌کنند، نیازی نیست سازمان‌دهی داخلی خود را rearrange کنید: در عوض، می‌توانید با استفاده از `pub use` آیتم‌ها را re-export کنید تا ساختار publicای ایجاد کنید که با ساختار private شما متفاوت است. *Re-export کردن* یک آیتم public را از یک location می‌گیرد و آن را در location دیگری public می‌کند، گویی در آن location دیگر تعریف شده است.

برای مثال، فرض کنید libraryای به نام `art` برای مدل‌سازی مفاهیم artistic ساخته‌ایم. درون این library دو ماژول وجود دارد: یک ماژول `kinds` که حاوی دو enum به نام‌های `PrimaryColor` و `SecondaryColor` است و یک ماژول `utils` که حاوی تابعی به نام `mix` است، همان‌طور که در Listing 14-3 نشان داده شده است.

<Listing number="14-3" file-name="src/lib.rs" caption="یک library `art` با آیتم‌های سازمان‌دهی‌شده در ماژول‌های `kinds` و `utils`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-03/src/lib.rs:here}}
```

</Listing>

شکل 14-3 نشان می‌دهد صفحهٔ اول مستندات این کریت که توسط `cargo doc` تولید شده چگونه به نظر می‌رسد.

<img alt="Rendered documentation for the `art` crate that lists the `kinds` and `utils` modules" src="img/trpl14-03.png" class="center" />

<span class="caption">شکل 14-3: صفحهٔ اول مستندات کریت `art` که ماژول‌های `kinds` و `utils` را فهرست می‌کند</span>

توجه کنید typeهای `PrimaryColor` و `SecondaryColor` در صفحهٔ اول فهرست نشده‌اند، و همچنین تابع `mix`. باید روی `kinds` و `utils` کلیک کنیم تا آن‌ها را ببینیم.

کریت دیگری که به این library وابسته است نیاز به `use` statementهایی دارد که آیتم‌ها را از `art` به scope می‌آورند و ساختار ماژولی که در حال حاضر تعریف شده را مشخص می‌کند. Listing 14-4 مثالی از کریتی که از آیتم‌های `PrimaryColor` و `mix` از کریت `art` استفاده می‌کند نشان می‌دهد.

<Listing number="14-4" file-name="src/main.rs" caption="یک کریت که از آیتم‌های کریت `art` استفاده می‌کند با ساختار داخلی آن exportشده">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-04/src/main.rs}}
```

</Listing>

نویسندهٔ کد در Listing 14-4 که از کریت `art` استفاده می‌کند باید می‌فهمید که `PrimaryColor` در ماژول `kinds` و `mix` در ماژول `utils` است. ساختار ماژول کریت `art` برای توسعه‌دهندگانی که روی کریت `art` کار می‌کنند بیشتر relevant است تا کسانی که از آن استفاده می‌کنند. ساختار داخلی هیچ اطلاعات مفیدی برای کسی که می‌خواهد بفهمد چگونه از کریت `art` استفاده کند فراهم نمی‌کند، بلکه باعث confusion می‌شود زیرا توسعه‌دهندگانی که از آن استفاده می‌کنند باید بفهمند کجا باید look کنند و باید نام ماژول‌ها را در `use` statementها مشخص کنند.

برای حذف سازمان‌دهی داخلی از public API، می‌توانیم کد کریت `art` در Listing 14-3 را تغییر دهیم تا `pub use` statementهایی برای re-export کردن آیتم‌ها در سطح بالا اضافه کنیم، همان‌طور که در Listing 14-5 نشان داده شده است.

<Listing number="14-5" file-name="src/lib.rs" caption="افزودن `pub use` statementها برای re-export کردن آیتم‌ها">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-05/src/lib.rs:here}}
```

</Listing>

مستندات API که `cargo doc` برای این کریت تولید می‌کند اکنون re-exportها را در صفحهٔ اول فهرست و link می‌کند، همان‌طور که در شکل 14-4 نشان داده شده است و typeهای `PrimaryColor` و `SecondaryColor` و تابع `mix` را راحت‌تر می‌یابید.

<img alt="Rendered documentation for the `art` crate with the re-exports on the front page" src="img/trpl14-04.png" class="center" />

<span class="caption">شکل 14-4: صفحهٔ اول مستندات کریت `art` که re-exportها را فهرست می‌کند</span>

کاربران کریت `art` همچنان می‌توانند ساختار داخلی از Listing 14-3 را ببینند و استفاده کنند همان‌طور که در Listing 14-4 نشان داده شد، یا می‌توانند از ساختار راحت‌تر در Listing 14-5 استفاده کنند، همان‌طور که در Listing 14-6 نشان داده شده است.

<Listing number="14-6" file-name="src/main.rs" caption="یک برنامه که از آیتم‌های re-exportشده از کریت `art` استفاده می‌کند">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-06/src/main.rs:here}}
```

</Listing>

در مواردی که چندین ماژول تو در تو وجود دارد، re-export کردن typeها در سطح بالا با `pub use` می‌تواند تفاوت قابل توجهی در تجربهٔ افرادی که از کریت استفاده می‌کنند ایجاد کند. یکی دیگر از کاربردهای رایج `pub use` re-export کردن definitionهای یک وابستگی در کریت فعلی است تا آن definitionها بخشی از public API کریت شما شوند.

ایجاد یک ساختار public API مفید بیشتر هنر است تا علم، و می‌توانید iterate کنید تا APIای که برای کاربران شما بهترین کار می‌کند را بیابید. انتخاب `pub use` به شما flexibility در نحوهٔ سازمان‌دهی داخلی کریت خود می‌دهد و آن ساختار داخلی را از آنچه به کاربران خود present می‌کنید decouple می‌کند. کد برخی از کریت‌هایی که نصب کرده‌اید را ببینید تا ببینید آیا ساختار داخلی آن‌ها با public API آن‌ها متفاوت است یا نه.

<span id="setting-up-a-cratesio-account"></span>
### راه‌اندازی یک حساب Crates.io

پیش از اینکه هر کریتی را منتشر کنید، باید یک حساب در [crates.io](https://crates.io/)<!-- ignore --> ایجاد کنید و یک API token بگیرید. برای این کار، به صفحهٔ اصلی [crates.io](https://crates.io/)<!-- ignore --> بروید و از طریق حساب GitHub لاگین کنید. (حساب GitHub در حال حاضر یک requirement است، اما سایت ممکن است در آینده روش‌های دیگری برای ایجاد حساب پشتیبانی کند.) پس از لاگین، به تنظیمات حساب خود در [https://crates.io/me/](https://crates.io/me/)<!-- ignore --> بروید و API key خود را دریافت کنید. سپس، دستور `cargo login` را اجرا کنید و API key خود را هنگام prompt شدن paste کنید، مانند این:

```console
$ cargo login
abcdefghijklmnopqrstuvwxyz012345
```

این دستور به Cargo اطلاع می‌دهد که API token شما چیست و آن را به‌طور محلی در _~/.cargo/credentials.toml_ ذخیره می‌کند. توجه کنید این token یک secret است: آن را با هیچ‌کس دیگری share نکنید. اگر به هر دلیلی آن را با کسی share کردید، باید آن را revoke کنید و token جدیدی در [crates.io](https://crates.io/)<!-- ignore --> تولید کنید.

<span id="adding-metadata-to-a-new-crate"></span>
### افزودن Metadata به یک کریت جدید

فرض کنید کریتی دارید که می‌خواهید آن را منتشر کنید. پیش از انتشار، باید برخی metadata را در بخش `[package]` فایل _Cargo.toml_ کریت خود اضافه کنید.

کریت شما به یک نام unique نیاز دارد. هنگامی که روی یک کریت به‌طور محلی کار می‌کنید، می‌توانید کریت را هر چه می‌خواهید نام‌گذاری کنید. با این حال، نام‌های کریت در [crates.io](https://crates.io/)<!-- ignore --> بر اساس اولویت first-come, first-served تخصیص داده می‌شوند. وقتی نام یک کریت گرفته شد، هیچ‌کس دیگری نمی‌تواند کریتی با آن نام منتشر کند. پیش از تلاش برای انتشار یک کریت، نامی را که می‌خواهید استفاده کنید search کنید. اگر نام استفاده شده باشد، باید نام دیگری بیابید و field `name` را در فایل _Cargo.toml_ زیر بخش `[package]` ویرایش کنید تا از نام جدید برای انتشار استفاده کنید، مانند این:

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
```

حتی اگر نام uniqueای انتخاب کرده باشید، وقتی `cargo publish` را برای انتشار کریت در این نقطه اجرا کنید، یک warning و سپس یک error دریافت خواهید کرد:

<!-- manual-regeneration
Create a new package with an unregistered name, making no further modifications
  to the generated package, so it is missing the description and license fields.
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
warning: manifest has no description, license, license-file, documentation, homepage or repository.
See https://doc.rust-lang.org/cargo/reference/manifest.html#package-metadata for more info.
--snip--
error: failed to publish to registry at https://crates.io

Caused by:
  the remote server responded with an error (status 400 Bad Request): missing or empty metadata fields: description, license. Please see https://doc.rust-lang.org/cargo/reference/manifest.html for more information on configuring these fields
```

این نتیجهٔ یک error است زیرا برخی اطلاعات حیاتی را کم دارید: یک description و license ضروری هستند تا افراد بدانند کریت شما چه کاری انجام می‌دهد و تحت چه termsای می‌توانند از آن استفاده کنند. در _Cargo.toml_، descriptionای اضافه کنید که فقط یک یا دو جمله باشد، زیرا همراه با کریت شما در نتایج search ظاهر خواهد شد. برای field `license`، باید یک _license identifier value_ بدهید. [Linux Foundation’s Software Package Data Exchange (SPDX)][spdx] identifierهایی که می‌توانید برای این مقدار استفاده کنید را فهرست می‌کند. برای مثال، برای مشخص کردن اینکه کریت خود را تحت MIT License منتشر کرده‌اید، identifier `MIT` را اضافه کنید:

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
license = "MIT"
```

اگر می‌خواهید از licenseای استفاده کنید که در SPDX ظاهر نمی‌شود، باید متن آن license را در یک فایل قرار دهید، فایل را در پروژهٔ خود include کنید و سپس از `license-file` برای مشخص کردن نام آن فایل به جای استفاده از کلید `license` استفاده کنید.

راهنمایی دربارهٔ اینکه کدام license برای پروژهٔ شما appropriate است خارج از scope این کتاب است. بسیاری از افراد در جامعهٔ راست پروژه‌های خود را مانند راست تحت dual license `MIT OR Apache-2.0` منتشر می‌کنند. این practice نشان می‌دهد می‌توانید همچنین چند license identifier را که با `OR` جدا شده‌اند مشخص کنید تا چند license برای پروژهٔ خود داشته باشید.

با یک نام unique، version، description و license اضافه‌شده، فایل _Cargo.toml_ برای پروژه‌ای که آمادهٔ انتشار است ممکن است به این شکل باشد:

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"

[dependencies]
```

[مستندات Cargo](https://doc.rust-lang.org/cargo/) metadataهای دیگری که می‌توانید مشخص کنید را توضیح می‌دهد تا دیگران بتوانند کریت شما را راحت‌تر بیابند و استفاده کنند.

<span id="publishing-to-cratesio"></span>
### انتشار در Crates.io

اکنون که یک حساب ایجاد کرده‌اید، API token خود را ذخیره کرده‌اید، نامی برای کریت خود انتخاب کرده‌اید و metadata ضروری را مشخص کرده‌اید، آمادهٔ انتشار هستید! انتشار یک کریت یک version خاص را در [crates.io](https://crates.io/)<!-- ignore --> بارگذاری می‌کند تا دیگران بتوانند از آن استفاده کنند.

مراقب باشید، زیرا یک publish _دائمی_ است. version هرگز نمی‌تواند overwrite شود و کد نمی‌تواند حذف شود مگر در circumstances خاص. یکی از اهداف اصلی Crates.io این است که به‌عنوان یک archive دائمی از کد عمل کند تا build تمام پروژه‌هایی که به کریت‌های crates.io وابسته هستند کار کند. اجازه دادن به حذف versionها fulfillment آن هدف را impossible می‌کند. با این حال، هیچ محدودیتی در تعداد versionهای کریت که می‌توانید منتشر کنید وجود ندارد.

دستور `cargo publish` را دوباره اجرا کنید. باید اکنون موفق شود:

<!-- manual-regeneration
go to some valid crate, publish a new version
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
   Packaging guessing_game v0.1.0 (file:///projects/guessing_game)
     Packaged 6 files, 1.2KiB (895.0B compressed)
    Verifying guessing_game v0.1.0 (file:///projects/guessing_game)
    Compiling guessing_game v0.1.0
(file:///projects/guessing_game/target/package/guessing_game-0.1.0)
     Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.19s
    Uploading guessing_game v0.1.0 (file:///projects/guessing_game)
     Uploaded guessing_game v0.1.0 to registry `crates-io`
note: waiting for `guessing_game v0.1.0` to be available at registry
`crates-io`.
You may press ctrl-c to skip waiting; the crate should be available shortly.
    Published guessing_game v0.1.0 at registry `crates-io`
```

تبریک! کد خود را با جامعهٔ راست به اشتراک گذاشته‌اید و هر کسی می‌تواند به‌راحتی کریت شما را به‌عنوان وابستگی پروژهٔ خود اضافه کند.

<span id="publishing-a-new-version-of-an-existing-crate"></span>
### انتشار یک version جدید از یک کریت موجود

وقتی تغییراتی در کریت خود داده‌اید و آمادهٔ release یک version جدید هستید، مقدار `version` مشخص‌شده در فایل _Cargo.toml_ خود را تغییر دهید و دوباره منتشر کنید. از [Semantic Versioning rules][semver] برای تصمیم‌گیری دربارهٔ version number بعدی appropriate، بر اساس kind تغییراتی که داده‌اید، استفاده کنید. سپس، `cargo publish` را اجرا کنید تا version جدید بارگذاری شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="removing-versions-from-cratesio-with-cargo-yank"></a>
<a id="deprecating-versions-from-cratesio-with-cargo-yank"></a>

<span id="deprecating-versions-from-cratesio"></span>
### Deprecating versionها از Crates.io

اگرچه نمی‌توانید versionهای قبلی یک کریت را حذف کنید، می‌توانید جلوی افزودن آن‌ها به‌عنوان وابستگی جدید در پروژه‌های آینده را بگیرید. این وقتی مفید است که یک version کریت به یک دلیل یا دلیل دیگری broken باشد. در چنین situationهایی، Cargo yank کردن یک version کریت را پشتیبانی می‌کند.

_Yanking_ یک version جلوی وابستگی پروژه‌های جدید به آن version را می‌گیرد در حالی که به تمام پروژه‌های موجودی که به آن وابسته هستند اجازه می‌دهد ادامه دهند. essentially، یک yank به این معنی است که تمام پروژه‌هایی که _Cargo.lock_ دارند نمی‌شکنند و هر _Cargo.lock_ فایلی که در آینده تولید شود از version yankedشده استفاده نخواهد کرد.

برای yank کردن یک version از یک کریت، در پوشهٔ کریتی که پیش‌تر منتشر کرده‌اید، `cargo yank` را اجرا کنید و مشخص کنید کدام version را می‌خواهید yank کنید. برای مثال، اگر کریتی به نام `guessing_game` version 1.0.1 را منتشر کرده باشیم و بخواهیم آن را yank کنیم، در پوشهٔ پروژهٔ `guessing_game` موارد زیر را اجرا می‌کنیم:

<!-- manual-regeneration:
cargo yank carol-test --version 2.1.0
cargo yank carol-test --version 2.1.0 --undo
-->

```console
$ cargo yank --vers 1.0.1
    Updating crates.io index
        Yank guessing_game@1.0.1
```

با افزودن `--undo` به دستور، می‌توانید یک yank را هم undo کنید و به پروژه‌ها اجازه دهید دوباره به یک version وابسته شوند:

```console
$ cargo yank --vers 1.0.1 --undo
    Updating crates.io index
      Unyank guessing_game@1.0.1
```

یک yank کدی را _حذف نمی‌کند_. نمی‌تواند، برای مثال، secretهایی که accidental uploaded شده‌اند را حذف کند. اگر چنین اتفاقی افتاد، باید فوراً آن secretها را reset کنید.

[spdx]: https://spdx.org/licenses/
[semver]: https://semver.org/
