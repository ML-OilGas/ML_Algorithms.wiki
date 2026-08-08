<div dir="rtl" align="right">

# رگرسیون لجستیک

در رگرسیون لجستیک، هدف پیش‌بینی احتمال تعلق هر نمونه به یک یا چند کلاس است. این روش برای مسائل طبقه‌بندی استفاده می‌شود و می‌تواند احتمال تعلق نمونه به کلاس‌های مختلف را محاسبه کند.

## مدل ریاضی

در حالت دودویی، احتمال تعلق نمونه به یک کلاس با استفاده از تابع لجستیک به‌صورت زیر محاسبه می‌شود:

$$
p(x)=\frac{e^{\beta_0+\beta_1x}}{1+e^{\beta_0+\beta_1x}}
$$

که در آن:
- β ضرایب مدل
- p(x) احتمال تعلق نمونه به یک کلاس
- x متغیر مستقل

در حالت چندکلاسه، از تابع Softmax برای محاسبه احتمال تعلق نمونه به هر یک از کلاس‌ها استفاده می‌شود.

### 📄 آموزش کامل (PDF)
- [دانلود فایل آموزش رگرسیون لجستیک](https://github.com/ML-OilGas/ML_Algorithms/tree/main/Logistic_Regression/LogisticRegression.pdf)


## پیاده‌سازی

پیاده‌سازی کامل این مثال با استفاده از یک دیتاست واقعی پتروفیزیکی Volve در نوت‌بوک پایتون در لینک زیر در دسترس است:

🔗 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ML-OilGas/ML_Algorithms/blob/main/Logistic_Regression/LogisticRegression.ipynb)

</div>