TikTok Scroll-Back - פרויקט אנדרואיד (WebView)

אפשרות א' - בלי להתקין כלום (GitHub):
1. פתח חשבון חינמי ב-github.com ולחץ New repository (אפשר פרטי).
2. העלה את כל תוכן התיקייה הזו (Add file > Upload files), כולל התיקייה .github
3. לשונית Actions > "Build APK" > Run workflow (או שזה ירוץ לבד אחרי ההעלאה).
4. אחרי כמה דקות: נכנסים להרצה הירוקה, למטה ב-Artifacts מורידים TikTokViewer-apk
   (ZIP ובתוכו app-debug.apk).

אפשרות ב' - Android Studio:
File > Open > בחר את התיקייה הזו > חכה ל-Sync > Build > Build APK(s)
הקובץ ייצא ל- app/build/outputs/apk/debug/app-debug.apk

התקנה בטלפון: להעביר את ה-APK, לפתוח אותו ולאשר "התקנה ממקורות לא ידועים".
