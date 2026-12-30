<span id="comments"></span>
## کامنت‌ها

تمام برنامه‌نویسان می‌کوشند کد خود را آسان برای فهم کنند، اما گاهی توضیح اضافی موجه است. در این موارد، برنامه‌نویسان _کامنت_هایی در کد منبع خود می‌گذارند که کامپایلر آن‌ها را نادیده می‌گیرد اما خوانندگان کد منبع ممکن است مفید بیابند.

در اینجا یک کامنت ساده:

```rust
// hello, world
```

در راست، سبک کامنت قراردادی با دو slash کامنت را شروع می‌کند و کامنت تا پایان خط ادامه می‌یابد. برای کامنت‌هایی که فراتر از یک خط ادامه دارند، باید `//` را در هر خط شامل کنید، مانند:

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

کامنت‌ها همچنین می‌توانند در انتهای خطوط حاوی کد قرار گیرند:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

اما شما بیشتر آن‌ها را در این فرمت خواهید دید، با کامنت در خطی جداگانه بالای کدی که annotate می‌کند:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

راست همچنین نوع دیگری از کامنت دارد، کامنت‌های مستندسازی، که ما در بخش [«انتشار Crate به Crates.io»][publishing]<!-- ignore --> در فصل ۱۴ بررسی خواهیم کرد.

[publishing]: ch14-02-publishing-to-crates-io.html
