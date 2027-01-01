آیکون Add to Home Screen - سه رنگ دیگر (فقط فایل‌های جدید)

همه‌ی فایل‌ها کنار index.html قرار می‌گیرند. فایل‌های کرم فعلی دست‌نخورده می‌مانند.

برای امتحان یک رنگ (مثلاً choco)، در index.html سه خط زیر را عوض کنید:

  <link rel="manifest" href="manifest.webmanifest">
  <link rel="icon" type="image/png" href="favicon-64.png">
  <link rel="apple-touch-icon" href="apple-touch-icon.png">

به این‌ها:

  <link rel="manifest" href="manifest-choco.webmanifest">
  <link rel="icon" type="image/png" href="favicon-64-choco.png">
  <link rel="apple-touch-icon" href="apple-touch-icon-choco.png">

نام رنگ‌ها: choco (شکلاتی) · sky (آبی روشن) · burg (زرشکی)
برای برگشت به کرم، همان سه خط اصلی را بگذارید.
نکته: اگر قبلاً سایت را به صفحه‌ی اصلی اضافه کرده‌اید، آیکون قدیمی را حذف و دوباره اضافه کنید.
