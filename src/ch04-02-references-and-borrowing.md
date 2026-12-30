<span id="references-and-borrowing"></span>
## Referenceها و قرض‌گیری

مشکل کد tuple در list 4-5 این است که باید `String` را به تابع فراخواننده برگردانیم تا بتوانیم پس از فراخوانی `calculate_length` همچنان از `String` استفاده کنیم، زیرا `String` به `calculate_length` move شده بود. در عوض، می‌توانیم reference به مقدار `String` فراهم کنیم. یک reference مانند pointer است در اینکه آدرسی است که می‌توانیم دنبال کنیم تا به دادهٔ ذخیره‌شده در آن آدرس دسترسی پیدا کنیم؛ آن داده توسط متغیر دیگری مالک است. برخلاف pointer، reference تضمین شده به مقدار معتبری از نوع خاص برای طول عمر آن reference اشاره می‌کند.

در اینجا نحوهٔ تعریف و استفاده تابع `calculate_length` که به جای گرفتن مالکیت مقدار، reference به یک شیء به‌عنوان پارامتر دارد:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:all}}
```

</Listing>

اول، توجه کنید که تمام کد tuple در اعلان متغیر و مقدار بازگشتی تابع از بین رفته است. دوم، توجه کنید که ما `&s1` را به `calculate_length` پاس می‌دهیم و در تعریف آن، `&String` به جای `String` می‌گیریم. این ampersandها referenceها را نمایندگی می‌کنند و به شما امکان می‌دهند به مقداری اشاره کنید بدون اینکه مالکیت آن را بگیرید. شکل 4-6 این مفهوم را تصویر می‌کند.

<img alt="Three tables: the table for s contains only a pointer to the table for s1. The table for s1 contains the stack data for s1 and points to the string data on the heap." src="img/trpl04-06.svg" class="center" />

<span class="caption">شکل 4-6: نمودار `&String` `s` که به `String` `s1` اشاره می‌کند</span>

> نکته: معکوس referencing با استفاده `&`، _dereferencing_ است که با عملگر dereference، `*`، انجام می‌شود. ما برخی استفاده‌های عملگر dereference را در فصل ۸ خواهیم دید و جزئیات dereferencing را در فصل ۱۵ بررسی خواهیم کرد.

بیایید به فراخوانی تابع در اینجا دقیق‌تر نگاه کنیم:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:here}}
```

Syntax `&s1` به ما امکان می‌دهد referenceای بسازیم که _به_ مقدار `s1` اشاره می‌کند اما آن را مالک نیست. از آنجا که reference آن را مالک نیست، مقداری که به آن اشاره می‌کند وقتی reference دیگر استفاده نشود drop نخواهد شد.

همچنین، signature تابع از `&` استفاده می‌کند تا نشان دهد نوع پارامتر `s` یک reference است. بیایید چند annotation توضیحی اضافه کنیم:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-08-reference-with-annotations/src/main.rs:here}}
```

scope که در آن متغیر `s` معتبر است همان scope هر پارامتر تابع است، اما مقداری که reference به آن اشاره می‌کند وقتی `s` دیگر استفاده نشود drop نمی‌شود، زیرا `s` مالکیت ندارد. وقتی توابع referenceها را به‌عنوان پارامتر به جای مقادیر واقعی دارند، نیازی نداریم مقادیر را برای بازگرداندن مالکیت برگردانیم، زیرا هرگز مالکیت نداشتیم.

ما عمل ایجاد reference را _قرض‌گیری_ می‌نامیم. مانند زندگی واقعی، اگر کسی چیزی را مالک باشد، می‌توانید آن را از او قرض بگیرید. وقتی کارتان تمام شد، باید آن را برگردانید. شما مالک نیستید.

پس چه اتفاقی می‌افتد اگر تلاش کنیم چیزی را که قرض گرفته‌ایم تغییر دهیم؟ کد در list 4-6 را امتحان کنید. هشدار spoiler: کار نمی‌کند!

<Listing number="4-6" file-name="src/main.rs" caption="تلاش برای تغییر مقدار قرض‌گرفته‌شده">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-06/src/main.rs}}
```

</Listing>

در اینجا خطا:

```console
{{#include ../listings/ch04-understanding-ownership/listing-04-06/output.txt}}
```

همان‌طور که متغیرها به‌طور پیش‌فرض تغییرناپذیر هستند، referenceها نیز هستند. ما مجاز نیستیم چیزی را که reference به آن داریم تغییر دهیم.

<span id="mutable-references"></span>
### Mutable Referenceها

می‌توانیم کد list 4-6 را با چند تغییر کوچک که به جای آن _mutable reference_ استفاده می‌کنند تصحیح کنیم تا اجازه دهیم مقدار قرض‌گرفته‌شده را تغییر دهیم:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-09-fixes-listing-04-06/src/main.rs}}
```

</Listing>

اول، `s` را `mut` می‌کنیم. سپس mutable reference با `&mut s` می‌سازیم وقتی `change` را فراخوانی می‌کنیم و signature تابع را به‌روزرسانی می‌کنیم تا mutable reference با `some_string: &mut String` بپذیرد. این کاملاً روشن می‌کند که تابع `change` مقداری را که قرض می‌گیرد تغییر خواهد داد.

Mutable referenceها یک محدودیت بزرگ دارند: اگر mutable reference به مقداری دارید، نمی‌توانید هیچ reference دیگری به آن مقدار داشته باشید. این کد که تلاش می‌کند دو mutable reference به `s` بسازد شکست می‌خورد:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/src/main.rs:here}}
```

</Listing>

در اینجا خطا:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/output.txt}}
```

این خطا می‌گوید این کد نامعتبر است زیرا نمی‌توانیم `s` را بیش از یک بار در هر زمان mutable قرض بگیریم. اولین mutable borrow در `r1` است و باید تا وقتی که در `println!` استفاده شود ادامه یابد، اما بین ایجاد آن mutable reference و استفاده آن، تلاش کردیم mutable reference دیگری در `r2` بسازیم که همان دادهٔ `r1` را قرض می‌گیرد.

محدودیت جلوگیری از چندین mutable reference به همان داده در همان زمان اجازهٔ mutation را می‌دهد اما به شیوه‌ای بسیار کنترل‌شده. چیزی است که راستی‌های جدید با آن دست و پنجه نرم می‌کنند زیرا بیشتر زبان‌ها به شما اجازه می‌دهند هر وقت می‌خواهید mutate کنید. مزیت داشتن این محدودیت این است که راست می‌تواند data raceها را در زمان کامپایل جلوگیری کند. _data race_ مشابه race condition است و وقتی این سه رفتار رخ می‌دهند اتفاق می‌افتد:

- دو یا چند pointer به همان داده در همان زمان دسترسی دارند.
- حداقل یکی از pointerها برای نوشتن در داده استفاده می‌شود.
- مکانیزمی برای همگام‌سازی دسترسی به داده استفاده نمی‌شود.

Data raceها باعث رفتار تعریف‌نشده می‌شوند و می‌توانند تشخیص و رفع آن‌ها در زمان اجرا دشوار باشد؛ راست این مشکل را با امتناع از کامپایل کد با data raceها حل می‌کند!

همان‌طور که همیشه، می‌توانیم از آکولادها برای ایجاد scope جدید استفاده کنیم و اجازهٔ چندین mutable reference، اما نه _همزمان_، بدهیم:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-11-muts-in-separate-scopes/src/main.rs:here}}
```

راست قاعدهٔ مشابهی برای ترکیب mutable و immutable referenceها اعمال می‌کند. این کد به خطا منجر می‌شود:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/src/main.rs:here}}
```

در اینجا خطا:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/output.txt}}
```

وای! ما _همچنین_ نمی‌توانیم mutable reference داشته باشیم وقتی immutable reference به همان مقدار داریم.

کاربران immutable reference انتظار ندارند مقدار به‌طور ناگهانی از زیر آن‌ها تغییر کند! با این حال، چندین immutable reference مجاز هستند زیرا هیچ‌کس که فقط داده را می‌خواند توانایی تأثیرگذاری بر خواندن دادهٔ دیگری را ندارد.

توجه کنید که scope reference از جایی که معرفی می‌شود شروع می‌شود و تا آخرین بار که آن reference استفاده می‌شود ادامه می‌یابد. برای مثال، این کد کامپایل می‌شود زیرا آخرین استفاده immutable referenceها در `println!` است، پیش از معرفی mutable reference:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-13-reference-scope-ends/src/main.rs:here}}
```

scopeهای immutable referenceهای `r1` و `r2` پس از `println!` که آخرین بار استفاده می‌شوند پایان می‌یابند، که پیش از ایجاد mutable reference `r3` است. این scopeها همپوشانی ندارند، بنابراین این کد مجاز است: کامپایلر می‌تواند بگوید reference دیگر در نقطه‌ای پیش از پایان scope استفاده نمی‌شود.

حتی با اینکه خطاهای قرض‌گیری گاهی ناامیدکننده هستند، به یاد داشته باشید که کامپایلر راست باگ بالقوه را زود (در زمان کامپایل به جای زمان اجرا) نشان می‌دهد و دقیقاً محل مشکل را نشان می‌دهد. سپس نیازی ندارید ردیابی کنید چرا دادهٔ شما آن چیزی نیست که فکر می‌کردید.

<span id="dangling-references"></span>
### Referenceهای Dangling

در زبان‌هایی با pointerها، به‌راحتی می‌توانید _pointer dangling_ به‌طور اشتباه بسازید—pointerی که به مکانی در حافظه اشاره می‌کند که ممکن است به کسی دیگر داده شده باشد—با آزاد کردن حافظه‌ای در حالی که pointer به آن حافظه را نگه می‌دارید. در راست، برعکس، کامپایلر تضمین می‌کند که referenceها هرگز dangling نخواهند بود: اگر reference به داده‌ای دارید، کامپایلر تضمین می‌کند که داده پیش از reference به داده از scope خارج نمی‌شود.

بیایید تلاش کنیم dangling reference بسازیم تا ببینیم راست چگونه با خطای زمان کامپایل جلوگیری می‌کند:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/src/main.rs}}
```

</Listing>

در اینجا خطا:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/output.txt}}
```

این پیام خطا به ویژگی‌ای که هنوز پوشش نداده‌ایم اشاره می‌کند: lifetimeها. ما lifetimeها را با جزئیات در فصل ۱۰ بررسی خواهیم کرد. اما اگر بخش‌های مربوط به lifetimeها را نادیده بگیرید، پیام کلید حل اینکه چرا این کد مشکل است را در بر دارد:

```text
this function's return type contains a borrowed value, but there is no value
for it to be borrowed from
```

بیایید دقیقاً ببینیم در هر مرحلهٔ کد `dangle` ما چه اتفاقی می‌افتد:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-15-dangling-reference-annotated/src/main.rs:here}}
```

</Listing>

از آنجا که `s` درون `dangle` ایجاد می‌شود، وقتی کد `dangle` تمام می‌شود، `s` deallocate خواهد شد. اما ما تلاش کردیم reference به آن برگردانیم. این به این معنی است که این reference به `String` نامعتبری اشاره می‌کرد. این خوب نیست! راست اجازهٔ این کار را نمی‌دهد.

راه‌حل در اینجا برگرداندن `String` مستقیماً است:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-16-no-dangle/src/main.rs:here}}
```

این بدون هیچ مشکلی کار می‌کند. مالکیت منتقل می‌شود و چیزی deallocate نمی‌شود.

<span id="the-rules-of-references"></span>
### قوانین Referenceها

بیایید آنچه دربارهٔ referenceها بحث کردیم را recap کنیم:

- در هر زمان مشخص، می‌توانید _یا_ یک mutable reference _یا_ هر تعداد immutable reference داشته باشید.
- Referenceها همیشه باید معتبر باشند.

در ادامه، به نوع دیگری از reference نگاه خواهیم کرد: sliceها.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess