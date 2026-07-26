# Flexy Launcher — Auto Updater

## איך לעדכן את הלאנצר לכולם

### כשאתה רוצה לשחרר גרסה חדשה:

1. **בנה את הלאנצר** - 
pm run tauri build
2. **עדכן version.txt** - שנה את המספר, לדוגמה 1.1.0
3. **צור Release ב-GitHub**:
   - כנס ל: https://github.com/Oz134/flexy-updates/releases/new
   - Tag: 1.1.0
   - שם: Flexy Launcher 1.1.0
   - **העלה את Flexy.exe** כ-asset
   - לחץ Publish
4. **עדכן version.txt** בדף הזה ל-1.1.0

---

### איך המשתמשים מקבלים עדכון:
- מפעילים updater.bat
- הוא בודק את ersion.txt כאן
- אם יש גרסה חדשה — מוריד ומחליף אוטומטית
- פותח את הלאנצר