<span id="refcellt-and-the-interior-mutability-pattern"></span>
## `RefCell<T>` و الگوی Interior Mutability

_Interior mutability_ یک الگوی طراحی در راست است که به شما اجازه می‌دهد داده را تغییر دهید حتی وقتی به آن داده referenceهای immutable وجود دارند؛ به‌طور معمول، این عمل توسط قواعد borrowing ممنوع است. برای تغییر دادن داده، الگو از کد `unsafe` داخل یک ساختار داده استفاده می‌کند تا قواعد معمول راست دربارهٔ mutation و borrowing را کمی خم کند. کد unsafe به کامپایلر می‌گوید ما قواعد را به‌جای اعتماد به کامپایلر برای بررسی، به‌صورت دستی بررسی می‌کنیم؛ در فصل ۲۰ بیشتر دربارهٔ کد unsafe بحث خواهیم کرد.

ما می‌توانیم از انواعی که از الگوی interior mutability استفاده می‌کنند تنها وقتی استفاده کنیم که بتوانیم اطمینان حاصل کنیم قواعد borrowing در زمان اجرا دنبال خواهند شد، هرچند کامپایلر نمی‌تواند این را تضمین کند. کد `unsafe` درگیر سپس در یک API امن پیچیده می‌شود، و نوع بیرونی همچنان immutable می‌ماند.

بیایید این مفهوم را با نگاه کردن به نوع `RefCell<T>` که از الگوی interior mutability پیروی می‌کند کاوش کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="enforcing-borrowing-rules-at-runtime-with-refcellt"></a>

<span id="enforcing-borrowing-rules-at-runtime"></span>
### اعمال قواعد borrowing در زمان اجرا

برخلاف `Rc<T>`، نوع `RefCell<T>` نمایندهٔ مالکیت واحد روی دادهٔ که نگه می‌دارد است. پس چه چیزی `RefCell<T>` را از نوعی مانند `Box<T>` متفاوت می‌کند؟ قواعد borrowing را که در فصل ۴ آموختید به یاد بیاورید:

- در هر لحظه، می‌توانید _یا_ یک mutable reference _یا_ هر تعداد reference immutable (اما نه هر دو) داشته باشید.
- referenceها همیشه باید معتبر باشند.

با referenceها و `Box<T>`، invariantهای قواعد borrowing در زمان کامپایل اعمال می‌شوند. با `RefCell<T>`، این invariantها در زمان _اجرا_ اعمال می‌شوند. با referenceها، اگر این قواعد را بشکنید، خطای کامپایلر دریافت می‌کنید. با `RefCell<T>`، اگر این قواعد را بشکنید، برنامهٔ شما panic می‌کند و خارج می‌شود.

مزایای بررسی قواعد borrowing در زمان کامپایل این است که خطاها زودتر در فرایند توسعه گرفته می‌شوند، و هیچ تأثیری روی کارایی زمان اجرا نیست زیرا همهٔ تحلیل پیش‌تر انجام شده است. به همین دلایل، بررسی قواعد borrowing در زمان کامپایل بهترین انتخاب در اکثر موارد است، و به همین دلیل این پیش‌فرض راست است.

مزیت بررسی قواعد borrowing در زمان اجرا به جای آن این است که برخی سناریوهای memory-safe آنگاه مجاز می‌شوند، جایی که توسط بررسی‌های زمان کامپایل ممنوع شده بودند. تحلیل استاتیک، مانند کامپایلر راست، ذاتاً محافظه‌کار است. برخی ویژگی‌های کد با تحلیل کد قابل تشخیص نیستند: مشهورترین مثال Halting Problem است، که خارج از حوزهٔ این کتاب است اما موضوع جالبی برای پژوهش است.

از آنجا که برخی تحلیل‌ها غیرممکن‌اند، اگر کامپایلر راست نتواند مطمئن شود کد با قواعد مالکیت مطابقت دارد، ممکن است یک برنامهٔ درست را رد کند؛ به این شکل محافظه‌کار است. اگر راست یک برنامهٔ نادرست را پذیرفت، کاربران نمی‌توانستند به تضمین‌هایی که راست ارائه می‌کند اعتماد کنند. با این حال، اگر راست یک برنامهٔ درست را رد کند، برنامه‌نویس اذیت می‌شود، اما هیچ فاجعهٔ رخ نمی‌دهد. نوع `RefCell<T>` زمانی مفید است که مطمئن هستید کد شما قواعد borrowing را دنبال می‌کند اما کامپایلر قادر به فهمیدن و تضمین آن نیست.

مشابه `Rc<T>`، `RefCell<T>` تنها برای سناریوهای single-threaded است و اگر تلاش کنید آن را در context چندنخی استفاده کنید خطای زمان کامپایل می‌دهد. در فصل ۱۶ دربارهٔ چگونگی به‌دست آوردن functionality `RefCell<T>` در یک برنامهٔ چندنخی صحبت خواهیم کرد.

در اینجا خلاصه‌ای از دلایل انتخاب `Box<T>`، `Rc<T>`، یا `RefCell<T>` آمده است:

- `Rc<T>` امکان چند مالک برای دادهٔ یکسان را فراهم می‌کند؛ `Box<T>` و `RefCell<T>` مالک واحد دارند.
- `Box<T>` اجازهٔ borrowهای immutable یا mutable که در زمان کامپایل بررسی می‌شوند را می‌دهد؛ `Rc<T>` تنها borrowهای immutable که در زمان کامپایل بررسی می‌شوند را اجازه می‌دهد؛ `RefCell<T>` اجازهٔ borrowهای immutable یا mutable که در زمان اجرا بررسی می‌شوند را می‌دهد.
- از آنجا که `RefCell<T>` اجازهٔ mutable borrowهای بررسی‌شده در زمان اجرا را می‌دهد، می‌توانید مقدار داخل `RefCell<T>` را حتی وقتی خود `RefCell<T>` immutable است تغییر دهید.

تغییر دادن مقدار داخل یک مقدار immutable همان الگوی interior mutability است. بیایید به وضعیتی نگاه کنیم که در آن interior mutability مفید است و بررسی کنیم چگونه ممکن است.

<!-- Old headings. Do not remove or links may break. -->

<a id="interior-mutability-a-mutable-borrow-to-an-immutable-value"></a>

<span id="using-interior-mutability"></span>
### استفاده از Interior Mutability

یک پیامد قواعد borrowing این است که وقتی مقدار immutable دارید، نمی‌توانید آن را به‌صورت mutable borrow کنید. برای مثال، این کد کامپایل نمی‌شود:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/src/main.rs}}
```

اگر تلاش کنید این کد را کامپایل کنید، خطای زیر را دریافت می‌کنید:

```console
{{#include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/output.txt}}
```

با این حال، وضعیت‌هایی وجود دارند که در آن‌ها مفید است مقداری بتواند خودش را در متدهای خود تغییر دهد اما به کد دیگر immutable به نظر برسد. کد بیرون از متدهای مقدار نمی‌تواند مقدار را تغییر دهد. استفاده از `RefCell<T>` یکی از راه‌های به‌دست آوردن قابلیت interior mutability است، اما `RefCell<T>` قواعد borrowing را به‌طور کامل دور نمی‌زند: borrow checker در کامپایلر این interior mutability را مجاز می‌داند، و قواعد borrowing به‌جای آن در زمان اجرا بررسی می‌شوند. اگر قواعد را نقض کنید، به‌جای خطای کامپایلر `panic!` دریافت می‌کنید.

بیایید یک مثال کاربردی را کار کنیم که در آن از `RefCell<T>` برای تغییر یک مقدار immutable استفاده می‌کنیم و ببینیم چرا مفید است.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-use-case-for-interior-mutability-mock-objects"></a>

<span id="testing-with-mock-objects"></span>
#### آزمایش با Mock Objectها

گاهی در حین آزمایش، برنامه‌نویس از یک نوع به‌جای نوع دیگر استفاده می‌کند تا رفتار خاصی را مشاهده کرده و assert کند که به‌درستی پیاده‌سازی شده است. این نوع جایگزین _test double_ نامیده می‌شود. آن را در معنای stunt double در فیلم‌سازی تصور کنید، که در آن شخصی جایگزین بازیگر می‌شود تا صحنهٔ به‌ویژه مشکلی را انجام دهد. Test doubleها در حین اجرای آزمایش‌ها جایگزین انواع دیگر می‌شوند. _Mock object_ها انواع خاصی از test doubleها هستند که آنچه در حین آزمایش رخ می‌دهد را ضبط می‌کنند تا بتوانید assert کنید که اقدامات صحیح انجام شده‌اند.

راست objectها را به همان معنایی که زبان‌های دیگر object دارند ندارد، و functionality mock object به‌طور پیش‌ساخته در کتابخانهٔ استاندارد مانند برخی زبان‌های دیگر وجود ندارد. با این حال، قطعاً می‌توانید یک struct بسازید که همان اهداف یک mock object را دنبال کند.

در اینجا سناریویی که آزمایش خواهیم کرد: کتابخانه‌ای خواهیم ساخت که یک مقدار را در مقابل یک مقدار حداکثر پیگیری می‌کند و بر اساس اینکه مقدار جاری چقدر به حداکثر نزدیک است پیام ارسال می‌کند. این کتابخانه می‌تواند برای پیگیری quotaٔ کاربر برای تعداد فراخوانی‌های API که مجاز به انجام آن هستند استفاده شود، برای مثال.

کتابخانهٔ ما تنها functionality پیگیری چگونگی نزدیک بودن یک مقدار به حداکثر و اینکه پیام‌ها باید چه زمانی چه باشند را فراهم می‌کند. از applicationهایی که از کتابخانهٔ ما استفاده می‌کنند انتظار می‌رود مکانیسم ارسال پیام‌ها را فراهم کنند: application می‌تواند پیام را مستقیماً به کاربر نشان دهد، ایمیل ارسال کند، پیام متنی ارسال کند، یا کار دیگری انجام دهد. کتابخانه نیازی ندارد آن جزئیات را بداند. تنها چیزی که نیاز دارد چیزی است که traitی به نام `Messenger` را پیاده‌سازی می‌کند که فراهم خواهیم کرد. Listing 15-20 کد کتابخانه را نشان می‌دهد.

<Listing number="15-20" file-name="src/lib.rs" caption="کتابخانه‌ای برای پیگیری چگونگی نزدیک بودن یک مقدار به یک مقدار حداکثر و هشدار دادن وقتی مقدار در سطوح خاصی است">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-20/src/lib.rs}}
```

</Listing>

یک بخش مهم این کد این است که trait `Messenger` یک متد به نام `send` دارد که یک reference immutable به `self` و متن پیام را می‌گیرد. این trait رابطی است که mock object ما باید پیاده‌سازی کند تا mock بتواند به همان شیوهٔ یک object واقعی استفاده شود. بخش مهم دیگر این است که می‌خواهیم رفتار متد `set_value` روی `LimitTracker` را آزمایش کنیم. می‌توانیم آنچه به پارامتر `value` می‌دهیم را تغییر دهیم، اما `set_value` چیزی برای assert کردن بازنمی‌گرداند. می‌خواهیم بگوییم اگر یک `LimitTracker` با چیزی که trait `Messenger` را پیاده‌سازی می‌کند و یک مقدار خاص برای `max` بسازیم، messenger وقتی اعداد مختلفی برای `value` می‌دهیم به ارسال پیام‌های مناسب گفته می‌شود.

به یک mock object نیاز داریم که به جای ارسال ایمیل یا پیام متنی وقتی `send` فراخوانی می‌شود، تنها پیام‌هایی را که به ارسال آن‌ها گفته شده پیگیری کند. می‌توانیم یک instance جدید از mock object بسازیم، یک `LimitTracker` بسازیم که از mock object استفاده می‌کند، متد `set_value` را روی `LimitTracker` فراخوانی کنیم، و سپس بررسی کنیم که mock object پیام‌هایی را که انتظار داریم دارد. Listing 15-21 تلاش برای پیاده‌سازی یک mock object برای انجام دقیقاً این کار را نشان می‌دهد، اما borrow checker آن را مجاز نمی‌داند.

<Listing number="15-21" file-name="src/lib.rs" caption="تلاش برای پیاده‌سازی یک `MockMessenger` که توسط borrow checker مجاز نیست">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-21/src/lib.rs:here}}
```

</Listing>

این کد آزمایش یک struct `MockMessenger` تعریف می‌کند که فیلد `sent_messages` با `Vec`ی از مقادیر `String` دارد تا پیام‌هایی را که به ارسال آن‌ها گفته شده پیگیری کند. همچنین یک associated function `new` تعریف می‌کنیم تا ساختن مقادیر جدید `MockMessenger` که با لیست خالی پیام‌ها شروع می‌شوند راحت باشد. سپس trait `Messenger` را برای `MockMessenger` پیاده‌سازی می‌کنیم تا بتوانیم یک `MockMessenger` به یک `LimitTracker` بدهیم. در تعریف متد `send`، پیام داده‌شده به‌عنوان پارامتر را می‌گیریم و آن را در لیست `sent_messages` مربوط به `MockMessenger` ذخیره می‌کنیم.

در آزمایش، رفتاری را آزمایش می‌کنیم که وقتی به `LimitTracker` گفته می‌شود `value` را روی چیزی بیشتر از ۷۵ درصد `max` تنظیم کند. ابتدا یک `MockMessenger` جدید می‌سازیم که با لیست خالی پیام‌ها شروع می‌شود. سپس یک `LimitTracker` جدید می‌سازیم و به آن referenceی به `MockMessenger` جدید و مقدار `max` برابر `100` می‌دهیم. متد `set_value` را روی `LimitTracker` با مقدار `80` فراخوانی می‌کنیم که بیشتر از ۷۵ درصد ۱۰۰ است. سپس assert می‌کنیم که لیست پیام‌هایی که `MockMessenger` در حال پیگیری آن‌هاست اکنون باید یک پیام داشته باشد.

با این حال، یک مشکل با این آزمایش وجود دارد، همان‌طور که اینجا نشان داده شده:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-21/output.txt}}
```

ما نمی‌توانیم `MockMessenger` را تغییر دهیم تا پیام‌ها را پیگیری کند، زیرا متد `send` یک reference immutable به `self` می‌گیرد. همچنین نمی‌توانیم پیشنهاد متن خطا را بپذیریم که از `&mut self` هم در متد `impl` و هم در تعریف trait استفاده کنیم. نمی‌خواهیم trait `Messenger` را صرفاً به خاطر آزمایش تغییر دهیم. در عوض، باید راهی پیدا کنیم که کد آزمایش با طراحی موجود به‌درستی کار کند.

این وضعیتی است که interior mutability می‌تواند کمک کند! ما `sent_messages` را داخل `RefCell<T>` ذخیره می‌کنیم، و آنگاه متد `send` می‌تواند `sent_messages` را تغییر دهد تا پیام‌هایی را که دیده‌ایم ذخیره کند. Listing 15-22 نشان می‌دهد چگونه به نظر می‌رسد.

<Listing number="15-22" file-name="src/lib.rs" caption="استفاده از `RefCell<T>` برای تغییر یک مقدار درونی در حالی که مقدار بیرونی immutable در نظر گرفته می‌شود">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-22/src/lib.rs:here}}
```

</Listing>

فیلد `sent_messages` اکنون از نوع `RefCell<Vec<String>>` است نه `Vec<String>`. در تابع `new`، یک instance جدید `RefCell<Vec<String>>` حول vector خالی ایجاد می‌کنیم.

برای پیاده‌سازی متد `send`، پارامتر اول همچنان یک borrow immutable از `self` است که با تعریف trait مطابقت دارد. ما `borrow_mut` را روی `RefCell<Vec<String>>` در `self.sent_messages` فراخوانی می‌کنیم تا یک reference mutable به مقدار داخل `RefCell<Vec<String>>`، که vector است، به‌دست آوریم. سپس می‌توانیم `push` را روی reference mutable به vector فراخوانی کنیم تا پیام‌های ارسال‌شده در حین آزمایش را پیگیری کنیم.

آخرین تغییری که باید انجام دهیم در assertion است: برای دیدن اینکه چند item در vector درونی وجود دارد، `borrow` را روی `RefCell<Vec<String>>` فراخوانی می‌کنیم تا یک reference immutable به vector به‌دست آوریم.

اکنون که دیدید چگونه از `RefCell<T>` استفاده کنید، بیایید به اینکه چگونه کار می‌کند عمیق‌تر بپردازیم!

<!-- Old headings. Do not remove or links may break. -->

<a id="keeping-track-of-borrows-at-runtime-with-refcellt"></a>

<span id="tracking-borrows-at-runtime"></span>
#### پیگیری borrowingها در زمان اجرا

وقتی referenceهای immutable و mutable ایجاد می‌کنیم، به‌ترتیب از syntax `&` و `&mut` استفاده می‌کنیم. با `RefCell<T>`، از متدهای `borrow` و `borrow_mut` استفاده می‌کنیم که بخشی از safe API متعلق به `RefCell<T>` هستند. متد `borrow` smart pointer type `Ref<T>` را برمی‌گرداند، و `borrow_mut` smart pointer type `RefMut<T>` را برمی‌گرداند. هر دو type trait `Deref` را پیاده‌سازی می‌کنند، بنابراین می‌توانیم آن‌ها را مانند referenceهای معمولی رفتار دهیم.

`RefCell<T>` پیگیری می‌کند چند smart pointer `Ref<T>` و `RefMut<T>` در حال حاضر فعال‌اند. هر بار که `borrow` را فراخوانی می‌کنیم، `RefCell<T>` شمارش borrowهای immutable فعال را افزایش می‌دهد. وقتی یک مقدار `Ref<T>` از scope خارج می‌شود، شمارش borrowهای immutable یکی کم می‌شود. دقیقاً مانند قواعد borrowing زمان کامپایل، `RefCell<T>` به ما اجازه می‌دهد در هر لحظه بسیاری borrow immutable یا یک borrow mutable داشته باشیم.

اگر تلاش کنیم این قواعد را نقض کنیم، به جای خطای کامپایلر که با referenceها رخ می‌دهد، پیاده‌سازی `RefCell<T>` در زمان اجرا panic می‌کند. Listing 15-23 تغییری در پیاده‌سازی `send` در Listing 15-22 را نشان می‌دهد. ما به‌عمد تلاش می‌کنیم دو borrow mutable فعال در یک scope یکسان ایجاد کنیم تا نشان دهیم `RefCell<T>` از این کار در زمان اجرا جلوگیری می‌کند.

<Listing number="15-23" file-name="src/lib.rs" caption="ایجاد دو reference mutable در یک scope یکسان برای دیدن اینکه `RefCell<T>` panic می‌کند">

```rust,ignore,panics
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-23/src/lib.rs:here}}
```

</Listing>

ما یک متغیر `one_borrow` برای smart pointer `RefMut<T>` که از `borrow_mut` برگردانده شده ایجاد می‌کنیم. سپس به همان شیوه یک borrow mutable دیگر در متغیر `two_borrow` ایجاد می‌کنیم. این دو reference mutable در یک scope یکسان ایجاد می‌کند که مجاز نیست. وقتی آزمایش‌های کتابخانهٔ خود را اجرا می‌کنیم، کد در Listing 15-23 بدون هیچ خطایی کامپایل می‌شود، اما آزمایش fail می‌کند:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-23/output.txt}}
```

توجه داشته باشید که کد با پیام `already borrowed: BorrowMutError` panic کرد. این چگونگی برخورد `RefCell<T>` با نقض قواعد borrowing در زمان اجراست.

انتخاب گرفتن خطاهای borrowing در زمان اجرا به جای زمان کامپایل، همان‌طور که اینجا انجام دادیم، به این معنی است که ممکن است اشتباهات در کد خود را دیرتر در فرایند توسعه پیدا کنید: احتمالاً تا زمانی که کد شما در production مستقر شده است. همچنین کد شما به دلیل پیگیری borrowها در زمان اجرا به جای زمان کامپایل متحمل یک جریمهٔ کوچک کارایی زمان اجرا می‌شود. با این حال، استفاده از `RefCell<T>` ممکن می‌کند یک mock object بنویسید که می‌تواند خودش را تغییر دهد تا پیام‌هایی را که دیده است پیگیری کند در حالی که در contextی استفاده می‌شود که تنها مقادیر immutable مجازند. می‌توانید از `RefCell<T>` علیرغم trade-offهایش استفاده کنید تا functionality بیشتری نسبت به referenceهای معمولی به‌دست آورید.

<!-- Old headings. Do not remove or links may break. -->

<a id="having-multiple-owners-of-mutable-data-by-combining-rc-t-and-ref-cell-t"></a>
<a id="allowing-multiple-owners-of-mutable-data-with-rct-and-refcellt"></a>

<span id="allowing-multiple-owners-of-mutable-data"></span>
### اجازه دادن به چند مالک برای دادهٔ mutable

یک روش رایج برای استفاده از `RefCell<T>` ترکیب آن با `Rc<T>` است. به یاد بیاورید `Rc<T>` به شما اجازه می‌دهد چند مالک برای دادهٔ داشته باشید، اما تنها دسترسی immutable به آن داده را می‌دهد. اگر `Rc<T>`ی داشته باشید که `RefCell<T>` را نگه می‌دارد، می‌توانید مقداری به‌دست آورید که چند مالک داشته باشد _و_ بتوانید آن را تغییر دهید!

برای مثال، cons list example در Listing 15-18 را به یاد بیاورید که در آن از `Rc<T>` استفاده کردیم تا چند لیست اجازه داشته باشند یک لیست دیگر را به‌صورت shared مالکیت کنند. از آنجا که `Rc<T>` تنها مقادیر immutable را نگه می‌دارد، نمی‌توانیم هیچ‌یک از مقادیر در لیست را پس از ساختن آن‌ها تغییر دهیم. بیایید `RefCell<T>` را برای توانایی تغییر مقادیر در لیست‌ها اضافه کنیم. Listing 15-24 نشان می‌دهد که با استفاده از `RefCell<T>` در تعریف `Cons`، می‌توانیم مقدار ذخیره‌شده در همهٔ لیست‌ها را تغییر دهیم.

<Listing number="15-24" file-name="src/main.rs" caption="استفاده از `Rc<RefCell<i32>>` برای ساخت یک `List` که می‌توانیم آن را تغییر دهیم">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-24/src/main.rs}}
```

</Listing>

ما مقداری که یک instance از `Rc<RefCell<i32>>` است می‌سازیم و آن را در متغیری به نام `value` ذخیره می‌کنیم تا بتوانیم بعداً مستقیماً به آن دسترسی داشته باشیم. سپس یک `List` در `a` با variant `Cons` که `value` را نگه می‌دارد می‌سازیم. باید `value` را clone کنیم تا هم `a` و هم `value` مالک مقدار درونی `5` باشند نه اینکه مالکیت از `value` به `a` منتقل شود یا `a` از `value` borrow کند.

ما لیست `a` را در `Rc<T>` می‌پیچیم تا وقتی لیست‌های `b` و `c` را می‌سازیم، بتوانند هر دو به `a` اشاره کنند، که همان کاری بود که در Listing 15-18 انجام دادیم.

پس از ساختن لیست‌ها در `a`، `b`، و `c`، می‌خواهیم ۱۰ به مقدار در `value` اضافه کنیم. این کار را با فراخوانی `borrow_mut` روی `value` انجام می‌دهیم، که قابلیت dereferencing خودکار را که در [«اپراتور `->` کجاست؟»][wheres-the---operator]<!-- ignore --> در فصل ۵ بحث کردیم استفاده می‌کند تا `Rc<T>` را به مقدار درونی `RefCell<T>` dereference کند. متد `borrow_mut` یک smart pointer `RefMut<T>` برمی‌گرداند، و ما از اپراتور dereference روی آن استفاده می‌کنیم و مقدار درونی را تغییر می‌دهیم.

وقتی `a`، `b`، و `c` را چاپ می‌کنیم، می‌توانیم ببینیم همهٔ آن‌ها مقدار تغییریافتهٔ `15` را به جای `5` دارند:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-24/output.txt}}
```

این تکنیک کاملاً شیک است! با استفاده از `RefCell<T>`، یک مقدار `List` داریم که به‌ظاهر immutable است. اما می‌توانیم از متدهای روی `RefCell<T>` که دسترسی به interior mutability آن را فراهم می‌کنند استفاده کنیم تا دادهٔ خود را وقتی نیاز داریم تغییر دهیم. بررسی‌های زمان اجرا قواعد borrowing ما را از data raceها محافظت می‌کنند، و گاهی ارزش دارد کمی سرعت را با این انعطاف‌پذیری در ساختارهای دادهٔ خود معاوضه کنیم. توجه داشته باشید `RefCell<T>` برای کد چندنخی کار نمی‌کند! `Mutex<T>` نسخهٔ thread-safe از `RefCell<T>` است، و در فصل ۱۶ دربارهٔ `Mutex<T>` بحث خواهیم کرد.

[wheres-the---operator]: ch05-03-method-syntax.html#wheres-the---operator
