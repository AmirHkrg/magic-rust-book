<span id="implementing-an-object-oriented-design-pattern"></span>
## پیاده‌سازی یک الگوی طراحی شیءگرا

الگوی _state_ یک الگوی طراحی شیءگرا
است. هستهٔ الگو این است که مجموعه‌ای از
stateهایی که یک value می‌تواند به صورت
داخلی داشته باشد را تعریف می‌کنیم. stateها
با مجموعه‌ای از _state objectها_
نمایندگی می‌شوند، و behavior value بر اساس state
آن تغییر می‌کند. ما مثالی از یک struct
blog post که فیلدی برای نگه‌داشتن state خود
دارد و این state یک state object از
مجموعهٔ «draft»، «review» یا «published» خواهد بود
را بررسی خواهیم کرد.

state objectها functionality مشترکی
دارند: در راست، البته، به جای objectها و
inheritance از structها و traitها
استفاده می‌کنیم. هر state object مسئول
behavior خود و همچنین تعیین این است که
چه زمانی باید به state دیگری تغییر کند.
valueای که یک state object را نگه
می‌دارد چیزی دربارهٔ behaviorهای متفاوت stateها
یا زمان transition بین stateها نمی‌داند.

مزیت استفاده از الگوی state این است که وقتی business requirementهای برنامه
تغییر می‌کنند، نیازی نیست کد valueای که state را نگه می‌دارد یا کدی که از آن
value استفاده می‌کند را تغییر دهیم. فقط باید کد داخل یکی از state objectها را
برای تغییر ruleهای آن یا شاید اضافه کردن state objectهای بیشتر به‌روزرسانی کنیم.

ابتدا الگوی state را به شکلی سنتی‌تر و شیءگرا پیاده‌سازی خواهیم کرد. سپس
approachی که در راست کمی طبیعی‌تر است به کار خواهیم برد. بیایید برای پیاده‌سازی
گام‌به‌گام یک workflow blog post با استفاده از الگوی state غوطه‌ور شویم.

functionality نهایی به این شکل خواهد بود:

1. یک blog post به صورت یک draft خالی شروع می‌شود.
1. وقتی draft تمام شد، reviewی post درخواست می‌شود.
1. وقتی post تأیید شد، منتشر می‌شود.
1. فقط blog postهای منتشرشده content را برای چاپ برمی‌گردانند تا postهای
   تأییدنشده اشتباهاً منتشر نشوند.

هرگونه تغییر دیگری که روی یک post امتحان شود باید بی‌اثر باشد. برای مثال، اگر
سعی کنیم یک draft blog post را قبل از درخواست review تأیید کنیم، post باید یک
draft منتشرنشده باقی بماند.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-traditional-object-oriented-attempt"></a>

<span id="attempting-traditional-object-oriented-style"></span>
### تلاش برای سبک شیءگرای سنتی

راه‌های بی‌شماری برای structure کردن کد برای حل یک مسئلهٔ یکسان وجود دارد که هر
کدام trade-offهای متفاوتی دارند. پیاده‌سازی این بخش بیشتر سبکی سنتی و شیءگرا
است که نوشتن آن در راست ممکن است، اما از برخی از قوت‌های راست استفاده نمی‌کند.
بعداً solution متفاوتی را نشان خواهیم داد که هنوز از الگوی طراحی شیءگرا استفاده
می‌کند اما به شکلی structure شده که ممکن است برای programmerهایی با تجربهٔ
شیءگرا کمتر آشنا باشد. دو solution را مقایسه خواهیم کرد تا trade-offهای طراحی
کد راست متفاوت از کد زبان‌های دیگر را تجربه کنیم.

Listing 18-11 این workflow را به شکل کد نشان می‌دهد: این یک example usage از
API است که در یک library crate به نام `blog` پیاده‌سازی خواهیم کرد. این هنوز
کامپایل نخواهد شد زیرا crate `blog` را پیاده‌سازی نکرده‌ایم.

<Listing number="18-11" file-name="src/main.rs" caption="Code that demonstrates the desired behavior we want our `blog` crate to have">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:all}}
```

</Listing>

می‌خواهیم به کاربر اجازه دهیم یک draft blog post جدید با `Post::new` ایجاد کند.
می‌خواهیم اجازه دهیم text به blog post اضافه شود. اگر سعی کنیم بلافاصله قبل از
تأیید content post را بگیریم، نباید هیچ text دریافت کنیم زیرا post هنوز یک draft
است. `assert_eq!` را در کد برای demonstration purposeها اضافه کرده‌ایم. یک unit
test عالی برای این مورد assert کردن این است که یک draft blog post یک empty string
از متد `content` برمی‌گرداند، اما برای این example test نخواهیم نوشت.

در ادامه، می‌خواهیم امکان درخواست reviewی post را فعال کنیم، و می‌خواهیم
`content` هنگام انتظار برای review یک empty string برگرداند. وقتی post تأیید
دریافت کرد، باید منتشر شود، یعنی text post هنگام فراخوانی `content` برگردانده
خواهد شد.

توجه کنید که تنها typeای که از crate با آن تعامل داریم type `Post` است. این type
از الگوی state استفاده خواهد کرد و valueای را نگه می‌دارد که یکی از سه state
object نمایندهٔ stateهای مختلفی است که یک post می‌تواند در آن باشد—draft،
review یا published. تغییر از یک state به state دیگر به صورت داخلی درون type
`Post` مدیریت خواهد شد. stateها در پاسخ به متدهایی که کاربران library روی
نمونهٔ `Post` فراخوانی می‌کنند تغییر می‌کنند، اما آن‌ها نباید مدیریت تغییرات
state را مستقیماً بر عهده بگیرند. همچنین، کاربران نمی‌توانند با stateها اشتباه
کنند، مانند منتشر کردن یک post قبل از review آن.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-post-and-creating-a-new-instance-in-the-draft-state"></a>

<span id="defining-post-and-creating-a-new-instance"></span>
#### تعریف `Post` و ایجاد یک نمونهٔ جدید

بیایید شروع به پیاده‌سازی library کنیم! می‌دانیم به یک struct عمومی `Post`
نیاز داریم که مقداری content نگه می‌دارد، پس با تعریف struct و یک تابع عمومی
مرتبط `new` برای ایجاد یک نمونه از `Post` شروع می‌کنیم، همان‌طور که در Listing
18-12 نشان داده شده است. همچنین یک trait خصوصی `State` ایجاد خواهیم کرد که
behaviorای که تمام state objectهای یک `Post` باید داشته باشند را تعریف می‌کند.

سپس `Post` یک trait object از `Box<dyn State>` را داخل یک `Option<T>` در یک
فیلد خصوصی به نام `state` نگه می‌دارد تا state object را نگه دارد. به زودی
خواهید دید چرا `Option<T>` ضروری است.

<Listing number="18-12" file-name="src/lib.rs" caption="Definition of a `Post` struct and a `new` function that creates a new `Post` instance, a `State` trait, and a `Draft` struct">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-12/src/lib.rs}}
```

</Listing>

trait `State` behavior مشترک بین stateهای مختلف post را تعریف می‌کند. state
objectها `Draft`، `PendingReview` و `Published` هستند و همه trait `State` را
پیاده‌سازی خواهند کرد. فعلاً trait هیچ متدی ندارد، و با تعریف فقط state
`Draft` شروع می‌کنیم زیرا stateای است که می‌خواهیم یک post در آن شروع شود.

وقتی یک `Post` جدید ایجاد می‌کنیم، فیلد `state` آن را روی یک value `Some`
که یک `Box` را نگه می‌دارد تنظیم می‌کنیم. این `Box` به یک نمونهٔ جدید از
struct `Draft` اشاره می‌کند. این تضمین می‌کند که هر وقت یک نمونهٔ جدید از
`Post` ایجاد کنیم، به صورت یک draft شروع خواهد شد. چون فیلد `state` از `Post`
خصوصی است، هیچ راهی برای ایجاد یک `Post` در state دیگری وجود ندارد! در تابع
`Post::new`، فیلد `content` را روی یک `String` جدید و خالی تنظیم می‌کنیم.

<span id="storing-the-text-of-the-post-content"></span>
#### ذخیرهٔ text محتوای Post

در Listing 18-11 دیدیم که می‌خواهیم بتوانیم متدی به نام `add_text` را فراخوانی
کنیم و یک `&str` به آن بدهیم که سپس به عنوان text content blog post اضافه
می‌شود. این را به صورت یک متد پیاده‌سازی می‌کنیم، به جای اینکه فیلد `content`
را به صورت `pub` expose کنیم، تا بعداً بتوانیم متدی پیاده‌سازی کنیم که کنترل
کند data فیلد `content` چگونه خوانده شود. متد `add_text` کاملاً straightforward
است، پس بیایید implementation را در Listing 18-13 به block `impl Post` اضافه
کنیم.

<Listing number="18-13" file-name="src/lib.rs" caption="Implementing the `add_text` method to add text to a post’s `content`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-13/src/lib.rs:here}}
```

</Listing>

متد `add_text` یک mutable reference به `self` می‌گیرد زیرا نمونهٔ `Post`ای که
`add_text` را روی آن فراخوانی می‌کنیم را تغییر می‌دهیم. سپس `push_str` را روی
`String` درون `content` فراخوانی می‌کنیم و آرگومان `text` را برای اضافه کردن به
`content` ذخیره‌شده می‌دهیم. این behavior به stateای که post در آن است بستگی
ندارد، پس بخشی از الگوی state نیست. متد `add_text` اصلاً با فیلد `state` تعامل
ندارد، اما بخشی از behaviorی است که می‌خواهیم پشتیبانی کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="ensuring-the-content-of-a-draft-post-is-empty"></a>

<span id="ensuring-that-the-content-of-a-draft-post-is-empty"></span>
#### اطمینان از خالی بودن content یک Draft Post

حتی بعد از اینکه `add_text` را فراخوانی کردیم و مقداری content به post اضافه
کردیم، هنوز می‌خواهیم متد `content` یک empty string slice برگرداند زیرا post
هنوز در state draft است، همان‌طور که توسط اولین `assert_eq!` در Listing 18-11
نشان داده شده است. فعلاً بیایید متد `content` را با ساده‌ترین چیزی که این
requirement را برآورده می‌کند پیاده‌سازی کنیم: همیشه یک empty string slice
برگرداند. این را بعداً وقتی توانایی تغییر state یک post را پیاده‌سازی کردیم تا
بتواند منتشر شود تغییر خواهیم داد. تاکنون postها فقط می‌توانند در state draft
باشند، پس content post باید همیشه خالی باشد. Listing 18-14 این placeholder
implementation را نشان می‌دهد.

<Listing number="18-14" file-name="src/lib.rs" caption="Adding a placeholder implementation for the `content` method on `Post` that always returns an empty string slice">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-14/src/lib.rs:here}}
```

</Listing>

با این متد `content` اضافه‌شده، همهٔ چیز در Listing 18-11 تا اولین `assert_eq!`
طبق انتظار کار می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="requesting-a-review-of-the-post-changes-its-state"></a>
<a id="requesting-a-review-changes-the-posts-state"></a>

<span id="requesting-a-review-which-changes-the-posts-state"></span>
#### درخواست Review، که State Post را تغییر می‌دهد

در ادامه، باید functionality برای درخواست review یک post را اضافه کنیم که باید
state آن را از `Draft` به `PendingReview` تغییر دهد. Listing 18-15 این کد را
نشان می‌دهد.

<Listing number="18-15" file-name="src/lib.rs" caption="Implementing `request_review` methods on `Post` and the `State` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-15/src/lib.rs:here}}
```

</Listing>

به `Post` یک متد عمومی به نام `request_review` می‌دهیم که یک mutable reference
به `self` می‌گیرد. سپس یک متد داخلی `request_review` را روی state فعلی `Post`
فراخوانی می‌کنیم، و این دومین متد `request_review` state فعلی را consume می‌کند
و state جدیدی برمی‌گرداند.

متد `request_review` را به trait `State` اضافه می‌کنیم؛ تمام typeهایی که trait را
پیاده‌سازی می‌کنند حالا باید متد `request_review` را پیاده‌سازی کنند. توجه کنید
که به جای داشتن `self`، `&self` یا `&mut self` به عنوان اولین پارامتر متد،
`self: Box<Self>` داریم. این syntax به این معنی است که متد فقط وقتی روی یک
`Box` که type را نگه می‌دارد فراخوانی می‌شود valid است. این syntax ownership
`Box<Self>` را می‌گیرد و state قدیمی را invalid می‌کند تا value state از `Post`
بتواند به state جدیدی transform شود.

برای consume کردن state قدیمی، متد `request_review` باید ownership value state
را بگیرد. این جایی است که `Option` در فیلد `state` از `Post` وارد می‌شود: ما
متد `take` را فراخوانی می‌کنیم تا value `Some` را از فیلد `state` بیرون بکشیم و
به جای آن `None` بگذاریم زیرا راست اجازه نمی‌دهد فیلدهای unpopulated در structها
داشته باشیم. این به ما اجازه می‌دهد value `state` را از `Post` move کنیم به جای
borrow کردن آن. سپس value `state` post را روی نتیجهٔ این operation تنظیم
خواهیم کرد.

باید `state` را موقتاً روی `None` تنظیم کنیم به جای اینکه مستقیماً با کدی مثل
`self.state = self.state.request_review();` آن را تنظیم کنیم تا ownership value
`state` را بگیریم. این تضمین می‌کند که `Post` نمی‌تواند بعد از transform کردن
state قدیمی به state جدید از value `state` قدیمی استفاده کند.

متد `request_review` روی `Draft` یک نمونهٔ جدید و boxed از یک struct جدید
`PendingReview` برمی‌گرداند که state وقتی یک post در انتظار review است را
نمایندگی می‌کند. struct `PendingReview` هم متد `request_review` را پیاده‌سازی
می‌کند اما هیچ transformationای انجام نمی‌دهد. بلکه خودش را برمی‌گرداند زیرا
وقتی روی postی که از قبل در state `PendingReview` است review درخواست می‌کنیم،
باید در state `PendingReview` بماند.

حالا می‌توانیم شروع به دیدن مزایای الگوی state کنیم: متد `request_review` روی
`Post` هر چه value `state` آن باشد یکسان است. هر state مسئول ruleهای خود است.

متد `content` روی `Post` را همان‌طور که هست رها خواهیم کرد و یک empty string
slice برمی‌گرداند. حالا می‌توانیم یک `Post` در state `PendingReview` هم داشته
باشیم و هم در state `Draft`، اما می‌خواهیم behavior یکسانی در state
`PendingReview` داشته باشیم. Listing 18-11 حالا تا دومین فراخوانی `assert_eq!`
کار می‌کند!

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-the-approve-method-that-changes-the-behavior-of-content"></a>
<a id="adding-approve-to-change-the-behavior-of-content"></a>

<span id="adding-approve-to-change-contents-behavior"></span>
#### اضافه کردن `approve` برای تغییر behavior `content`

متد `approve` شبیه متد `request_review` خواهد بود: `state` را روی valueای که
state فعلی می‌گوید هنگام تأیید آن state باید داشته باشد تنظیم می‌کند، همان‌طور
که در Listing 18-16 نشان داده شده است.

<Listing number="18-16" file-name="src/lib.rs" caption="Implementing the `approve` method on `Post` and the `State` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-16/src/lib.rs:here}}
```

</Listing>

متد `approve` را به trait `State` اضافه می‌کنیم و یک struct جدید که `State` را
پیاده‌سازی می‌کند، state `Published` را اضافه می‌کنیم.

شبیه به روشی که `request_review` روی `PendingReview` کار می‌کند، اگر متد
`approve` را روی یک `Draft` فراخوانی کنیم، بی‌اثر خواهد بود زیرا `approve`
`self` را برمی‌گرداند. وقتی `approve` را روی `PendingReview` فراخوانی می‌کنیم،
یک نمونهٔ جدید و boxed از struct `Published` برمی‌گرداند. struct `Published`
trait `State` را پیاده‌سازی می‌کند، و برای هر دو متد `request_review` و
`approve` خودش را برمی‌گرداند زیرا post باید در آن موارد در state `Published`
بماند.

حالا باید متد `content` روی `Post` را به‌روزرسانی کنیم. می‌خواهیم valueای که
از `content` برگردانده می‌شود به state فعلی `Post` بستگی داشته باشد، پس `Post`
را وادار می‌کنیم به یک متد `content` که روی `state` آن تعریف شده delegate کند،
همان‌طور که در Listing 18-17 نشان داده شده است.

<Listing number="18-17" file-name="src/lib.rs" caption="Updating the `content` method on `Post` to delegate to a `content` method on `State`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-17/src/lib.rs:here}}
```

</Listing>

چون هدف نگه‌داشتن تمام این ruleها داخل structهایی است که `State` را
پیاده‌سازی می‌کنند، یک متد `content` را روی value داخل `state` فراخوانی
می‌کنیم و نمونهٔ post (یعنی `self`) را به عنوان آرگومان می‌دهیم. سپس valueای
که از استفادهٔ متد `content` روی value `state` برگردانده می‌شود را
برمی‌گردانیم.

متد `as_ref` را روی `Option` فراخوانی می‌کنیم زیرا می‌خواهیم یک reference به
value داخل `Option` داشته باشیم به جای ownership value. چون `state` یک
`Option<Box<dyn State>>` است، وقتی `as_ref` را فراخوانی می‌کنیم، یک
`Option<&Box<dyn State>>` برگردانده می‌شود. اگر `as_ref` را فراخوانی نمی‌کردیم،
خطا می‌گرفتیم زیرا نمی‌توانیم `state` را از `&self` borrowed پارامتر تابع move
کنیم.

سپس متد `unwrap` را فراخوانی می‌کنیم که می‌دانیم هرگز panic نخواهد کرد زیرا
می‌دانیم متدهای روی `Post` تضمین می‌کنند که `state` همیشه وقتی آن متدها تمام
می‌شوند یک value `Some` خواهد داشت. این یکی از مواردی است که در بخش
[«When You Have More Information Than the
Compiler»][more-info-than-rustc]<!-- ignore --> فصل ۹ درباره‌اش صحبت کردیم وقتی
می‌دانیم یک value `None` هرگز ممکن نیست، حتی اگر کامپایلر نتواند آن را
بفهمد.

در این مرحله، وقتی `content` را روی `&Box<dyn State>` فراخوانی می‌کنیم، deref
coercion روی `&` و `Box` اثر خواهد گذاشت تا در نهایت متد `content` روی typeای
که trait `State` را پیاده‌سازی می‌کند فراخوانی شود. این به این معنی است که
باید `content` را به تعریف trait `State` اضافه کنیم، و آنجا logic برای اینکه
بسته به stateای که داریم چه contentی برگردانده شود را قرار خواهیم داد،
همان‌طور که در Listing 18-18 نشان داده شده است.

<Listing number="18-18" file-name="src/lib.rs" caption="Adding the `content` method to the `State` trait">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-18/src/lib.rs:here}}
```

</Listing>

یک default implementation برای متد `content` اضافه می‌کنیم که یک empty string
slice برمی‌گرداند. این به این معنی است که نیازی نیست `content` را روی structهای
`Draft` و `PendingReview` پیاده‌سازی کنیم. struct `Published` متد `content` را
override خواهد کرد و value در `post.content` را برمی‌گرداند. اگرچه convenient
است، داشتن متد `content` روی `State` برای تعیین content `Post` مرزهای بین
مسئولیت `State` و مسئولیت `Post` را blur می‌کند.

توجه کنید که به lifetime annotationها روی این متد نیاز داریم، همان‌طور که در
فصل ۱۰ بحث کردیم. ما یک reference به یک `post` به عنوان آرگومان می‌گیریم و یک
reference به بخشی از آن `post` برمی‌گردانیم، پس lifetime reference برگردانده‌شده
به lifetime آرگومان `post` مرتبط است.

و تمام شد—حالا همهٔ Listing 18-11 کار می‌کند! الگوی state را با ruleهای workflow
blog post پیاده‌سازی کردیم. logic مرتبط با ruleها در state objectها زندگی می‌کند
به جای اینکه در سراسر `Post` پراکنده باشد.

<span id="why-not-an-enum"></span>
> ### چرا Enum نه؟
> 
> ممکن است تعجب کرده باشید چرا از یک enum با stateهای مختلف ممکن post به عنوان
> variantها استفاده نکردیم. این قطعاً یک solution ممکن است؛ آن را امتحان کنید و
> نتایج نهایی را مقایسه کنید تا ببینید کدام را ترجیح می‌دهید! یک disadvantage
> استفاده از enum این است که هر جایی که value enum را بررسی می‌کند به یک
> expression `match` یا مشابه برای handle کردن هر variant ممکن نیاز دارد. این
> می‌تواند repetitiveتر از این solution trait object شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="trade-offs-of-the-state-pattern"></a>

<span id="evaluating-the-state-pattern"></span>
#### ارزیابی الگوی State

نشان دادیم که راست قادر به پیاده‌سازی الگوی state شیءگرا برای encapsulate کردن
kindهای مختلف behaviorی است که یک post باید در هر state داشته باشد. متدهای روی
`Post` چیزی دربارهٔ behaviorهای مختلف نمی‌دانند. به دلیل روشی که کد را organize
کردیم، باید فقط به یک جا نگاه کنیم تا بدانیم یک post منتشرشده به چه شکل‌هایی
می‌تواند behave کند: implementation trait `State` روی struct `Published`.

اگر یک implementation جایگزین ایجاد می‌کردیم که از الگوی state استفاده نمی‌کرد،
ممکن بود به جای آن از expressionهای `match` در متدهای روی `Post` یا حتی در کد
`main` که state post را بررسی می‌کند و behavior را در آن مکان‌ها تغییر می‌دهد
استفاده کنیم. این به این معنی بود که باید در چندین جا نگاه می‌کردیم تا تمام
implicationهای یک post در state published را بفهمیم.

با الگوی state، متدهای `Post` و مکان‌هایی که از `Post` استفاده می‌کنیم به
expressionهای `match` نیاز ندارند، و برای اضافه کردن یک state جدید، فقط باید یک
struct جدید اضافه کنیم و متدهای trait را روی آن یک struct در یک مکان پیاده‌سازی
کنیم.

Implementationی که از الگوی state استفاده می‌کند برای اضافه کردن functionality
بیشتر آسان برای extend است. برای دیدن سادگی نگه‌داری کدی که از الگوی state
استفاده می‌کند، چند پیشنهاد زیر را امتحان کنید:

- یک متد `reject` اضافه کنید که state post را از `PendingReview` به `Draft`
  برگرداند.
- دو فراخوانی `approve` را قبل از اینکه state بتواند به `Published` تغییر کند
  لازم کنید.
- به کاربران اجازه دهید text content را فقط وقتی post در state `Draft` است اضافه
  کنند. Hint: state object را مسئول آنچه ممکن است دربارهٔ content تغییر کند
  بکنید اما مسئول modify کردن `Post` نباشد.

یک downside الگوی state این است که چون stateها transitionهای بین stateها را
پیاده‌سازی می‌کنند، برخی از stateها به یکدیگر coupled هستند. اگر state دیگری
بین `PendingReview` و `Published`، مانند `Scheduled`، اضافه کنیم، باید کد در
`PendingReview` را تغییر دهیم تا به جای آن به `Scheduled` transition کند.
کار کمتری بود اگر `PendingReview` نیاز نداشت با اضافه شدن یک state جدید تغییر
کند، اما این به معنی switch کردن به یک design pattern دیگر بود.

یک downside دیگر این است که مقداری logic را duplicate کرده‌ایم. برای حذف بخشی
از duplication، ممکن است تلاش کنیم default implementationهایی برای متدهای
`request_review` و `approve` روی trait `State` که `self` را برمی‌گردانند بسازیم.
با این حال، این کار نمی‌کرد: وقتی از `State` به عنوان یک trait object استفاده
می‌کنیم، trait نمی‌داند concrete `self` دقیقاً چه خواهد بود، پس return type
در زمان کامپایل known نیست. (این یکی از ruleهای dyn compatibility است که قبلاً
ذکر شد.)

duplicationهای دیگر شامل implementationهای مشابه متدهای `request_review` و
`approve` روی `Post` می‌شود. هر دو متد از `Option::take` با فیلد `state` از
`Post` استفاده می‌کنند، و اگر `state` `Some` باشد، به implementation متد
هم‌نام value wrapped delegate می‌کنند و value جدید فیلد `state` را روی نتیجه
تنظیم می‌کنند. اگر متدهای زیادی روی `Post` داشتیم که این pattern را دنبال
می‌کردند، ممکن بود تعریف یک macro برای حذف repetition را در نظر بگیریم (بخش
[«Macros»][macros]<!-- ignore --> در فصل ۲۰ را ببینید).

با پیاده‌سازی الگوی state دقیقاً به شکلی که برای زبان‌های شیءگرا تعریف شده،
به اندازهٔ کاملی که می‌توانستیم از قوت‌های راست استفاده نمی‌کنیم. بیایید به
برخی تغییراتی که می‌توانیم روی crate `blog` انجام دهیم نگاه کنیم که می‌تواند
stateهای invalid و transitionها را به compile-time error تبدیل کند.

<span id="encoding-states-and-behavior-as-types"></span>
### کدگذاری Stateها و Behavior به عنوان Typeها

به شما نشان خواهیم داد چگونه الگوی state را بازطراحی کنیم تا مجموعهٔ متفاوتی
از trade-offها به دست آوریم. به جای encapsulate کردن کامل stateها و
transitionها به گونه‌ای که کد بیرونی هیچ دانشی از آن‌ها نداشته باشد، stateها را
در typeهای مختلف encode خواهیم کرد. در نتیجه، سیستم type-checking راست تلاش برای
استفاده از draft postها در جایی که فقط published postها مجاز هستند را با صدور
یک compiler error جلوگیری خواهد کرد.

بیایید به بخش اول `main` در Listing 18-11 نگاه کنیم:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:here}}
```

</Listing>

هنوز ایجاد postهای جدید در state draft با استفاده از `Post::new` و توانایی
اضافه کردن text به content post را فعال می‌کنیم. اما به جای داشتن یک متد
`content` روی یک draft post که empty string برمی‌گرداند، کاری می‌کنیم که
draft postها اصلاً متد `content` نداشته باشند. به این ترتیب، اگر سعی کنیم
content یک draft post را بگیریم، یک compiler error دریافت می‌کنیم که می‌گوید
متد وجود ندارد. در نتیجه، غیرممکن خواهد بود که اشتباهاً content یک draft post
را در production نمایش دهیم زیرا آن کد حتی کامپایل نخواهد شد. Listing 18-19
تعریف یک struct `Post` و یک struct `DraftPost`، و همچنین متدهای روی هر یک را
نشان می‌دهد.

<Listing number="18-19" file-name="src/lib.rs" caption="A `Post` with a `content` method and a `DraftPost` without a `content` method">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-19/src/lib.rs}}
```

</Listing>

هر دو struct `Post` و `DraftPost` یک فیلد خصوصی `content` دارند که text blog
post را ذخیره می‌کند. structها دیگر فیلد `state` ندارند زیرا encoding state را
به typeهای structها move می‌کنیم. struct `Post` یک post منتشرشده را نمایندگی
خواهد کرد، و متد `content`ی دارد که `content` را برمی‌گرداند.

هنوز تابع `Post::new` را داریم، اما به جای برگرداندن یک نمونه از `Post`، یک
نمونه از `DraftPost` برمی‌گرداند. چون `content` خصوصی است و هیچ تابعی که `Post`
برگرداند وجود ندارد، ایجاد یک نمونه از `Post` در حال حاضر ممکن نیست.

struct `DraftPost` یک متد `add_text` دارد، پس می‌توانیم text را به `content`
همان‌طور که قبل اضافه کنیم، اما توجه کنید که `DraftPost` متد `content` تعریف‌شده
روی خود ندارد! پس حالا برنامه تضمین می‌کند که تمام postها به صورت draft post
شروع می‌شوند، و draft postها content خود را برای نمایش در دسترس ندارند. هر
تلاشی برای دور زدن این constraintها به یک compiler error منجر خواهد شد.

<!-- Old headings. Do not remove or links may break. -->

<a id="implementing-transitions-as-transformations-into-different-types"></a>

پس چگونه یک post منتشرشده به دست می‌آوریم؟ می‌خواهیم ruleای را enforce کنیم
که یک draft post باید قبل از اینکه بتواند منتشر شود review و approve شود. یک
post در state pending review هنوز نباید هیچ contentی نمایش دهد. بیایید این
constraintها را با اضافه کردن یک struct دیگر، `PendingReviewPost`، تعریف متد
`request_review` روی `DraftPost` برای برگرداندن یک `PendingReviewPost` و تعریف
یک متد `approve` روی `PendingReviewPost` برای برگرداندن یک `Post` پیاده‌سازی
کنیم، همان‌طور که در Listing 18-20 نشان داده شده است.

<Listing number="18-20" file-name="src/lib.rs" caption="A `PendingReviewPost` that gets created by calling `request_review` on `DraftPost` and an `approve` method that turns a `PendingReviewPost` into a published `Post`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-20/src/lib.rs:here}}
```

</Listing>

متدهای `request_review` و `approve` ownership `self` را می‌گیرند، بنابراین نمونه‌های
`DraftPost` و `PendingReviewPost` را consume می‌کنند و به ترتیب آن‌ها را به یک
`PendingReviewPost` و یک `Post` منتشرشده transform می‌کنند. به این ترتیب، بعد از
فراخوانی `request_review` روی آن‌ها هیچ نمونهٔ lingering `DraftPost` نخواهیم داشت،
و به همین ترتیب. struct `PendingReviewPost` متد `content` تعریف‌شده روی خود ندارد،
پس تلاش برای خواندن content آن به یک compiler error منجر می‌شود، مانند `DraftPost`.
چون تنها راه برای به دست آوردن یک نمونهٔ `Post` منتشرشده که متد `content` تعریف‌شده
دارد فراخوانی متد `approve` روی یک `PendingReviewPost` است، و تنها راه برای به دست
آوردن یک `PendingReviewPost` فراخوانی متد `request_review` روی یک `DraftPost` است،
حالا workflow blog post را در type system encode کرده‌ایم.

اما همچنین باید تغییرات کوچکی در `main` انجام دهیم. متدهای `request_review` و
`approve` نمونه‌های جدید برمی‌گردانند به جای modify کردن structی که روی آن
فراخوانی می‌شوند، پس باید assignmentهای shadowing `let post =` بیشتری برای ذخیرهٔ
نمونه‌های برگردانده‌شده اضافه کنیم. همچنین نمی‌توانیم assertionهایی دربارهٔ content
های draft و pending review postها به عنوان empty string داشته باشیم، و نیازی هم
به آن‌ها نداریم: دیگر نمی‌توانیم کدی که سعی می‌کند از content postها در آن stateها
استفاده کند کامپایل کنیم. کد به‌روزشده در `main` در Listing 18-21 نشان داده شده
است.

<Listing number="18-21" file-name="src/main.rs" caption="Modifications to `main` to use the new implementation of the blog post workflow">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-21/src/main.rs}}
```

</Listing>

تغییراتی که برای reassign کردن `post` در `main` لازم داشتیم به این معنی است که
این implementation دیگر کاملاً از الگوی state شیءگرا پیروی نمی‌کند:
transformationهای بین stateها دیگر به صورت کامل درون implementation `Post`
encapsulate نشده‌اند. با این حال، دستاورد ما این است که stateهای invalid حالا به
دلیل type system و type checkingی که در زمان کامپایل اتفاق می‌افتد غیرممکن
هستند! این تضمین می‌کند که bugهای خاصی، مانند نمایش content یک post
منتشرنشده، قبل از اینکه به production برسند کشف خواهند شد.

taskهای پیشنهادشده در ابتدای این بخش را روی crate `blog` آن‌طور که بعد از
Listing 18-21 است امتحان کنید تا ببینید دربارهٔ طراحی این version از کد چه
فکر می‌کنید. توجه کنید که برخی از taskها ممکن است در این طراحی از قبل تکمیل
شده باشند.

دیدیم که حتی اگر راست قادر به پیاده‌سازی design patternهای شیءگرا باشد،
patternهای دیگر، مانند encode کردن state در type system، هم در راست موجود
هستند. این patternها trade-offهای متفاوتی دارند. اگرچه ممکن است با patternهای
شیءگرا بسیار آشنا باشید، بازطراحی مسئله برای استفاده از featureهای راست
می‌تواند benefitهایی، مانند جلوگیری از برخی bugها در زمان کامپایل، فراهم کند.
patternهای شیءگرا همیشه بهترین solution در راست نخواهند بود به دلیل featureهایی
مانند ownership که زبان‌های شیءگرا آن‌ها را ندارند.

<span id="summary"></span>
## خلاصه

فارغ از اینکه بعد از خواندن این فصل فکر می‌کنید راست یک زبان شیءگرا هست یا
نه، حالا می‌دانید که می‌توانید از trait objectها برای به دست آوردن برخی featureهای
شیءگرا در راست استفاده کنید. dynamic dispatch می‌تواند به کد شما مقداری flexibility
در ازای کمی performance runtime بدهد. می‌توانید از این flexibility برای
پیاده‌سازی patternهای شیءگرا استفاده کنید که می‌توانند maintainability کد شما
را بهبود دهند. راست همچنین featureهای دیگری، مانند ownership، دارد که زبان‌های
شیءگرا آن‌ها را ندارند. یک pattern شیءگرا همیشه بهترین راه برای استفاده از
قوت‌های راست نخواهد بود، اما یک گزینهٔ موجود است.

در ادامه به patternها نگاه خواهیم کرد که یکی دیگر از featureهای راست هستند که
flexibility زیادی فراهم می‌کنند. ما در سراسر کتاب به صورت مختصر به آن‌ها نگاه
کرده‌ایم اما هنوز capability کامل آن‌ها را ندیده‌ایم. برویم!

[more-info-than-rustc]: ch09-03-to-panic-or-not-to-panic.html#cases-in-which-you-have-more-information-than-the-compiler
[macros]: ch20-05-macros.html#macros
