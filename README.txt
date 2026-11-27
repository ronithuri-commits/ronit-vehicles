הרכבים שלי — גרסת Google Drive

התקנה (חד פעמית):
1. צרו מאגר GitHub ציבורי חדש, למשל my-vehicles, והעלו את קובצי החבילה לשורש המאגר. אין להעלות אליו מסמכי ביטוח או גיבויים.
2. Settings > Pages > Deploy from a branch > main / (root). כתובת האתר תהיה כתובת GitHub Pages של המאגר.
3. https://console.cloud.google.com/ — צרו פרויקט Google Cloud נפרד ללא הפעלת חיוב. הפעילו Google Drive API.
4. Google Auth Platform: הגדירו Branding (שם האפליקציה, מייל תמיכה ויצירת קשר), Audience מסוג External, ובמצב Testing הוסיפו את כתובות ה-Gmail של המשתמשות כ-Test users. ב-Data Access הוסיפו openid, email (userinfo.email), https://www.googleapis.com/auth/drive.appdata. הוסיפו את כתובת דף הפרטיות אם נדרש.
5. Clients > Create client > Web application. ב-Authorized JavaScript origins הזינו את כתובת המקור בלבד (למשל https://USERNAME.github.io ללא שם המאגר). אין צורך ב-redirect URI עבור חלון ההרשאה. אם Google דורשת אימות דומיין/מיתוג, השלימו בהתאם להנחיותיה או השתמשו במצב בדיקה למשתמשות שהוגדרו.
6. העתקו את ה-Client ID בלבד (מסתיים ב-apps.googleusercontent.com) לקובץ config.js, במקום הערך REPLACE_WITH_GOOGLE_OAUTH_CLIENT_ID. אין לפרסם Client Secret.
7. פתחו את כתובת GitHub Pages ב-Chrome והתחברו עם Google. בדקו הוספת רכב ומסמך לא רגיש, התנתקות, כניסה חוזרת, וכניסה עם חשבון אחר. רק לאחר בדיקה זו השתמשו במסמכים אמיתיים. הוסיפו למסך הבית מתפריט הדפדפן.

האפליקציה שומרת את הנתונים והמסמכים בקובץ JSON אחד באזור appDataFolder הפרטי של Drive, שאינו מופיע בתיקיות הרגילות. האפליקציה אינה קוראת קבצים אחרים בחשבון. מגבלה בגרסה זו: 40MB לקובץ הכולל, כולל קידוד base64 (בערך 30MB מסמכים לפני קידוד). יש צורך באינטרנט ובכניסה מחדש בעת פתיחת האפליקציה/פקיעת ההרשאה. אין לערוך במקביל בשני מכשירים של אותו חשבון. התראות במכשיר דורשות ייבוא ליומן. מומלץ לייצא גיבוי ידני מדי פעם ולשמור במקום פרטי. אין צורך בכרטיס אשראי לשימוש רגיל במסגרת מכסות Google Drive ו-GitHub Pages.
