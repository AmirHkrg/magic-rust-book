<!-- Old headings. Do not remove or links may break. -->

<a id="closures-anonymous-functions-that-can-capture-their-environment"></a>
<a id="closures-anonymous-functions-that-capture-their-environment"></a>

<span id="closures"></span>
## کلوژرها

کلوژرهای راست توابع بی‌نامی هستند که می‌توانید در یک متغیر ذخیره کنید یا به‌عنوان آرگومان به دیگر توابع پاس دهید. می‌توانید کلوژر را در یک جا ایجاد کنید و سپس آن را جای دیگری فراخوانی کنید تا در context متفاوتی ارزیابی شود. برخلاف توابع، کلوژرها می‌توانند مقادیر را از scopeای که در آن تعریف شده‌اند capture کنند. ما نشان خواهیم داد که چگونه این ویژگی‌های کلوژر امکان بازاستفاده از کد و سفارشی‌سازی behavior را فراهم می‌کنند.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-an-abstraction-of-behavior-with-closures"></a>
<a id="refactoring-using-functions"></a>
<a id="refactoring-with-closures-to-store-code"></a>
<a id="capturing-the-environment-with-closures"></a>

<span id="capturing-the-environment"></span>
### Capture کردن محیط

ابتدا بررسی می‌کنیم که چگونه می‌توانیم از کلوژرها برای capture کردن مقادیر از محیطی که در آن تعریف شده‌اند برای استفادهٔ بعدی استفاده کنیم. سناریو این است: هر از گاهی، شرکت تی‌شرت ما یک تی‌شرت انحصاری، limited-edition به فردی در mailing list ما به‌عنوان تبلیغ هدیه می‌دهد. افراد در mailing list می‌توانند به‌صورت اختیاری رنگ مورد علاقهٔ خود را به profile خود اضافه کنند. اگر فرد انتخاب‌شده برای تی‌شرت رایگان رنگ مورد علاقهٔ خود را تنظیم کرده باشد، تی‌شرت آن رنگ را می‌گیرد. اگر فرد رنگ مورد علاقه را مشخص نکرده باشد، هر رنگی که شرکت بیشترین موجودی آن را دارد می‌گیرد.

راه‌های بسیاری برای پیاده‌سازی این وجود دارد. برای این مثال، ما از یک enum به نام `ShirtColor` استفاده می‌کنیم که variantهای `Red` و `Blue` را دارد (برای سادگی، تعداد رنگ‌های موجود را محدود می‌کنیم). ما موجودی شرکت را با یک struct به نام `Inventory` نمایش می‌دهیم که فیلدی به نام `shirts` دارد که شامل `Vec<ShirtColor>` است که نمایندهٔ رنگ‌های تی‌شرت‌های موجود در stock است. متد `giveaway` تعریف‌شده روی `Inventory` preference رنگ تی‌شرت اختیاری برندهٔ تی‌شرت رایگان را می‌گیرد و رنگ تی‌شرتی که فرد دریافت خواهد کرد را برمی‌گرداند. این setup در Listing 13-1 نشان داده شده است.

<Listing number="13-1" file-name="src/main.rs" caption="Shirt company giveaway situation">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-01/src/main.rs}}
```

</Listing>

`store` تعریف‌شده در `main` دو تی‌شرت آبی و یک تی‌شرت قرمز برای توزیع در این تبلیغ limited-edition باقی مانده دارد. ما متد `giveaway` را برای کاربری با preference برای تی‌شرت قرمز و کاربری بدون هیچ preference فراخوانی می‌کنیم.

دوباره، این کد می‌تواند به راه‌های بسیاری پیاده‌سازی شود و در اینجا، برای تمرکز روی کلوژرها، به مفاهیمی که قبلاً یاد گرفته‌اید پایبند مانده‌ایم، به‌جز بدنهٔ متد `giveaway` که از یک کلوژر استفاده می‌کند. در متد `giveaway`، ما user preference را به‌عنوان پارامتری از نوع `Option<ShirtColor>` می‌گیریم و متد `unwrap_or_else` را روی `user_preference` فراخوانی می‌کنیم. متد [`unwrap_or_else` روی `Option<T>`][unwrap-or-else]<!-- ignore --> توسط کتابخانهٔ استاندارد تعریف شده است. این متد یک آرگومان می‌گیرد: یک کلوژر بدون هیچ آرگومانی که مقداری از نوع `T` (همان نوع ذخیره‌شده در variant `Some` از `Option<T>`, در این مورد `ShirtColor`) برمی‌گرداند. اگر `Option<T>` variant `Some` باشد، `unwrap_or_else` مقدار داخل `Some` را برمی‌گرداند. اگر `Option<T>` variant `None` باشد، `unwrap_or_else` کلوژر را فراخوانی می‌کند و مقدار برگردانده‌شده توسط کلوژر را برمی‌گرداند.

ما عبارت کلوژر `|| self.most_stocked()` را به‌عنوان آرگومان به `unwrap_or_else` مشخص می‌کنیم. این کلوژری است که هیچ پارامتری نمی‌گیرد (اگر کلوژر پارامتر داشت، آن‌ها بین دو خط عمودی ظاهر می‌شدند). بدنهٔ کلوژر `self.most_stocked()` را فراخوانی می‌کند. ما کلوژر را اینجا تعریف می‌کنیم و پیاده‌سازی `unwrap_or_else` کلوژر را بعداً، اگر نتیجه مورد نیاز باشد، ارزیابی خواهد کرد.

اجرای این کد چاپ می‌کند:

```console
{{#include ../listings/ch13-functional-features/listing-13-01/output.txt}}
```

یک جنبهٔ جالب اینجا این است که ما کلوژری پاس داده‌ایم که `self.most_stocked()` را روی نمونهٔ فعلی `Inventory` فراخوانی می‌کند. کتابخانهٔ استاندارد نیازی نداشت چیزی دربارهٔ انواع `Inventory` یا `ShirtColor` که ما تعریف کرده‌ایم، یا منطقی که در این سناریو می‌خواهیم استفاده کنیم بداند. کلوژر یک reference immutable به نمونهٔ `self` `Inventory` capture می‌کند و آن را همراه با کدی که مشخص می‌کنیم به متد `unwrap_or_else` پاس می‌دهد. توابع، از طرف دیگر، نمی‌توانند محیط خود را به این شکل capture کنند.

<!-- Old headings. Do not remove or links may break. -->

<a id="closure-type-inference-and-annotation"></a>

<span id="inferring-and-annotating-closure-types"></span>
### استنباط و annotation کردن نوع‌های کلوژر

تفاوت‌های بیشتری بین توابع و کلوژرها وجود دارد. کلوژرها معمولاً نیازی ندارند که نوع پارامترها یا مقدار بازگشتی را مثل توابع `fn` annotate کنید. type annotationها روی توابع ضروری‌اند زیرا انواع بخشی از interface صریحی هستند که به کاربران شما expose می‌شوند. تعریف این interface به‌صورت rigid برای اطمینان از اینکه همه دربارهٔ انواع مقادیری که یک تابع استفاده می‌کند و برمی‌گرداند توافق دارند مهم است. کلوژرها، از طرف دیگر، در interface exposeشدهای مثل این استفاده نمی‌شوند: آن‌ها در متغیرها ذخیره می‌شوند و بدون نام‌گذاری و expose کردن آن‌ها به کاربران کتابخانهٔ ما استفاده می‌شوند.

کلوژرها معمولاً کوتاه هستند و تنها در context محدودی مرتبط‌اند نه در هر سناریوی دلخواه. در این contextهای محدود، کامپایلر می‌تواند انواع پارامترها و نوع بازگشتی را استنباط کند، شبیه به اینکه چگونه می‌تواند انواع بیشتر متغیرها را استنباط کند (caseهای نادری وجود دارند که کامپایلر به type annotation کلوژر نیز نیاز دارد).

همانند متغیرها، می‌توانیم type annotation اضافه کنیم اگر بخواهیم explicitness و clarity را به هزینهٔ verboseتر بودن از آنچه که کاملاً ضروری است افزایش دهیم. annotate کردن انواع برای یک کلوژر به شکل تعریف نشان داده‌شده در Listing 13-2 خواهد بود. در این مثال، ما کلوژری تعریف و در متغیری ذخیره می‌کنیم به جای اینکه کلوژر را در جایی که به‌عنوان آرگومان پاس می‌دهیم تعریف کنیم، همان‌طور که در Listing 13-1 انجام دادیم.

<Listing number="13-2" file-name="src/main.rs" caption="Adding optional type annotations of the parameter and return value types in the closure">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-02/src/main.rs:here}}
```

</Listing>

با افزودن type annotationها، syntax کلوژرها بیشتر شبیه syntax توابع می‌شود. در اینجا، ما تابعی تعریف می‌کنیم که ۱ به پارامتر خود اضافه می‌کند و کلوژری که behavior یکسانی دارد، برای مقایسه. ما چند فاصله اضافه کرده‌ایم تا بخش‌های مرتبط را تراز کنیم. این نشان می‌دهد که syntax کلوژر چگونه شبیه syntax تابع است به‌جز استفاده از pipeها و مقدار syntaxای که optional است:

```rust,ignore
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

خط اول تعریف تابع و خط دوم تعریف کلوژر کاملاً annotateشده را نشان می‌دهد. در خط سوم، ما type annotationها را از تعریف کلوژر حذف می‌کنیم. در خط چهارم، ما bracketها را حذف می‌کنیم که optional هستند زیرا بدنهٔ کلوژر تنها یک expression دارد. همهٔ این‌ها تعریف‌های معتبری هستند که هنگام فراخوانی behavior یکسانی تولید می‌کنند. خطوط `add_one_v3` و `add_one_v4` نیاز دارند کلوژرها برای compile شدن ارزیابی شوند زیرا انواع از usage آن‌ها استنباط خواهند شد. این شبیه به `let v = Vec::new();` است که نیاز به type annotation یا مقادیری از نوعی دارد که در `Vec` درج شوند تا راست بتواند نوع را استنباط کند.

برای تعریف‌های کلوژر، کامپایلر یک نوع concrete برای هر کدام از پارامترهای آن‌ها و برای مقدار بازگشتی آن‌ها استنباط می‌کند. برای مثال، Listing 13-3 تعریف یک کلوژر کوتاه را نشان می‌دهد که تنها مقداری که دریافت می‌کند را برمی‌گرداند. این کلوژر به‌جز برای اهداف این مثال چندان مفید نیست. توجه کنید که ما هیچ type annotation به تعریف اضافه نکرده‌ایم. چون type annotation وجود ندارد، می‌توانیم کلوژر را با هر نوعی فراخوانی کنیم، که اینجا اولین بار با `String` انجام داده‌ایم. اگر سپس بخواهیم `example_closure` را با یک integer فراخوانی کنیم، خطا می‌گیریم.

<Listing number="13-3" file-name="src/main.rs" caption="Attempting to call a closure whose types are inferred with two different types">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-03/src/main.rs:here}}
```

</Listing>

کامپایلر این خطا را به ما می‌دهد:

```console
{{#include ../listings/ch13-functional-features/listing-13-03/output.txt}}
```

اولین بار که `example_closure` را با مقدار `String` فراخوانی می‌کنیم، کامپایلر نوع `x` و نوع بازگشتی کلوژر را `String` استنباط می‌کند. آن انواع سپس در کلوژر در `example_closure` قفل می‌شوند و وقتی دفعهٔ بعد بخواهیم از نوع متفاوتی با همان کلوژر استفاده کنیم خطای نوع می‌گیریم.

<span id="capturing-references-or-moving-ownership"></span>
### Capture کردن referenceها یا move کردن ownership

کلوژرها می‌توانند مقادیر را از محیط خود به سه روش capture کنند که مستقیماً به سه روشی که یک تابع می‌تواند پارامتر بگیرد map می‌شوند: borrowing immutable، borrowing mutable و taking ownership. کلوژر تصمیم می‌گیرد کدام را استفاده کند بر اساس اینکه بدنهٔ تابع با مقادیر captureشده چه کاری انجام می‌دهد.

در Listing 13-4، ما کلوژری تعریف می‌کنیم که یک reference immutable به vector به نام `list` capture می‌کند زیرا تنها به یک reference immutable برای چاپ مقدار نیاز دارد.

<Listing number="13-4" file-name="src/main.rs" caption="Defining and calling a closure that captures an immutable reference">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-04/src/main.rs}}
```

</Listing>

این مثال همچنین نشان می‌دهد که یک متغیر می‌تواند به تعریف کلوژر bind شود و ما بعداً می‌توانیم کلوژر را با استفاده از نام متغیر و پرانتزها فراخوانی کنیم گویی نام متغیر نام تابع است.

چون می‌توانیم چندین reference immutable به `list` در یک زمان داشته باشیم، `list` هنوز از کد قبل از تعریف کلوژر، بعد از تعریف کلوژر اما قبل از فراخوانی کلوژر و بعد از فراخوانی کلوژر قابل دسترسی است. این کد compile می‌شود، اجرا می‌شود و چاپ می‌کند:

```console
{{#include ../listings/ch13-functional-features/listing-13-04/output.txt}}
```

سپس، در Listing 13-5، ما بدنهٔ کلوژر را تغییر می‌دهیم تا عنصری به vector `list` اضافه کند. کلوژر اکنون یک reference mutable capture می‌کند.

<Listing number="13-5" file-name="src/main.rs" caption="Defining and calling a closure that captures a mutable reference">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-05/src/main.rs}}
```

</Listing>

این کد compile می‌شود، اجرا می‌شود و چاپ می‌کند:

```console
{{#include ../listings/ch13-functional-features/listing-13-05/output.txt}}
```

توجه کنید که دیگر هیچ `println!` بین تعریف و فراخوانی کلوژر `borrows_mutably` وجود ندارد: وقتی `borrows_mutably` تعریف می‌شود، reference mutable به `list` را capture می‌کند. ما بعد از فراخوانی کلوژر دوباره از کلوژر استفاده نمی‌کنیم، پس mutable borrow پایان می‌یابد. بین تعریف کلوژر و فراخوانی کلوژر، یک borrow immutable برای چاپ مجاز نیست، زیرا وقتی mutable borrow وجود دارد هیچ borrow دیگری مجاز نیست. برای دیدن اینکه چه پیام خطایی می‌گیرید، سعی کنید آنجا یک `println!` اضافه کنید!

اگر بخواهید کلوژر را مجبور کنید ownership مقادیری که در محیط استفاده می‌کند را بگیرد حتی اگر بدنهٔ کلوژر به‌طور strict به ownership نیاز نداشته باشد، می‌توانید از کلیدواژهٔ `move` قبل از parameter list استفاده کنید.

این تکنیک بیشتر وقتی مفید است که کلوژر را به thread جدیدی پاس می‌دهید تا داده‌ها move شوند تا متعلق به thread جدید باشند. ما در فصل ۱۶ وقتی دربارهٔ concurrency صحبت می‌کنیم threadها و اینکه چرا می‌خواهید از آن‌ها استفاده کنید را به تفصیل بررسی خواهیم کرد، اما فعلاً، بیایید به‌طور مختصر explore کنیم که چگونه thread جدیدی با استفاده از کلوژری که به کلیدواژهٔ `move` نیاز دارد spawn کنیم. Listing 13-6 Listing 13-4 را تغییر داده است تا vector را در thread جدید به جای thread اصلی چاپ کند.

<Listing number="13-6" file-name="src/main.rs" caption="Using `move` to force the closure for the thread to take ownership of `list`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-06/src/main.rs}}
```

</Listing>

ما thread جدیدی spawn می‌کنیم و کلوژری را به‌عنوان آرگومان به thread برای اجرا می‌دهیم. بدنهٔ کلوژر list را چاپ می‌کند. در Listing 13-4، کلوژر تنها `list` را با استفاده از یک reference immutable capture می‌کرد زیرا آن کمترین میزان دسترسی به `list` بود که برای چاپ آن نیاز داشت. در این مثال، حتی اگر بدنهٔ کلوژر هنوز تنها به یک reference immutable نیاز دارد، باید مشخص کنیم که `list` باید با قرار دادن کلیدواژهٔ `move` در ابتدای تعریف کلوژر به کلوژر move شود. اگر thread اصلی عملیات بیشتری قبل از فراخوانی `join` روی thread جدید انجام دهد، thread جدید ممکن است قبل از بقیهٔ thread اصلی تمام شود، یا thread اصلی ممکن است اول تمام شود. اگر thread اصلی ownership `list` را حفظ کند اما قبل از thread جدید تمام شود و `list` را drop کند، reference immutable در thread نامعتبر خواهد بود. بنابراین، کامپایلر نیاز دارد که `list` به کلوژر داده‌شده به thread جدید move شود تا reference معتبر باشد. برای دیدن خطاهای کامپایلری که می‌گیرید، سعی کنید کلیدواژهٔ `move` را حذف کنید یا `list` را در thread اصلی بعد از تعریف کلوژر استفاده کنید!

<!-- Old headings. Do not remove or links may break. -->

<a id="storing-closures-using-generic-parameters-and-the-fn-traits"></a>
<a id="limitations-of-the-cacher-implementation"></a>
<a id="moving-captured-values-out-of-the-closure-and-the-fn-traits"></a>
<a id="moving-captured-values-out-of-closures-and-the-fn-traits"></a>

<span id="moving-captured-values-out-of-closures"></span>
### Move کردن مقادیر capture شده از کلوژرها

وقتی کلوژری referenceای را capture کرده یا ownership مقداری را از محیطی که کلوژر در آن تعریف شده گرفته است (بنابراین روی اینکه چه چیزی، اگر هر چیزی، _به_ کلوژر move شده تأثیر می‌گذارد)، کد در بدنهٔ کلوژر تعریف می‌کند که وقتی کلوژر بعداً ارزیابی می‌شود با referenceها یا مقادیر چه اتفاقی می‌افتد (بنابراین روی اینکه چه چیزی، اگر هر چیزی، _از_ کلوژر move شده تأثیر می‌گذارد).

بدنهٔ کلوژر می‌تواند هر یک از این کارها را انجام دهد: یک مقدار captureشده را از کلوژر move کند، مقدار captureشده را mutate کند، نه move و نه mutate کند، یا از ابتدا چیزی از محیط capture نکند.

روشی که کلوژر مقادیر را از محیط capture و handle می‌کند بر traitهایی که کلوژر پیاده‌سازی می‌کند تأثیر می‌گذارد و traitها چگونه توابع و structها می‌توانند مشخص کنند که چه kinds of کلوژرها می‌توانند استفاده کنند را تعریف می‌کنند. کلوژرها به‌طور خودکار یک، دو یا هر سه از این traitهای `Fn` را، به‌صورت additive، بسته به اینکه بدنهٔ کلوژر با مقادیر چگونه رفتار می‌کند پیاده‌سازی می‌کنند:

* `FnOnce` برای کلوژرهایی اعمال می‌شود که یک بار می‌توانند فراخوانی شوند. همهٔ کلوژرها حداقل این trait را پیاده‌سازی می‌کنند زیرا همهٔ کلوژرها قابل فراخوانی‌اند. کلوژری که مقادیر captureشده را از بدنهٔ خود move می‌کند تنها `FnOnce` و هیچ‌یک از دیگر traitهای `Fn` را پیاده‌سازی خواهد کرد زیرا تنها یک بار قابل فراخوانی است.
* `FnMut` برای کلوژرهایی اعمال می‌شود که مقادیر captureشده را از بدنهٔ خود move نمی‌کنند اما ممکن است مقادیر captureشده را mutate کنند. این کلوژرها می‌توانند بیش از یک بار فراخوانی شوند.
* `Fn` برای کلوژرهایی اعمال می‌شود که مقادیر captureشده را از بدنهٔ خود move نمی‌کنند و مقادیر captureشده را mutate نمی‌کنند، و همچنین کلوژرهایی که چیزی از محیط خود capture نمی‌کنند. این کلوژرها می‌توانند بیش از یک بار بدون mutate کردن محیط خود فراخوانی شوند، که در caseهایی مثل فراخوانی یک کلوژر چند بار به‌طور concurrent مهم است.

بیایید تعریف متد `unwrap_or_else` روی `Option<T>` که در Listing 13-1 استفاده کردیم را بررسی کنیم:

```rust,ignore
impl<T> Option<T> {
    pub fn unwrap_or_else<F>(self, f: F) -> T
    where
        F: FnOnce() -> T
    {
        match self {
            Some(x) => x,
            None => f(),
        }
    }
}
```

یادآوری کنید که `T` نوع جنریکی است که نمایندهٔ نوع مقدار در variant `Some` از `Option` است. آن نوع `T` همچنین return type تابع `unwrap_or_else` است: کدی که `unwrap_or_else` را روی `Option<String>` فراخوانی می‌کند `String` خواهد گرفت.

سپس، توجه کنید که تابع `unwrap_or_else` type parameter جنریک اضافی `F` دارد. نوع `F` نوع پارامتر نام‌گذاری‌شده `f` است که کلوژری است که ما هنگام فراخوانی `unwrap_or_else` فراهم می‌کنیم.

trait bound مشخص‌شده روی نوع جنریک `F` عبارت است از `FnOnce() -> T` که یعنی `F` باید بتواند یک بار فراخوانی شود، هیچ آرگومانی نگیرد و `T` برگرداند. استفاده از `FnOnce` در trait bound constraintای را بیان می‌کند که `unwrap_or_else` `f` را بیش از یک بار فراخوانی نخواهد کرد. در بدنهٔ `unwrap_or_else` می‌توانیم ببینیم که اگر `Option` برابر `Some` باشد، `f` فراخوانی نخواهد شد. اگر `Option` برابر `None` باشد، `f` یک بار فراخوانی خواهد شد. چون همهٔ کلوژرها `FnOnce` را پیاده‌سازی می‌کنند، `unwrap_or_else` هر سه kinds کلوژر را می‌پذیرد و تا جایی که می‌تواند flexible است.

> نکته: اگر کاری که می‌خواهیم انجام دهیم نیازی به capture کردن مقداری از محیط نداشته باشد، می‌توانیم نام یک تابع را به جای کلوژر جایی که چیزی که یکی از traitهای `Fn` را پیاده‌سازی می‌کند نیاز داریم استفاده کنیم. برای مثال، روی مقدار `Option<Vec<T>>`، می‌توانیم `unwrap_or_else(Vec::new)` را فراخوانی کنیم تا اگر مقدار `None` باشد vector جدید و خالی بگیریم. کامپایلر به‌طور خودکار whichever از traitهای `Fn` را که برای تعریف تابع قابل اعمال باشد پیاده‌سازی می‌کند.

حالا بیایید متد کتابخانهٔ استاندارد `sort_by_key` را که روی sliceها تعریف شده بررسی کنیم تا ببینیم چگونه با `unwrap_or_else` متفاوت است و چرا `sort_by_key` به جای `FnOnce` از `FnMut` برای trait bound استفاده می‌کند. کلوژر یک آرگومان به شکل reference به item فعلی در slice که در حال بررسی است می‌گیرد و مقداری از نوع `K` که قابل مرتب‌سازی است برمی‌گرداند. این تابع وقتی مفید است که بخواهید slice را بر اساس attribute خاصی از هر item مرتب کنید. در Listing 13-7، ما listی از نمونه‌های `Rectangle` داریم و از `sort_by_key` استفاده می‌کنیم تا آن‌ها را بر اساس attribute `width` شان از کم به زیاد مرتب کنیم.

<Listing number="13-7" file-name="src/main.rs" caption="Using `sort_by_key` to order rectangles by width">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-07/src/main.rs}}
```

</Listing>

این کد چاپ می‌کند:

```console
{{#include ../listings/ch13-functional-features/listing-13-07/output.txt}}
```

دلیل اینکه `sort_by_key` برای گرفتن یک کلوژر `FnMut` تعریف شده این است که کلوژر را چند بار فراخوانی می‌کند: یک بار برای هر item در slice. کلوژر `|r| r.width` چیزی را capture، mutate یا move نمی‌کند از محیط خود، پس الزامات trait bound را برآورده می‌کند.

در contrast، Listing 13-8 مثالی از کلوژری را نشان می‌دهد که تنها trait `FnOnce` را پیاده‌سازی می‌کند، زیرا مقداری را از محیط move می‌کند. کامپایلر به ما اجازهٔ استفاده از این کلوژر با `sort_by_key` نمی‌دهد.

<Listing number="13-8" file-name="src/main.rs" caption="Attempting to use an `FnOnce` closure with `sort_by_key`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-08/src/main.rs}}
```

</Listing>

این روشی contrived و convoluted (که کار نمی‌کند) برای تلاش به شمارش تعداد دفعاتی است که `sort_by_key` کلوژر را هنگام مرتب‌سازی `list` فراخوانی می‌کند. این کد تلاش می‌کند این شمارش را با push کردن `value`—یک `String` از محیط کلوژر—به vector `sort_operations` انجام دهد. کلوژر `value` را capture می‌کند و سپس `value` را از کلوژر با انتقال ownership `value` به vector `sort_operations` move می‌کند. این کلوژر می‌تواند یک بار فراخوانی شود؛ تلاش برای فراخوانی دوم آن کار نمی‌کرد، زیرا `value` دیگر در محیط برای push شدن به `sort_operations` دوباره نخواهد بود! بنابراین، این کلوژر تنها `FnOnce` را پیاده‌سازی می‌کند. وقتی تلاش می‌کنیم این کد را compile کنیم، این خطا را می‌گیریم که `value` نمی‌تواند از کلوژر move شود زیرا کلوژر باید `FnMut` را پیاده‌سازی کند:

```console
{{#include ../listings/ch13-functional-features/listing-13-08/output.txt}}
```

خطا به خط در بدنهٔ کلوژر که `value` را از محیط move می‌کند اشاره می‌کند. برای fix کردن این، باید بدنهٔ کلوژر را تغییر دهیم تا مقادیر را از محیط move نکند. نگه داشتن counter در محیط و increment کردن مقدار آن در بدنهٔ کلوژر روش straightforwardتری برای شمارش تعداد دفعات فراخوانی کلوژر است. کلوژر در Listing 13-9 با `sort_by_key` کار می‌کند زیرا تنها یک reference mutable به counter `num_sort_operations` را capture می‌کند و بنابراین می‌تواند بیش از یک بار فراخوانی شود.

<Listing number="13-9" file-name="src/main.rs" caption="Using an `FnMut` closure with `sort_by_key` is allowed.">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-09/src/main.rs}}
```

</Listing>

traitهای `Fn` هنگام تعریف یا استفاده از توابع یا انواعی که از کلوژرها استفاده می‌کنند مهم‌اند. در بخش بعد، دربارهٔ ایتریتورها صحبت خواهیم کرد. بسیاری از متدهای ایتریتور آرگومان‌های کلوژر می‌گیرند، پس این جزئیات کلوژر را در نظر داشته باشید وقتی ادامه می‌دهیم!

[unwrap-or-else]: ../std/option/enum.Option.html#method.unwrap_or_else
