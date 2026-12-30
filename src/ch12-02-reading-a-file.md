<span id="reading-a-file"></span>
## خواندن یک فایل

حال functionality برای خواندن فایل مشخص‌شده در آرگومان `file_path` اضافه می‌کنیم. اول، به فایل sample برای تست آن نیاز داریم: فایلی با مقدار کمی متن روی چند خط با برخی واژه‌های تکراری استفاده می‌کنیم. list 12-3 شعر Emily Dickinson را دارد که test case خوبی خواهد بود! فایلی به نام _poem.txt_ در root level پروژهٔ خود ایجاد کنید و شعر “I’m Nobody! Who are you?” را وارد کنید.

<Listing number="12-3" file-name="poem.txt" caption="شعری از Emily Dickinson test case خوبی می‌سازد.">

```text
{{#include ../listings/ch12-an-io-project/listing-12-03/poem.txt}}
```

</Listing>

با قرار گرفتن متن، _src/main.rs_ را ویرایش کنید و کد برای خواندن فایل را اضافه کنید، همان‌طور که در list 12-4 نشان داده شده.

<Listing number="12-4" file-name="src/main.rs" caption="خواندن محتوای فایل مشخص‌شده توسط دومین آرگومان">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/src/main.rs:here}}
```

</Listing>

اول، بخش relevant کتابخانهٔ استاندارد را با statement `use` به scope می‌آوریم: برای مدیریت فایل‌ها به `std::fs` نیاز داریم.

در `main`، statement جدید `fs::read_to_string` `file_path` را می‌گیرد، آن فایل را باز می‌کند و مقداری از نوع `std::io::Result<String>` که حاوی محتوای فایل است برمی‌گرداند.

پس از آن، again statement `println!` موقتی اضافه می‌کنیم که مقدار `contents` را after خواندن فایل چاپ می‌کند تا بررسی کنیم برنامه so far کار می‌کند.

بیایید این کد را با هر string به‌عنوان اولین آرگومان خط فرمان (چون searching part را هنوز implement نکرده‌ایم) و فایل _poem.txt_ به‌عنوان دومین آرگومان اجرا کنیم:

```console
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/output.txt}}
```

عالی! کد فایل را خواند و سپس محتوای آن را چاپ کرد. اما کد چند flaw دارد. در حال حاضر، تابع `main` چند responsibility دارد: generally، توابع clearتر و maintain کردن آن‌ها آسان‌تر است اگر هر تابع تنها برای یک idea responsible باشد. مشکل دیگر این است که ما به اندازهٔ کافی errorها را مدیریت نمی‌کنیم. برنامه هنوز کوچک است، بنابراین این flawها problem بزرگی نیستند، اما وقتی برنامه رشد می‌کند، fix کردن آن‌ها cleanly سخت‌تر خواهد شد. good practice است که early on هنگام developing برنامه refactoring را شروع کنید زیرا refactor کردن مقدار کمتر کد بسیار آسان‌تر است. ما آن را next انجام می‌دهیم.
