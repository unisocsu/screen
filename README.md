# ScreenTool – צילום מסך מהתראת מערכת (Kotlin)

גרסת Kotlin של אפליקציית צילום המסך (`com.example.screentool`) – הפעם דרך התראה קבועה, בלי צורך לפתוח את האפליקציה בכל פעם.

## איך זה עובד

1. במסך הראשי כפתור אחד: **"הפעל התראת צילום"** – מפעיל את `NotificationService` וסוגר את המסך.
2. השירות מציג התראה קבועה: **"כלי צילום מסך – לחץ כאן כדי לצלם את המסך הנוכחי"**.
3. לחיצה על ההתראה שולחת action `TAKE_SCREENSHOT` לשירות, שמריץ דרך root: `screencap -p <Pictures>/screenshot_<time>.png`.
4. לאחר הצילום מוצג Toast: "המסך צולם ונשמר בגלריה!" (או שגיאה אם אין root).

## תאימות

- העיצוב נבנה כולו בקוד (ללא קבצי XML של layout).
- תמיכה ב-Android KitKat ומעלה: יצירת `NotificationChannel` רק מ-API 26, ודגלי `PendingIntent` מותאמים ל-API 23+.
- הרשאות: `WRITE_EXTERNAL_STORAGE`, `READ_EXTERNAL_STORAGE`, `FOREGROUND_SERVICE`.

## בנייה

ה-workflow `.github/workflows/main.yml` בונה את ה-APK. אפשר גם לפתוח את הפרויקט ב-Android Studio.
