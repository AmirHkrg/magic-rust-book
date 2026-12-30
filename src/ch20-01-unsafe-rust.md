<span id="unsafe-rust"></span>
## راست ناامن

تمام کدی که تاکنون بحث کردیم تضمین‌های ایمنی حافظهٔ راست را در زمان کامپایل
داشت. با این حال، راست یک زبان دوم در درون خود دارد که این تضمین‌های ایمنی
حافظه را اعمال نمی‌کند: به آن _راست ناامن_ می‌گویند و دقیقاً مانند راست
معمولی کار می‌کند اما به ما ابرقدرت‌های اضافی می‌دهد.

راست ناامن به این دلیل وجود دارد که تحلیل ایستا به‌طور ذاتی محافظه‌کار است.
وقتی کامپایلر تلاش می‌کند تعیین کند آیا کد تضمین‌ها را رعایت می‌کند یا نه،
برایش بهتر است برخی برنامه‌های معتبر را رد کند تا اینکه برخی برنامه‌های
نامعتبر را بپذیرد. اگرچه کد _ممکن است_ درست باشد، اگر کامپایلر راست به اندازهٔ
کافی اطلاعات نداشته باشد تا اعتماد کند، آن را رد می‌کند. در این موارد،
می‌توانید از کد ناامن استفاده کنید تا به کامپایلر بگویید «به من اعتماد کن،
می‌دانم چه می‌کنم.» اما هشدار: استفاده از راست ناامن به مسئولیت خودتان است:
اگر از کد ناامن به‌طور نادرست استفاده کنید، ممکن است مشکلاتی به دلیل ناامنی
حافظه رخ دهد، مانند dereferencing یک pointer null.

دلیل دیگر اینکه راست یک هویت ناامن دارد این است که سخت‌افزار کامپیوتر زیرین
به‌طور ذاتی ناامن است. اگر راست به شما اجازهٔ انجام عملیات ناامن نمی‌داد،
نمی‌توانستید برخی کارها را انجام دهید. راست باید به شما اجازه دهد برنامه‌نویسی
سیستمی سطح پایین انجام دهید، مانند تعامل مستقیم با سیستم‌عامل یا حتی نوشتن
سیستم‌عامل خودتان. کار با برنامه‌نویسی سیستمی سطح پایین یکی از اهداف زبان
است. بیایید بررسی کنیم با راست ناامن چه می‌توانیم بکنیم و چگونه.

<!-- Old headings. Do not remove or links may break. -->

<a id="unsafe-superpowers"></a>

<span id="performing-unsafe-superpowers"></span>
### انجام ابرقدرت‌های ناامن

برای تغییر به راست ناامن، از کلیدواژهٔ `unsafe` استفاده کنید و سپس یک بلوک
جدید شروع کنید که کد ناامن را در خود دارد. می‌توانید پنج کار در راست ناامن
انجام دهید که در راست امن نمی‌توانید، که ما به آن‌ها _ابرقدرت‌های ناامن_
می‌گوییم. آن ابرقدرت‌ها شامل این توانایی‌ها هستند:

1. dereference کردن یک raw pointer.
1. صدا زدن یک unsafe function یا method.
1. دسترسی یا تغییر یک mutable static variable.
1. پیاده‌سازی یک unsafe trait.
1. دسترسی به fieldهای `union`ها.

مهم است بفهمید که `unsafe` borrow checker را خاموش نمی‌کند و هیچ‌یک از دیگر
بررسی‌های ایمنی راست را غیرفعال نمی‌کند: اگر در کد ناامن از یک reference
استفاده کنید، همچنان بررسی خواهد شد. کلیدواژهٔ `unsafe` فقط به شما دسترسی به
این پنج ویژگی را می‌دهد که سپس توسط کامپایلر برای ایمنی حافظه بررسی نمی‌شوند.
شما همچنان درجه‌ای از ایمنی را درون یک unsafe block خواهید داشت.

علاوه بر این، `unsafe` به این معنا نیست که کد داخل بلوک لزوماً خطرناک است یا
قطعاً مشکلات ایمنی حافظه خواهد داشت: هدف این است که شما به‌عنوان برنامه‌نویس
تضمین کنید که کد داخل یک `unsafe` block به‌طور معتبر به حافظه دسترسی پیدا
می‌کند.

انسان‌ها اشتباه‌پذیرند و اشتباه‌ها رخ خواهند داد، اما با الزام اینکه پنج
عملیات ناامن باید داخل بلوک‌هایی با انواع `unsafe` قرار گیرند، خواهید دانست
که هر خطای مربوط به ایمنی حافظه باید درون یک `unsafe` block باشد. `unsafe`
blockها را کوچک نگه دارید؛ بعداً وقتی مشکلات حافظه را بررسی می‌کنید
تشکر خواهید کرد.

برای isolate کردن کد ناامن تا حد امکان، بهترین کار این است که چنین کدی را
درون یک انتزاع امن قرار دهید و یک API امن ارائه دهید، که بعداً در همین فصل
هنگام بررسی unsafe functionها و methodها دربارهٔ آن بحث خواهیم کرد. بخش‌هایی
از کتابخانهٔ استاندارد به‌عنوان انتزاع‌های امن روی کد ناامن پیاده‌سازی شده‌اند
که حسابرسی شده‌اند. پیچیدن کد ناامن در یک انتزاع امن جلوگیری می‌کند از اینکه
استفاده‌های `unsafe` به همهٔ جاهایی که شما یا کاربرانتان ممکن است بخواهید از
قابلیت پیاده‌سازی‌شده با کد `unsafe` استفاده کنید، نشت کند، زیرا استفاده از
یک انتزاع امن، امن است.

بیایید هر یک از پنج ابرقدرت ناامن را به ترتیب بررسی کنیم. همچنین به برخی
انتزاع‌هایی که یک interface امن برای کد ناامن فراهم می‌کنند نگاه خواهیم کرد.

<span id="dereferencing-a-raw-pointer"></span>
### dereference کردن یک Raw Pointer

در فصل ۴، در بخش [«Referenceهای Dangling»][dangling-references]<!-- ignore
-->، اشاره کردیم که کامپایلر تضمین می‌کند referenceها همیشه معتبر باشند. راست
ناامن دو نوع جدید به نام _raw pointer_ دارد که شبیه referenceها هستند. مانند
referenceها، raw pointerها می‌توانند immutable یا mutable باشند و به‌صورت
`*const T` و `*mut T` نوشته می‌شوند. ستارهٔ dereference operator نیست؛ بخشی
از نام نوع است. در متن raw pointerها، _immutable_ به این معناست که pointer
پس از dereference شدن مستقیماً قابل انتساب نیست.

متفاوت از referenceها و smart pointerها، raw pointerها:

- مجازند قوانین borrowing را با داشتن هر دو pointer immutable و mutable یا
  چندین pointer mutable به یک مکان نادیده بگیرند
- تضمین نمی‌شوند که به حافظهٔ معتبر اشاره کنند
- مجازند null باشند
- هیچ پاکسازی خودکاری را پیاده‌سازی نمی‌کنند

با opt out کردن از این تضمین‌ها، می‌توانید در ازای کارایی بیشتر یا توانایی
تعامل با زبان یا سخت‌افزار دیگری که تضمین‌های راست در آن اعمال نمی‌شود، ایمنی
تضمین‌شده را کنار بگذارید.

Listing 20-1 نشان می‌دهد چگونه یک raw pointer immutable و یک raw pointer
mutable بسازیم.

<Listing number="20-1" caption="Creating raw pointers with the raw borrow operators">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-01/src/main.rs:here}}
```

</Listing>

توجه کنید که ما کلیدواژهٔ `unsafe` را در این کد نمی‌گنجانیم. می‌توانیم raw
pointerها را در کد امن بسازیم؛ فقط نمی‌توانیم خارج از یک unsafe block raw
pointerها را dereference کنیم، همان‌طور که کمی بعد خواهید دید.

ما raw pointerها را با استفاده از raw borrow operatorها ساخته‌ایم: `&raw const
num` یک raw pointer immutable از نوع `*const i32` می‌سازد و `&raw mut num`
یک raw pointer mutable از نوع `*mut i32` می‌سازد. از آنجا که آن‌ها را مستقیماً
از یک متغیر محلی ساخته‌ایم، می‌دانیم این raw pointerهای خاص معتبرند، اما
نمی‌توانیم دربارهٔ هر raw pointer فرضی چنین فرضی کنیم.

برای نشان دادن این موضوع، در ادامه raw pointerی می‌سازیم که از اعتبارش چندان
مطمئن نیستیم، با استفاده از کلیدواژهٔ `as` برای cast کردن یک مقدار به‌جای
استفاده از raw borrow operator. Listing 20-2 نشان می‌دهد چگونه یک raw pointer
به یک مکان دلخواه در حافظه بسازیم. تلاش برای استفاده از حافظهٔ دلخواه
undefined است: ممکن است داده‌ای در آن آدرس باشد یا نباشد، کامپایلر ممکن است
کد را به‌گونه‌ای optimize کند که دسترسی به حافظه‌ای وجود نداشته باشد، یا
برنامه ممکن است با segmentation fault پایان یابد. معمولاً دلیل خوبی برای نوشتن
چنین کدی وجود ندارد، به‌ویژه در مواردی که می‌توانید به‌جای آن از raw borrow
operator استفاده کنید، اما این کار ممکن است.

<Listing number="20-2" caption="Creating a raw pointer to an arbitrary memory address">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-02/src/main.rs:here}}
```

</Listing>

به یاد بیاورید که می‌توانیم raw pointerها را در کد امن بسازیم، اما نمی‌توانیم
raw pointerها را dereference کنیم و دادهٔ که به آن اشاره می‌کنند را بخوانیم.
در Listing 20-3، ما از dereference operator `*` روی یک raw pointer استفاده
می‌کنیم که به یک `unsafe` block نیاز دارد.

<Listing number="20-3" caption="Dereferencing raw pointers within an `unsafe` block">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-03/src/main.rs:here}}
```

</Listing>

ساختن یک pointer هیچ آسیبی ندارد؛ فقط وقتی تلاش می‌کنیم به مقداری که به آن
اشاره می‌کند دسترسی پیدا کنیم ممکن است با مقدار نامعتبری مواجه شویم.

همچنین توجه کنید که در Listingهای 20-1 و 20-3، ما raw pointerهای `*const i32` و
`*mut i32` ساختیم که هر دو به یک مکان حافظه اشاره می‌کنند، جایی که `num`
ذخیره شده است. اگر به‌جای آن تلاش می‌کردیم یک reference immutable و یک
reference mutable به `num` بسازیم، کد کامپایل نمی‌شد زیرا قوانین مالکیت راست
اجازه نمی‌دهند یک reference mutable هم‌زمان با هر reference immutable وجود
داشته باشد. با raw pointerها، می‌توانیم یک pointer mutable و یک pointer
immutable به یک مکان بسازیم و از طریق pointer mutable داده را تغییر دهیم، که
ممکن است یک data race ایجاد کند. مراقب باشید!

با همهٔ این خطرها، چرا هرگز از raw pointerها استفاده می‌کنید؟ یک مورد استفادهٔ
اصلی هنگام تعامل با کد C است، همان‌طور که در بخش بعد خواهید دید. مورد دیگر
زمانی است که انتزاع‌های امنی می‌سازید که borrow checker آن‌ها را درک نمی‌کند.
ما unsafe functionها را معرفی می‌کنیم و سپس به یک مثال از یک انتزاع امن که
از کد ناامن استفاده می‌کند نگاه می‌کنیم.

<span id="calling-an-unsafe-function-or-method"></span>
### صدا زدن یک Unsafe Function یا Method

دومین نوع عملیاتی که می‌توانید در یک unsafe block انجام دهید صدا زدن unsafe
functionها است. Unsafe functionها و methodها دقیقاً مانند functionها و methodهای
معمولی به نظر می‌رسند، اما یک `unsafe` اضافی قبل از بقیهٔ تعریف دارند.
کلیدواژهٔ `unsafe` در این متن نشان می‌دهد function الزاماتی دارد که هنگام صدا
زدن این function باید رعایت کنیم، زیرا راست نمی‌تواند تضمین کند که ما این
الزامات را برآورده کرده‌ایم. با صدا زدن یک unsafe function درون یک `unsafe`
block، می‌گوییم که مستندات این function را خوانده‌ایم و مسئولیت رعایت قرارداد
function را بر عهده می‌گیریم.

در اینجا یک unsafe function به نام `dangerous` است که هیچ کاری در بدنهٔ خود
انجام نمی‌دهد:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-01-unsafe-fn/src/main.rs:here}}
```

باید function `dangerous` را درون یک `unsafe` block جداگانه صدا بزنیم. اگر
تلاش کنیم `dangerous` را بدون `unsafe` block صدا بزنیم، خطایی دریافت خواهیم
کرد:

```console
{{#include ../listings/ch20-advanced-features/output-only-01-missing-unsafe/output.txt}}
```

با `unsafe` block، به راست اعلام می‌کنیم که مستندات function را خوانده‌ایم،
می‌فهمیم چگونه به‌طور صحیح از آن استفاده کنیم و تأیید کرده‌ایم که قرارداد
function را برآورده می‌کنیم.

برای انجام عملیات ناامن در بدنهٔ یک `unsafe` function، همچنان به یک `unsafe`
block نیاز دارید، دقیقاً مانند یک function معمولی، و کامپایلر به شما هشدار
می‌دهد اگر فراموش کنید. این کمک می‌کند `unsafe` blockها را تا حد امکان کوچک
نگه داریم، زیرا ممکن است عملیات ناامن در کل بدنهٔ function مورد نیاز
نباشد.

<span id="creating-a-safe-abstraction-over-unsafe-code"></span>
#### ساختن یک انتزاع امن روی کد ناامن

فقط به این دلیل که یک function حاوی کد ناامن است، لزوماً نیاز نیست کل
function را به‌عنوان unsafe علامت بزنیم. در واقع، پیچیدن کد ناامن در یک safe
function یک انتزاع رایج است. به‌عنوان مثال، بیایید function `split_at_mut`
از کتابخانهٔ استاندارد را مطالعه کنیم که به کمی کد ناامن نیاز دارد. ما بررسی
می‌کنیم چگونه ممکن است آن را پیاده‌سازی کنیم. این method امن روی mutable
sliceها تعریف شده است: یک slice را می‌گیرد و آن را با split کردن slice در
index داده‌شده به‌عنوان آرگومان به دو بخش تقسیم می‌کند. Listing 20-4 نشان
می‌دهد چگونه از `split_at_mut` استفاده کنیم.

<Listing number="20-4" caption="Using the safe `split_at_mut` function">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-04/src/main.rs:here}}
```

</Listing>

نمی‌توانیم این function را فقط با استفاده از راست امن پیاده‌سازی کنیم. یک
تلاش ممکن است مانند Listing 20-5 باشد، که کامپایل نمی‌شود. برای سادگی، ما
`split_at_mut` را به‌عنوان یک function به‌جای یک method پیاده‌سازی می‌کنیم
و فقط برای sliceهای مقادیر `i32` به‌جای یک نوع generic `T`.

<Listing number="20-5" caption="An attempted implementation of `split_at_mut` using only safe Rust">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-05/src/main.rs:here}}
```

</Listing>

این function ابتدا طول کل slice را به دست می‌آورد. سپس، assert می‌کند که
index داده‌شده به‌عنوان پارامتر درون slice است با بررسی اینکه آیا آن کوچکتر
یا مساوی طول است. این assertion به این معناست که اگر indexی بزرگتر از طول برای
split کردن slice ارسال کنیم، function قبل از تلاش برای استفاده از آن index
panic خواهد کرد.

سپس، دو mutable slice را در یک tuple برمی‌گردانیم: یکی از ابتدای slice اصلی
تا index `mid` و دیگری از `mid` تا انتهای slice.

وقتی تلاش کنیم کد در Listing 20-5 را کامپایل کنیم، خطایی دریافت خواهیم کرد:

```console
{{#include ../listings/ch20-advanced-features/listing-20-05/output.txt}}
```

borrow checker راست نمی‌تواند بفهمد که ما بخش‌های مختلف slice را قرض می‌گیریم؛
فقط می‌داند که دوبار از یک slice قرض می‌گیریم. قرض گرفتن بخش‌های مختلف یک
slice اساساً اشکالی ندارد زیرا دو slice overlap ندارند، اما راست آنقدر باهوش
نیست که این را بداند. وقتی می‌دانیم کد درست است اما راست نمی‌داند، وقت آن
است که به کد ناامن روی بیاوریم.

Listing 20-6 نشان می‌دهد چگونه از یک `unsafe` block، یک raw pointer و برخی
صدا زدن‌های unsafe function برای اینکه پیاده‌سازی `split_at_mut` کار کند
استفاده کنیم.

<Listing number="20-6" caption="Using unsafe code in the implementation of the `split_at_mut` function">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-06/src/main.rs:here}}
```

</Listing>

به یاد بیاورید از بخش [«نوع Slice»][the-slice-type]<!-- ignore --> در فصل ۴ که
یک slice یک pointer به برخی داده‌ها و طول slice است. ما از method `len` برای
به دست آوردن طول یک slice و از method `as_mut_ptr` برای دسترسی به raw pointer
یک slice استفاده می‌کنیم. در اینجا، از آنجا که یک mutable slice به مقادیر
`i32` داریم، `as_mut_ptr` یک raw pointer از نوع `*mut i32` برمی‌گرداند که آن
را در متغیر `ptr` ذخیره کرده‌ایم.

ما assertion را نگه می‌داریم که index `mid` درون slice است. سپس به کد ناامن
می‌رسیم: function `slice::from_raw_parts_mut` یک raw pointer و یک طول می‌گیرد
و یک slice می‌سازد. ما از این function برای ساختن یک slice استفاده می‌کنیم
که از `ptr` شروع می‌شود و `mid` عنصر طول دارد. سپس، method `add` را روی `ptr`
با `mid` به‌عنوان آرگومان صدا می‌زنیم تا یک raw pointer بگیریم که از `mid`
شروع می‌شود و با استفاده از آن pointer و تعداد باقی‌ماندهٔ عناصر بعد از `mid`
به‌عنوان طول، یک slice می‌سازیم.

function `slice::from_raw_parts_mut` ناامن است زیرا یک raw pointer می‌گیرد و
باید به این اعتماد کند که این pointer معتبر است. method `add` روی raw
pointerها نیز ناامن است زیرا باید به این اعتماد کند که مکان offset نیز یک
pointer معتبر است. بنابراین، مجبور بودیم یک `unsafe` block دور صدا زدن‌هایمان
به `slice::from_raw_parts_mut` و `add` قرار دهیم تا بتوانیم آن‌ها را صدا
بزنیم. با نگاه کردن به کد و با اضافه کردن assertion که `mid` باید کوچکتر یا
مساوی `len` باشد، می‌توانیم بگوییم همهٔ raw pointerهای استفاده‌شده درون
`unsafe` block، pointerهای معتبری به داده‌های درون slice خواهند بود. این یک
استفادهٔ قابل قبول و مناسب از `unsafe` است.

توجه کنید که نیازی نیست function حاصل `split_at_mut` را به‌عنوان `unsafe`
علامت بزنیم و می‌توانیم این function را از راست امن صدا بزنیم. ما یک انتزاع
امن برای کد ناامن با یک پیاده‌سازی function ساخته‌ایم که از کد `unsafe` به
شکلی امن استفاده می‌کند، زیرا فقط pointerهای معتبر از داده‌ای که این function
به آن دسترسی دارد می‌سازد.

در مقابل، استفاده از `slice::from_raw_parts_mut` در Listing 20-7 احتمالاً
هنگام استفاده از slice crash خواهد کرد. این کد یک مکان حافظهٔ دلخواه می‌گیرد
و یک slice با 10,000 عنصر می‌سازد.

<Listing number="20-7" caption="Creating a slice from an arbitrary memory location">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-07/src/main.rs:here}}
```

</Listing>

ما مالک حافظهٔ در این مکان دلخواه نیستیم و هیچ تضمینی وجود ندارد که sliceی
که این کد می‌سازد حاوی مقادیر معتبر `i32` باشد. تلاش برای استفاده از `values`
گویی که یک slice معتبر است به undefined behavior می‌انجامد.

<span id="using-extern-functions-to-call-external-code"></span>
#### استفاده از functionهای `extern` برای صدا زدن کد خارجی

گاهی کد راست شما ممکن است نیاز داشته باشد با کدی که به زبان دیگر نوشته شده
تعامل کند. برای این کار، راست کلیدواژهٔ `extern` را دارد که تسهیل‌کنندهٔ
ایجاد و استفاده از یک _Foreign Function Interface (FFI)_ است، که راهی برای یک
زبان برنامه‌نویسی است تا functionها را تعریف کند و یک زبان برنامه‌نویسی
دیگر (foreign) را قادر سازد آن functionها را صدا بزند.

Listing 20-8 نشان می‌دهد چگونه یک integration با function `abs` از کتابخانهٔ
استاندارد C تنظیم کنیم. Functionهای اعلان‌شده درون `extern` blockها به‌طور
کلی ناامن هستند برای صدا زدن از کد راست، بنابراین `extern` blockها نیز باید
به‌عنوان `unsafe` علامت‌گذاری شوند. دلیل این است که زبان‌های دیگر قوانین و
تضمین‌های راست را اعمال نمی‌کنند و راست نمی‌تواند آن‌ها را بررسی کند، بنابراین
مسئولیت بر عهدهٔ برنامه‌نویس است که ایمنی را تضمین کند.

<Listing number="20-8" file-name="src/main.rs" caption="Declaring and calling an `extern` function defined in another language">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-08/src/main.rs}}
```

</Listing>

درون `unsafe extern "C"` block، ما نام‌ها و signatureهای functionهای خارجی از
زبان دیگری که می‌خواهیم صدا بزنیم را فهرست می‌کنیم. بخش `"C"` تعیین می‌کند
کدام _application binary interface (ABI)_ را function خارجی استفاده می‌کند:
ABI تعریف می‌کند چگونه function را در سطح assembly صدا بزنیم. ABI `"C"` رایج‌ترین
است و از ABI زبان برنامه‌نویسی C پیروی می‌کند. اطلاعات دربارهٔ همهٔ ABIهایی
که راست پشتیبانی می‌کند در [the Rust Reference][ABI] موجود است.

هر item اعلان‌شده درون یک `unsafe extern` block به‌طور ضمنی unsafe است. با این
حال، برخی functionهای FFI *امن* برای صدا زدن هستند. برای مثال، function `abs`
از کتابخانهٔ استاندارد C هیچ ملاحظهٔ ایمنی حافظه‌ای ندارد و می‌دانیم می‌توان
آن را با هر `i32` صدا زد. در مواردی مانند این، می‌توانیم از کلیدواژهٔ `safe`
استفاده کنیم تا بگوییم این function خاص حتی با اینکه در یک `unsafe extern`
block است، امن برای صدا زدن است. پس از انجام این تغییر، صدا زدن آن دیگر به
یک `unsafe` block نیاز ندارد، همان‌طور که Listing 20-9 نشان می‌دهد.

<Listing number="20-9" file-name="src/main.rs" caption="Explicitly marking a function as `safe` within an `unsafe extern` block and calling it safely">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-09/src/main.rs}}
```

</Listing>

علامت‌گذاری یک function به‌عنوان `safe` به‌طور ذاتی آن را امن نمی‌کند!
در عوض، مانند یک قول است که شما به راست می‌دهید که امن است. همچنان مسئولیت
شماست که مطمئن شوید آن قول حفظ می‌شود!

<span id="calling-rust-functions-from-other-languages"></span>
#### صدا زدن functionهای راست از زبان‌های دیگر

همچنین می‌توانیم از `extern` برای ایجاد یک interface استفاده کنیم که به
زبان‌های دیگر اجازه دهد functionهای راست را صدا بزنند. به‌جای ایجاد یک
`extern` block کامل، کلیدواژهٔ `extern` و ABI برای استفاده را دقیقاً قبل از
کلیدواژهٔ `fn` برای function مربوطه اضافه می‌کنیم. همچنین باید یک annotation
`#[unsafe(no_mangle)]` اضافه کنیم تا به کامپایلر راست بگوییم نام این function
را mangle نکند. _Mangling_ وقتی است که کامپایلر نامی را که به یک function
داده‌ایم به نام دیگری تغییر می‌دهد که حاوی اطلاعات بیشتری برای دیگر بخش‌های
فرآیند کامپایل برای مصرف است اما کمتر برای انسان خوانا است. هر کامپایلر زبان
برنامه‌نویسی اندکی نام‌ها را متفاوت mangle می‌کند، بنابراین برای اینکه یک
function راست توسط زبان‌های دیگر قابل نام‌گذاری باشد، باید name mangling
کامپایلر راست را غیرفعال کنیم. این کار unsafe است زیرا ممکن است بدون mangling
داخلی، name collisionها در بین کتابخانه‌ها رخ دهد، بنابراین مسئولیت ما است که
مطمئن شویم نامی که انتخاب می‌کنیم بدون mangle کردن امن برای export است.

در مثال زیر، function `call_from_c` را پس از کامپایل به یک shared library و
link کردن از C، از کد C قابل دسترس می‌کنیم:

```
#[unsafe(no_mangle)]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```

این استفاده از `extern` فقط در attribute به `unsafe` نیاز دارد، نه در `extern`
block.

<span id="accessing-or-modifying-a-mutable-static-variable"></span>
### دسترسی یا تغییر یک Mutable Static Variable

در این کتاب، تاکنون دربارهٔ متغیرهای سراسری صحبت نکرده‌ایم، که راست از آن‌ها
پشتیبانی می‌کند اما می‌توانند با قوانین مالکیت راست مشکل‌ساز باشند. اگر دو
thread به یک mutable global variable یکسان دسترسی داشته باشند، ممکن است یک
data race ایجاد شود.

در راست، متغیرهای سراسری _static_ نامیده می‌شوند. Listing 20-10 یک مثال از
اعلان و استفاده از یک static variable با یک string slice به‌عنوان مقدار را
نشان می‌دهد.

<Listing number="20-10" file-name="src/main.rs" caption="Defining and using an immutable static variable">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-10/src/main.rs}}
```

</Listing>

Static variableها شبیه ثابت‌ها هستند، که در بخش [«اعلان ثابت‌ها»][constants]<!--
ignore --> در فصل ۳ دربارهٔ آن‌ها بحث کردیم. نام static variableها به‌طور
قراردادی در `SCREAMING_SNAKE_CASE` است. Static variableها فقط می‌توانند
referenceهایی با lifetime `'static` را ذخیره کنند، که به این معناست کامپایلر
راست می‌تواند lifetime را بفهمد و ما مجبور نیستیم آن را به‌طور صریح annotate
کنیم. دسترسی به یک immutable static variable امن است.

یک تفاوت ظریف بین ثابت‌ها و immutable static variableها این است که مقادیر در
یک static variable یک آدرس ثابت در حافظه دارند. استفاده از مقدار همیشه به
همان داده دسترسی خواهد داشت. ثابت‌ها، از سوی دیگر، مجازند هر بار که استفاده
می‌شوند داده‌شان را duplicate کنند. تفاوت دیگر این است که static variableها
می‌توانند mutable باشند. دسترسی و تغییر mutable static variableها _ناامن_ است.
Listing 20-11 نشان می‌دهد چگونه یک mutable static variable به نام `COUNTER`
را اعلان، دسترسی و تغییر دهیم.

<Listing number="20-11" file-name="src/main.rs" caption="Reading from or writing to a mutable static variable is unsafe.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-11/src/main.rs}}
```

</Listing>

مانند متغیرهای معمولی، mutability را با استفاده از کلیدواژهٔ `mut` مشخص
می‌کنیم. هر کدی که از `COUNTER` می‌خواند یا به آن می‌نویسد باید درون یک
`unsafe` block باشد. کد در Listing 20-11 کامپایل می‌شود و `COUNTER: 3` را
چاپ می‌کند همان‌طور که انتظار داریم زیرا single-threaded است. دسترسی چندین
thread به `COUNTER` احتمالاً به data race منجر می‌شود، بنابراین undefined
behavior است. بنابراین، باید کل function را به‌عنوان `unsafe` علامت بزنیم و
محدودیت ایمنی را مستند کنیم تا هر کسی که function را صدا می‌زند بداند چه
کارهایی را مجاز است به‌طور امن انجام دهد و چه کارهایی را نه.

هرگاه یک unsafe function می‌نویسیم، این یک idiom است که یک کامنت با شروع
`SAFETY` بنویسیم و توضیح دهیم caller برای صدا زدن امن function باید چه کار
کند. همچنین، هرگاه یک عملیات ناامن انجام می‌دهیم، این یک idiom است که یک
کامنت با شروع `SAFETY` بنویسیم تا توضیح دهیم چگونه قوانین ایمنی رعایت شده‌اند.

علاوه بر این، کامپایلر به‌طور پیش‌فرض هر تلاش برای ایجاد reference به یک
mutable static variable را از طریق یک compiler lint رد می‌کند. باید یا به‌طور
صریح از محافظت‌های آن lint با اضافه کردن annotation `#[allow(static_mut_refs)]`
opt out کنید یا به mutable static variable از طریق یک raw pointer که با یکی
از raw borrow operatorها ساخته شده دسترسی پیدا کنید. این شامل مواردی است که
reference به‌طور نامرئی ایجاد می‌شود، مانند وقتی در `println!` در این کد listing
استفاده می‌شود. الزام اینکه referenceها به static mutable variableها از طریق
raw pointerها ساخته شوند کمک می‌کند الزامات ایمنی برای استفاده از آن‌ها
واضح‌تر شود.

با دادهٔ mutable که به‌طور سراسری قابل دسترس است، تضمین اینکه هیچ data raceی
وجود ندارد دشوار است، به همین دلیل راست mutable static variableها را ناامن
می‌داند. در جایی که ممکن است، ترجیح داده می‌شود از تکنیک‌های همزمانی و
smart pointerهای thread-safe که در فصل ۱۶ بحث کردیم استفاده کنیم تا کامپایلر
بررسی کند که دسترسی به داده از threadهای مختلف به‌طور امن انجام می‌شود.

<span id="implementing-an-unsafe-trait"></span>
### پیاده‌سازی یک Unsafe Trait

می‌توانیم از `unsafe` برای پیاده‌سازی یک unsafe trait استفاده کنیم. یک trait
ناامن است وقتی حداقل یکی از methodهایش invariantی دارد که کامپایلر نمی‌تواند
تأیید کند. ما اعلام می‌کنیم که یک trait `unsafe` است با اضافه کردن کلیدواژهٔ
`unsafe` قبل از `trait` و پیاده‌سازی trait را نیز به‌عنوان `unsafe` علامت
می‌زنیم، همان‌طور که Listing 20-12 نشان می‌دهد.

<Listing number="20-12" caption="Defining and implementing an unsafe trait">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-12/src/main.rs:here}}
```

</Listing>

با استفاده از `unsafe impl`، قول می‌دهیم که invariantهایی را که کامپایلر
نمی‌تواند تأیید کند، رعایت خواهیم کرد.

به‌عنوان مثال، به یاد بیاورید traitهای marker `Send` و `Sync` را که در بخش
[«همزمانی گسترش‌پذیر با `Send` و `Sync`»][send-and-sync]<!-- ignore --> در
فصل ۱۶ بحث کردیم: کامپایلر این traitها را به‌طور خودکار پیاده‌سازی می‌کند
اگر typeهای ما کاملاً از typeهای دیگری تشکیل شده باشند که `Send` و `Sync` را
پیاده‌سازی می‌کنند. اگر typeی پیاده‌سازی کنیم که حاوی typeی است که `Send`
یا `Sync` را پیاده‌سازی نمی‌کند، مانند raw pointerها، و بخواهیم آن type را
به‌عنوان `Send` یا `Sync` علامت بزنیم، باید از `unsafe` استفاده کنیم. راست
نمی‌تواند تأیید کند که type ما تضمین‌های ارسال امن بین threadها یا دسترسی از
چندین thread را رعایت می‌کند؛ بنابراین باید این بررسی‌ها را به‌طور دستی
انجام دهیم و با `unsafe` آن را نشان دهیم.

<span id="accessing-fields-of-a-union"></span>
### دسترسی به Fieldهای یک Union

آخرین کاری که فقط با `unsafe` کار می‌کند دسترسی به fieldهای یک union است.
یک *union* شبیه یک `struct` است، اما فقط یک field اعلان‌شده در یک instance
خاص در یک زمان استفاده می‌شود. Unionها عمدتاً برای تعامل با unionها در کد C
استفاده می‌شوند. دسترسی به fieldهای union ناامن است زیرا راست نمی‌تواند نوع
داده‌ای که در حال حاضر در instance union ذخیره شده است را تضمین کند. می‌توانید
اطلاعات بیشتر دربارهٔ unionها را در [the Rust Reference][unions] بیاموزید.

<span id="using-miri-to-check-unsafe-code"></span>
### استفاده از Miri برای بررسی کد ناامن

وقتی کد ناامن می‌نویسید، ممکن است بخواهید بررسی کنید که آنچه نوشته‌اید
واقعاً امن و صحیح است. یکی از بهترین راه‌ها برای این کار استفاده از Miri است،
یک ابزار رسمی راست برای شناسایی undefined behavior. در حالی که borrow checker
یک ابزار _ایستا_ است که در زمان کامپایل کار می‌کند، Miri یک ابزار _پویا_ است
که در زمان اجرا کار می‌کند. کد شما را با اجرای برنامهٔ شما، یا مجموعهٔ testهای
شما، بررسی می‌کند و زمانی که قوانینی را که دربارهٔ چگونگی کارکرد راست می‌داند
نقض می‌کنید شناسایی می‌کند.

استفاده از Miri نیاز به یک build nightly راست دارد (که در [پیوست G: چگونه
راست ساخته می‌شود و «راست Nightly»][nightly]<!-- ignore --> بیشتر دربارهٔ آن
صحبت می‌کنیم). می‌توانید هر دو نسخهٔ nightly راست و ابزار Miri را با تایپ
`rustup +nightly component add miri` نصب کنید. این تغییری در نسخهٔ راستی که
پروژهٔ شما استفاده می‌کند ایجاد نمی‌کند؛ فقط ابزار را به سیستم شما اضافه
می‌کند تا وقتی بخواهید بتوانید از آن استفاده کنید. می‌توانید Miri را روی یک
پروژه با تایپ `cargo +nightly miri run` یا `cargo +nightly miri test` اجرا
کنید.

برای مثالی از اینکه این چقدر مفید می‌تواند باشد، در نظر بگیرید وقتی آن را
روی Listing 20-7 اجرا می‌کنیم چه رخ می‌دهد.

```console
{{#include ../listings/ch20-advanced-features/listing-20-07/output.txt}}
```

Miri به‌درستی به ما هشدار می‌دهد که ما در حال cast کردن یک integer به یک
pointer هستیم، که ممکن است مشکل باشد، اما Miri نمی‌تواند تعیین کند آیا
مشکلی وجود دارد یا نه زیرا نمی‌داند pointer چگونه منشأ گرفته است. سپس، Miri
خطایی برمی‌گرداند که Listing 20-7 undefined behavior دارد زیرا ما یک dangling
pointer داریم. به لطف Miri، اکنون می‌دانیم که خطر undefined behavior وجود
دارد و می‌توانیم دربارهٔ اینکه چگونه کد را امن کنیم فکر کنیم. در برخی موارد،
Miri حتی می‌تواند توصیه‌هایی دربارهٔ چگونه رفع خطاها بدهد.

Miri همهٔ چیزهایی را که ممکن است هنگام نوشتن کد ناامن اشتباه کنید تشخیص
نمی‌دهد. Miri یک ابزار تحلیل پویا است، بنابراین فقط مشکلات کدی را که واقعاً
اجرا می‌شود تشخیص می‌دهد. این به این معناست که باید آن را در کنار تکنیک‌های
خوب testing برای افزایش اعتماد به کد ناامنی که نوشته‌اید استفاده کنید. Miri
همچنین همهٔ راه‌های ممکن که کد شما می‌تواند unsound باشد را پوشش نمی‌دهد.

به شکل دیگر: اگر Miri *مشکلی* تشخیص دهد، می‌دانید که یک bug وجود دارد، اما
فقط به این دلیل که Miri *bugی* تشخیص نمی‌دهد به این معنا نیست که مشکلی
وجود ندارد. با این حال، می‌تواند بسیاری از موارد را تشخیص دهد. سعی کنید آن
را روی دیگر مثال‌های کد ناامن در این فصل اجرا کنید و ببینید چه می‌گوید!

می‌توانید اطلاعات بیشتر دربارهٔ Miri را در [مخزن GitHub آن][miri] بیاموزید.

<!-- Old headings. Do not remove or links may break. -->

<a id="when-to-use-unsafe-code"></a>

<span id="using-unsafe-code-correctly"></span>
### استفادهٔ صحیح از کد ناامن

استفاده از `unsafe` برای استفاده از یکی از پنج ابرقدرتی که بحث کردیم اشتباه
یا حتی مذموم نیست، اما درست کردن کد `unsafe` به دلیل اینکه کامپایلر نمی‌تواند
ایمنی حافظه را تضمین کند، پیچیده‌تر است. وقتی دلیلی برای استفاده از کد
`unsafe` دارید، می‌توانید این کار را بکنید و داشتن annotation صریح `unsafe`
پیدا کردن منبع مشکلات هنگام وقوع آن‌ها را آسان‌تر می‌کند. هرگاه کد ناامن
می‌نویسید، می‌توانید از Miri استفاده کنید تا اعتماد بیشتری داشته باشید که
کدی که نوشته‌اید قوانین راست را رعایت می‌کند.

برای کاوش بسیار عمیق‌تر دربارهٔ چگونگی کار مؤثر با راست ناامن، راهنمای رسمی
راست برای `unsafe`، [The Rustonomicon][nomicon]، را بخوانید.

[dangling-references]: ch04-02-references-and-borrowing.html#dangling-references
[ABI]: ../reference/items/external-blocks.html#abi
[constants]: ch03-01-variables-and-mutability.html#declaring-constants
[send-and-sync]: ch16-04-extensible-concurrency-sync-and-send.html
[the-slice-type]: ch04-03-slices.html#the-slice-type
[unions]: ../reference/items/unions.html
[miri]: https://github.com/rust-lang/miri
[editions]: appendix-05-editions.html
[nightly]: appendix-07-nightly-rust.html
[nomicon]: https://doc.rust-lang.org/nomicon/
