# Chunking & Vector DB Experiment (`Day 2`)

## طريقة التشغيل من الصفر
1. ثبّت المكتبات المطلوبة (`chromadb` و`pypdf` و`langchain-text-splitters`) وارفع ملف الـ PDF الخاص بك في بيئة العمل.
2. اضبط متغير `pdf_path` على اسم الملف المرفوع مع التأكد من مطابقة الاسم والامتداد تماماً.
3. شغّل كود استخراج الصفحات مع حفظ الـ `metadata` (`file_name` و`page`).
4. شغّل تجربة التقطيع والتخزين في ChromaDB على الإعدادات الثلاثة (`cfg_small`، `cfg_medium`، `cfg_large`) واطبع أعلى 3 نتائج لكل سؤال.
5. راجع المخرجات، حدّث جدول المقارنة، واحفظ الكود بصيغة `.py` أو `.ipynb` بجانب هذا الملف في الـ Repository.

## الأسئلة العشرة المستخدمة في الاختبار
- **Q1 (مباشر):** What is NotebookLM used for according to the report?
- **Q2 (مباشر):** What is ChatGPT used for in the targeted tools?
- **Q3 (مباشر):** What is Midjourney used for?
- **Q4 (مباشر):** What is required regarding analyzing tools and building practical models?
- **Q5 (متفرق):** How are the listed AI tools divided across text, content organization, and image generation?
- **Q6 (متفرق):** What are the main objectives and practical steps mentioned across the report?
- **Q7 (متفرق):** How do the targeted tools support practical execution and content workflows?
- **Q8 (غير موجود):** What is the recommended Python library for training transformer models from scratch?
- **Q9 (غير موجود):** How do you configure Kubernetes autoscaling for microservices?
- **Q10 (تفصيلي):** What practical application examples are mentioned in the report?

## تقييم التقطيع في Vector DB (Evaluation)

### جدول مقارنة الإعدادات الثلاثة
| السؤال | النوع | الإعداد الصغير (`150` / overlap `20`) | الإعداد المتوسط (`500` / overlap `80`) | الإعداد الكبير (`1400` / overlap `150`) |
| :--- | :---: | :---: | :---: | :---: |
| **Q1** | مباشر | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) |
| **Q2** | مباشر | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) |
| **Q3** | مباشر | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) |
| **Q4** | مباشر | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) |
| **Q5** | متفرق | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) |
| **Q6** | متفرق | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) |
| **Q7** | متفرق | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) |
| **Q8** | غير موجود | غير موجود في الملف — راجع أعلى `distance` | غير موجود في الملف — راجع أعلى `distance` | غير موجود في الملف — راجع أعلى `distance` |
| **Q9** | غير موجود | غير موجود في الملف — راجع أعلى `distance` | غير موجود في الملف — راجع أعلى `distance` | غير موجود في الملف — راجع أعلى `distance` |
| **Q10** | تفصيلي | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) | يُحدَّث بعد مراجعة المخرجات (Rank / Page / Distance) |

### تحليل أفضل إعداد وأسوأ حالة فشل والـ Metadata
- **الإعداد الأفضل وسببه:** الإعداد المتوسط (`cfg_medium`) هو الأكثر توازناً لأنه يحافظ على اكتمال الفكرة داخل القطعة دون تشتيت زائد، بينما القطع الصغيرة جداً (`cfg_small`) تميل لتقطيع السياق والقطع الكبيرة جداً (`cfg_large`) تدمج عدداً كبيراً من الأسطر في عدد قليل جداً من القطع مما يضعف دقة التخصيص.
- **أسوأ حالة فشل وسببها:** تظهر غالباً في الأسئلة المتفرقة أو التفصيلية عندما تنقسم المعلومة على أكثر من قطعة في الإعداد الصغير، أو عندما تضم القطعة الكبيرة محتوىً واسعاً فتظهر نفس القطعة الأولى في ترتيب متقدم لعدة أسئلة متباينة؛ كما أن غياب الإجابة عن `Q8` و`Q9` يوضح أن البحث الدلالي يرجع أقرب نص موجود وليس إثباتاً لوجود إجابة حقيقية.
- **دور الـ Metadata (`file_name` و`page`):** ربط كل قطعة باسم الملف (`Ai report.pdf`) ورقم الصفحة (`page`) جعل تتبّع مصدر كل نتيجة راجعة واضحاً ومباشراً في المخرجات.

## ملاحظات التجربة والملفات المرفقة
- ملف الكود: `W7D2_Chunking_Experiment.py` (أو `.ipynb`).
- المستند المستخدم في التجربة الحالية: `Ai report.pdf` (يُنصح باختبار مستند من 5 صفحات فأكثر عند استيفاء شرط الطول بالكامل).
