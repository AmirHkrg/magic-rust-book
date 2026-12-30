<!-- Old headings. Do not remove or links may break. -->

<a id="digging-into-the-traits-for-async"></a>

<span id="a-closer-look-at-the-traits-for-async"></span>
## نگاهی دقیق‌تر به traitهای Async

در طول این فصل، traitهای `Future`، `Stream` و `StreamExt` را به شیوه‌های
متفاوتی به‌کار برده‌ایم. با این حال، تاکنون از ورود به جزئیات نحوهٔ کار
آن‌ها یا نحوهٔ ترکیب‌شان پرهیز کرده‌ایم، که برای کار روزمرهٔ راست بیشتر
اوقات خوب است. با این حال، گاهی situationهایی را تجربه خواهید کرد که در آن‌ها
نیاز دارید جزئیات بیشتری از این traitها را، همراه با type `Pin` و trait
`Unpin`، بفهمید. در این بخش، به اندازهٔ کافی برای کمک در آن situationها
کاوش می‌کنیم و همچنان _واقعاً عمیق_ را به مستندات دیگر واگذار می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="future"></a>

<span id="the-future-trait"></span>
### trait `Future`

بیایید با نگاهی دقیق‌تر به نحوهٔ کار trait `Future` شروع کنیم. راست آن را
این گونه تعریف می‌کند:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

این تعریف trait شامل چند type جدید و همچنین syntaxی است که پیش از این
ندیده‌ایم، بنابراین بیایید تعریف را قطعه به قطعه بررسی کنیم.

اول، associated type `Output` متعلق به `Future` می‌گوید فیوچر به چه چیزی
resolve می‌شود. این analogous به associated type `Item` برای trait `Iterator`
است. دوم، `Future` متد `poll` را دارد که برای پارامتر `self` خود یک reference
ویژهٔ `Pin` و یک reference mutable به یک type `Context` می‌گیرد، و یک
`Poll<Self::Output>` برمی‌گرداند. در لحظه‌ای دیگر بیشتر دربارهٔ `Pin` و
`Context` صحبت می‌کنیم. فعلاً تمرکز کنیم روی آنچه متد برمی‌گرداند، type
`Poll`:

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

این type `Poll` شبیه یک `Option` است. یک variant دارد که value دارد،
`Ready(T)`، و یکی که ندارد، `Pending`. با این حال، `Poll` معنایی کاملاً متفاوت
از `Option` دارد! variant `Pending` نشان می‌دهد فیوچر هنوز کاری برای انجام دادن
دارد، بنابراین caller باید بعداً دوباره بررسی کند. variant `Ready` نشان می‌دهد
`Future` کار خود را تمام کرده و value `T` در دسترس است.

> یادداشت: نیاز به فراخوانی مستقیم `poll` نادر است، اما اگر نیاز داشتید،
> در ذهن داشته باشید که با بیشتر فیوچرها، caller نباید پس از اینکه فیوچر
> `Ready` برگرداند دوباره `poll` را فراخوانی کند. بسیاری از فیوچرها اگر پس
> از ready شدن دوباره poll شوند panic می‌کنند. فیوچرهایی که poll کردنشان
> دوباره امن است، این را صراحتاً در مستندات خود می‌گویند. این شبیه نحوهٔ
> رفتار `Iterator::next` است.

وقتی کدی را می‌بینید که از `await` استفاده می‌کند، راست آن را در زیر
پوسته به کدی کامپایل می‌کند که `poll` را فراخوانی می‌کند. اگر به Listing 17-4
برگردید، جایی که عنوان صفحه برای یک URL را پس از resolve شدن چاپ کردیم، راست
آن را به چیزی شبیه این (گرچه دقیقاً این نیست) کامپایل می‌کند:

```rust,ignore
match page_title(url).poll() {
    Ready(page_title) => match page_title {
        Some(title) => println!("The title for {url} was {title}"),
        None => println!("{url} had no title"),
    }
    Pending => {
        // But what goes here?
    }
}
```

وقتی فیوچر هنوز `Pending` است چه باید بکنیم؟ به روشی نیاز داریم تا دوباره
و دوباره و دوباره تلاش کنیم، تا وقتی که فیوچر نهایتاً آماده شود. به عبارت
دیگر، به یک حلقه نیاز داریم:

```rust,ignore
let mut page_title_fut = page_title(url);
loop {
    match page_title_fut.poll() {
        Ready(value) => match page_title {
            Some(title) => println!("The title for {url} was {title}"),
            None => println!("{url} had no title"),
        }
        Pending => {
            // continue
        }
    }
}
```

با این حال، اگر راست آن را دقیقاً به این کد کامپایل می‌کرد، هر `await`
blocking می‌شد—دقیقاً برعکس چیزی که دنبالش بودیم! در عوض، راست تضمین می‌کند
که حلقه بتواند کنترل را به چیزی واگذار کند که می‌تواند کار روی این فیوچر را
pause کند تا روی فیوچرهای دیگر کار کند و سپس این یکی را دوباره بعداً بررسی
کند. همان‌طور که دیده‌ایم، آن چیز یک async runtime است و این کار scheduling و
هماهنگ‌سازی یکی از وظایف اصلی آن است.

در بخش [«Sending Data Between Two Tasks Using Message
Passing»][message-passing]<!-- ignore -->، دربارهٔ انتظار روی `rx.recv` صحبت
کردیم. فراخوانی `recv` یک فیوچر برمی‌گرداند و await کردن فیوچر آن را poll
می‌کند. گفتیم که یک runtime فیوچر را تا وقتی که با `Some(message)` یا `None`
(وقتی کانال close می‌شود) آماده شود pause می‌کند. با درک عمیق‌ترمان از trait
`Future` و به‌طور خاص `Future::poll`، می‌توانیم ببینیم این چگونه کار می‌کند.
runtime می‌داند فیوچر آماده نیست وقتی `Poll::Pending` برمی‌گرداند. برعکس،
runtime می‌داند فیوچر _آماده_ است و آن را پیش می‌برد وقتی `poll`
`Poll::Ready(Some(message))` یا `Poll::Ready(None)` برمی‌گرداند.

جزئیات دقیق نحوهٔ انجام این کار توسط runtime خارج از scope این کتاب است،
اما نکتهٔ کلیدی دیدن مکانیک‌های پایه‌ای فیوچرهاست: یک runtime هر فیوچری را
که مسئول آن است _poll_ می‌کند و وقتی هنوز آماده نیست فیوچر را دوباره به خواب
می‌برد.

<!-- Old headings. Do not remove or links may break. -->

<a id="pinning-and-the-pin-and-unpin-traits"></a>
<a id="the-pin-and-unpin-traits"></a>

<span id="the-pin-type-and-the-unpin-trait"></span>
### type `Pin` و trait `Unpin`

در Listing 17-13، از macro `trpl::join!` برای await کردن سه فیوچر استفاده
کردیم. با این حال، داشتن collectionی مانند vector که حاوی تعدادی فیوچر است که
تا runtime شناخته نمی‌شود رایج است. بیایید Listing 17-13 را به کد Listing 17-23
تغییر دهیم که سه فیوچر را در یک vector قرار می‌دهد و به جای آن تابع
`trpl::join_all` را فراخوانی می‌کند، که هنوز compile نخواهد شد.

<Listing number="17-23" caption="await کردن فیوچرها در یک collection"  file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-23/src/main.rs:here}}
```

</Listing>

هر فیوچر را درون یک `Box` قرار می‌دهیم تا آن‌ها را به _trait objectها_
تبدیل کنیم، همان‌طور که در بخش «Returning Errors from `run`» در فصل ۱۲ انجام
دادیم. (trait objectها را به‌طور کامل در فصل ۱۸ پوشش می‌دهیم.) استفاده از trait
objectها به ما امکان می‌دهد هر یک از فیوچرهای anonymous تولیدشده توسط این
typeها را به‌عنوان یک type یکسان تلقی کنیم، زیرا همهٔ آن‌ها trait `Future` را
پیاده‌سازی می‌کنند.

این ممکن است تعجب‌برانگیز باشد. در نهایت، هیچ‌کدام از async blockها چیزی
برنمی‌گردانند، بنابراین هر کدام `Future<Output = ()>` تولید می‌کند. با این
حال به یاد داشته باشید که `Future` یک trait است و کامپایلر برای هر async block
یک enum منحصربه‌فرد ایجاد می‌کند، حتی وقتی output typeهای identical دارند.
همان‌طور که نمی‌توانید دو struct دست‌نویس متفاوت را در یک `Vec` بگذارید،
نمی‌توانید enumهای تولیدشده توسط کامپایلر را با هم mix کنید.

سپس collection فیوچرها را به تابع `trpl::join_all` پاس می‌دهیم و روی نتیجه
await می‌کنیم. با این حال، این compile نمی‌شود؛ اینجا بخش مرتبط پیامهای error
آمده است.

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-23
cargo build
copy *only* the final `error` block from the errors
-->

```text
error[E0277]: `dyn Future<Output = ()>` cannot be unpinned
  --> src/main.rs:48:33
   |
48 |         trpl::join_all(futures).await;
   |                                 ^^^^^ the trait `Unpin` is not implemented for `dyn Future<Output = ()>`
   |
   = note: consider using the `pin!` macro
           consider using `Box::pin` if you need to access the pinned value outside of the current scope
   = note: required for `Box<dyn Future<Output = ()>>` to implement `Future`
note: required by a bound in `futures_util::future::join_all::JoinAll`
  --> file:///home/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/futures-util-0.3.30/src/future/join_all.rs:29:8
   |
27 | pub struct JoinAll<F>
   |            ------- required by a bound in this struct
28 | where
29 |     F: Future,
   |        ^^^^^^ required by this bound in `JoinAll`
```

note در این پیام error به ما می‌گوید باید از macro `pin!` برای _pin کردن_
valueها استفاده کنیم، که به معنای قرار دادن آن‌ها درون type `Pin` است که
تضمین می‌کند valueها در حافظه move نخواهند شد. پیام error می‌گوید pinning لازم
است زیرا `dyn Future<Output = ()>` باید trait `Unpin` را پیاده‌سازی کند و
در حال حاضر این کار را نمی‌کند.

تابع `trpl::join_all` structی به نام `JoinAll` برمی‌گرداند. آن struct
جنریک روی type `F` است، که محدود شده تا trait `Future` را پیاده‌سازی کند.
await کردن مستقیم یک فیوچر با `await` به‌طور ضمنی فیوچر را pin می‌کند. به
همین دلیل نیاز نداریم همه‌جا که می‌خواهیم فیوچرها را await کنیم از `pin!`
استفاده کنیم.

با این حال، اینجا مستقیماً یک فیوچر را await نمی‌کنیم. در عوض، با پاس دادن
collectionی از فیوچرها به تابع `join_all`، یک فیوچر جدید به نام JoinAll
می‌سازیم. signature تابع `join_all` می‌خواهد typeهای itemهای داخل collection
همه trait `Future` را پیاده‌سازی کنند، و `Box<T>` trait `Future` را فقط در
صورتی پیاده‌سازی می‌کند که `T`ی که wrap می‌کند فیوچری باشد که trait `Unpin`
را پیاده‌سازی می‌کند.

جذب این مقدار زیاد است! برای فهم واقعی آن، بیایید کمی بیشتر به اینکه trait
`Future` واقعاً چگونه کار می‌کند، به‌ویژه دربارهٔ pinning، غوطه‌ور شویم.
دوباره به تعریف trait `Future` نگاه کنید:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    // Required method
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

پارامتر `cx` و type `Context` آن کلید نحوهٔ فهم واقعی runtime از زمان
بررسی هر فیوچر داده‌شده در حالی که همچنان lazy باقی می‌ماند است. باز هم،
جزئیات نحوهٔ کار آن خارج از scope این فصل است و عموماً فقط وقتی پیاده‌سازی
`Future` سفارشی می‌نویسید باید به آن فکر کنید. در عوض تمرکز می‌کنیم روی type
برای `self`، زیرا این اولین بار است که متدی می‌بینیم که `self` در آن type
annotation دارد. یک type annotation برای `self` مانند type annotationها برای
دیگر پارامترهای تابع کار می‌کند اما با دو تفاوت کلیدی:

- به راست می‌گوید `self` برای فراخوانی متد باید چه type باشد.
- نمی‌تواند هر type دلخواهی باشد. محدود به typeای است که متد روی آن پیاده‌سازی
  شده، reference یا smart pointer به آن type، یا `Pin`ای که یک reference به آن
  type را wrap می‌کند.

در [فصل ۱۸][ch-18]<!-- ignore --> بیشتر دربارهٔ این syntax خواهیم دید.
فعلاً کافی است بدانیم اگر بخواهیم یک فیوچر را poll کنیم تا ببینیم `Pending`
است یا `Ready(Output)`، به یک mutable reference wrapشده با `Pin` به type
نیاز داریم.

`Pin` یک wrapper برای typeهای pointer-like مانند `&`، `&mut`، `Box` و `Rc`
است. (از نظر فنی، `Pin` با typeهایی کار می‌کند که traitهای `Deref` یا
`DerefMut` را پیاده‌سازی می‌کنند، اما این عملاً معادل کار کردن فقط با
referenceها و smart pointerهاست.) `Pin` خود یک pointer نیست و هیچ رفتار خاص خود
مانند `Rc` و `Arc` با reference counting ندارد؛ صرفاً ابزاری است که کامپایلر
می‌تواند برای اعمال constraintها روی استفاده از pointerها به‌کار برد.

با یادآوری اینکه `await` بر حسب فراخوانیهای `poll` پیاده‌سازی شده، شروع
به توضیح پیام errorی می‌کند که پیشتر دیدیم، اما آن دربارهٔ `Unpin` بود نه
`Pin`. پس `Pin` دقیقاً چگونه با `Unpin` مرتبط است و چرا `Future` برای
فراخوانی `poll` نیاز دارد `self` در یک type `Pin` باشد؟

از پیشتر در این فصل به یاد بیاورید که سری از await pointها در یک فیوچر به
یک state machine کامپایل می‌شوند و کامپایلر تضمین می‌کند آن state machine
همهٔ قواعد عادی راست دربارهٔ ایمنی، از جمله borrowing و ownership را دنبال
کند. برای کارکرد این، راست بررسی می‌کند چه داده‌ای میان یک await point و
await point بعدی یا پایان async block لازم است. سپس variant متناظری در state
machine کامپایل‌شده ایجاد می‌کند. هر variant دسترسی لازم به داده‌ای که در آن
بخش از source code استفاده خواهد شد را به‌دست می‌آورد، چه با گرفتن ownership
آن داده چه با گرفتن یک reference mutable یا immutable به آن.

تا اینجا خوب است: اگر در یک async block هر چیزی دربارهٔ ownership یا
referenceها اشتباه کنیم، borrow checker به ما خواهد گفت. وقتی می‌خواهیم فیوچر
متناظر با آن block را جابه‌جا کنیم—مانند move کردنش به یک `Vec` برای پاس دادن
به `join_all`—چیزها پیچیده‌تر می‌شوند.

وقتی فیوچری را move می‌کنیم—چه با push کردنش به یک data structure برای
استفاده به‌عنوان iterator با `join_all` چه با return کردنش از یک function—در
واقع به معنای move کردن state machineای است که راست برای ما می‌سازد. و برخلاف
بیشتر typeهای دیگر در راست، فیوچرهایی که راست برای async blockها می‌سازد
می‌توانند به referenceهایی به خودشان در fieldهای هر variant داده‌شده ختم شوند،
همان‌طور که در تصویر ساده‌شده در شکل 17-4 نشان داده شده است.

<figure>

<img alt="A single-column, three-row table representing a future, fut1, which has data values 0 and 1 in the first two rows and an arrow pointing from the third row back to the second row, representing an internal reference within the future." src="img/trpl17-04.svg" class="center" />

<figcaption>شکل 17-4: یک type دادهٔ self-referential</figcaption>

</figure>

با این حال، به‌طور پیش‌فرض، هر objectی که reference به خود دارد move کردنش
unsafe است، زیرا referenceها همیشه به آدرس حافظهٔ واقعی هر چیزی که به آن
اشاره می‌کنند point می‌کنند (شکل 17-5 را ببینید). اگر خود data structure را
move کنید، آن referenceهای داخلی به location قدیمی point خواهند ماند. با این
حال، آن location حافظه اکنون invalid است. برای یک چیز، مقدار آن وقتی تغییراتی
در data structure می‌دهید به‌روز نخواهد شد. برای چیز دیگر—مهم‌تر—رایانه اکنون
آزاد است آن حافظه را برای اهداف دیگر reuse کند! ممکن است بعداً کاملاً
داده‌های unrelated بخوانید.

<figure>

<img alt="Two tables, depicting two futures, fut1 and fut2, each of which has one column and three rows, representing the result of having moved a future out of fut1 into fut2. The first, fut1, is grayed out, with a question mark in each index, representing unknown memory. The second, fut2, has 0 and 1 in the first and second rows and an arrow pointing from its third row back to the second row of fut1, representing a pointer that is referencing the old location in memory of the future before it was moved." src="img/trpl17-05.svg" class="center" />

<figcaption>شکل 17-5: نتیجهٔ unsafe move کردن یک type دادهٔ self-referential</figcaption>

</figure>

از نظر تئوری، کامپایلر راست می‌توانست تلاش کند هر reference به یک object
را وقتی move می‌شود به‌روز کند، اما این می‌توانست overhead کارایی زیادی اضافه
کند، به‌ویژه اگر web کاملی از referenceها نیاز به به‌روزرسانی داشته باشد. اگر
در عوض بتوانیم تضمین کنیم data structure مورد نظر _در حافظه move نمی‌شود_،
نیاز نداشتیم هیچ referenceی را به‌روز کنیم. این دقیقاً چیزی است که borrow
checker راست برای آن است: در کد امن، شما را از move کردن هر itemی با یک
reference فعال به آن بازمی‌دارد.

`Pin` روی آن بنا می‌شود تا تضمین دقیق مورد نیاز ما را بدهد. وقتی یک value را
با wrap کردن یک pointer به آن value در `Pin` _pin_ می‌کنیم، دیگر نمی‌تواند
move شود. بنابراین، اگر `Pin<Box<SomeType>>` داشته باشید، در واقع value
`SomeType` را pin می‌کنید، _نه_ pointer `Box`. شکل 17-6 این فرآیند را نشان
می‌دهد.

<figure>

<img alt="Three boxes laid out side by side. The first is labeled “Pin”, the second “b1”, and the third “pinned”. Within “pinned” is a table labeled “fut”, with a single column; it represents a future with cells for each part of the data structure. Its first cell has the value “0”, its second cell has an arrow coming out of it and pointing to the fourth and final cell, which has the value “1” in it, and the third cell has dashed lines and an ellipsis to indicate there may be other parts to the data structure. All together, the “fut” table represents a future which is self-referential. An arrow leaves the box labeled “Pin”, goes through the box labeled “b1” and terminates inside the “pinned” box at the “fut” table." src="img/trpl17-06.svg" class="center" />

<figcaption>شکل 17-6: pin کردن یک `Box` که به یک type فیوچر self-referential point می‌کند</figcaption>

</figure>

در واقع، pointer `Box` همچنان می‌تواند آزادانه جابه‌جا شود. به یاد داشته
باشید: ما به تضمین اینکه دادهٔ نهایتاً referencedشده در جای خود بماند اهمیت
می‌دهیم. اگر یک pointer جابه‌جا شود، _اما داده‌ای که به آن point می‌کند_ در
همان جا باشد، همان‌طور که در شکل 17-7 آمده، هیچ problem بالقوه‌ای وجود ندارد.
(به‌عنوان یک تمرین مستقل، مستندات typeها و همچنین module `std::pin` را ببینید
و سعی کنید کار کردن آن را با یک `Pin` که یک `Box` را wrap می‌کند درک کنید.)
کلید این است که خود type self-referential نمی‌تواند move شود، زیرا همچنان
pinned است.

<figure>

<img alt="Four boxes laid out in three rough columns, identical to the previous diagram with a change to the second column. Now there are two boxes in the second column, labeled “b1” and “b2”, “b1” is grayed out, and the arrow from “Pin” goes through “b2” instead of “b1”, indicating that the pointer has moved from “b1” to “b2”, but the data in “pinned” has not moved." src="img/trpl17-07.svg" class="center" />

<figcaption>شکل 17-7: move کردن یک `Box` که به یک type فیوچر self-referential point می‌کند</figcaption>

</figure>

با این حال، بیشتر typeها move کردنشان کاملاً امن است، حتی اگر پشت یک
pointer `Pin` باشند. ما فقط وقتی itemها internal reference دارند باید دربارهٔ
pinning فکر کنیم. valueهای primitive مانند اعداد و Booleans امن هستند زیرا
بدیهی است هیچ internal referenceی ندارند. بیشتر typeهایی که به‌طور عادی در
راست با آن‌ها کار می‌کنید نیز همین‌طورند. برای مثال، می‌توانید یک `Vec` را
بدون نگرانی move کنید. با توجه به چیزهایی که تاکنون دیده‌ایم، اگر
`Pin<Vec<String>>` داشته باشید، باید همه چیز را از طریق APIهای امن اما محدود
فراهم‌شده توسط `Pin` انجام دهید، حتی اگر `Vec<String>` همیشه move کردنش
وقتی reference دیگری به آن نباشد امن باشد. به روشی نیاز داریم تا به کامپایلر
بگوییم move کردن itemها در چنین situationهایی خوب است—و اینجاست که `Unpin`
وارد می‌شود.

`Unpin` یک marker trait است، شبیه traitهای `Send` و `Sync` که در فصل ۱۶
دیدیم، و بنابراین هیچ functionality خودش ندارد. marker traitها صرفاً برای گفتن
به کامپایلر وجود دارند که استفاده از type پیاده‌سازی‌کنندهٔ یک trait داده‌شده
در context خاصی امن است. `Unpin` به کامپایلر اطلاع می‌دهد که یک type داده‌شده
نیاز ندارد هیچ تضمینی دربارهٔ اینکه آیا value مورد نظر می‌تواند به‌طور امن
move شود را uphold کند.

<!--
  The inline `<code>` in the next block is to allow the inline `<em>` inside it,
  matching what NoStarch does style-wise, and emphasizing within the text here
  that it is something distinct from a normal type.
-->

همان‌طور که با `Send` و `Sync`، کامپایلر `Unpin` را به‌طور خودکار برای
همهٔ typeهایی که می‌تواند prove کند امن است پیاده‌سازی می‌کند. یک مورد خاص،
باز هم شبیه `Send` و `Sync`، وقتی است که `Unpin` برای یک type پیاده‌سازی
_نشده_ باشد. notation برای این <code>impl !Unpin for <em>SomeType</em></code>
است، که در آن <code><em>SomeType</em></code> نام typeی است که برای امن بودن
هر وقت pointer به آن type در یک `Pin` استفاده شود _باید_ آن تضمینها را uphold
کند.

به عبارت دیگر، دو چیز دربارهٔ رابطهٔ میان `Pin` و `Unpin` باید در ذهن
داشته باشید. اول، `Unpin` case «عادی» است و `!Unpin` case خاص. دوم، اینکه یک
type `Unpin` یا `!Unpin` را پیاده‌سازی می‌کند _فقط_ وقتی که از یک pinned
pointer به آن type استفاده می‌کنید مانند <code>Pin<&mut
<em>SomeType</em>></code> اهمیت دارد.

برای concrete کردن، به یک `String` فکر کنید: length و کاراکترهای Unicode
که آن را تشکیل می‌دهند را دارد. می‌توانیم یک `String` را در `Pin` wrap کنیم،
همان‌طور که در شکل 17-8 دیده می‌شود. با این حال، `String` به‌طور خودکار
`Unpin` را پیاده‌سازی می‌کند، همان‌طور که بیشتر typeهای دیگر در راست.

<figure>

<img alt="A box labeled “Pin” on the left with an arrow going from it to a box labeled “String” on the right. The “String” box contains the data 5usize, representing the length of the string, and the letters “h”, “e”, “l”, “l”, and “o” representing the characters of the string “hello” stored in this String instance. A dotted rectangle surrounds the “String” box and its label, but not the “Pin” box." src="img/trpl17-08.svg" class="center" />

<figcaption>شکل 17-8: pin کردن یک `String`؛ خط چین نشان می‌دهد `String` trait `Unpin` را پیاده‌سازی می‌کند و بنابراین pinned نیست</figcaption>

</figure>

در نتیجه، می‌توانیم کارهایی انجام دهیم که اگر `String` به جای آن `!Unpin`
را پیاده‌سازی می‌کرد illegal بودند، مانند جایگزین کردن یک string با string
دیگر در همان location دقیق در حافظه، همان‌طور که در شکل 17-9 آمده. این قرارداد
`Pin` را نقض نمی‌کند، زیرا `String` هیچ internal referenceی ندارد که move
کردنش را unsafe کند. دقیقاً به همین دلیل `Unpin` را به جای `!Unpin`
پیاده‌سازی می‌کند.

<figure>

<img alt="The same “hello” string data from the previous example, now labeled “s1” and grayed out. The “Pin” box from the previous example now points to a different String instance, one that is labeled “s2”, is valid, has a length of 7usize, and contains the characters of the string “goodbye”. s2 is surrounded by a dotted rectangle because it, too, implements the Unpin trait." src="img/trpl17-09.svg" class="center" />

<figcaption>شکل 17-9: جایگزین کردن `String` با یک `String` کاملاً متفاوت در حافظه</figcaption>

</figure>

اکنون به اندازهٔ کافی می‌دانیم تا errorهای گزارش‌شده برای آن فراخوانی
`join_all` از Listing 17-23 را بفهمیم. ما ابتدا تلاش کردیم فیوچرهای تولیدشده
توسط async blockها را به `Vec<Box<dyn Future<Output = ()>>>` move کنیم، اما
همان‌طور که دیدیم، آن فیوچرها ممکن است internal reference داشته باشند، بنابراین
به‌طور خودکار `Unpin` را پیاده‌سازی نمی‌کنند. وقتی آن‌ها را pin می‌کنیم،
می‌توانیم resulting type `Pin` را به `Vec` پاس دهیم، با confidence که دادهٔ
underlying در فیوچرها _move نخواهد شد_. Listing 17-24 نشان می‌دهد چگونه کد را
با فراخوانی macro `pin!` در جایی که هر یک از سه فیوچر تعریف می‌شوند و تنظیم
type trait object رفع کنیم.

<Listing number="17-24" caption="pin کردن فیوچرها برای امکان move کردنشان به vector">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-24/src/main.rs:here}}
```

</Listing>

این مثال اکنون compile و run می‌شود و می‌توانیم در runtime فیوچرها را به
vector اضافه یا از آن حذف کنیم و همهٔ آن‌ها را join کنیم.

`Pin` و `Unpin` بیشتر برای ساخت کتابخانه‌های lower-level یا وقتی runtime
خود را می‌سازید مهم هستند، نه برای کد روزمرهٔ راست. با این حال، وقتی این
traitها را در پیامهای error می‌بینید، اکنون ایدهٔ بهتری از چگونگی رفع کد
خود خواهید داشت!

> یادداشت: این ترکیب `Pin` و `Unpin` امکان پیاده‌سازی امن یک کلاس کامل از
> typeهای پیچیده در راست را فراهم می‌کند که در غیر این صورت چون self-referential
> هستند چالش‌برانگیز می‌بودند. typeهایی که `Pin` را نیاز دارند امروزه بیشتر
> در async راست ظاهر می‌شوند، اما هر از گاهی ممکن است در contextهای دیگری هم
> آن‌ها را ببینید.
>
> جزئیات چگونگی کار `Pin` و `Unpin` و قواعدی که باید uphold کنند، به‌طور
> گسترده در مستندات API برای `std::pin` پوشش داده شده است، بنابراین اگر
> علاقه‌مند به یادگیری بیشتر هستید، جای عالی برای شروع است.
>
> اگر می‌خواهید درک کنید چگونه چیزها در زیر پوسته کار می‌کنند، با جزئیات
> بیشتر، به فصل‌های [2][under-the-hood]<!-- ignore --> و
> [4][pinning]<!-- ignore --> از
> [_Asynchronous Programming in Rust_][async-book] مراجعه کنید.

<span id="the-stream-trait"></span>
### trait `Stream`

اکنون که grasp عمیق‌تری از traitهای `Future`، `Pin` و `Unpin` دارید،
می‌توانیم توجه خود را به trait `Stream` معطوف کنیم. همان‌طور که پیشتر در این
فصل یاد گرفتید، streamها شبیه iteratorهای ناهمگام هستند. برخلاف
`Iterator` و `Future`، `Stream` تا زمان نوشتن این متن هیچ تعریفی در
standard library ندارد، اما تعریفی بسیار رایج از crate `futures` وجود دارد که
در سراسر ecosystem استفاده می‌شود.

بیایید پیش از نگاه کردن به اینکه یک trait `Stream` چگونه ممکن است آن‌ها را
با هم merge کند، تعریفهای traitهای `Iterator` و `Future` را مرور کنیم. از
`Iterator`، ایدهٔ یک sequence داریم: متد `next` آن یک `Option<Self::Item>`
فراهم می‌کند. از `Future`، ایدهٔ readiness در طول زمان را داریم: متد `poll`
آن یک `Poll<Self::Output>` فراهم می‌کند. برای نمایش sequenceای از itemهایی که
در طول زمان آماده می‌شوند، trait `Stream`ای تعریف می‌کنیم که آن featureها را
با هم قرار می‌دهد:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>>;
}
```

trait `Stream` یک associated type به نام `Item` برای type itemهایی که stream
تولید می‌کند تعریف می‌کند. این شبیه `Iterator` است، که ممکن است صفر تا بسیاری
item داشته باشد، و برخلاف `Future`، که همیشه یک `Output` واحد دارد، حتی اگر
unit type `()` باشد.

`Stream` همچنین متدی برای گرفتن آن itemها تعریف می‌کند. ما آن را
`poll_next` می‌نامیم، تا روشن باشد که به همان روشی که `Future::poll` انجام
می‌دهد poll می‌کند و sequenceای از itemها را به همان روشی که `Iterator::next`
انجام می‌دهد تولید می‌کند. return type آن `Poll` را با `Option` ترکیب
می‌کند. type بیرونی `Poll` است، زیرا باید برای readiness بررسی شود، دقیقاً
همان‌طور که یک future. type درونی `Option` است، زیرا باید signal دهد که آیا
پیام بیشتری هست، دقیقاً همان‌طور که یک iterator.

چیزی بسیار شبیه این تعریف احتمالاً در نهایت بخشی از standard library راست
خواهد شد. در میانه، بخشی از toolkit بیشتر runtimeهاست، بنابراین می‌توانید به
آن تکیه کنید و هر چیزی که در ادامه پوشش می‌دهیم عموماً باید اعمال شود!

در مثالهایی که در بخش [«Streams: Futures in Sequence»][streams]<!--
ignore --> دیدیم، با این حال، نه از `poll_next` _و نه_ از `Stream` استفاده
نکردیم، بلکه از `next` و `StreamExt` استفاده کردیم. _می‌توانستیم_ مستقیماً با
API `poll_next` کار کنیم با دست‌نویسی state machineهای `Stream` خودمان، البته،
همان‌طور که _می‌توانستیم_ مستقیماً با futureها از طریق متد `poll` آن‌ها کار
کنیم. با این حال استفاده از `await` بسیار nicer است، و trait `StreamExt` متد
`next` را فراهم می‌کند تا بتوانیم دقیقاً همین کار را بکنیم:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-stream-ext/src/lib.rs:here}}
```

<!--
TODO: update this if/when tokio/etc. update their MSRV and switch to using async functions
in traits, since the lack thereof is the reason they do not yet have this.
-->

> یادداشت: تعریف واقعی که پیشتر در این فصل استفاده کردیم کمی متفاوت از این
> به نظر می‌رسد، زیرا از versionهای راستی پشتیبانی می‌کند که هنوز استفاده از
> توابع async در traitها را پشتیبانی نمی‌کردند. در نتیجه، به این شکل است:
>
> ```rust,ignore
> fn next(&mut self) -> Next<'_, Self> where Self: Unpin;
> ```
>
> آن type `Next` یک `struct` است که `Future` را پیاده‌سازی می‌کند و به ما امکان
> می‌دهد lifetime reference به `self` را با `Next<'_, Self>` نام‌گذاری کنیم،
> تا `await` بتواند با این متد کار کند.

trait `StreamExt` همچنین خانهٔ تمام methodهای جالبی است که برای استفاده با
streamها در دسترس‌اند. `StreamExt` به‌طور خودکار برای هر typeای که `Stream`
را پیاده‌سازی می‌کند پیاده‌سازی می‌شود، اما این traitها به‌طور جداگانه تعریف
شده‌اند تا به community امکان iterate کردن روی convenience APIها بدون تأثیر
گذاشتن روی trait بنیادین را بدهند.

در version `StreamExt` استفاده‌شده در crate `trpl`، trait نه تنها متد `next`
را تعریف می‌کند بلکه یک implementation پیش‌فرض از `next` را نیز فراهم
می‌کند که جزئیات فراخوانی `Stream::poll_next` را به‌درستی مدیریت می‌کند. این
به این معناست که حتی وقتی نیاز دارید streaming data type خود را بنویسید،
_فقط_ باید `Stream` را پیاده‌سازی کنید، و سپس هر کسی که از data type شما
استفاده می‌کند می‌تواند `StreamExt` و methodهایش را با آن به‌طور خودکار
استفاده کند.

این همهٔ چیزی است که برای جزئیات lower-level این traitها پوشش می‌دهیم.
برای جمع‌بندی، بیایید بررسی کنیم futureها (شامل streamها)، taskها و threadها
چگونه با هم جور می‌شوند!

[message-passing]: ch17-02-concurrency-with-async.md#sending-data-between-two-tasks-using-message-passing
[ch-18]: ch18-00-oop.html
[async-book]: https://rust-lang.github.io/async-book/
[under-the-hood]: https://rust-lang.github.io/async-book/02_execution/01_chapter.html
[pinning]: https://rust-lang.github.io/async-book/04_pinning/01_chapter.html
[first-async]: ch17-01-futures-and-syntax.html#our-first-async-program
[any-number-futures]: ch17-03-more-futures.html#working-with-any-number-of-futures
[streams]: ch17-04-streams.html
