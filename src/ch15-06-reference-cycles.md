<span id="reference-cycles-can-leak-memory"></span>
## چرخه‌های Reference می‌توانند حافظه Leak کنند

تضمین‌های ایمنی حافظهٔ راست ایجاد تصادفی حافظه‌ای که هرگز پاک نمی‌شود را دشوار، اما نه غیرممکن، می‌کند (که به آن _memory leak_ می‌گویند). جلوگیری کامل از memory leakها یکی از تضمین‌های راست نیست، به این معنی که memory leakها در راست memory safe هستند. ما می‌توانیم ببینیم راست اجازهٔ memory leak را با استفاده از `Rc<T>` و `RefCell<T>` می‌دهد: این امکان وجود دارد که referenceهایی بسازید که itemها به یکدیگر در یک چرخه اشاره کنند. این چرخه‌ها memory leak ایجاد می‌کنند زیرا شمارش reference هر item در چرخه هرگز به ۰ نمی‌رسد و valueها هرگز drop نمی‌شوند.

<span id="creating-a-reference-cycle"></span>
### ایجاد یک چرخهٔ Reference

بیایید نگاهی بیندازیم به اینکه یک چرخهٔ reference چگونه ممکن است رخ دهد و چگونه از آن جلوگیری کنیم، با شروع از تعریف enum `List` و یک متد `tail` در Listing 15-25.

<Listing number="15-25" file-name="src/main.rs" caption="تعریفی از cons list که یک `RefCell<T>` نگه می‌دارد تا بتوانیم آنچه یک variant `Cons` به آن اشاره می‌کند را تغییر دهیم">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-25/src/main.rs:here}}
```

</Listing>

ما از یک variation دیگر از تعریف `List` از Listing 15-5 استفاده می‌کنیم. عنصر دوم در variant `Cons` حالا `RefCell<Rc<List>>` است، به این معنی که به جای توانایی تغییر مقدار `i32` مانند Listing 15-24، می‌خواهیم مقدار `List`ی که یک variant `Cons` به آن اشاره می‌کند را تغییر دهیم. همچنین یک متد `tail` اضافه می‌کنیم تا دسترسی به item دوم را در صورتی که یک variant `Cons` داشته باشیم راحت کنیم.

در Listing 15-26، ما یک تابع `main` اضافه می‌کنیم که از تعریف‌های Listing 15-25 استفاده می‌کند. این کد یک list در `a` و یک list در `b` می‌سازد که به list در `a` اشاره می‌کند. سپس list در `a` را طوری تغییر می‌دهد که به `b` اشاره کند، و یک چرخهٔ reference ایجاد می‌کند. دستورهای `println!` در طول مسیر وجود دارند تا نشان دهند شمارش referenceها در نقاط مختلف این فرایند چگونه است.

<Listing number="15-26" file-name="src/main.rs" caption="ایجاد یک چرخهٔ reference از دو مقدار `List` که به یکدیگر اشاره می‌کنند">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-26/src/main.rs:here}}
```

</Listing>

ما یک instance `Rc<List>` که یک مقدار `List` را نگه می‌دارد در متغیر `a` با لیست اولیهٔ `5, Nil` می‌سازیم. سپس یک instance `Rc<List>` دیگر که مقدار `List` دیگری را نگه می‌دارد در متغیر `b` می‌سازیم که حاوی مقدار `10` است و به list در `a` اشاره می‌کند.

ما `a` را طوری تغییر می‌دهیم که به جای `Nil` به `b` اشاره کند، و یک چرخه ایجاد می‌کنیم. این کار را با استفاده از متد `tail` برای گرفتن reference به `RefCell<Rc<List>>` در `a` انجام می‌دهیم که آن را در متغیر `link` قرار می‌دهیم. سپس از متد `borrow_mut` روی `RefCell<Rc<List>>` استفاده می‌کنیم تا مقدار داخل آن را از یک `Rc<List>` که مقدار `Nil` را نگه می‌دارد به `Rc<List>` در `b` تغییر دهیم.

وقتی این کد را اجرا می‌کنیم، با نگه داشتن آخرین `println!` به‌صورت کامنت برای فعلاً، این خروجی را دریافت می‌کنیم:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-26/output.txt}}
```

شمارش reference instanceهای `Rc<List>` در هر دو `a` و `b` پس از تغییر list در `a` برای اشاره به `b` برابر ۲ است. در پایان `main`، راست متغیر `b` را drop می‌کند که شمارش reference instance `Rc<List>` مربوط به `b` را از ۲ به ۱ کاهش می‌دهد. حافظهٔ که `Rc<List>` روی heap دارد در این نقطه drop نمی‌شود زیرا شمارش reference آن ۱ است، نه ۰. سپس راست `a` را drop می‌کند که شمارش reference instance `Rc<List>` مربوط به `a` را نیز از ۲ به ۱ کاهش می‌دهد. حافظهٔ این instance نیز نمی‌تواند drop شود زیرا instance `Rc<List>` دیگر هنوز به آن اشاره می‌کند. حافظه تخصیص‌یافته به list برای همیشه جمع‌آوری‌نشده باقی می‌ماند. برای تجسم این چرخهٔ reference، نموداری در شکل ۱۵-۴ ایجاد کرده‌ایم.

<img alt="A rectangle labeled 'a' that points to a rectangle containing the integer 5. A rectangle labeled 'b' that points to a rectangle containing the integer 10. The rectangle containing 5 points to the rectangle containing 10, and the rectangle containing 10 points back to the rectangle containing 5, creating a cycle." src="img/trpl15-04.svg" class="center" />

<span class="caption">شکل ۱۵-۴: یک چرخهٔ reference از لیست‌های `a` و `b` که به یکدیگر اشاره می‌کنند</span>

اگر آخرین `println!` را از کامنت خارج کنید و برنامه را اجرا کنید، راست تلاش می‌کند این چرخه را با `a` که به `b` اشاره می‌کند و `b` که به `a` اشاره می‌کند و به همین ترتیب تا زمانی که stack overflow کند چاپ کند.

در مقایسه با یک برنامهٔ دنیای واقعی، پیامدهای ایجاد یک چرخهٔ reference در این مثال چندان وخیم نیست: دقیقاً پس از ایجاد چرخهٔ reference، برنامه پایان می‌یابد. با این حال، اگر یک برنامهٔ پیچیده‌تر مقدار زیادی حافظه در یک چرخه تخصیص دهد و برای مدت طولانی آن را نگه دارد، برنامه از حافظهٔ بیشتری نسبت به نیاز خود استفاده می‌کند و ممکن است سیستم را overwhelm کند و باعث شود حافظهٔ موجود تمام شود.

ایجاد چرخه‌های reference به‌راحتی انجام نمی‌شود، اما غیرممکن هم نیست. اگر مقدارهای `RefCell<T>` داشته باشید که حاوی `Rc<T>` یا ترکیب‌های nested مشابهی از نوع‌ها با interior mutability و شمارش reference باشند، باید مطمئن شوید که چرخه ایجاد نمی‌کنید؛ نمی‌توانید به راست برای گرفتن آن‌ها اعتماد کنید. ایجاد یک چرخهٔ reference یک logic bug در برنامهٔ شما خواهد بود که باید با استفاده از آزمایش‌های خودکار، code reviewها و دیگر رویه‌های توسعهٔ نرم‌افزار به حداقل برسانید.

راه‌حل دیگری برای جلوگیری از چرخه‌های reference، سازمان‌دهی مجدد ساختارهای دادهٔ شماست تا برخی referenceها مالکیت را بیان کنند و برخی نه. در نتیجه، می‌توانید چرخه‌هایی داشته باشید که از برخی روابط مالکیت و برخی روابط non-ownership تشکیل شده‌اند، و تنها روابط مالکیت بر اینکه یک مقدار بتواند drop شود یا نه تأثیر می‌گذارند. در Listing 15-25، ما همیشه می‌خواهیم variantهای `Cons` مالک list خود باشند، پس سازمان‌دهی مجدد ساختار داده امکان‌پذیر نیست. بیایید به مثالی با استفاده از گراف‌هایی که از nodeهای parent و nodeهای child تشکیل شده‌اند نگاه کنیم تا ببینیم چه زمانی روابط non-ownership روش مناسبی برای جلوگیری از چرخه‌های reference هستند.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-reference-cycles-turning-an-rct-into-a-weakt"></a>

<span id="preventing-reference-cycles-using-weakt"></span>
### جلوگیری از چرخه‌های Reference با استفاده از `Weak<T>`

تا اینجا، نشان دادیم که فراخوانی `Rc::clone` شمارش `strong_count` یک instance `Rc<T>` را افزایش می‌دهد، و یک instance `Rc<T>` تنها وقتی پاک می‌شود که `strong_count` آن ۰ باشد. می‌توانید با فراخوانی `Rc::downgrade` و ارسال یک reference به `Rc<T>`، یک weak reference به مقدار درون یک instance `Rc<T>` نیز ایجاد کنید. _Strong referenceها_ راهی هستند که می‌توانید مالکیت shared یک instance `Rc<T>` را داشته باشید. _Weak referenceها_ یک رابطهٔ مالکیت را بیان نمی‌کنند، و شمارش آن‌ها بر اینکه یک instance `Rc<T>` چه زمانی پاک می‌شود تأثیر نمی‌گذارد. آن‌ها باعث چرخهٔ reference نمی‌شوند، زیرا هر چرخه‌ای که شامل برخی weak referenceها باشد، به محض اینکه شمارش strong reference مقدارهای درگیر ۰ شود شکسته می‌شود.

وقتی `Rc::downgrade` را فراخوانی می‌کنید، یک smart pointer از نوع `Weak<T>` دریافت می‌کنید. به جای افزایش `strong_count` در instance `Rc<T>` به اندازهٔ ۱، فراخوانی `Rc::downgrade` شمارش `weak_count` را به اندازهٔ ۱ افزایش می‌دهد. نوع `Rc<T>` از `weak_count` برای پیگیری اینکه چند reference `Weak<T>` وجود دارند استفاده می‌کند، مشابه `strong_count`. تفاوت این است که `weak_count` برای پاک شدن instance `Rc<T>` نیازی ندارد ۰ باشد.

از آنجا که مقداری که `Weak<T>` به آن اشاره می‌کند ممکن است drop شده باشد، برای انجام هر کاری با مقداری که یک `Weak<T>` به آن اشاره دارد باید مطمئن شوید مقدار هنوز وجود دارد. این کار را با فراخوانی متد `upgrade` روی یک instance `Weak<T>` انجام می‌دهید، که یک `Option<Rc<T>>` برمی‌گرداند. اگر مقدار `Rc<T>` هنوز drop نشده باشد نتیجهٔ `Some` و اگر مقدار `Rc<T>` drop شده باشد نتیجهٔ `None` را دریافت خواهید کرد. از آنجا که `upgrade` یک `Option<Rc<T>>` برمی‌گرداند، راست تضمین می‌کند که case `Some` و case `None` هر دو handle شوند، و هیچ pointer نامعتبری وجود نخواهد داشت.

به‌عنوان یک مثال، به جای استفاده از یک list که itemهای آن تنها دربارهٔ item بعدی می‌دانند، ما یک tree خواهیم ساخت که itemهای آن دربارهٔ child itemهای خود _و_ parent itemهای خود می‌دانند.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-tree-data-structure-a-node-with-child-nodes"></a>

<span id="creating-a-tree-data-structure"></span>
#### ایجاد یک ساختار دادهٔ Tree

برای شروع، ما یک tree با nodeهایی خواهیم ساخت که از child nodeهای خود آگاه‌اند. یک struct به نام `Node` می‌سازیم که مقدار `i32` خود را و همچنین referenceهایی به child `Node` valueهای خود را نگه می‌دارد:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:here}}
```

ما می‌خواهیم یک `Node` مالک childهای خود باشد، و می‌خواهیم این مالکیت را با متغیرها share کنیم تا بتوانیم مستقیماً به هر `Node` در tree دسترسی داشته باشیم. برای این کار، itemهای `Vec<T>` را از نوع `Rc<Node>` تعریف می‌کنیم. همچنین می‌خواهیم child nodeهای یک node دیگر را تغییر دهیم، بنابراین `RefCell<T>` را در `children` حول `Vec<Rc<Node>>` قرار می‌دهیم.

سپس از تعریف struct خود استفاده می‌کنیم و یک instance `Node` به نام `leaf` با مقدار `3` و بدون childها، و instance دیگری به نام `branch` با مقدار `5` و `leaf` به‌عنوان یکی از childهای آن ایجاد می‌کنیم، همان‌طور که در Listing 15-27 نشان داده شده است.

<Listing number="15-27" file-name="src/main.rs" caption="ساخت یک node `leaf` بدون child و یک node `branch` با `leaf` به‌عنوان یکی از childهای آن">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:there}}
```

</Listing>

ما `Rc<Node>` در `leaf` را clone می‌کنیم و آن را در `branch` ذخیره می‌کنیم، به این معنی که `Node` در `leaf` اکنون دو مالک دارد: `leaf` و `branch`. ما می‌توانیم از `branch` به `leaf` از طریق `branch.children` برسیم، اما راهی برای رسیدن از `leaf` به `branch` وجود ندارد. دلیل این است که `leaf` هیچ referenceی به `branch` ندارد و نمی‌داند که مرتبط‌اند. ما می‌خواهیم `leaf` بداند که `branch` parent آن است. این کار را در مرحلهٔ بعد انجام می‌دهیم.

<span id="adding-a-reference-from-a-child-to-its-parent"></span>
#### اضافه کردن یک Reference از یک Child به Parent آن

برای آگاه کردن child node از parent خود، باید یک فیلد `parent` به تعریف struct `Node` خود اضافه کنیم. مشکل در تصمیم‌گیری دربارهٔ نوع `parent` است. می‌دانیم نمی‌تواند حاوی `Rc<T>` باشد، زیرا این کار یک چرخهٔ reference با `leaf.parent` که به `branch` اشاره می‌کند و `branch.children` که به `leaf` اشاره می‌کند ایجاد می‌کند، که باعث می‌شود مقدارهای `strong_count` آن‌ها هرگز ۰ نشوند.

با فکر کردن به روابط به شیوهٔ دیگر، یک parent node باید childهای خود را مالک باشد: اگر یک parent node drop شود، child nodeهای آن نیز باید drop شوند. با این حال، یک child نباید parent خود را مالک باشد: اگر یک child node را drop کنیم، parent باید هنوز وجود داشته باشد. این موردی برای weak referenceهاست!

پس به جای `Rc<T>`، نوع `parent` را `Weak<T>` می‌کنیم، به‌طور خاص یک `RefCell<Weak<Node>>`. حالا تعریف struct `Node` ما به این شکل است:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:here}}
```

یک node می‌تواند به parent node خود اشاره کند اما parent خود را مالک نیست. در Listing 15-28، ما `main` را با استفاده از این تعریف جدید به‌روزرسانی می‌کنیم تا `leaf` node راهی برای اشاره به parent خود، `branch`، داشته باشد.

<Listing number="15-28" file-name="src/main.rs" caption="یک node `leaf` با یک weak reference به parent node خود، `branch`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:there}}
```

</Listing>

ساخت node `leaf` شبیه Listing 15-27 است با این استثناء که فیلد `parent`: `leaf` در ابتدا بدون parent شروع می‌کند، بنابراین یک instance جدید و خالی `Weak<Node>` reference ایجاد می‌کنیم.

در این نقطه، وقتی تلاش می‌کنیم با استفاده از متد `upgrade` referenceی به parent `leaf` به‌دست آوریم، مقدار `None` دریافت می‌کنیم. ما این را در خروجی اولین دستور `println!` می‌بینیم:

```text
leaf parent = None
```

وقتی node `branch` را می‌سازیم، آن نیز یک reference جدید `Weak<Node>` در فیلد `parent` خواهد داشت زیرا `branch` parent node ندارد. هنوز `leaf` یکی از childهای `branch` است. وقتی instance `Node` را در `branch` داریم، می‌توانیم `leaf` را تغییر دهیم تا یک reference `Weak<Node>` به parent خود بدهد. ما از متد `borrow_mut` روی `RefCell<Weak<Node>>` در فیلد `parent` `leaf` استفاده می‌کنیم، و سپس از تابع `Rc::downgrade` برای ایجاد یک reference `Weak<Node>` به `branch` از `Rc<Node>` در `branch` استفاده می‌کنیم.

وقتی parent `leaf` را دوباره چاپ می‌کنیم، این بار یک variant `Some` حاوی `branch` دریافت خواهیم کرد: اکنون `leaf` می‌تواند به parent خود دسترسی داشته باشد! وقتی `leaf` را چاپ می‌کنیم، همچنین از چرخه‌ای که در نهایت به stack overflow ختم شد مانند Listing 15-26 جلوگیری می‌کنیم؛ referenceهای `Weak<Node>` به‌صورت `(Weak)` چاپ می‌شوند:

```text
leaf parent = Some(Node { value: 5, parent: RefCell { value: (Weak) },
children: RefCell { value: [Node { value: 3, parent: RefCell { value: (Weak) },
children: RefCell { value: [] } }] } })
```

عدم وجود خروجی بی‌نهایت نشان می‌دهد که این کد یک چرخهٔ reference ایجاد نکرده است. ما همچنین می‌توانیم این را با نگاه کردن به مقدارهایی که از فراخوانی `Rc::strong_count` و `Rc::weak_count` به‌دست می‌آوریم بگوییم.

<span id="visualizing-changes-to-strong_count-and-weak_count"></span>
#### تجسم تغییرات `strong_count` و `weak_count`

بیایید نگاهی بیندازیم به اینکه مقدارهای `strong_count` و `weak_count` instanceهای `Rc<Node>` چگونه تغییر می‌کنند با ایجاد یک scope داخلی جدید و انتقال ساخت `branch` به آن scope. با انجام این کار، می‌توانیم ببینیم وقتی `branch` ساخته می‌شود و سپس وقتی از scope خارج می‌شود drop می‌شود چه اتفاقی می‌افتد. تغییرات در Listing 15-29 نشان داده شده‌اند.

<Listing number="15-29" file-name="src/main.rs" caption="ساخت `branch` در یک scope داخلی و بررسی شمارش referenceهای strong و weak">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-29/src/main.rs:here}}
```

</Listing>

پس از ساخته شدن `leaf`، `Rc<Node>` آن یک strong count برابر ۱ و یک weak count برابر ۰ دارد. در scope داخلی، ما `branch` را می‌سازیم و آن را با `leaf` مرتبط می‌کنیم، در آن نقطه وقتی countها را چاپ می‌کنیم، `Rc<Node>` در `branch` یک strong count برابر ۱ و یک weak count برابر ۱ (برای `leaf.parent` که به `branch` با یک `Weak<Node>` اشاره می‌کند) خواهد داشت. وقتی countها را در `leaf` چاپ می‌کنیم، می‌بینیم strong count آن برابر ۲ خواهد بود زیرا `branch` اکنون یک clone از `Rc<Node>` مربوط به `leaf` را در `branch.children` ذخیره می‌کند اما weak count آن همچنان ۰ خواهد بود.

وقتی scope داخلی پایان می‌یابد، `branch` از scope خارج می‌شود و strong count `Rc<Node>` به ۰ کاهش می‌یابد، بنابراین `Node` آن drop می‌شود. weak count برابر ۱ از `leaf.parent` هیچ تأثیری بر اینکه آیا `Node` drop می‌شود یا نه ندارد، پس هیچ memory leakی نداریم!

اگر تلاش کنیم پس از پایان scope به parent `leaf` دسترسی داشته باشیم، دوباره `None` دریافت خواهیم کرد. در پایان برنامه، `Rc<Node>` در `leaf` یک strong count برابر ۱ و یک weak count برابر ۰ دارد زیرا متغیر `leaf` اکنون تنها reference به `Rc<Node>` است.

همهٔ منطقی که شمارش‌ها و drop کردن مقدار را مدیریت می‌کند در `Rc<T>` و `Weak<T>` و پیاده‌سازی‌های آن‌ها از صفت `Drop` ساخته شده است. با مشخص کردن اینکه رابطهٔ از یک child به parent آن باید یک reference `Weak<T>` در تعریف `Node` باشد، می‌توانید parent nodeها را طوری داشته باشید که به child nodeها اشاره کنند و بالعکس بدون ایجاد یک چرخهٔ reference و memory leak.

<span id="summary"></span>
## خلاصه

این فصل پوشش داد چگونه از اشاره‌گرهای هوشمند برای ارائهٔ تضمین‌ها و trade-offهای متفاوت از آنچه راست به‌طور پیش‌فرض با referenceهای معمولی فراهم می‌کند استفاده کنیم. نوع `Box<T>` اندازهٔ شناخته‌شده‌ای دارد و به داده‌ای که روی heap تخصیص داده شده اشاره می‌کند. نوع `Rc<T>` شمارش تعداد referenceها به دادهٔ روی heap را نگه می‌دارد تا داده بتواند چند مالک داشته باشد. نوع `RefCell<T>` با interior mutability خود typeی به ما می‌دهد که وقتی به یک نوع immutable نیاز داریم اما باید یک مقدار داخلی آن نوع را تغییر دهیم می‌توانیم استفاده کنیم؛ همچنین قواعد borrowing را در زمان اجرا به جای زمان کامپایل اعمال می‌کند.

همچنین صفت‌های `Deref` و `Drop` بحث شدند که بخش زیادی از functionality اشاره‌گرهای هوشمند را فراهم می‌کنند. ما چرخه‌های reference را که می‌توانند memory leak ایجاد کنند و چگونگی جلوگیری از آن‌ها با استفاده از `Weak<T>` را کاوش کردیم.

اگر این فصل علاقهٔ شما را برانگیخته و می‌خواهید اشاره‌گرهای هوشمند خود را پیاده‌سازی کنید، [«The Rustonomicon»][nomicon] را برای اطلاعات بیشتر بررسی کنید.

بعد، دربارهٔ concurrency در راست صحبت خواهیم کرد. حتی چند اشاره‌گر هوشمند جدید هم یاد خواهید گرفت.

[nomicon]: ../nomicon/index.html
