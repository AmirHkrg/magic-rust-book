<!-- Old headings. Do not remove or links may break. -->

<a id="concurrency-with-async"></a>

<span id="applying-concurrency-with-async"></span>
## اعمال همزمانی با async

در این بخش، async را به برخی از همان چالش‌های همزمانی که در فصل ۱۶ با threadها حل کردیم اعمال می‌کنیم. از آنجا که بسیاری از ایده‌های کلیدی را آنجا بحث کردیم، در این بخش روی تفاوت‌های threadها و futureها تمرکز می‌کنیم.

در بسیاری از موارد، APIهای کار با همزمانی با استفاده از async بسیار شبیه به APIهای استفاده از threadها هستند. در موارد دیگر، کاملاً متفاوت می‌شوند. حتی وقتی APIها بین threadها و async _شبیه به نظر می‌رسند_، اغلب رفتار متفاوتی دارند—و تقریباً همیشه ویژگی‌های عملکردی متفاوتی دارند.

<!-- Old headings. Do not remove or links may break. -->

<a id="counting"></a>

<span id="creating-a-new-task-with-spawn_task"></span>
### ایجاد یک task جدید با `spawn_task`

اولین عملیاتی که در بخش [«ایجاد یک نخ جدید با `spawn`»][thread-spawn]<!-- ignore --> در فصل ۱۶ بررسی کردیم، شمارش رو به بالا روی دو thread جداگانه بود. بیایید همین کار را با async انجام دهیم. crate `trpl` تابعی به نام `spawn_task` فراهم می‌کند که بسیار شبیه API `thread::spawn` است، و تابعی به نام `sleep` که نسخهٔ async API `thread::sleep` است. می‌توانیم این‌ها را با هم برای پیاده‌سازی مثال شمارش استفاده کنیم، همان‌طور که در Listing 17-6 نشان داده شده است.

<Listing number="17-6" caption="ایجاد یک task جدید برای چاپ یک چیز در حالی که task اصلی چیز دیگری چاپ می‌کند" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-06/src/main.rs:all}}
```

</Listing>

به‌عنوان نقطهٔ شروع، تابع `main` خود را با `trpl::block_on` تنظیم می‌کنیم تا تابع سطح بالای ما بتواند async باشد.

> توجه: از این نقطه به بعد در فصل، هر مثال شامل همین کد پوششی با `trpl::block_on` در `main` خواهد بود، پس ما اغلب آن را درست مانند `main` حذف می‌کنیم. به یاد داشته باشید آن را در کد خود بگنجانید!

سپس دو حلقه درون آن block می‌نویسیم، که هر کدام حاوی یک فراخوانی `trpl::sleep` هستند که پیش از فرستادن پیام بعدی نیم ثانیه (۵۰۰ میلی‌ثانیه) منتظر می‌ماند. یک حلقه را در بدنهٔ یک `trpl::spawn_task` قرار می‌دهیم و دیگری را در یک حلقهٔ `for` سطح بالا. همچنین یک `await` پس از فراخوانی‌های `sleep` اضافه می‌کنیم.

این کد مشابه پیاده‌سازی مبتنی بر thread رفتار می‌کند—از جمله این واقعیت که ممکن است هنگام اجرای آن پیام‌ها را به ترتیب متفاوتی در ترمینال خود ببینید:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
```

این نسخه به محض اینکه حلقهٔ `for` در بدنهٔ block async اصلی تمام شود متوقف می‌شود، زیرا taskی که توسط `spawn_task` spawn شده وقتی تابع `main` پایان می‌یابد خاموش می‌شود. اگر می‌خواهید تا پایان کامل task اجرا شود، باید از یک join handle برای انتظار تکمیل اولین task استفاده کنید. با threadها، از متد `join` برای «block» کردن تا پایان یافتن thread استفاده کردیم. در Listing 17-7 می‌توانیم همین کار را با `await` انجام دهیم، زیرا خود handle task یک future است. نوع `Output` آن یک `Result` است، پس پس از await کردن آن هم unwrap می‌کنیم.

<Listing number="17-7" caption="استفاده از `await` با یک join handle برای اجرای یک task تا تکمیل" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-07/src/main.rs:handle}}
```

</Listing>

این نسخهٔ به‌روزشده تا پایان یافتن _هر دو_ حلقه اجرا می‌شود:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

تا اینجا، به نظر می‌رسد async و threadها نتایج مشابهی به ما می‌دهند، فقط با نحو متفاوت: استفاده از `await` به‌جای فراخوانی `join` روی join handle، و await کردن فراخوانی‌های `sleep`.

تفاوت بزرگ‌تر این است که برای انجام این کار نیازی به spawn کردن یک thread دیگر سیستم‌عامل نداشتیم. در واقع، اینجا حتی نیازی به spawn کردن یک task هم نداریم. از آنجا که async blockها به futureهای anonymous کامپایل می‌شوند، می‌توانیم هر حلقه را در یک async block قرار دهیم و runtime را واداریم هر دو را با استفاده از تابع `trpl::join` تا تکمیل اجرا کند.

در بخش [«انتظار برای پایان تمام نخ‌ها»][join-handles]<!-- ignore --> در فصل ۱۶، نشان دادیم چگونه از متد `join` روی نوع `JoinHandle` که هنگام فراخوانی `std::thread::spawn` برگردانده می‌شود استفاده کنیم. تابع `trpl::join` مشابه است، اما برای futureها. وقتی دو future به آن می‌دهید، یک future جدید واحد تولید می‌کند که خروجی‌اش یک tuple حاوی خروجی هر futureای است که پاس داده‌اید، وقتی _هر دو_ تکمیل شوند. بنابراین، در Listing 17-8، از `trpl::join` برای انتظار تکمیل هر دو `fut1` و `fut2` استفاده می‌کنیم. ما `fut1` و `fut2` را await _نمی‌کنیم_، بلکه future جدید تولیدشده توسط `trpl::join` را await می‌کنیم. خروجی را نادیده می‌گیریم، زیرا فقط یک tuple حاوی دو مقدار unit است.

<Listing number="17-8" caption="استفاده از `trpl::join` برای await کردن دو future anonymous" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-08/src/main.rs:join}}
```

</Listing>

وقتی این را اجرا می‌کنیم، می‌بینیم هر دو future تا تکمیل اجرا می‌شوند:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the first task!
hi number 1 from the second task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

اکنون، هر بار ترتیب دقیقاً یکسانی را خواهید دید، که بسیار متفاوت از آن چیزی است که با threadها و با `trpl::spawn_task` در Listing 17-7 دیدیم. این به این دلیل است که تابع `trpl::join` _منصفانه_ (fair) است، یعنی هر future را به‌طور مساوی و به نوبت بررسی می‌کند، و هرگز اجازه نمی‌دهد یکی وقتی دیگری آماده است پیش بیفتد. با threadها، سیستم‌عامل تصمیم می‌گیرد کدام thread را بررسی کند و به آن چقدر اجازهٔ اجرا بدهد. با async راست، runtime تصمیم می‌گیرد کدام task را بررسی کند. (در عمل، جزئیات پیچیده می‌شوند زیرا یک async runtime ممکن است در زیر پوشش از threadهای سیستم‌عامل به‌عنوان بخشی از نحوهٔ مدیریت همزمانی استفاده کند، پس تضمین منصفانگی می‌تواند کار بیشتری برای runtime باشد—اما همچنان ممکن است!) Runtimeها مجبور نیستند برای هر عملیاتی منصفانگی را تضمین کنند، و اغلب APIهای متفاوتی فراهم می‌کنند تا بتوانید انتخاب کنید آیا منصفانگی می‌خواهید یا نه.

برخی از این تغییرات روی await کردن futureها را امتحان کنید و ببینید چه می‌کنند:

- async block را از اطراف یکی یا هر دو حلقه بردارید.
- هر async block را بلافاصله پس از تعریف await کنید.
- فقط حلقهٔ اول را در یک async block بپیچید، و future حاصل را پس از بدنهٔ حلقهٔ دوم await کنید.

برای چالشی اضافی، ببینید می‌توانید پیش از اجرای کد خروجی هر مورد را _پیش‌بینی_ کنید!

<!-- Old headings. Do not remove or links may break. -->

<a id="message-passing"></a>
<a id="counting-up-on-two-tasks-using-message-passing"></a>

<span id="sending-data-between-two-tasks-using-message-passing"></span>
### ارسال داده بین دو task با استفاده از ارسال پیام

اشتراک‌گذاری داده بین futureها نیز آشنا خواهد بود: دوباره از ارسال پیام استفاده می‌کنیم، اما این بار با نسخه‌های async نوع‌ها و توابع. مسیر کمی متفاوتی از آنچه در بخش [«انتقال داده بین threadها با ارسال پیام»][message-passing-threads]<!-- ignore --> در فصل ۱۶ طی کردیم خواهیم پیمود تا برخی تفاوت‌های کلیدی بین همزمانی مبتنی بر thread و مبتنی بر future را نشان دهیم. در Listing 17-9، با تنها یک async block شروع می‌کنیم—_نه_ spawn کردن یک task جداگانه، همان‌طور که یک thread جداگانه spawn کردیم.

<Listing number="17-9" caption="ساخت یک channel async و اختصاص دو نیمهٔ آن به `tx` و `rx`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-09/src/main.rs:channel}}
```

</Listing>

در اینجا از `trpl::channel` استفاده می‌کنیم، نسخهٔ async API channel چندتولیدکننده، تک‌مصرف‌کننده‌ای که در فصل ۱۶ با threadها استفاده کردیم. نسخهٔ async API تنها کمی با نسخهٔ مبتنی بر thread متفاوت است: از یک receiver `rx` mutable به‌جای immutable استفاده می‌کند، و متد `recv` آن یک future تولید می‌کند که باید await کنیم، به‌جای تولید مستقیم مقدار. اکنون می‌توانیم پیام‌ها را از sender به receiver بفرستیم. توجه کنید نیازی نیست یک thread جداگانه یا حتی یک task spawn کنیم؛ تنها باید فراخوانی `rx.recv` را await کنیم.

متد `Receiver::recv` همزمان در `std::mpsc::channel` block می‌کند تا وقتی پیامی دریافت کند. متد `trpl::Receiver::recv` این کار را نمی‌کند، زیرا async است. به‌جای block کردن، کنترل را به runtime برمی‌گرداند تا وقتی یا پیامی دریافت شود یا سمت send channel بسته شود. در مقابل، فراخوانی `send` را await نمی‌کنیم، زیرا block نمی‌کند. نیازی هم ندارد، زیرا channelای که به آن می‌فرستیم unbounded است.

> توجه: از آنجا که همهٔ این کد async در یک async block در فراخوانی `trpl::block_on` اجرا می‌شود، همه‌چیز درون آن می‌تواند از block شدن اجتناب کند. با این حال، کد _خارج_ از آن روی بازگشت `block_on` block می‌شود. همین نکتهٔ اصلی تابع `trpl::block_on` است: به شما اجازه می‌دهد _انتخاب_ کنید کجا روی مجموعه‌ای از کد async block شوید، و بنابراین کجا بین sync و async code جابه‌جا شوید.

دو نکته دربارهٔ این مثال توجه کنید. اول، پیام بلافاصله می‌رسد. دوم، اگرچه اینجا از یک future استفاده می‌کنیم، هنوز هیچ همزمانی وجود ندارد. همه‌چیز در listing به ترتیب اتفاق می‌افتد، درست مانند وقتی که هیچ futureای در کار نبود.

بیایید بخش اول را با فرستادن مجموعه‌ای از پیام‌ها و sleep کردن بین آن‌ها برطرف کنیم، همان‌طور که در Listing 17-10 نشان داده شده است.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-10" caption="فرستادن و دریافت چندین پیام روی channel async و sleep کردن با یک `await` بین هر پیام" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-10/src/main.rs:many-messages}}
```

</Listing>

علاوه بر فرستادن پیام‌ها، باید آن‌ها را دریافت کنیم. در این مورد، از آنجا که می‌دانیم چند پیام وارد می‌شوند، می‌توانیم این کار را به‌صورت دستی با فراخوانی `rx.recv().await` چهار بار انجام دهیم. اما در دنیای واقعی، عموماً در انتظار تعدادی _نامعلوم_ از پیام‌ها خواهیم بود، پس باید به انتظار ادامه دهیم تا مشخص شود دیگر پیامی نیست.

در Listing 16-10، از یک حلقهٔ `for` برای پردازش همهٔ آیتم‌های دریافت‌شده از یک channel همزمان استفاده کردیم. با این حال، راست هنوز راهی برای استفاده از حلقهٔ `for` با مجموعه‌ای از آیتم‌های _به‌صورت نامتقارن تولیدشده_ ندارد، پس باید از حلقه‌ای که قبلاً ندیده‌ایم استفاده کنیم: حلقهٔ شرطی `while let`. این نسخهٔ حلقهٔ ساختار `if let` است که در بخش [«کنترل جریان مختصر با `if let` و `let...else`»][if-let]<!-- ignore --> در فصل ۶ دیدیم. حلقه تا زمانی که pattern مشخص‌شده‌اش به match کردن مقدار ادامه دهد اجرا می‌شود.

فراخوانی `rx.recv` یک future تولید می‌کند که آن را await می‌کنیم. runtime future را تا آماده شدن pause می‌کند. وقتی پیامی می‌رسد، future به `Some(message)` resolve می‌شود به هر تعداد باری که پیامی برسد. وقتی channel بسته می‌شود، بدون توجه به اینکه _هیچ_ پیامی رسیده یا نه، future به‌جای آن به `None` resolve می‌شود تا نشان دهد دیگر مقداری نیست و بنابراین باید polling را متوقف کنیم—یعنی await کردن را متوقف کنیم.

حلقهٔ `while let` همهٔ این‌ها را کنار هم می‌گذارد. اگر نتیجهٔ فراخوانی `rx.recv().await` برابر `Some(message)` باشد، به پیام دسترسی پیدا می‌کنیم و می‌توانیم در بدنهٔ حلقه از آن استفاده کنیم، درست مانند `if let`. اگر نتیجه `None` باشد، حلقه پایان می‌یابد. هر بار که حلقه کامل می‌شود، دوباره به await point می‌رسد، پس runtime دوباره آن را pause می‌کند تا پیام دیگری برسد.

کد اکنون با موفقیت همهٔ پیام‌ها را می‌فرستد و دریافت می‌کند. متأسفانه همچنان چند مشکل وجود دارد. از یک‌سو، پیام‌ها در فواصل نیم‌ثانیه‌ای نمی‌رسند. همهٔ آن‌ها یک‌باره، ۲ ثانیه (۲۰۰۰ میلی‌ثانیه) پس از شروع برنامه می‌رسند. از سوی دیگر، این برنامه هم هرگز خارج نمی‌شود! در عوض، برای همیشه منتظر پیام‌های جدید می‌ماند. باید آن را با <kbd>ctrl</kbd>-<kbd>C</kbd> خاموش کنید.

<span id="code-within-one-async-block-executes-linearly"></span>
#### کد درون یک async block به‌صورت خطی اجرا می‌شود

بیایید با بررسی اینکه چرا پیام‌ها پس از تأخیر کامل یک‌باره می‌رسند، به‌جای رسیدن با تأخیر بین هر کدام، شروع کنیم. درون یک async block مشخص، ترتیبی که کلیدواژه‌های `await` در کد ظاهر می‌شوند همان ترتیب اجرای آن‌ها هنگام اجرای برنامه نیز هست.

در Listing 17-10 تنها یک async block وجود دارد، پس همه‌چیز در آن به‌صورت خطی اجرا می‌شود. همچنان هیچ همزمانی وجود ندارد. همهٔ فراخوانی‌های `tx.send` اتفاق می‌افتند، در هم‌تنیده با همهٔ فراخوانی‌های `trpl::sleep` و await pointهای مرتبط با آن‌ها. تنها پس از آن است که حلقهٔ `while let` می‌تواند از هر یک از await pointهای روی فراخوانی‌های `recv` عبور کند.

برای به‌دست آوردن رفتار مطلوب، که در آن تأخیر sleep بین هر پیام اتفاق می‌افتد، باید عملیات‌های `tx` و `rx` را در async blockهای خودشان قرار دهیم، همان‌طور که در Listing 17-11 نشان داده شده است. سپس runtime می‌تواند هر کدام را جداگانه با استفاده از `trpl::join` اجرا کند، درست مانند Listing 17-8. بار دیگر، نتیجهٔ فراخوانی `trpl::join` را await می‌کنیم، نه futureهای مجزا را. اگر futureهای مجزا را به ترتیب await می‌کردیم، دوباره به یک جریان متوالی می‌رسیدیم—دقیقاً همان چیزی که _تلاش_ می‌کنیم انجام _ندهیم_.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-11" caption="جدا کردن `send` و `recv` در async blockهای خودشان و await کردن futureهای آن blockها" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-11/src/main.rs:futures}}
```

</Listing>

با کد به‌روزشده در Listing 17-11، پیام‌ها در فواصل ۵۰۰ میلی‌ثانیه‌ای چاپ می‌شوند، به‌جای اینکه همهٔ آن‌ها بعد از ۲ ثانیه به‌صورت هجومی چاپ شوند.

<span id="moving-ownership-into-an-async-block"></span>
#### انتقال مالکیت به یک async block

با این حال، برنامه همچنان هرگز خارج نمی‌شود، به دلیل نحوهٔ تعامل حلقهٔ `while let` با `trpl::join`:

- future برگردانده‌شده از `trpl::join` تنها وقتی _هر دو_ future پاس‌داده‌شده به آن تکمیل شده باشند تکمیل می‌شود.
- future `tx_fut` پس از پایان sleep کردن پس از فرستادن آخرین پیام در `vals` تکمیل می‌شود.
- future `rx_fut` تا پایان یافتن حلقهٔ `while let` تکمیل نخواهد شد.
- حلقهٔ `while let` تا زمانی که awaiting `rx.recv` یک `None` تولید کند پایان نمی‌یابد.
- awaiting `rx.recv` تنها وقتی سمت دیگر channel بسته شده باشد `None` برمی‌گرداند.
- channel تنها در صورت فراخوانی `rx.close` یا وقتی سمت sender، `tx`، drop شود بسته خواهد شد.
- ما `rx.close` را هیچ‌جا فراخوانی نمی‌کنیم، و `tx` تا زمانی که outermost async block پاس‌داده‌شده به `trpl::block_on` پایان نیابد drop نخواهد شد.
- block نمی‌تواند پایان یابد زیرا روی تکمیل `trpl::join` block شده است، که ما را به بالای این فهرست برمی‌گرداند.

در حال حاضر، async blockای که در آن پیام‌ها را می‌فرستیم تنها `tx` را _امانت می‌گیرد_ (borrow)، زیرا فرستادن یک پیام نیاز به مالکیت ندارد، اما اگر بتوانیم `tx` را به آن async block _move_ کنیم، وقتی آن block پایان یابد drop خواهد شد. در بخش [«گرفتن referenceها یا انتقال مالکیت»][capture-or-move]<!-- ignore --> در فصل ۱۳، یاد گرفتید چگونه از کلیدواژهٔ `move` با closureها استفاده کنید، و همان‌طور که در بخش [«استفاده از closureهای `move` با threadها»][move-threads]<!-- ignore --> در فصل ۱۶ بحث شد، اغلب هنگام کار با threadها نیاز داریم داده را به closureها move کنیم. همان پویایی‌های پایه در مورد async blockها نیز صدق می‌کند، پس کلیدواژهٔ `move` با async blockها دقیقاً مانند closureها کار می‌کند.

در Listing 17-12، block استفاده‌شده برای فرستادن پیام‌ها را از `async` به `async move` تغییر می‌دهیم.

<Listing number="17-12" caption="بازنگری کد Listing 17-11 که هنگام تکمیل به‌درستی خاموش می‌شود" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-12/src/main.rs:with-move}}
```

</Listing>

وقتی _این_ نسخه از کد را اجرا می‌کنیم، پس از فرستاده و دریافت شدن آخرین پیام، به‌صورت graceful خاموش می‌شود. بعد، ببینیم برای فرستادن داده از بیش از یک future چه باید تغییر کند.

<span id="joining-a-number-of-futures-with-the-join-macro"></span>
#### join کردن تعدادی future با macro `join!`

این channel async نیز یک channel چندتولیدکننده است، پس اگر بخواهیم پیام‌ها را از چندین future بفرستیم، می‌توانیم روی `tx` متد `clone` را فراخوانی کنیم، همان‌طور که در Listing 17-13 نشان داده شده است.

<Listing number="17-13" caption="استفاده از چندین تولیدکننده با async blockها" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-13/src/main.rs:here}}
```

</Listing>

ابتدا `tx` را clone می‌کنیم و `tx1` را خارج از اولین async block می‌سازیم. `tx1` را به آن block move می‌کنیم، درست مانند آنچه پیش‌تر با `tx` کردیم. سپس، بعدتر، `tx` اصلی را به یک async block _جدید_ move می‌کنیم، که در آن پیام‌های بیشتری را با تأخیری کمی کندتر می‌فرستیم. اتفاقاً این async block جدید را پس از async block دریافت پیام‌ها قرار می‌دهیم، اما می‌توانست پیش از آن هم باشد. کلید کار ترتیبی است که futureها در آن await می‌شوند، نه ترتیبی که در آن ساخته می‌شوند.

هر دو async block برای فرستادن پیام‌ها باید `async move` block باشند تا وقتی آن blockها پایان می‌یابند هم `tx` و هم `tx1` drop شوند. در غیر این صورت، دوباره به همان حلقهٔ بی‌نهایتی که از آن شروع کردیم برمی‌گردیم.

در نهایت، برای مدیریت future اضافی، از `trpl::join` به `trpl::join!` تغییر می‌دهیم: macro `join!` تعداد دلخواهی از futureها را await می‌کند که تعداد آن‌ها را در زمان کامپایل می‌دانیم. await کردن یک مجموعه از futureهایی با تعداد نامعلوم را بعدتر در این فصل بحث خواهیم کرد.

اکنون همهٔ پیام‌ها را از هر دو future فرستنده می‌بینیم، و از آنجا که futureهای فرستنده پس از ارسال از تأخیرهای کمی متفاوت استفاده می‌کنند، پیام‌ها نیز در همان فواصل متفاوت دریافت می‌شوند:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
received 'hi'
received 'more'
received 'from'
received 'the'
received 'messages'
received 'future'
received 'for'
received 'you'
```

ما بررسی کردیم چگونه از ارسال پیام برای فرستادن داده بین futureها استفاده کنیم، چگونه کد درون یک async block به‌صورت متوالی اجرا می‌شود، چگونه مالکیت را به یک async block move کنیم، و چگونه چندین future را join کنیم. بعد، بحث می‌کنیم چگونه و چرا به runtime بگوییم می‌تواند به task دیگری سوییچ کند.

[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[join-handles]: ch16-01-threads.html#waiting-for-all-threads-to-finish
[message-passing-threads]: ch16-02-message-passing.html
[if-let]: ch06-03-if-let.html
[capture-or-move]: ch13-01-closures.html#capturing-references-or-moving-ownership
[move-threads]: ch16-01-threads.html#using-move-closures-with-threads
