ד'6 סעיף 2:
כן, האפליקציה המשיכה לעבוד גם כה- image של backend היה שבור
1. chart לעומת release
chart הוא התבנית, "המתכון": התיקייה helm/shoplist. release הוא התקנה אחת של ה-chart בתוך ה-cluster: shop ב-namespace shop. מאותו chart אפשר להתקין כמה releases, למשל shop2.

2. למה הסרנו את namespace.yml
את ה-namespace קובעים בזמן ההתקנה, עם -n shop --create-namespace. התבניות מקבלות אותו דרך {{ .Release.Namespace }}. כך אפשר להתקין את אותו chart בכל namespace, בלי לשנות קבצים.

3. מאיפה הגיע nodePort
Helm ממזג את הקבצים. values.yaml נותן את ברירות המחדל, ו-values-big.yaml מחליף רק את הערכים שכתובים בו. nodePort לא כתוב ב-values-big.yaml, ולכן הוא נלקח מ-values.yaml.

4. למה האפליקציה עבדה
בזמן rolling update, Kubernetes לא מוחק את ה-pods הישנים עד שהחדשים מוכנים. ה-pod החדש נשבר ואף פעם לא הגיע למצב Ready, ולכן ה-pods הישנים של backend המשיכו לעבוד. ה-Service שולח בקשות רק ל-pods שנמצאים ב-Ready.

5. למה 4 revisions ולא 2
rollback לא מוחק את ההיסטוריה. הוא יוצר revision חדש, שהוא העתק של revision 2. כך נשמר תיעוד מלא של מה שקרה, ואפשר לחזור גם לכל גרסה אחרת.

6. בלי keep
uninstall היה מוחק גם את ה-PVC, ואיתו את כל הנתונים. אחרי ההתקנה מחדש, מסד הנתונים היה ריק, ושלושת המוצרים היו נעלמים.

7. .replica במקום .replicas
Helm לא נותן שגיאה על ערך שלא קיים. הוא פשוט מכניס ערך ריק, השדה נשאר replicas: בלי מספר, ו-Kubernetes משתמש בברירת המחדל: עותק אחד במקום שניים. אפשר לגלות את זה ב-helm template, שבו מופיעה שורה ריקה אחרי replicas:, או ב-kubectl get pods, שבו רואים רק pod אחד.

8. זיכרון לעומת CPU
מעבר ל-512Mi: ה-container נהרג (OOMKilled) ומופעל מחדש. מעבר לליבה אחת: הוא לא נהרג, אלא מואט (throttling). זמן מעבד אפשר לחלק ולעכב, אבל זיכרון שכבר נלקח אי אפשר להחזיר בלי לעצור את התהליך.