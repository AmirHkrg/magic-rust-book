<span id="control-flow"></span>
## کنترل جریان

توانایی اجرای برخی کد بسته به اینکه آیا شرطی `true` است و توانایی اجرای برخی کد به‌طور تکراری تا وقتی که شرطی `true` است، بلوک‌های ساختنی پایه در بیشتر زبان‌های برنامه‌نویسی هستند. رایج‌ترین constructهایی که به شما امکان کنترل جریان اجرای کد راست را می‌دهند عبارت‌های `if` و حلقه‌ها هستند.

<span id="if-expressions"></span>
### عبارت‌های `if`

یک عبارت `if` به شما امکان می‌دهد کد خود را بسته به شرطها branch کنید. شما شرطی فراهم می‌کنید و سپس بیان می‌کنید: «اگر این شرط برآورده شد، این بلوک کد را اجرا کن. اگر شرط برآورده نشد، این بلوک کد را اجرا نکن.»

برای کاوش عبارت `if` یک پروژهٔ جدید به نام _branches_ در پوشهٔ _projects_ خود بسازید. در فایل _src/main.rs_، این را وارد کنید:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

تمام عبارت‌های `if` با کلیدواژهٔ `if` شروع می‌شوند، به دنبال آن یک شرط. در این مورد، شرط بررسی می‌کند که آیا متغیر `number` مقداری کمتر از ۵ دارد یا نه. ما بلوک کدی را که در صورت `true` بودن شرط باید اجرا شود بلافاصله پس از شرط داخل آکولادها قرار می‌دهیم. بلوک‌های کد مرتبط با شرطها در عبارت‌های `if` گاهی _arm_ نامیده می‌شوند، مانند armهای در عبارت‌های `match` که در بخش [«مقایسهٔ حدس با عدد مخفی»][comparing-the-guess-to-the-secret-number]<!-- ignore --> در فصل ۲ بحث کردیم.

اختیاراً، می‌توانیم یک عبارت `else` نیز شامل شویم که در اینجا انتخاب کردیم، تا برنامه یک بلوک کد جایگزین برای اجرا در صورت ارزیابی شرط به `false` داشته باشد. اگر `else` فراهم نکنید و شرط `false` باشد، برنامه فقط بلوک `if` را رد می‌کند و به بخش بعدی کد می‌رود.

اجرای این کد را امتحان کنید؛ باید خروجی زیر را ببینید:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

بیایید مقدار `number` را به مقداری تغییر دهیم که شرط را `false` کند تا ببینیم چه اتفاقی می‌افتد:

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

برنامه را دوباره اجرا کنید و خروجی را ببینید:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

همچنین ارزشمند است توجه کنید که شرط در این کد _باید_ `bool` باشد. اگر شرط `bool` نباشد، خطایی دریافت خواهیم کرد. برای مثال، اجرای کد زیر را امتحان کنید:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

شرط `if` این بار به مقدار `3` ارزیابی می‌شود و راست خطایی پرتاب می‌کند:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

خطا نشان می‌دهد که راست `bool` انتظار داشت اما integer دریافت کرد. برخلاف زبان‌هایی مانند Ruby و JavaScript، راست به‌طور خودکار انواع non-Boolean را به Boolean تبدیل نمی‌کند. باید صریح باشید و همیشه `if` را با Boolean به‌عنوان شرط آن فراهم کنید. اگر می‌خواهیم بلوک کد `if` فقط وقتی عددی نامساوی `0` است اجرا شود، برای مثال، می‌توانیم عبارت `if` را به شکل زیر تغییر دهیم:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

اجرای این کد `number was something other than zero` را چاپ می‌کند.

<span id="handling-multiple-conditions-with-else-if"></span>
#### مدیریت چند شرط با `else if`

می‌توانید چند شرط را با ترکیب `if` و `else` در یک عبارت `else if` استفاده کنید. برای مثال:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

این برنامه چهار مسیر ممکن برای طی کردن دارد. پس از اجرای آن، باید خروجی زیر را ببینید:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

وقتی این برنامه اجرا می‌شود، هر عبارت `if` را به ترتیب بررسی می‌کند و بدنهٔ اولی را که شرطش به `true` ارزیابی می‌شود اجرا می‌کند. توجه کنید که حتی با اینکه ۶ بر ۲ بخش‌پذیر است، خروجی `number is divisible by 2` را نمی‌بینیم، و نه متن `number is not divisible by 4, 3, or 2` از بلوک `else`. دلیلش این است که راست تنها بلوک اولین شرط `true` را اجرا می‌کند و وقتی یکی را یافت حتی بقیه را بررسی نمی‌کند.

استفاده تعداد زیادی عبارت `else if` می‌تواند کد شما را شلوغ کند، بنابراین اگر بیش از یکی دارید، ممکن است بخواهید کد خود را refactor کنید. فصل ۶ construct قدرتمند branch راست به نام `match` را برای این موارد توضیح می‌دهد.

<span id="using-if-in-a-let-statement"></span>
#### استفاده `if` در دستور `let`

از آنجا که `if` یک عبارت است، می‌توانیم آن را در سمت راست دستور `let` استفاده کنیم تا نتیجه را به یک متغیر انتساب دهیم، همان‌طور که در list 3-2.

<Listing number="3-2" file-name="src/main.rs" caption="انتساب نتیجهٔ عبارت `if` به یک متغیر">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

متغیر `number` بسته به نتیجهٔ عبارت `if` به مقداری متصل می‌شود. این کد را برای دیدن آنچه رخ می‌دهد اجرا کنید:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

به یاد داشته باشید که بلوک‌های کد به آخرین عبارت در آن‌ها ارزیابی می‌شوند و اعداد به‌تنهایی نیز عبارت‌اند. در این مورد، مقدار کل عبارت `if` بستگی به این دارد که کدام بلوک کد اجرا می‌شود. این به این معنی است که مقادیری که پتانسیل نتیجه بودن از هر arm `if` را دارند باید از همان نوع باشند؛ در list 3-2، نتایج هر دو arm `if` و `else` integerهای `i32` بودند. اگر انواع ناسازگار باشند، همان‌طور که در مثال زیر، خطایی دریافت خواهیم کرد:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/src/main.rs}}
```

وقتی تلاش می‌کنیم این کد را کامپایل کنیم، خطایی دریافت خواهیم کرد. armهای `if` و `else` انواع مقدار ناسازگار دارند و راست دقیقاً محل مشکل در برنامه را نشان می‌دهد:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/output.txt}}
```

عبارت در بلوک `if` به integer ارزیابی می‌شود و عبارت در بلوک `else` به string. این کار نمی‌کند، زیرا متغیرها باید یک نوع واحد داشته باشند و راست باید در زمان کامپایل به‌طور قطعی بداند نوع متغیر `number` چیست. دانستن نوع `number` به کامپایلر اجازه می‌دهد نوع را در هر جایی که `number` استفاده می‌شود تأیید کند. راست نمی‌توانست این کار را انجام دهد اگر نوع `number` فقط در زمان اجرا تعیین می‌شد؛ کامپایلر پیچیده‌تر می‌شد و تضمین‌های کمتری دربارهٔ کد می‌داد اگر باید انواع متعدد فرضی را برای هر متغیر پیگیری می‌کرد.

<span id="repetition-with-loops"></span>
### تکرار با حلقه‌ها

اغلب مفید است که بلوک کدی بیش از یک بار اجرا شود. برای این کار، راست چندین _حلقه_ فراهم می‌کند که کد داخل بدنهٔ حلقه را تا انتها اجرا می‌کنند و سپس بلافاصله به ابتدا برمی‌گردند. برای آزمایش حلقه‌ها، بیایید پروژهٔ جدیدی به نام _loops_ بسازیم.

راست سه نوع حلقه دارد: `loop`، `while` و `for`. بیایید هر کدام را امتحان کنیم.

<span id="repeating-code-with-loop"></span>
#### تکرار کد با `loop`

کلیدواژهٔ `loop` به راست می‌گوید بلوک کدی را بارها و بارها اجرا کند، یا برای همیشه یا تا وقتی که صریحاً بگویید متوقف شود.

به‌عنوان مثال، فایل _src/main.rs_ در پوشهٔ _loops_ خود را به این شکل تغییر دهید:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

وقتی این برنامه را اجرا می‌کنیم، `again!` را به‌طور مداوم و پیوسته چاپ خواهیم دید تا وقتی که برنامه را به‌صورت دستی متوقف کنیم. بیشتر terminalها از میانبر صفحه‌کلید <kbd>ctrl</kbd>-<kbd>C</kbd> برای قطع برنامه‌ای که در حلقهٔ مداوم گیر کرده پشتیبانی می‌کنند. آن را امتحان کنید:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-32-loop
cargo run
CTRL-C
-->

```console
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

نماد `^C` نشان می‌دهد کجا <kbd>ctrl</kbd>-<kbd>C</kbd> را فشار دادید.

ممکن است بسته به جایی که کد در حلقه بوده وقتی سیگنال interrupt را دریافت کرد، واژهٔ `again!` را پس از `^C` ببینید یا نبینید.

خوشبختانه، راست همچنین راهی برای خروج از حلقه با کد فراهم می‌کند. می‌توانید کلیدواژهٔ `break` را درون حلقه قرار دهید تا به برنامه بگویید چه وقت اجرای حلقه را متوقف کند. به یاد دارید که ما این کار را در بازی حدس عدد در بخش [«خروج پس از حدس درست»][quitting-after-a-correct-guess]<!-- ignore --> در فصل ۲ برای خروج از برنامه هنگام برد کاربر با حدس عدد درست انجام دادیم.

ما همچنین `continue` را در بازی حدس عدد استفاده کردیم که در حلقه به برنامه می‌گوید هر کد باقی‌مانده در این تکرار حلقه را رد کند و به تکرار بعدی برود.

<span id="returning-values-from-loops"></span>
#### برگرداندن مقادیر از حلقه‌ها

یکی از استفاده‌های `loop` تلاش مجدد برای عملیاتی است که می‌دانید ممکن است شکست بخورد، مانند بررسی اینکه آیا thread کار خود را تکمیل کرده است. ممکن است نیاز داشته باشید نتیجهٔ آن عملیات را از حلقه به بقیهٔ کد خود پاس دهید. برای این کار، می‌توانید مقداری را که می‌خواهید برگردانده شود پس از عبارت `break` که برای متوقف کردن حلقه استفاده می‌کنید اضافه کنید؛ آن مقدار از حلقه برگردانده می‌شود تا بتوانید آن را استفاده کنید، همان‌طور که اینجا نشان داده شده:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

پیش از حلقه، متغیری به نام `counter` اعلان می‌کنیم و آن را به `0` مقداردهی اولیه می‌کنیم. سپس متغیری به نام `result` برای نگهداری مقدار برگردانده‌شده از حلقه اعلان می‌کنیم. در هر تکرار حلقه، `1` را به متغیر `counter` اضافه می‌کنیم، سپس بررسی می‌کنیم که آیا `counter` برابر `10` است. وقتی هست، کلیدواژهٔ `break` را با مقدار `counter * 2` استفاده می‌کنیم. پس از حلقه، semicolon برای پایان دادن به دستوری که مقدار را به `result` انتساب می‌دهد استفاده می‌کنیم. در نهایت مقدار در `result`، که در این مورد `20` است، را چاپ می‌کنیم.

شما همچنین می‌توانید از داخل حلقه `return` کنید. در حالی که `break` تنها حلقهٔ فعلی را خارج می‌کند، `return` همیشه تابع فعلی را خارج می‌کند.

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

<span id="disambiguating-with-loop-labels"></span>
#### ابهام‌زدایی با برچسب‌های حلقه

اگر حلقه‌هایی درون حلقه‌ها داشته باشید، `break` و `continue` به داخلی‌ترین حلقه در آن نقطه اعمال می‌شوند. می‌توانید اختیاراً _برچسب حلقه_ روی یک حلقه مشخص کنید که سپس می‌توانید با `break` یا `continue` استفاده کنید تا مشخص کنید آن کلیدواژه‌ها به حلقهٔ برچسب‌دار به جای داخلی‌ترین حلقه اعمال می‌شوند. برچسب‌های حلقه باید با یک single quote شروع شوند. در اینجا مثالی با دو حلقهٔ تودرتو:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

حلقهٔ بیرونی برچسب `'counting_up` دارد و از ۰ تا ۲ می‌شمارد. حلقهٔ داخلی بدون برچسب از ۱۰ تا ۹ معکوس می‌شمارد. اولین `break` که برچسب مشخص نمی‌کند تنها حلقهٔ داخلی را خارج می‌کند. دستور `break 'counting_up;` حلقهٔ بیرونی را خارج می‌کند. این کد چاپ می‌کند:

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

<span id="streamlining-conditional-loops-with-while"></span>
#### ساده‌سازی حلقه‌های شرطی با while

برنامه‌ای اغلب نیاز دارد شرطی را درون حلقه ارزیابی کند. تا وقتی که شرط `true` است، حلقه اجرا می‌شود. وقتی شرط دیگر `true` نباشد، برنامه `break` را فراخوانی می‌کند و حلقه را متوقف می‌کند. اجرای رفتاری مانند این با ترکیب `loop`، `if`، `else` و `break` ممکن است؛ می‌توانید این را اکنون در برنامه‌ای امتحان کنید، اگر می‌خواهید. با این حال، این الگو آنقدر رایج است که راست construct زبانی built-in برای آن دارد، به نام حلقهٔ `while`. در list 3-3، ما از `while` برای حلقهٔ برنامه سه بار استفاده می‌کنیم، هر بار شمارش معکوس، و سپس، پس از حلقه، پیامی چاپ کرده و خارج می‌شویم.

<Listing number="3-3" file-name="src/main.rs" caption="استفاده حلقهٔ `while` برای اجرای کد تا وقتی که شرط به `true` ارزیابی می‌شود">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

این construct بسیاری از nesting را که اگر `loop`، `if`، `else` و `break` استفاده می‌کردید لازم بود حذف می‌کند و واضح‌تر است. تا وقتی که شرط به `true` ارزیابی می‌شود، کد اجرا می‌شود؛ در غیر این صورت از حلقه خارج می‌شود.

<span id="looping-through-a-collection-with-for"></span>
#### حلقهٔ زدن روی کالکشن با `for`

می‌توانید `while` را برای حلقهٔ زدن روی عناصر کالکشن، مانند array، استفاده کنید. برای مثال، حلقه در list 3-4 هر عنصر در array `a` را چاپ می‌کند.

<Listing number="3-4" file-name="src/main.rs" caption="حلقهٔ زدن روی هر عنصر کالکشن با استفاده حلقهٔ `while`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

در اینجا، کد از طریق عناصر array به سمت بالا می‌شمارد. از index `0` شروع می‌کند و سپس حلقه می‌زند تا به آخرین index در array برسد (یعنی وقتی `index < 5` دیگر `true` نیست). اجرای این کد هر عنصر را در array چاپ می‌کند:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

هر پنج مقدار array در terminal ظاهر می‌شوند، همان‌طور که انتظار می‌رود. حتی با اینکه `index` در نقطه‌ای به مقدار `5` می‌رسد، حلقه پیش از تلاش برای گرفتن ششمین مقدار از array متوقف می‌شود.

با این حال، این رویکرد مستعد خطا است؛ می‌توانستیم باعث شویم برنامه panic کند اگر مقدار index یا شرط تست نادرست باشد. برای مثال، اگر تعریف array `a` را به چهار عنصر تغییر دهید اما شرط را به `while index < 4` به‌روزرسانی نکنید، کد panic می‌کند. همچنین کند است، زیرا کامپایلر کد زمان اجرا برای انجام بررسی شرطی اینکه آیا index درون محدودهٔ array است را در هر تکرار حلقه اضافه می‌کند.

به‌عنوان جایگزینی مختصرتر، می‌توانید از حلقهٔ `for` استفاده کنید و کدی را برای هر آیتم در کالکشن اجرا کنید. یک حلقهٔ `for` شبیه کد در list 3-5 به نظر می‌رسد.

<Listing number="3-5" file-name="src/main.rs" caption="حلقهٔ زدن روی هر عنصر کالکشن با استفاده حلقهٔ `for`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

وقتی این کد را اجرا می‌کنیم، همان خروجی را که در list 3-4 دیدیم خواهیم دید. مهم‌تر اینکه، اکنون امنیت کد را افزایش داده‌ایم و شانس باگ‌هایی که ممکن است از رفتن فراتر از انتهای array یا نرسیدن به اندازهٔ کافی و از دست دادن برخی آیتم‌ها ناشی شوند را حذف کرده‌ایم. کد ماشین تولیدشده از حلقه‌های `for` نیز می‌تواند کاراتر باشد زیرا index نیازی ندارد در هر تکرار با طول array مقایسه شود.

با استفاده حلقهٔ `for`، اگر تعداد مقادیر در array را تغییر دهید نیازی ندارید به یاد داشته باشید که کد دیگری را تغییر دهید، همان‌طور که با روش استفاده‌شده در list 3-4.

امنیت و اختصار حلقه‌های `for` آن‌ها را رایج‌ترین construct حلقه در راست می‌کند. حتی در وضعیت‌هایی که می‌خواهید کدی را تعداد مشخصی بار اجرا کنید، مانند مثال شمارش معکوس که از حلقهٔ `while` در list 3-3 استفاده کرد، بیشتر راستی‌ها از حلقهٔ `for` استفاده می‌کنند. راه انجام این کار استفاده `Range` است که توسط کتابخانهٔ استاندارد فراهم می‌شود و تمام اعداد را به ترتیب از یک عدد شروع کرده و پیش از عدد دیگری تولید می‌کند.

در اینجا شمارش معکوس با استفاده حلقهٔ `for` و متد دیگری که هنوز دربارهٔ آن صحبت نکرده‌ایم، `rev`، برای معکوس کردن range، به این شکل خواهد بود:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

این کد کمی بهتر است، نه؟

<span id="summary"></span>
## خلاصه

شما موفق شدید! این فصل بزرگی بود: شما دربارهٔ متغیرها، انواع دادهٔ scalar و compound، توابع، کامنت‌ها، عبارت‌های `if` و حلقه‌ها یاد گرفتید! برای تمرین با مفاهیم بحث‌شده در این فصل، تلاش کنید برنامه‌هایی بسازید که کارهای زیر را انجام دهند:

- تبدیل دما بین فارنهایت و سلسیوس.
- تولید *n*امین عدد فیبوناچی.
- چاپ شعر سرود کریسمس «The Twelve Days of Christmas» با بهره‌برداری از تکرار در آهنگ.

وقتی آمادهٔ ادامه هستید، دربارهٔ مفهومی در راست صحبت خواهیم کرد که _به‌طور معمول_ در زبان‌های برنامه‌نویسی دیگر وجود ندارد: مالکیت.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess