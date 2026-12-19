# Machine Learning yordamida qo‘ziqorinlarni klassifikatsiya qilish

## Loyiha maqsadi

Qo‘ziqorinlarning kategorik xususiyatlari asosida ularni iste’molga yaroqli (0) yoki zaharli (1) sinflarga ajratish. Loyihada ma’lumotlarni tozalashdan boshlab modelni baholash va saqlashgacha bo‘lgan to‘liq Machine Learning jarayoni amalga oshirildi.

Mohirdev kursidagi klassifikatsiya bo‘yicha yakuniy amaliy topshiriq asosida tayyorlangan o‘quv loyihasi.

## Ma’lumotlar to‘plami

- [Dataset (CSV)](https://raw.githubusercontent.com/alishermutalov/praktikum-datasets/refs/heads/praktikum/mushrooms.csv)
- Kuzatuvlar soni: 8 124
- Tozalashdan keyingi xususiyatlar: 21 ta
- One-Hot Encodingdan keyingi xususiyatlar: 116 ta
- O‘qitish to‘plami: 6 499 ta; test to‘plami: 1 625 ta.

## Bajarilgan ishlar

1. Ma’lumotlarni yuklash, o‘rganish va tozalash.
2. Vizual tahlil (EDA) va Cramér's V yordamida statistik bog‘liqlikni baholash.
3. Stratifikatsiyalangan Train-Test Split va One-Hot Encoding.
4. Pipeline yordamida to‘rtta klassifikatsiya modelini yaratish.
5. Stratified 5-Fold Cross Validation orqali baholash.
6. KNN va Decision Tree parametrlarini GridSearchCV yordamida optimallashtirish.
7. Modellarni metrikalar va Confusion Matrix orqali taqqoslash.
8. Random Forest Feature Importance tahlili.
9. Modelni Joblib yordamida saqlash va qayta yuklab tekshirish.

## Test natijalari

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| KNN | 100% | 100% | 100% | 100% |
| Random Forest | 100% | 100% | 100% | 100% |
| Decision Tree | 99.88% | 100% | 99.74% | 99.87% |
| Logistic Regression | 99.94% | 100% | 99.87% | 99.94% |

Zaharli namunalarni noto‘g‘ri ravishda iste’molga yaroqli deb tasniflash (False Negative) xavfini kamaytirish uchun Recall metrikasiga ustuvorlik berildi. Random Forest modeli CV natijalari va xususiyatlar ahamiyatini tahlil qilish imkoniyati asosida tanlandi. Saqlangan Pipeline qayta yuklanganda test bashoratlari avvalgi natijalar bilan bir xil chiqdi.

## Xususiyatlarning ahamiyati (Feature Importance)

| Xususiyat | Nisbiy ahamiyati |
|---|---:|
| Odor — hid | 21.68% |
| Gill size — plastinka o‘lchami | 11.84% |
| Spore print color — spora izi rangi | 9.25% |

Ushbu qiymatlar modeldagi nisbiy ahamiyatni ifodalaydi, sabab-oqibat munosabatini emas.

## Ishlatilgan texnologiyalar

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, Joblib, Google Colab.

## Loyihani ishga tushirish

1. Repository fayllarini yuklab oling.
2. Lokal muhitda kerakli kutubxonalarni o‘rnating:

   ```bash
   pip install -r requirements.txt
   ```

3. `mushroom_classification.ipynb` faylini Jupyter Notebook yoki Google Colab orqali oching.
4. Cell'larni ketma-ket ishga tushiring. Datasetni yuklash uchun internet kerak.
5. Notebook `mushroom_classifier.joblib` model faylini yaratadi. Colab muhitida modelni yuklab olish uchun ixtiyoriy cell mavjud. Joblib fayllarini faqat ishonchli manbadan va mos kutubxona versiyalarida yuklang.

## Cheklovlar va rivojlantirish imkoniyatlari

Dastlabki EDA butun dataset asosida bajarilgan. KNN va Decision Tree parametrlarini tanlash va CV orqali taqqoslashda bir xil CV qismlari ishlatilgan. Mustaqil tashqi datasetda baholash hali bajarilmagan. Kelgusida Nested Cross Validation, tashqi validatsiya va hisoblash samaradorligini tahlil qilish mumkin.

**Loyiha faqat ta’lim maqsadida yaratilgan. Model haqiqiy qo‘ziqorinlarning iste’mol uchun xavfsizligini aniqlash vositasi emas.**

## Kasbiy yo‘nalish

Loyihada shakllantirilgan statistik tahlil, ma’lumotlarni tayyorlash, model yaratish va baholash ko‘nikmalari kelgusida sanoat korxonalarida iqtisodiy ma’lumotlarni tahlil qilish, risklarni baholash va qarorlarni ma’lumotlar asosida qo‘llab-quvvatlash uchun asos bo‘lib xizmat qiladi. Ushbu loyiha sanoat ma’lumotlarida sinovdan o‘tkazilmagan.

## Muallif

**Shaxboz Qahramonov** — iqtisodiyot yo‘nalishi talabasi, Data Science va Machine Learning yo‘nalishida rivojlanayotgan mutaxassis.
