<span id="macros"></span>
## ماکروها

ما در سراسر این کتاب از ماکروهایی مانند `println!` استفاده کرده‌ایم، اما هنوز به‌طور کامل بررسی نکرده‌ایم که ماکرو چیست و چگونه کار می‌کند. اصطلاح _ماکرو_ به خانواده‌ای از ویژگی‌ها در راست اشاره دارد—ماکروهای declarative با `macro_rules!` و سه kind ماکروی procedural:

- ماکروهای سفارشی `#[derive]` که کدی را مشخص می‌کنند که با attribute `derive` روی structها و enumها اضافه می‌شود
- ماکروهای attribute-like که attributeهای سفارشی تعریف می‌کنند که روی هر item قابل استفاده‌اند
- ماکروهای function-like که مانند فراخوانی تابع به نظر می‌رسند اما روی tokenهای مشخص‌شده به‌عنوان آرگومان خود کار می‌کنند

هر یک از این‌ها را به ترتیب بررسی می‌کنیم، اما ابتدا بیایید ببینیم وقتی قبلاً تابع داریم چرا اصلاً به ماکروها نیاز داریم.

<span id="the-difference-between-macros-and-functions"></span>
### تفاوت میان ماکروها و توابع

در ماهیت، ماکروها راهی برای نوشتن کدی هستند که کد دیگری تولید می‌کند، که به آن _metaprogramming_ می‌گویند. در پیوست C، attribute `derive` را بحث می‌کنیم که پیاده‌سازی انواع traitها را برای شما تولید می‌کند. ما همچنین از ماکروهای `println!` و `vec!` در سراسر کتاب استفاده کرده‌ایم. همهٔ این ماکروها _expand_ می‌شوند تا کد بیشتری نسبت به کدی که دستی نوشته‌اید تولید کنند.

Metaprogramming برای کاهش مقدار کدی که باید بنویسید و نگهداری کنید مفید است، که یکی از نقش‌های توابع نیز هست. با این حال، ماکروها قدرت‌های اضافی‌ای دارند که توابع ندارند.

یک signature تابع باید تعداد و نوع پارامترهای تابع را اعلان کند. ماکروها، از سوی دیگر، می‌توانند تعداد متغیری پارامتر بگیرند: ما می‌توانیم `println!("hello")` را با یک آرگومان یا `println!("hello {}", name)` را با دو آرگومان فراخوانی کنیم. همچنین، ماکروها پیش از آنکه کامپایلر معنای کد را تفسیر کند expand می‌شوند، بنابراین یک ماکرو می‌تواند برای مثال یک trait را روی یک type مشخص پیاده‌سازی کند. یک تابع نمی‌تواند، زیرا در زمان اجرا فراخوانی می‌شود و یک trait باید در زمان کامپایل پیاده‌سازی شود.

downside پیاده‌سازی یک ماکرو به‌جای یک تابع این است که تعریف‌های ماکرو پیچیده‌تر از تعریف‌های تابع هستند زیرا در حال نوشتن کد راستی هستید که کد راست تولید می‌کند. به دلیل این indirection، تعریف‌های ماکرو عموماً خواندن، فهمیدن و نگهداری‌شان نسبت به تعریف‌های تابع دشوارتر است.

تفاوت مهم دیگر میان ماکروها و توابع این است که باید ماکروها را تعریف کنید یا پیش از فراخوانی آن‌ها در یک فایل به scope بیاورید، در مقابل توابعی که می‌توانید هر جایی تعریف و هر جایی فراخوانی کنید.

<!-- Old headings. Do not remove or links may break. -->

<a id="declarative-macros-with-macro_rules-for-general-metaprogramming"></a>

<span id="declarative-macros-for-general-metaprogramming"></span>
### ماکروهای Declarative برای Metaprogramming عمومی

رایج‌ترین شکل ماکروها در راست _ماکروی declarative_ است. این‌ها گاهی «macros by example»، «ماکروهای `macro_rules!`» یا صرفاً «ماکروها» نیز خوانده می‌شوند. در هستهٔ خود، ماکروهای declarative به شما اجازه می‌دهند چیزی شبیه یک عبارت `match` راست بنویسید. همان‌طور که در فصل ۶ بحث کردیم، عبارت‌های `match` ساختارهای کنترلی هستند که یک عبارت می‌گیرند، مقدار نتیجهٔ عبارت را با patternها مقایسه می‌کنند و سپس کد مرتبط با pattern منطبق را اجرا می‌کنند. ماکروها نیز یک مقدار را با patternهایی مقایسه می‌کنند که به کد خاصی مرتبط هستند: در این situation، مقدار همان کد منبع راست literal است که به ماکرو پاس داده می‌شود؛ patternها با ساختار آن کد منبع مقایسه می‌شوند؛ و کد مرتبط با هر pattern، هنگام انطباق، جایگزین کد پاس‌داده‌شده به ماکرو می‌شود. همهٔ این‌ها در زمان کامپایل رخ می‌دهد.

برای تعریف یک ماکرو، از construct `macro_rules!` استفاده می‌کنید. بیایید نحوهٔ استفاده از `macro_rules!` را با نگاه به نحوهٔ تعریف ماکروی `vec!` کاوش کنیم. فصل ۸ پوشش داد چگونه می‌توانیم از ماکروی `vec!` برای ایجاد یک vector جدید با مقادیر خاص استفاده کنیم. برای مثال، ماکروی زیر یک vector جدید حاوی سه integer ایجاد می‌کند:

```rust
let v: Vec<u32> = vec![1, 2, 3];
```

همچنین می‌توانیم از ماکروی `vec!` برای ساختن یک vector از دو integer یا یک vector از پنج string slice استفاده کنیم. نمی‌توانستیم برای انجام همین کار از تابع استفاده کنیم زیرا از قبل تعداد یا نوع مقادیر را نمی‌دانستیم.

Listing 20-35 یک تعریف کمی ساده‌شده از ماکروی `vec!` را نشان می‌دهد.

<Listing number="20-35" file-name="src/lib.rs" caption="A simplified version of the `vec!` macro definition">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-35/src/lib.rs}}
```

</Listing>

> نکته: تعریف واقعی ماکروی `vec!` در کتابخانهٔ استاندارد شامل کدی برای pre-allocate کردن مقدار صحیح حافظه از پیش است. آن کد یک optimization است که برای ساده‌تر کردن مثال اینجا نمی‌گنجانیم.

annotation `#[macro_export]` نشان می‌دهد این ماکرو باید هر زمان که crateای که ماکرو در آن تعریف شده به scope آورده می‌شود در دسترس باشد. بدون این annotation، ماکرو نمی‌تواند به scope آورده شود.

سپس تعریف ماکرو را با `macro_rules!` و نام ماکرویی که تعریف می‌کنیم _بدون_ علامت تعجب شروع می‌کنیم. نام، در اینجا `vec`، با آکولادهایی دنبال می‌شود که body تعریف ماکرو را نشان می‌دهند.

ساختار در body `vec!` شبیه ساختار یک عبارت `match` است. اینجا یک arm با pattern `( $( $x:expr ),* )` داریم که با `=>` و بلوک کد مرتبط با این pattern دنبال می‌شود. اگر pattern منطبق شود، بلوک کد مرتبط emit خواهد شد. با توجه به اینکه این تنها pattern در این ماکرو است، فقط یک راه معتبر برای انطباق وجود دارد؛ هر pattern دیگری به خطا منجر می‌شود. ماکروهای پیچیده‌تر بیش از یک arm خواهند داشت.

syntax pattern معتبر در تعریف‌های ماکرو متفاوت از syntax pattern پوشش‌داده‌شده در فصل ۱۹ است زیرا patternهای ماکرو با ساختار کد راست مقایسه می‌شوند نه مقادیر. بیایید بررسی کنیم قطعات pattern در Listing 20-29 به چه معنا هستند؛ برای syntax کامل pattern ماکرو، [Rust Reference][ref] را ببینید.

ابتدا از یک مجموعه پرانتز برای encompass کردن کل pattern استفاده می‌کنیم. از علامت دلار (`$`) برای اعلان یک متغیر در سیستم ماکرو استفاده می‌کنیم که کد راست منطبق با pattern را در خود نگه می‌دارد. علامت دلار روشن می‌کند این یک متغیر ماکرو است در مقابل یک متغیر معمولی راست. سپس یک مجموعه پرانتز می‌آید که مقادیر منطبق با pattern درون پرانتزها را برای استفاده در کد جایگزینی capture می‌کند. درون `$()` عبارت `$x:expr` است که هر عبارت راست را match می‌کند و نام `$x` را به عبارت می‌دهد.

کاما بعد از `$()` نشان می‌دهد یک کاراکتر کاما literal باید بین هر instance کدی که با کد در `$()` منطبق می‌شود ظاهر شود. `*` مشخص می‌کند pattern صفر یا بیشتر از هر چیزی که قبل از `*` می‌آید را match می‌کند.

وقتی این ماکرو را با `vec![1, 2, 3];` فراخوانی می‌کنیم، pattern `$x` سه بار با سه عبارت `1`، `2` و `3` منطبق می‌شود.

حالا به pattern در body کد مرتبط با این arm نگاه کنیم: `temp_vec.push()` درون `$()*` برای هر بخشی که با `$()` در pattern منطبق می‌شود، صفر یا بیشتر بار بسته به تعداد بارهایی که pattern منطبق می‌شود تولید می‌شود. `$x` با هر عبارت منطبق جایگزین می‌شود. وقتی این ماکرو را با `vec![1, 2, 3];` فراخوانی می‌کنیم، کد تولیدشده که جایگزین این فراخوانی ماکرو می‌شود به شکل زیر خواهد بود:

```rust,ignore
{
    let mut temp_vec = Vec::new();
    temp_vec.push(1);
    temp_vec.push(2);
    temp_vec.push(3);
    temp_vec
}
```

ماکرویی تعریف کرده‌ایم که می‌تواند هر تعداد آرگومان از هر نوع را بگیرد و کدی برای ایجاد یک vector حاوی عناصر مشخص‌شده تولید کند.

برای یادگیری بیشتر دربارهٔ نوشتن ماکروها، به مستندات آنلاین یا منابع دیگر مانند [«The Little Book of Rust Macros»][tlborm] که توسط Daniel Keep شروع و توسط Lukas Wirth ادامه یافته مراجعه کنید.

<span id="procedural-macros-for-generating-code-from-attributes"></span>
### ماکروهای Procedural برای تولید کد از Attributeها

دومین شکل ماکروها ماکروی procedural است که بیشتر مانند تابع عمل می‌کند (و نوعی procedure است). _ماکروهای procedural_ کدی را به‌عنوان ورودی می‌گیرند، روی آن کد عمل می‌کنند و کدی را به‌عنوان خروجی تولید می‌کنند به‌جای اینکه مانند ماکروهای declarative با patternها مقایسه کنند و کد را با کد دیگر جایگزین کنند. سه kind ماکروی procedural عبارتند از `derive` سفارشی، attribute-like و function-like که همه به شکلی مشابه کار می‌کنند.

هنگام ایجاد ماکروهای procedural، تعریف‌ها باید در crate خودشان با یک crate type خاص قرار گیرند. این به دلایل فنی پیچیده‌ای است که امیدواریم در آینده حذف کنیم. در Listing 20-36، نحوهٔ تعریف یک ماکروی procedural را نشان می‌دهیم، که `some_attribute` placeholderی برای استفاده از یک variety خاص ماکرو است.

<Listing number="20-36" file-name="src/lib.rs" caption="An example of defining a procedural macro">

```rust,ignore
use proc_macro::TokenStream;

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
```

</Listing>

تابعی که یک ماکروی procedural تعریف می‌کند یک `TokenStream` را به‌عنوان ورودی می‌گیرد و یک `TokenStream` را به‌عنوان خروجی تولید می‌کند. نوع `TokenStream` توسط crate `proc_macro` که همراه راست آمده تعریف شده و نمایانگر یک دنبالهٔ token است. این هستهٔ ماکرو است: کد منبعی که ماکرو روی آن کار می‌کند ورودی `TokenStream` را تشکیل می‌دهد و کدی که ماکرو تولید می‌کند خروجی `TokenStream` است. تابع همچنین یک attribute متصل دارد که مشخص می‌کند چه kind ماکروی proceduralی ایجاد می‌کنیم. می‌توانیم چندین kind ماکروی procedural را در یک crate داشته باشیم.

بیایید به kindهای مختلف ماکروهای procedural نگاه کنیم. با یک ماکروی `derive` سفارشی شروع می‌کنیم و سپس dissimilarities کوچکی که دیگر شکل‌ها را متفاوت می‌سازند توضیح می‌دهیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="how-to-write-a-custom-derive-macro"></a>

<span id="custom-derive-macros"></span>
### ماکروهای `derive` سفارشی

بیایید یک crate به نام `hello_macro` بسازیم که یک trait به نام `HelloMacro` با یک associated function به نام `hello_macro` تعریف می‌کند. به‌جای اینکه کاربرانمان را مجبور کنیم trait `HelloMacro` را برای هر یک از typeهایشان پیاده‌سازی کنند، یک ماکروی procedural فراهم می‌کنیم تا کاربران بتوانند type خود را با `#[derive(HelloMacro)]` annotate کنند تا پیاده‌سازی پیش‌فرض function `hello_macro` را بگیرند. پیاده‌سازی پیش‌فرض `Hello, Macro! My name is TypeName!` را چاپ می‌کند که `TypeName` نام typeای است که این trait روی آن تعریف شده. به عبارت دیگر، crateای می‌نویسیم که به برنامه‌نویس دیگری امکان می‌دهد کدی مانند Listing 20-37 با استفاده از crate ما بنویسد.

<Listing number="20-37" file-name="src/main.rs" caption="The code a user of our crate will be able to write when using our procedural macro">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-37/src/main.rs}}
```

</Listing>

این کد وقتی کارمان تمام شود `Hello, Macro! My name is Pancakes!` را چاپ خواهد کرد. اولین گام ساختن یک library crate جدید است، به این شکل:

```console
$ cargo new hello_macro --lib
```

سپس، در Listing 20-38، trait `HelloMacro` و associated function آن را تعریف می‌کنیم.

<Listing file-name="src/lib.rs" number="20-38" caption="A simple trait that we will use with the `derive` macro">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-38/hello_macro/src/lib.rs}}
```

</Listing>

یک trait و function آن را داریم. در این نقطه، کاربر crate ما می‌توانست trait را برای رسیدن به functionality مطلوب پیاده‌سازی کند، همان‌طور که در Listing 20-39.

<Listing number="20-39" file-name="src/main.rs" caption="How it would look if users wrote a manual implementation of the `HelloMacro` trait">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-39/pancakes/src/main.rs}}
```

</Listing>

با این حال، آن‌ها باید implementation block را برای هر typeای که می‌خواستند با `hello_macro` استفاده کنند می‌نوشتند؛ ما می‌خواهیم آن‌ها را از انجام این کار معاف کنیم.

علاوه بر این، هنوز نمی‌توانیم به function `hello_macro` یک default implementation بدهیم که نام typeای که trait روی آن پیاده‌سازی شده را چاپ کند: راست قابلیت reflection ندارد، بنابراین نمی‌تواند نام type را در زمان اجرا جستجو کند. به ماکرویی نیاز داریم تا کد را در زمان کامپایل تولید کند.

گام بعدی تعریف ماکروی procedural است. در زمان نوشتن این متن، ماکروهای procedural باید در crate خودشان باشند. در نهایت ممکن است این محدودیت برداشته شود. قرارداد برای ساختاردهی crateها و macro crateها به این شکل است: برای crateای به نام `foo`، یک macro crate `derive` سفارشی به نام `foo_derive` خوانده می‌شود. بیایید یک crate جدید به نام `hello_macro_derive` درون پروژهٔ `hello_macro` خود شروع کنیم:

```console
$ cargo new hello_macro_derive --lib
```

دو crate ما به‌طور نزدیک مرتبط هستند، بنابراین macro crate procedural را درون پوشهٔ crate `hello_macro` خود ایجاد می‌کنیم. اگر تعریف trait را در `hello_macro` تغییر دهیم، باید پیاده‌سازی ماکروی procedural را در `hello_macro_derive` نیز تغییر دهیم. دو crate باید به‌طور جداگانه منتشر شوند و برنامه‌نویسانی که از این crateها استفاده می‌کنند باید هر دو را به‌عنوان dependency اضافه و هر دو را به scope بیاورند. می‌توانستیم به‌جای آن crate `hello_macro` را وادار کنیم از `hello_macro_derive` به‌عنوان dependency استفاده کند و کد ماکروی procedural را re-export کند. با این حال، شیوهٔ ساختاردهی پروژه‌مان این امکان را فراهم می‌کند که برنامه‌نویسان حتی اگر functionality `derive` را نخواهند بتوانند از `hello_macro` استفاده کنند.

باید crate `hello_macro_derive` را به‌عنوان یک procedural macro crate اعلان کنیم. همچنین به functionality crateهای `syn` و `quote` نیاز خواهیم داشت، همان‌طور که کمی بعد خواهید دید، بنابراین باید آن‌ها را به‌عنوان dependency اضافه کنیم. موارد زیر را به فایل _Cargo.toml_ برای `hello_macro_derive` اضافه کنید:

<Listing file-name="hello_macro_derive/Cargo.toml">

```toml
{{#include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/Cargo.toml:6:12}}
```

</Listing>

برای شروع تعریف ماکروی procedural، کد در Listing 20-40 را در فایل _src/lib.rs_ خود برای crate `hello_macro_derive` قرار دهید. توجه کنید این کد تا وقتی definition برای function `impl_hello_macro` اضافه نکنیم کامپایل نمی‌شود.

<Listing number="20-40" file-name="hello_macro_derive/src/lib.rs" caption="Code that most procedural macro crates will require in order to process Rust code">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/src/lib.rs}}
```

</Listing>

توجه کنید کد را به function `hello_macro_derive`، که مسئول parsing `TokenStream` است، و function `impl_hello_macro`، که مسئول transform کردن syntax tree است تقسیم کرده‌ایم: این نوشتن یک ماکروی procedural را راحت‌تر می‌کند. کد در function بیرونی (در اینجا `hello_macro_derive`) برای تقریباً هر macro crate proceduralی که می‌بینید یا ایجاد می‌کنید یکسان خواهد بود. کدی که در body function درونی (در اینجا `impl_hello_macro`) مشخص می‌کنید بسته به purpose ماکروی procedural شما متفاوت خواهد بود.

سه crate جدید معرفی کردیم: `proc_macro`، [`syn`][syn]<!-- ignore --> و [`quote`][quote]<!-- ignore -->. crate `proc_macro` همراه راست می‌آید، بنابراین نیاز نبود آن را به dependencyها در _Cargo.toml_ اضافه کنیم. crate `proc_macro` API کامپایلر است که به ما اجازه می‌دهد کد راست را از کد خود بخوانیم و manipulate کنیم.

crate `syn` کد راست را از یک string به یک data structure parse می‌کند که می‌توانیم روی آن عملیات انجام دهیم. crate `quote` data structureهای `syn` را دوباره به کد راست تبدیل می‌کند. این crateها parse کردن هر نوع کد راستی که ممکن است بخواهیم مدیریت کنیم را بسیار ساده‌تر می‌کنند: نوشتن یک parser کامل برای کد راست کار ساده‌ای نیست.

function `hello_macro_derive` وقتی کاربر کتابخانهٔ ما `#[derive(HelloMacro)]` را روی یک type مشخص می‌کند فراخوانی خواهد شد. این ممکن است زیرا function `hello_macro_derive` را در اینجا با `proc_macro_derive` annotate کرده‌ایم و نام `HelloMacro` را مشخص کرده‌ایم که با نام trait ما مطابقت دارد؛ این قراردادی است که بیشتر ماکروهای procedural از آن پیروی می‌کنند.

function `hello_macro_derive` ابتدا `input` را از `TokenStream` به یک data structure تبدیل می‌کند که سپس می‌توانیم آن را interpret کنیم و عملیات روی آن انجام دهیم. اینجا `syn` به کار می‌آید. function `parse` در `syn` یک `TokenStream` می‌گیرد و یک struct `DeriveInput` برمی‌گرداند که کد راست parse‌شده را نمایندگی می‌کند. Listing 20-41 بخش‌های مرتبط struct `DeriveInput` را نشان می‌دهد که از parsing string `struct Pancakes;` به دست می‌آوریم.

<Listing number="20-41" caption="The `DeriveInput` instance we get when parsing the code that has the macro’s attribute in Listing 20-37">

```rust,ignore
DeriveInput {
    // --snip--

    ident: Ident {
        ident: "Pancakes",
        span: #0 bytes(95..103)
    },
    data: Struct(
        DataStruct {
            struct_token: Struct,
            fields: Unit,
            semi_token: Some(
                Semi
            )
        }
    )
}
```

</Listing>

fieldهای این struct نشان می‌دهند کد راستی که parse کرده‌ایم یک unit struct با `ident` (_identifier_، به معنی نام) `Pancakes` است. fieldهای بیشتری روی این struct برای توصیف انواع کد راست وجود دارند؛ برای اطلاعات بیشتر [`syn` documentation for `DeriveInput`][syn-docs] را بررسی کنید.

به‌زودی function `impl_hello_macro` را تعریف می‌کنیم که جایی است که کد راست جدیدی را که می‌خواهیم include کنیم می‌سازیم. اما پیش از آن، توجه کنید خروجی ماکروی `derive` ما نیز یک `TokenStream` است. `TokenStream` برگردانده‌شده به کدی که کاربران crate ما می‌نویسند اضافه می‌شود، بنابراین وقتی crate خود را کامپایل می‌کنند، functionality اضافی‌ای را که در `TokenStream` تغییریافته فراهم می‌کنیم دریافت خواهند کرد.

ممکن است متوجه شده باشید که ما `unwrap` را فراخوانی می‌کنیم تا باعث panic function `hello_macro_derive` شویم اگر فراخوانی function `syn::parse` در اینجا شکست بخورد. ضروری است ماکروی procedural ما در صورت خطا panic کند زیرا functionهای `proc_macro_derive` باید به‌جای `Result` یک `TokenStream` برگردانند تا با procedural macro API conform شوند. ما این مثال را با استفاده از `unwrap` ساده کرده‌ایم؛ در کد production، باید پیام‌های خطای خاص‌تری دربارهٔ آنچه اشتباه رفته با استفاده از `panic!` یا `expect` فراهم کنید.

اکنون که کد برای تبدیل کد راست annotate‌شده از یک `TokenStream` به یک instance `DeriveInput` را داریم، بیایید کدی که trait `HelloMacro` را روی type annotate‌شده پیاده‌سازی می‌کند تولید کنیم، همان‌طور که در Listing 20-42 نشان داده شده.

<Listing number="20-42" file-name="hello_macro_derive/src/lib.rs" caption="Implementing the `HelloMacro` trait using the parsed Rust code">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-42/hello_macro/hello_macro_derive/src/lib.rs:here}}
```

</Listing>

یک instance struct `Ident` حاوی نام (identifier) type annotate‌شده را با استفاده از `ast.ident` می‌گیریم. struct در Listing 20-41 نشان می‌دهد وقتی function `impl_hello_macro` را روی کد در Listing 20-37 اجرا می‌کنیم، `ident`ای که می‌گیریم field `ident` با مقدار `"Pancakes"` خواهد داشت. بنابراین، متغیر `name` در Listing 20-42 حاوی یک instance struct `Ident` خواهد بود که وقتی چاپ می‌شود string `"Pancakes"` خواهد بود، نام struct در Listing 20-37.

ماکروی `quote!` به ما اجازه می‌دهد کد راستی را که می‌خواهیم برگردانیم تعریف کنیم. کامپایلر چیزی متفاوت از نتیجهٔ مستقیم اجرای ماکروی `quote!` انتظار دارد، بنابراین باید آن را به `TokenStream` تبدیل کنیم. این کار را با فراخوانی method `into` انجام می‌دهیم که این representation میانی را consume می‌کند و مقداری از نوع `TokenStream` مورد نیاز برمی‌گرداند.

ماکروی `quote!` همچنین برخی templating mechanicهای بسیار جالب فراهم می‌کند: می‌توانیم `#name` وارد کنیم و `quote!` آن را با مقدار متغیر `name` جایگزین می‌کند. حتی می‌توانید تکراری شبیه به نحوهٔ کار ماکروهای معمولی انجام دهید. برای معرفی جامع، [docs crate `quote`][quote-docs] را بررسی کنید.

می‌خواهیم ماکروی procedural ما یک پیاده‌سازی از trait `HelloMacro` برای typeای که کاربر annotate کرده تولید کند، که می‌توانیم با استفاده از `#name` آن را بگیریم. پیاده‌سازی trait یک function `hello_macro` دارد که body آن functionalityای را که می‌خواهیم فراهم کنیم در خود دارد: چاپ `Hello, Macro! My name is` و سپس نام type annotate‌شده.

ماکروی `stringify!` استفاده‌شده در اینجا built into راست است. یک عبارت راست مانند `1 + 2` را می‌گیرد و در زمان کامپایل عبارت را به یک string literal مانند `"1 + 2"` تبدیل می‌کند. این با `format!` یا `println!` متفاوت است که ماکروهایی هستند که عبارت را evaluate می‌کنند و سپس نتیجه را به `String` تبدیل می‌کنند. احتمال وجود دارد که ورودی `#name` یک expression برای چاپ literal باشد، بنابراین از `stringify!` استفاده می‌کنیم. استفاده از `stringify!` همچنین با تبدیل `#name` به یک string literal در زمان کامپایل یک allocation را ذخیره می‌کند.

در این نقطه، `cargo build` باید در هر دو `hello_macro` و `hello_macro_derive` با موفقیت کامل شود. بیایید این crateها را به کد در Listing 20-37 وصل کنیم تا ماکروی procedural را در عمل ببینیم! یک پروژهٔ باینری جدید در پوشهٔ _projects_ خود با استفاده از `cargo new pancakes` ایجاد کنید. باید `hello_macro` و `hello_macro_derive` را به‌عنوان dependency در _Cargo.toml_ crate `pancakes` اضافه کنیم. اگر نسخه‌های خود از `hello_macro` و `hello_macro_derive` را در [crates.io](https://crates.io/)<!-- ignore --> منتشر می‌کنید، آن‌ها dependencyهای معمولی خواهند بود؛ اگر نه، می‌توانید آن‌ها را به‌عنوان `path` dependency به شکل زیر مشخص کنید:

```toml
{{#include ../listings/ch20-advanced-features/no-listing-21-pancakes/pancakes/Cargo.toml:6:8}}
```

کد در Listing 20-37 را در _src/main.rs_ قرار دهید و `cargo run` را اجرا کنید: باید `Hello, Macro! My name is Pancakes!` را چاپ کند. پیاده‌سازی trait `HelloMacro` از ماکروی procedural بدون اینکه crate `pancakes` نیاز به پیاده‌سازی آن داشته باشد include شد؛ `#[derive(HelloMacro)]` پیاده‌سازی trait را اضافه کرد.

در ادامه، بیایید بررسی کنیم دیگر kindهای ماکروهای procedural چگونه از ماکروهای `derive` سفارشی متفاوت هستند.

<span id="attribute-like-macros"></span>
### ماکروهای Attribute-Like

ماکروهای attribute-like شبیه ماکروهای `derive` سفارشی هستند، اما به‌جای تولید کد برای attribute `derive`، به شما اجازه می‌دهند attributeهای جدید ایجاد کنید. آن‌ها همچنین flexibleتر هستند: `derive` فقط برای structها و enumها کار می‌کند؛ attributeها می‌توانند روی itemهای دیگر نیز اعمال شوند، مانند توابع. در اینجا مثالی از استفاده از یک ماکروی attribute-like است. فرض کنید attributeای به نام `route` دارید که هنگام استفاده از یک web application framework روی توابع annotate می‌کند:

```rust,ignore
#[route(GET, "/")]
fn index() {
```

این attribute `#[route]` توسط framework به‌عنوان یک ماکروی procedural تعریف می‌شود. Signature function تعریف ماکرو به این شکل خواهد بود:

```rust,ignore
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

اینجا دو پارامتر از نوع `TokenStream` داریم. اولی برای محتوای attribute است: بخش `GET, "/"`. دومی body itemی است که attribute به آن متصل شده: در اینجا `fn index() {}` و بقیهٔ body تابع.

به‌جز این، ماکروهای attribute-like به همان شیوهٔ ماکروهای `derive` سفارشی کار می‌کنند: یک crate با crate type `proc-macro` ایجاد می‌کنید و functionی پیاده‌سازی می‌کنید که کد مورد نظر شما را تولید می‌کند!

<span id="function-like-macros"></span>
### ماکروهای Function-Like

ماکروهای function-like ماکروهایی تعریف می‌کنند که مانند فراخوانی تابع به نظر می‌رسند. مشابه ماکروهای `macro_rules!`، آن‌ها flexibleتر از توابع هستند؛ برای مثال، می‌توانند تعداد نامعلومی آرگومان بگیرند. با این حال، ماکروهای `macro_rules!` فقط با syntax match-like که در بخش [«ماکروهای Declarative برای Metaprogramming عمومی»][decl]<!-- ignore --> پیشتر بحث کردیم قابل تعریف هستند. ماکروهای function-like یک پارامتر `TokenStream` می‌گیرند و تعریف آن‌ها آن `TokenStream` را با استفاده از کد راست manipulate می‌کند، همان‌طور که دو نوع دیگر ماکروهای procedural انجام می‌دهند. مثالی از یک ماکروی function-like، ماکروی `sql!` است که ممکن است به این شکل فراخوانی شود:

```rust,ignore
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

این ماکرو statement SQL داخل خود را parse می‌کند و بررسی می‌کند که syntactically درست است، که processing بسیار پیچیده‌تری نسبت به کاری است که یک ماکروی `macro_rules!` می‌تواند انجام دهد. ماکروی `sql!` به این شکل تعریف می‌شود:

```rust,ignore
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

این تعریف شبیه signature ماکروی `derive` سفارشی است: tokenهایی را که درون پرانتزها هستند دریافت می‌کنیم و کدی را که می‌خواستیم تولید کنیم برمی‌گردانیم.

<span id="summary"></span>
## خلاصه

فوف! حالا چند ویژگی راست در جعبه‌ابزار خود دارید که احتمالاً اغلب از آن‌ها استفاده نمی‌کنید، اما می‌دانید در circumstanceهای بسیار خاص در دسترس هستند. ما چند موضوع پیچیده معرفی کردیم تا وقتی آن‌ها را در پیشنهادهای پیام خطا یا در کد دیگران می‌بینید، بتوانید این مفاهیم و syntax را بشناسید. از این فصل به‌عنوان referenceای برای هدایت به سمت راه‌حل‌ها استفاده کنید.

در ادامه، همهٔ چیزهایی که در سراسر کتاب بحث کردیم را به عمل درمی‌آوریم و یک پروژهٔ دیگر انجام می‌دهیم!

[ref]: ../reference/macros-by-example.html
[tlborm]: https://veykril.github.io/tlborm/
[syn]: https://crates.io/crates/syn
[quote]: https://crates.io/crates/quote
[syn-docs]: https://docs.rs/syn/2.0/syn/struct.DeriveInput.html
[quote-docs]: https://docs.rs/quote
[decl]: #declarative-macros-with-macro_rules-for-general-metaprogramming
