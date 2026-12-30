<span id="an-io-project-building-a-command-line-program"></span>
# پروژهٔ I/O: ساخت برنامهٔ خط فرمان

این فصل recap بسیاری از skillهایی است که تا کنون یاد گرفته‌اید و کاوش برخی featureهای بیشتر کتابخانهٔ استاندارد. برنامهٔ خط فرمانی می‌سازیم که با ورودی/خروجی فایل و خط فرمان تعامل می‌کند تا برخی مفاهیم راست که اکنون در اختیار دارید را تمرین کنید.

سرعت، امنیت، خروجی binary واحد و پشتیبانی cross-platform راست آن را زبانی ideal برای ایجاد ابزارهای خط فرمان می‌سازد، بنابراین برای پروژهٔ خود، نسخهٔ خودمان از ابزار classic جستجوی خط فرمان `grep` (**g**lobally search a **r**egular **e**xpression and **p**rint) را می‌سازیم. در ساده‌ترین use case، `grep` فایل مشخص‌شده را برای string مشخص‌شده جستجو می‌کند. برای انجام این کار، `grep` path فایل و string را به‌عنوان آرگومان‌های خود می‌گیرد. سپس فایل را می‌خواند، خطوطی در آن فایل که حاوی آرگومان string هستند را می‌یابد و آن خطوط را چاپ می‌کند.

در طول مسیر، نشان می‌دهیم چگونه ابزار خط فرمان ما از featureهای terminal که بسیاری از ابزارهای خط فرمان دیگر استفاده می‌کنند بهره ببرد. مقدار environment variable را می‌خوانیم تا به کاربر امکان configure کردن behavior ابزار ما را بدهیم. همچنین پیام‌های خطا را به standard error console stream (`stderr`) به جای standard output (`stdout`) چاپ می‌کنیم تا، برای مثال، کاربر بتواند successful output را به فایل redirect کند در حالی که همچنان پیام‌های خطا را روی صفحه ببیند.

یکی از اعضای جامعهٔ راست، Andrew Gallant، نسخهٔ fully featured و بسیار سریع `grep` به نام `ripgrep` را already ایجاد کرده است. در مقایسه، نسخهٔ ما fairly simple خواهد بود، اما این فصل background knowledgeای را که برای فهم پروژهٔ real-world مانند `ripgrep` نیاز دارید به شما می‌دهد.

پروژهٔ `grep` ما چند concept که تا کنون یاد گرفته‌اید را ترکیب می‌کند:

- سازمان‌دهی کد ([فصل ۷][ch7]<!-- ignore -->)
- استفاده از vectorها و stringها ([فصل ۸][ch8]<!-- ignore -->)
- مدیریت خطا ([فصل ۹][ch9]<!-- ignore -->)
- استفاده از صفت‌ها و طول عمرها where appropriate ([فصل ۱۰][ch10]<!-- ignore -->)
- نوشتن تست ([فصل ۱۱][ch11]<!-- ignore -->)

همچنین به‌طور مختصر closureها، iteratorها و trait objectها را معرفی می‌کنیم که [فصل ۱۳][ch13]<!-- ignore --> و [فصل ۱۸][ch18]<!-- ignore --> آن‌ها را به‌طور کامل پوشش می‌دهند.

[ch7]: ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[ch8]: ch08-00-common-collections.html
[ch9]: ch09-00-error-handling.html
[ch10]: ch10-00-generics.html
[ch11]: ch11-00-testing.html
[ch13]: ch13-00-functional-features.html
[ch18]: ch18-00-oop.html
