# مختبر تفسير نماذج الذكاء الاصطناعي | Explainable AI Lab

**المبرمج مرتضى / Programmer Mortada**

- المعاينة | Preview: https://murtaza-omr.github.io/ai-explainability-lab/
- المستودع | Repository: https://github.com/Murtaza-omr/ai-explainability-lab

## بالعربية

أداة ذكاء اصطناعي قابل للتفسير (XAI) حقيقية مثل أدوات أمريكا وأوروبا، ونادرة بالعربي في الشرق الأوسط: درّب نماذج على بياناتك أنت ثم افتح صندوقها الأسود.

- **بياناتك الحقيقية**: الصق CSV أو استورد ملفاً (فاصلة/فاصلة منقوطة/تاب، حقول مقتبسة RFC4180، أرقام عربية ٠١٢٣). اختيار عمود الهدف، واكتشاف تلقائي لنوع المهمة (تصنيف ثنائي/متعدد أو انحدار) من نوع الهدف، ميزات رقمية وفئوية (one-hot بحد معلن 12 فئة لكل عمود والباقي «أخرى»)، تعويض مفقود بوسيط/منوال مجموعة التدريب مع تقرير (الميزات بلا قيم تدريب تُسقط مع تحذير)، حدود معلنة: 5000 صف مستخدم بعد حذف صفوف الهدف المفقود، 60 ميزة كحد أقصى، لصق/ملف حتى 5MB تقريباً. الأرقام العربية موحّدة مع اللاتينية (١ = 1 = 1.0 للهدف)، وInfinity تُعامل كمفقودة. عيّنتان اصطناعيتان موسومتان بوضوح ببانر (موافقة قرض للتصنيف، أسعار بيوت للانحدار) بتوليد حتمي ببذرة — لا تُقدَّمان كبيانات حقيقية.
- **ثلاثة نماذج حقيقية تُبنى في المتصفح**: انحدار لوجستي (تدرج Adam + توحيد قياس؛ خطي Ridge للانحدار)، شجرة قرار (Gini/تباين، عمق قابل للضبط)، غابة عشوائية (أشجار bootstrap ببذرة + درجة OOB). تقسيم تدريب/اختبار ببذرة قابلة للتكرار (طبقي للتصنيف فقط)، وخطي Ridge (λ=0.01) للانحدار، ومقاييس حقيقية على الاختبار: دقة/F1/AUC/LogLoss ومصفوفة ارتباك للتصنيف، R²/RMSE/MAE للانحدار.
- **تفسير عالمي**: أهمية التبديل Permutation Importance بتكرارات (افتراضي 10) وبذرة على مجموعة الاختبار مع انحراف معياري وأشرطة خطأ، أهمية الشجرة/الغابة الداخلية (impurity) للمقارنة مع تحذير انحيازها، ومعاملات النموذج الخطي الموحّدة القياس.
- **اعتماد جزئي PDP + ICE** لميزة مختارة على شبكة كميات من بيانات التدريب، رسم SVG حي مع اتجاه نصي؛ والفئوية بأعمدة متباعدة لكل فئة بما فيها باقة «أخرى».
- **تفسير محلي** لصف مختار بطريقة الاستبدال بالوسيط/المنوال (occlusion) المعلنة: مساهمة كل ميزة موجبة/سالبة مع قيمة الاستبدال والتنبؤ قبل/بعد.
- **مثال مضاد Counterfactual**: بحث حقيقي عن أصغر تغيير يقلب التنبؤ ضمن نطاقات البيانات الفعلية — نبحث المفردة والأزواج معاً (الأزواج لأهم 6 ميزات بشبكة 7 قيم) ونعيد الأرخص فعلاً، مع التغييرات والكلفة المعيارية (IQR)، أو رسالة صادقة إن لم يوجد.
- **تحذيرات ارتباط عالٍ** بين الميزات (|r| > 0.85) محسوبة فعلياً لأنها تشوّه أهمية التبديل.
- **لوحة تحكم بارزة** بتسعة مؤشرات حقيقية (صفوف، ميزات، نوع المهمة، أفضل نموذج ومقياسه، أهم ميزة وأهميتها، فجوة تدريب/اختبار، ارتباطات عالية، مصدر البيانات، زمن التدريب المقاس) + سجل أحداث، وتصدير تقرير JSON وCSV للأهمية ونسخ ملخص، ومساعد صابونة AI 🔴 يجيب من بياناتك الحية.

**بصراحة:** عتبات الشجرة من حتى 24 مرشحاً كمياً (quantile) مضافاً إليها حدود القيم الفريدة حتى 48 حداً لا كل القيم، أهمية التبديل على حتى 500 صف اختبار، PDP على حتى 300 صف، والمثال المضاد بحث شبكي ضمن النطاقات المشاهدة لا أمثلية رياضية مضمونة. التفسير المحلي استبدال بالوسيط/المنوال وليس SHAP. الأهمية لا تعني سببية.

### طريقة الاستخدام
1. الصق CSV بياناتك ثم اضغط «استيراد من النص» (اللصق وحده لا يستورد)، أو استورد ملفاً، أو جرّب العيّنة الاصطناعية الموسومة أولاً.
2. اختر عمود الهدف (نوع المهمة يُكتشف تلقائياً ويمكن تجاوزه).
3. اضبط البذرة ونسبة الاختبار والعمق وعدد الأشجار وتكرارات أهمية التبديل واختر «النموذج المفسَّر» ثم «درّب وفسّر» وقارن النماذج على الاختبار (تغيير الإعدادات بعد التدريب يحتاج إعادة تدريب).
4. اقرأ أهمية التبديل وانتبه لتحذيرات الارتباط، حرّك ميزة في PDP، فسّر صفاً محلياً، وابحث عن أصغر مثال مضاد (للانحدار اضبط عتبة المثال المضاد أولاً).
5. صدّر التقرير واسأل صابونة AI عن أي مؤشر.

## English

A real Explainable AI (XAI) tool like US/European XAI apps, rare in Arabic in the Middle East: train models on your own data, then open the black box.

- **Your real data**: paste CSV or import a file (comma/semicolon/tab, RFC4180 quoted fields, Arabic numerals ٠١٢٣). Pick the target column; task type (binary/multiclass classification or regression) is auto-detected from the target, numeric and categorical features (one-hot with a declared 12-category cap per column, rest = “other”), missing values imputed with train median/mode with a full report (features with no training values are dropped with a warning), declared caps: 5000 rows used after dropping missing-target rows, at most 60 features, paste/file up to about 5MB. Arabic numerals are unified with Latin ones (١ = 1 = 1.0 for the target), and Infinity counts as missing. Two clearly banner-labelled synthetic samples (loan approval for classification, house prices for regression), deterministically generated from a seed — never presented as real data.
- **Three real models built in the browser**: logistic regression (Adam gradient descent + standardisation; Ridge linear for regression), decision tree (Gini/variance, adjustable depth), random forest (seeded bootstrap trees + OOB score). Train/test split with a reproducible seed (stratified for classification only), Ridge linear (λ=0.01) for regression, and real test metrics: accuracy/F1/AUC/LogLoss + confusion matrix for classification, R²/RMSE/MAE for regression.
- **Global explanation**: Permutation Importance with repeats (default 10) and a seed on the test set, with standard deviation and error bars; tree/forest internal impurity importance for comparison with its bias warning; standardised linear coefficients.
- **Partial Dependence (PDP) + ICE** for a chosen feature on a grid of training-data quantiles, live SVG chart with a text direction summary; categorical features as diverging per-category bars including the “other” bucket.
- **Local explanation** for a chosen row by the declared median/mode occlusion method: each feature's positive/negative contribution with the replacement value and prediction before/after.
- **Counterfactual**: a real search for the smallest change that flips the prediction inside the data's actual ranges — singles and pairs searched together (pairs for the top 6 features on a 7-value grid), returning the truly cheapest, with the changes and IQR-normalised cost, or an honest message if none exists.
- **High-correlation warnings** between features (|r| > 0.85), really computed, because they distort permutation importance.
- **Prominent dashboard** with nine real indicators (rows, features, task type, best model and its metric, top feature and its importance, train/test gap, high correlations, data source, measured training time) + event log, JSON report and importance CSV export, copyable summary, and Sabouna AI 🔴 answering from your live data.

**Honestly:** tree thresholds come from up to 24 quantile candidates plus unique-value boundaries capped at 48 (not every value), permutation importance uses up to 500 test rows, PDP up to 300 rows, and the counterfactual is a grid search inside observed ranges, not a guaranteed mathematical optimum. Local explanation is median/mode occlusion, not SHAP. Importance is not causation.

### How to use
1. Paste your CSV then press “Import from text” (pasting alone does not import), or import a file, or try the labelled synthetic sample first.
2. Pick the target column (task type is auto-detected and can be overridden).
3. Set the seed, test %, depth, tree count and permutation repeats, choose the “Model to explain”, then “Train & explain” and compare models on the test set (changing settings afterwards needs a retrain).
4. Read permutation importance, heed correlation warnings, move a feature in PDP, explain a row locally, and find the smallest counterfactual (for regression, set the counterfactual threshold first).
5. Export the report and ask Sabouna AI about any indicator.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المبرمج مرتضى / Programmer Mortada
