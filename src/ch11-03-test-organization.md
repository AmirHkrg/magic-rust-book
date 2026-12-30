<span id="test-organization"></span>
## سازمان‌دهی تست‌ها

همان‌طور که در ابتدای فصل ذکر شد، تست کردن discipline پیچیده‌ای است و افراد مختلف terminology و organization متفاوتی استفاده می‌کنند. جامعهٔ راست تست‌ها را به‌عنوان دو category اصلی می‌بیند: unit testها و integration testها. _unit testها_ کوچک‌تر و focusedتر هستند، یک ماژول را در یک زمان به‌طور isolated تست می‌کنند و می‌توانند private interfaceها را تست کنند. _integration testها_ کاملاً external به library شما هستند و کد شما را به همان شکلی که هر کد external دیگری استفاده می‌کند استفاده می‌کنند، تنها از public interface استفاده می‌کنند و potentially چند ماژول را در هر تست exercise می‌کنند.

نوشتن هر دو نوع تست برای تضمین اینکه pieceهای library شما همان‌طور که expect می‌کنید، separately و together، کار می‌کنند مهم است.

<span id="unit-tests"></span>
### Unit Testها

purpose unit testها تست کردن هر unit کد به‌طور isolated از بقیهٔ کد برای pinpoint کردن سریع اینکه کد کجا کار می‌کند و کجا کار نمی‌کند است. unit testها را در پوشهٔ _src_ در هر فایل با کدی که تست می‌کنند قرار می‌دهید. convention ایجاد ماژولی به نام `tests` در هر فایل برای contain کردن توابع تست و annotate کردن ماژول با `cfg(test)` است.

<span id="the-tests-module-and-cfgtest"></span>
#### ماژول `tests` و `#[cfg(test)]`

annotation `#[cfg(test)]` روی ماژول `tests` به راست می‌گوید کد تست را تنها وقتی `cargo test` را اجرا می‌کنید کامپایل و اجرا کند، نه وقتی `cargo build` را اجرا می‌کنید. این compile time را هنگامی که تنها می‌خواهید library را build کنید ذخیره می‌کند و فضای artifact کامپایل‌شدهٔ حاصل را ذخیره می‌کند زیرا تست‌ها included نیستند. خواهید دید که چون integration testها در پوشهٔ متفاوتی قرار دارند، نیازی به annotation `#[cfg(test)]` ندارند. با این حال، چون unit testها در همان فایل‌های کد قرار دارند، از `#[cfg(test)]` برای مشخص کردن اینکه آن‌ها نباید در نتیجهٔ کامپایل‌شده included شوند استفاده می‌کنید.

یادآوری کنید وقتی پروژهٔ `adder` جدید را در اولین بخش این فصل generate کردیم، Cargo این کد را برای ما generate کرد:

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

روی ماژول `tests` generate‌شده به‌طور خودکار، attribute `cfg` برای _configuration_ مخفف است و به راست می‌گوید item زیر تنها با گزینهٔ configuration خاصی included شود. در این مورد، گزینهٔ configuration `test` است که راست برای کامپایل و اجرای تست‌ها فراهم می‌کند. با استفاده از attribute `cfg`، Cargo کد تست ما را تنها اگر actively تست‌ها را با `cargo test` اجرا کنیم کامپایل می‌کند. این شامل هر helper functionی که ممکن است داخل این ماژول باشد، علاوه بر توابع annotate‌شده با `#[test]`، می‌شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-private-functions"></a>

<span id="private-function-tests"></span>
#### تست‌های تابع private

در جامعهٔ تست debate وجود دارد که آیا توابع private باید directly تست شوند یا نه و دیگر زبان‌ها تست کردن توابع private را دشوار یا impossible می‌سازند. صرف‌نظر از اینکه کدام ideology تست را adhere می‌کنید، ruleهای privacy راست به شما امکان می‌دهند توابع private را تست کنید. کد list 11-12 با تابع private `internal_adder` را در نظر بگیرید.

<Listing number="11-12" file-name="src/lib.rs" caption="تست کردن تابع private">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-12/src/lib.rs}}
```

</Listing>

توجه کنید تابع `internal_adder` به‌عنوان `pub` mark نشده است. تست‌ها فقط کد راست هستند و ماژول `tests` فقط ماژول دیگری است. همان‌طور که در [«Paths for Referring to an Item in the Module Tree»][paths]<!-- ignore --> بحث کردیم، آیتم‌های در child moduleها می‌توانند از آیتم‌های در ancestor moduleهای خود استفاده کنند. در این تست، تمام آیتم‌های متعلق به parent ماژول `tests` را با `use super::*` به scope می‌آوریم و سپس تست می‌تواند `internal_adder` را فراخوانی کند. اگر فکر نمی‌کنید توابع private باید تست شوند، چیزی در راست نیست که شما را وادار به انجام آن کند.

<span id="integration-tests"></span>
### Integration Testها

در راست، integration testها کاملاً external به library شما هستند. آن‌ها library شما را به همان شکلی که هر کد دیگری استفاده می‌کند استفاده می‌کنند، که به این معنی است که تنها می‌توانند توابعی را که بخشی از public API library شما هستند فراخوانی کنند. purpose آن‌ها تست کردن این است که آیا بسیاری از بخش‌های library شما به‌طور correct با هم کار می‌کنند. Unitهای کد که به‌طور جداگانه correct کار می‌کنند ممکن است هنگام integrate مشکل داشته باشند، بنابراین test coverage کد integrate‌شده نیز مهم است. برای ایجاد integration testها، اول به پوشهٔ _tests_ نیاز دارید.

<span id="the-tests-directory"></span>
#### پوشهٔ _tests_

پوشهٔ _tests_ را در top level پوشهٔ پروژهٔ خود، next to _src_ ایجاد می‌کنیم. Cargo می‌داند integration test fileها را در این پوشه جستجو کند. سپس می‌توانیم به تعداد دلخواه test file ایجاد کنیم و Cargo هر فایل را به‌عنوان individual crate کامپایل می‌کند.

بیایید integration test ایجاد کنیم. با کد list 11-12 همچنان در فایل _src/lib.rs_، پوشهٔ _tests_ ایجاد کنید و فایل جدیدی به نام _tests/integration_test.rs_ ایجاد کنید. ساختار پوشهٔ شما باید به این شکل باشد:

```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

کد list 11-13 را در فایل _tests/integration_test.rs_ وارد کنید.

<Listing number="11-13" file-name="tests/integration_test.rs" caption="integration test تابعی در crate `adder`">

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-13/tests/integration_test.rs}}
```

</Listing>

هر فایل در پوشهٔ _tests_ crate جداگانه است، بنابراین باید library خود را به scope هر test crate بیاوریم. به همین دلیل، `use adder::add_two;` را در بالای کد اضافه می‌کنیم که در unit testها نیاز نبود.

نیازی نیست هیچ کدی را در _tests/integration_test.rs_ با `#[cfg(test)]` annotate کنیم. Cargo پوشهٔ _tests_ را specially treat می‌کند و فایل‌ها را در این پوشه تنها وقتی `cargo test` را اجرا می‌کنیم کامپایل می‌کند. `cargo test` را حالا اجرا کنید:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-13/output.txt}}
```

سه بخش خروجی شامل unit testها، integration test و doc testها هستند. توجه کنید اگر تستی در بخشی fail شود، بخش‌های بعدی اجرا نمی‌شوند. برای مثال، اگر unit testی fail شود، هیچ outputی برای integration و doc testها نخواهد بود، زیرا آن تست‌ها تنها وقتی تمام unit testها pass باشند اجرا می‌شوند.

بخش اول برای unit testها همانی است که دیده‌ایم: یک خط برای هر unit test (یکی به نام `internal` که در list 11-12 اضافه کردیم) و سپس خط خلاصه برای unit testها.

بخش integration testها با خط `Running tests/integration_test.rs` شروع می‌شود. سپس یک خط برای هر تابع تست در آن integration test و خط خلاصهٔ نتایج integration test درست قبل از شروع بخش `Doc-tests adder` قرار دارد.

هر integration test file بخش خود را دارد، بنابراین اگر فایل‌های بیشتری در پوشهٔ _tests_ اضافه کنیم، بخش‌های integration test بیشتری خواهند بود.

همچنان می‌توانیم تابع تست integration خاصی را با مشخص کردن نام تابع تست به‌عنوان آرگومان به `cargo test` اجرا کنیم. برای اجرای تمام تست‌ها در یک integration test file خاص، از آرگومان `--test` `cargo test` پس از آن نام فایل استفاده کنید:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-05-single-integration/output.txt}}
```

این دستور تنها تست‌ها را در فایل _tests/integration_test.rs_ اجرا می‌کند.

<span id="submodules-in-integration-tests"></span>
#### زیرماژول‌ها در integration testها

با افزودن integration testهای بیشتر، ممکن است بخواهید فایل‌های بیشتری در پوشهٔ _tests_ برای کمک به organize کردن آن‌ها ایجاد کنید؛ برای مثال، می‌توانید توابع تست را بر اساس functionality که تست می‌کنند گروه‌بندی کنید. همان‌طور که پیش‌تر ذکر شد، هر فایل در پوشهٔ _tests_ به‌عنوان crate جداگانه کامپایل می‌شود که برای ایجاد scopeهای جداگانه برای تقلید دقیق‌تر از نحوهٔ استفادهٔ end userها از crate شما مفید است. با این حال، این به این معنی است که فایل‌های در پوشهٔ _tests_ behavior یکسانی با فایل‌های در _src_ ندارند، همان‌طور که در فصل ۷ دربارهٔ جدا کردن کد به ماژول‌ها و فایل‌ها یاد گرفتید.

behavior متفاوت فایل‌های پوشهٔ _tests_ بیشتر وقتی محسوس است که مجموعه‌ای از helper functionها برای استفاده در چند integration test file داشته باشید و تلاش کنید گام‌های بخش [«Separating Modules into Different Files»][separating-modules-into-files]<!-- ignore --> فصل ۷ را برای extract کردن آن‌ها به ماژول common دنبال کنید. برای مثال، اگر _tests/common.rs_ ایجاد کنیم و تابعی به نام `setup` را در آن قرار دهیم، می‌توانیم برخی کد به `setup` اضافه کنیم که می‌خواهیم از چند تابع تست در چند test file فراخوانی کنیم:

<span class="filename">Filename: tests/common.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/tests/common.rs}}
```

وقتی تست‌ها را دوباره اجرا می‌کنیم، بخش جدیدی در test output برای فایل _common.rs_ می‌بینیم، حتی اگر این فایل هیچ تابع تستی نداشته باشد و function `setup` را از هیچ جایی فراخوانی نکرده باشیم:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/output.txt}}
```

داشتن `common` در نتایج تست با نمایش `running 0 tests` برای آن آن چیزی نیست که می‌خواستیم. ما فقط می‌خواستیم برخی کد را با دیگر integration test fileها به اشتراک بگذاریم. برای جلوگیری از ظاهر شدن `common` در test output، به جای ایجاد _tests/common.rs_، _tests/common/mod.rs_ ایجاد می‌کنیم. پوشهٔ پروژه اکنون به این شکل است:

```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```

این naming convention قدیمی‌تر است که راست نیز می‌فهمد و در [«Alternate File Paths»][alt-paths]<!-- ignore --> فصل ۷ ذکر کردیم. نام‌گذاری فایل به این شکل به راست می‌گوید ماژول `common` را به‌عنوان integration test file treat نکند. وقتی کد تابع `setup` را به _tests/common/mod.rs_ منتقل می‌کنیم و فایل _tests/common.rs_ را حذف می‌کنیم، بخش در test output دیگر ظاهر نمی‌شود. فایل‌های در subdirectoryهای پوشهٔ _tests_ به‌عنوان crateهای جداگانه کامپایل نمی‌شوند و sectionهایی در test output ندارند.

پس از ایجاد _tests/common/mod.rs_، می‌توانیم آن را از هر یک از integration test fileها به‌عنوان ماژول استفاده کنیم. در اینجا مثالی از فراخوانی تابع `setup` از تست `it_adds_two` در _tests/integration_test.rs_:

<span class="filename">Filename: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-13-fix-shared-test-code-problem/tests/integration_test.rs}}
```

توجه کنید declaration `mod common;` همان module declarationی است که در list 7-21 نشان دادیم. سپس، در تابع تست، می‌توانیم تابع `common::setup()` را فراخوانی کنیم.

<span id="integration-tests-for-binary-crates"></span>
#### Integration Testها برای binary crateها

اگر پروژهٔ ما binary crateای است که تنها فایل _src/main.rs_ دارد و فایل _src/lib.rs_ ندارد، نمی‌توانیم integration testها را در پوشهٔ _tests_ ایجاد کنیم و توابع تعریف‌شده در فایل _src/main.rs_ را با statement `use` به scope بیاوریم. تنها library crateها توابعی را که crateهای دیگر می‌توانند استفاده کنند expose می‌کنند؛ binary crateها meant to be run on their own هستند.

این یکی از دلایلی است که پروژه‌های راست که binary فراهم می‌کنند فایل _src/main.rs_ ساده‌ای دارند که logic را که در فایل _src/lib.rs_ زندگی می‌کند فراخوانی می‌کند. با استفاده از آن structure، integration testها _می‌توانند_ library crate را با `use` تست کنند تا functionality مهم در دسترس قرار گیرد. اگر functionality مهم کار کند، مقدار کم کد در فایل _src/main.rs_ نیز کار خواهد کرد و آن مقدار کم کد نیازی به تست ندارد.

<span id="summary"></span>
## خلاصه

امکانات تست راست راهی برای مشخص کردن چگونگی عملکرد کد فراهم می‌کنند تا تضمین کنید همان‌طور که expect می‌کنید کار می‌کند، حتی وقتی تغییراتی می‌دهید. Unit testها بخش‌های مختلف library را separately exercise می‌کنند و می‌توانند private implementation detailها را تست کنند. Integration testها بررسی می‌کنند که بسیاری از بخش‌های library به‌طور correct با هم کار می‌کنند و آن‌ها از public API library برای تست کد به همان شکلی که کد external آن را استفاده خواهد کرد استفاده می‌کنند. حتی اگر type system و ownership ruleهای راست به جلوگیری از برخی kindهای bug کمک می‌کنند، تست‌ها همچنان برای کاهش logic bugهای مرتبط با چگونگی expected behavior کد شما مهم هستند.

بیایید دانشی را که در این فصل و فصل‌های قبل یاد گرفتید ترکیب کنیم تا روی پروژه‌ای کار کنیم!

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[separating-modules-into-files]: ch07-05-separating-modules-into-different-files.html
[alt-paths]: ch07-05-separating-modules-into-different-files.html#alternate-file-paths
