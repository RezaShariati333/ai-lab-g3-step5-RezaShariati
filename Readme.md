# شبه‌کد و تقسیم الگوریتم سیستم پیشنهاد فیلم
# Pseudocode & Algorithm Design

## ۱. معرفی الگوریتم‌های پروژه

هدف پروژه، طراحی یک سیستم پیشنهاد فیلم است که بتواند با استفاده از امتیازهای کاربران، فیلم‌های مناسب را به آن‌ها پیشنهاد دهد.

در این پروژه دو الگوریتم اصلی بررسی می‌شوند:

- Baseline Recommendation
- K-Means Clustering Recommendation

برای ارزیابی عملکرد الگوریتم‌ها از معیار Precision@10 استفاده می‌شود.

---

## ۲. تقسیم‌بندی کلی الگوریتم

۱. دریافت داده‌های فیلم‌ها و امتیاز کاربران

۲. آماده‌سازی و پاک‌سازی داده‌ها

۳. تقسیم داده‌ها به مجموعه آموزش و آزمایش

۴. پیاده‌سازی الگوریتم Baseline

۵. پیاده‌سازی الگوریتم K-Means

۶. تولید پیشنهادهای فیلم برای کاربران

۷. ارزیابی نتایج با Precision@10

۸. مقایسه عملکرد دو الگوریتم

---

## ۳. الگوریتم Baseline Recommendation

### هدف

ایجاد یک سیستم پیشنهاد ساده که فیلم‌های محبوب‌تر را به کاربران پیشنهاد دهد.

در این روش، محبوبیت فیلم‌ها بر اساس تعداد امتیازهای ثبت‌شده در مجموعه آموزش محاسبه می‌شود.

### مراحل الگوریتم

۱. دریافت اطلاعات کاربران و فیلم‌ها.

۲. مرتب‌سازی زمانی امتیازهای هر کاربر.

۳. اختصاص ۸۰ درصد امتیازهای ابتدایی هر کاربر به مجموعه آموزش و ۲۰ درصد پایانی به مجموعه آزمایش.

۴. محاسبه تعداد امتیازهای ثبت‌شده برای هر فیلم در مجموعه آموزش.

۵. مرتب‌سازی فیلم‌ها بر اساس محبوبیت.

۶. حذف فیلم‌هایی که کاربر قبلاً مشاهده کرده است.

۷. انتخاب ۱۰ فیلم محبوب باقی‌مانده.

۸. ارزیابی پیشنهادها با استفاده از امتیازهای مجموعه آزمایش.

### Pseudocode

```text
INPUT: Movies and Ratings

FOR each user:
    SORT ratings by timestamp
    SPLIT ratings into:
        80% Training Data
        20% Test Data

CALCULATE rating count for each movie

SORT movies by rating count in descending order

FOR each user:
    GET movies already rated by user
    REMOVE already rated movies
    SELECT top 10 popular movies

EVALUATE recommendations using Precision@10

OUTPUT: Recommended movies and evaluation score
```

---

## ۴. الگوریتم K-Means Clustering Recommendation

### هدف

تقسیم کاربران به گروه‌های مختلف بر اساس سلیقه سینمایی و پیشنهاد فیلم بر اساس رفتار کاربران هم‌گروه.

در این روش، کاربرانی که به فیلم‌های مشابه امتیازهای نزدیک داده‌اند، در یک خوشه قرار می‌گیرند.

### مراحل الگوریتم

۱. دریافت داده‌های امتیازدهی کاربران از مجموعه آموزش.

۲. ساخت ماتریس کاربران و فیلم‌ها.

۳. آماده‌سازی مقادیر ناموجود در ماتریس و نرمال‌سازی امتیازها بر اساس میانگین امتیاز هر کاربر.

۴. انتخاب تعداد خوشه‌ها (K).

۵. اجرای الگوریتم K-Means و اختصاص هر کاربر به یک خوشه.

۶. شناسایی خوشه مربوط به کاربر موردنظر.

۷. محاسبه میانگین امتیاز فیلم‌ها در خوشه کاربر.

۸. حذف فیلم‌هایی که کاربر قبلاً مشاهده کرده است.

۹. مرتب‌سازی فیلم‌های باقی‌مانده بر اساس میانگین امتیاز در خوشه.

۱۰. انتخاب ۱۰ فیلم برتر و ارائه به کاربر.

### Pseudocode

```text
INPUT: Training Ratings

CREATE User-Movie Rating Matrix

CENTER ratings using each user's average rating

FILL missing centered values with 0

SET number of clusters K

APPLY K-Means clustering

ASSIGN each user to a cluster

FOR each user:
    FIND user's cluster

    CALCULATE average movie ratings
    using users in the same cluster

    REMOVE movies already rated by user

    SORT remaining movies by average rating

    SELECT top 10 movies

EVALUATE recommendations using Precision@10

OUTPUT: Recommended movies and evaluation score
```

---

## ۵. ارزیابی الگوریتم‌ها با Precision@10

برای مقایسه عملکرد دو الگوریتم، از معیار Precision@10 استفاده می‌شود.

در این پروژه، فیلمی مرتبط (Relevant) در نظر گرفته می‌شود که امتیاز واقعی آن توسط کاربر برابر یا بیشتر از ۴ باشد.

### مراحل ارزیابی

۱. دریافت ۱۰ فیلم پیشنهادی هر کاربر.

۲. بررسی امتیاز واقعی فیلم‌ها در مجموعه آزمایش.

۳. شمارش تعداد فیلم‌های مرتبط در میان ۱۰ پیشنهاد.

۴. تقسیم تعداد فیلم‌های مرتبط بر ۱۰.

۵. محاسبه میانگین Precision@10 برای تمام کاربران.

### Pseudocode

```text
FOR each user:
    GET top 10 recommended movies

    COUNT movies with actual rating >= 4

    Precision@10 = Relevant Movies / 10

CALCULATE average Precision@10 across users

OUTPUT: Final Precision@10
```

---

## ۶. مقایسه الگوریتم‌ها

### Baseline

- پیاده‌سازی ساده و سریع
- پیشنهاد فیلم‌های محبوب
- عدم توجه مستقیم به سلیقه شخصی کاربران
- مناسب به‌عنوان معیار اولیه مقایسه

### K-Means

- تقسیم کاربران بر اساس شباهت سلیقه
- پیشنهاد فیلم بر اساس رفتار کاربران هم‌خوشه
- توجه بیشتر به تفاوت سلیقه کاربران
- وابستگی عملکرد به تعداد خوشه‌ها و کیفیت داده‌ها

---

## ۷. نتیجه‌گیری طراحی الگوریتم

در ابتدا الگوریتم Baseline به‌عنوان مدل پایه پیاده‌سازی می‌شود تا عملکرد اولیه سیستم پیشنهاد فیلم مشخص شود.

سپس الگوریتم K-Means برای تقسیم کاربران به گروه‌های سلیقه‌ای استفاده می‌شود. در این روش، پیشنهادها بر اساس میانگین امتیاز فیلم‌ها در خوشه کاربر تولید می‌شوند.

در نهایت، هر دو الگوریتم با استفاده از مجموعه آزمایش یکسان و معیار Precision@10 ارزیابی می‌شوند تا بتوان عملکرد آن‌ها را با یکدیگر مقایسه کرد.