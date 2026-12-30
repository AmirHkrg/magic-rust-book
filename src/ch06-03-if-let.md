<span id="concise-control-flow-with-if-let-and-letelse"></span>
## کنترل جریان مختصر با `if let` و `let...else`

Syntax `if let` به شما امکان می‌دهد `if` و `let` را ترکیب کنید تا راهی کم‌کلمه‌تر برای مدیریت مقادیری که با یک pattern تطبیق دارند در حالی که بقیه را نادیده می‌گیرید داشته باشید. برنامهٔ list 6-6 را در نظر بگیرید که روی مقدار `Option<u8>` در متغیر `config_max` match می‌کند اما فقط می‌خواهد وقتی مقدار variant `Some` است کد اجرا کند.

<Listing number="6-6" caption="`match` که فقط به اجرای کد وقتی مقدار `Some` است اهمیت می‌دهد">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-06/src/main.rs:here}}
```

</Listing>

اگر مقدار `Some` باشد، مقدار درون variant `Some` را با bind کردن مقدار به متغیر `max` در pattern چاپ می‌کنیم. نمی‌خواهیم با مقدار `None` کاری کنیم. برای برآورده کردن عبارت `match`، باید `_ => ()` را پس از پردازش فقط یک variant اضافه کنیم که کد boilerplate آزاردهنده‌ای است.

در عوض، می‌توانستیم این را به شیوهٔ کوتاه‌تری با `if let` بنویسیم. کد زیر همان رفتار `match` در list 6-6 را دارد:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-12-if-let/src/main.rs:here}}
```

Syntax `if let` pattern و عبارتی را که با علامت مساوی از هم جدا شده‌اند می‌گیرد. به همان شیوهٔ `match` کار می‌کند که عبارت به `match` داده می‌شود و pattern اولین arm آن است. در این مورد، pattern `Some(max)` است و `max` به مقدار درون `Some` bind می‌شود. سپس می‌توانیم `max` را در بدنهٔ بلوک `if let` همان‌طور که `max` را در arm `match` مربوطه به‌کارگیری کردیم به‌کارگیری کنیم. کد در بلوک `if let` فقط وقتی مقدار با pattern تطبیق دارد اجرا می‌شود.

به‌کارگیری `if let` به معنی تایپ کمتر، indent کمتر و کد boilerplate کمتر است. با این حال، بررسی جامعی که `match` اعمال می‌کند را از دست می‌دهید که تضمین می‌کند هیچ caseای را برای مدیریت فراموش نکرده‌اید. انتخاب بین `match` و `if let` بستگی به آنچه در وضعیت خاص خود انجام می‌دهید و اینکه آیا به دست آوردن conciseness trade-off مناسبی برای از دست دادن بررسی جامع است.

به عبارت دیگر، می‌توانید `if let` را به‌عنوان syntax sugar برای `match` که کد را وقتی مقدار با یک pattern تطبیق دارد اجرا می‌کند و سپس تمام مقادیر دیگر را نادیده می‌گیرد در نظر بگیرید.

می‌توانیم `else` را با `if let` شامل کنیم. بلوک کدی که با `else` می‌آید همان بلوک کدی است که با case `_` در عبارت `match` معادل `if let` و `else` می‌آید. تعریف enum `Coin` را در list 6-4 به یاد دارید که variant `Quarter` نیز مقدار `UsState` نگه می‌داشت. اگر می‌خواستیم تمام سکه‌های غیر-quarter را که می‌بینیم بشماریم در حالی که ایالت quarterها را نیز اعلام می‌کنیم، می‌توانستیم این کار را با عبارت `match` مانند این انجام دهیم:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-13-count-and-announce-match/src/main.rs:here}}
```

یا می‌توانستیم از عبارت `if let` و `else` مانند این به‌کارگیری کنیم:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-14-count-and-announce-if-let-else/src/main.rs:here}}
```

<span id="staying-on-the-happy-path-with-letelse"></span>
## ماندن روی «Happy Path» با `let...else`

الگوی رایج انجام برخی محاسبات وقتی مقدار حاضر است و برگرداندن مقدار پیش‌فرض در غیر این صورت است. ادامهٔ مثال ما از سکه‌ها با مقدار `UsState`، اگر می‌خواستیم بسته به اینکه ایالت روی quarter چقدر قدیمی است چیزی خنده‌دار بگوییم، ممکن است متدی روی `UsState` برای بررسی سن ایالت معرفی کنیم، مانند:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:state}}
```

سپس می‌توانستیم از `if let` برای match کردن نوع سکه به‌کارگیری کنیم و متغیر `state` را درون بدنهٔ شرط معرفی کنیم، همان‌طور که در list 6-7.

<Listing number="6-7" caption="بررسی اینکه آیا ایالتی در ۱۹۰۰ وجود داشته با به‌کارگیری conditionalهای nested درون `if let`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:describe}}
```

</Listing>

این کار را انجام می‌دهد، اما کار را به درون بدنهٔ دستور `if let` هل داده است و اگر کاری که باید انجام شود پیچیده‌تر باشد، دنبال کردن دقیقاً اینکه چگونه branchهای سطح بالا مرتبط‌اند ممکن است سخت باشد. می‌توانستیم همچنین از این واقعیت بهره ببریم که عبارت‌ها مقداری تولید می‌کنند یا برای تولید `state` از `if let` یا برای return زودهنگام، همان‌طور که در list 6-8. (می‌توانستید چیزی مشابه با `match` نیز انجام دهید.)

<Listing number="6-8" caption="به‌کارگیری `if let` برای تولید مقدار یا return زودهنگام">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-08/src/main.rs:describe}}
```

</Listing>

این به شیوهٔ خود کمی آزاردهنده برای دنبال کردن است، با این حال! یک branch `if let` مقداری تولید می‌کند و دیگری کاملاً از تابع return می‌کند.

برای بیان این الگوی رایج به شیوهٔ بهتر، راست `let...else` دارد. Syntax `let...else` pattern را در سمت چپ و عبارت را در سمت راست می‌گیرد، بسیار شبیه `if let`، اما branch `if` ندارد، فقط branch `else`. اگر pattern تطبیق داشته باشد، مقدار را از pattern در scope بیرونی bind می‌کند. اگر pattern تطبیق _نداشته باشد_، برنامه به arm `else` جریان می‌یابد که باید از تابع return کند.

در list 6-9، می‌توانید ببینید list 6-8 چگونه با به‌کارگیری `let...else` به جای `if let` به نظر می‌رسد.

<Listing number="6-9" caption="به‌کارگیری `let...else` برای روشن کردن جریان در تابع">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-09/src/main.rs:describe}}
```

</Listing>

توجه کنید که به این شیوه روی «happy path» در بدنهٔ اصلی تابع می‌ماند بدون اینکه control flow بسیار متفاوتی برای دو branch داشته باشد مانند `if let`.

اگر وضعیتی دارید که برنامهٔ شما منطقی بسیار verbose دارد که با `match` بیان کردن آن سخت است، به یاد داشته باشید که `if let` و `let...else` نیز در جعبهٔ ابزار راست شما هستند.

<span id="summary"></span>
## خلاصه

ما اکنون پوشش داده‌ایم چگونه enumها را برای ایجاد انواع سفارشی که می‌توانند یکی از مجموعهٔ مقادیر شمارش‌شده باشند به‌کارگیری کنید. ما نشان دادیم که چگونه نوع `Option<T>` کتابخانهٔ استاندارد به شما کمک می‌کند از سیستم نوع برای جلوگیری از خطاها به‌کارگیری کنید. وقتی مقادیر enum داده‌ای درون خود دارند، می‌توانید از `match` یا `if let` برای بیرون کشیدن و به‌کارگیری آن مقادیر، بسته به اینکه چند case باید مدیریت کنید، به‌کارگیری کنید.

برنامه‌های راست شما اکنون می‌توانند مفاهیم در حوزهٔ کاربرد شما را با به‌کارگیری structها و enumها بیان کنند. ایجاد انواع سفارشی برای به‌کارگیری در API شما type safety را تضمین می‌کند: کامپایلر تضمین می‌کند که توابع شما تنها مقادیری از نوعی که هر تابع انتظار دارد را دریافت می‌کنند.

برای فراهم کردن API خوب سازمان‌یافته برای کاربران خود که straightforward برای به‌کارگیری است و دقیقاً آنچه کاربران شما نیاز خواهند داشت را expose می‌کند، بیایید اکنون به ماژول‌های راست روی بیاوریم.
