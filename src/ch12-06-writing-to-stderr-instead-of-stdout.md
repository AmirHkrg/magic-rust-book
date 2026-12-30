<!-- Old headings. Do not remove or links may break. -->

<a id="writing-error-messages-to-standard-error-instead-of-standard-output"></a>

<span id="redirecting-errors-to-standard-error"></span>
## Redirect کردن خطاها به standard error

در حال حاضر، تمام output خود را به terminal با استفاده از macro `println!` می‌نویسیم. در بیشتر terminalها، دو kind output وجود دارد: _standard output_ (`stdout`) برای اطلاعات عمومی و _standard error_ (`stderr`) برای پیام‌های خطا. این تمایز به userها امکان می‌دهد successful output برنامه را به فایل direct کنند اما همچنان پیام‌های خطا را روی صفحه ببینند.

Macro `println!` تنها capable of چاپ به standard output است، بنابراین باید چیز دیگری برای چاپ به standard error استفاده کنیم.

<span id="checking-where-errors-are-written"></span>
### بررسی اینکه خطاها کجا نوشته می‌شوند

ابتدا، ببینیم چگونه content چاپ‌شده توسط `minigrep` currently به standard output نوشته می‌شود، از جمله هر پیام خطایی که می‌خواهیم به standard error به جای آن بنویسیم. این کار را با redirect کردن standard output stream به فایل while intentionally باعث error شدن انجام می‌دهیم. standard error stream را redirect نمی‌کنیم، بنابراین هر content فرستاده‌شده به standard error همچنان روی صفحه نمایش داده می‌شود.

Command line programها expected هستند پیام‌های خطا را به standard error stream بفرستند تا بتوانیم پیام‌های خطا را روی صفحه ببینیم even اگر standard output stream را به فایل redirect کنیم. برنامهٔ ما currently well behaved نیست: به‌زودی می‌بینیم که output پیام خطا را به فایل save می‌کند instead!

برای demonstrate کردن این behavior، برنامه را با `>` و path فایل، _output.txt_، که می‌خواهیم standard output stream را به آن redirect کنیم اجرا می‌کنیم. هیچ آرگومانی پاس نمی‌دهیم که باید cause error شود:

```console
$ cargo run > output.txt
```

syntax `>` به shell می‌گوید contents standard output را به _output.txt_ به جای صفحه بنویسد. پیام خطایی که expect می‌کردیم روی صفحه ندیدیم، بنابراین به این معنی است که must have در فایل ended up شده. این آن چیزی است که _output.txt_ contain می‌کند:

```text
Problem parsing arguments: not enough arguments
```

Yup، پیام خطای ما به standard output نوشته می‌شود. بسیار مفیدتر خواهد بود اگر پیام‌های خطایی مانند این به standard error نوشته شوند تا تنها داده از successful run در فایل end up شود. ما آن را تغییر می‌دهیم.

<span id="printing-errors-to-standard-error"></span>
### چاپ خطاها به standard error

از کد list 12-24 برای تغییر نحوهٔ چاپ پیام‌های خطا استفاده می‌کنیم. چون refactoringی که پیش‌تر در این فصل انجام دادیم، تمام کدی که پیام‌های خطا را چاپ می‌کند در یک function، `main`، است. کتابخانهٔ استاندارد macro `eprintln!` را فراهم می‌کند که به standard error stream چاپ می‌کند، بنابراین دو جایی که `println!` را برای چاپ خطاها فراخوانی می‌کردیم را تغییر می‌دهیم تا به جای آن `eprintln!` استفاده کنند.

<Listing number="12-24" file-name="src/main.rs" caption="نوشتن پیام‌های خطا به standard error به جای standard output با استفاده از `eprintln!`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-24/src/main.rs:here}}
```

</Listing>

بیایید حالا برنامه را دوباره به همان شکل، بدون هیچ آرگومانی و redirect کردن standard output با `>` اجرا کنیم:

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

حال error را روی صفحه می‌بینیم و _output.txt_ حاوی nothing است که behavior مورد انتظار command line programها است.

بیایید برنامه را دوباره با آرگومان‌هایی که cause error نمی‌شوند اما همچنان standard output را به فایل redirect می‌کنیم اجرا کنیم، به این شکل:

```console
$ cargo run -- to poem.txt > output.txt
```

هیچ outputی به terminal نمی‌بینیم و _output.txt_ نتایج ما را contain خواهد کرد:

<span class="filename">Filename: output.txt</span>

```text
Are you nobody, too?
How dreary to be somebody!
```

این نشان می‌دهد که حالا standard output را برای successful output و standard error را برای error output به‌طور appropriate استفاده می‌کنیم.

<span id="summary"></span>
## خلاصه

این فصل recap برخی conceptهای major که تا کنون یاد گرفته‌اید را انجام داد و چگونگی perform کردن common I/O operationها در راست را پوشش داد. با استفاده از command line argumentها، فایل‌ها، environment variableها و macro `eprintln!` برای چاپ خطاها، حالا آمادهٔ نوشتن command line applicationها هستید. ترکیب با conceptهای فصل‌های قبل، کد شما well organized خواهد بود، داده را effectively در data structureهای appropriate ذخیره می‌کند، errorها را nicely مدیریت می‌کند و well tested خواهد بود.

Next، برخی featureهای راست که از زبان‌های functional influenced شده‌اند را کاوش می‌کنیم: closureها و iteratorها.
