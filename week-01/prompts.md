# Week 01: Prompt Engineering (T-C-R-E-I)

- **الاسم:** سلام الحمد
- **التاريخ:** 14/12/2026
- **النماذج المستخدمة:** ChatGPT / Claude

---

## Prompt 1: OOP (Lab · تمرين 1)

**الكود الأصلي:**
```python
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
```

### الأمر الضعيف
```
حول هذا الكود ل oop
[الكود]
```
- **النموذج:** ChatGpt
- **ملخص الرد:** حوّل الكود إلى class واحد اسمه Employee فيه init ودالة calc_salary. بقي if/else على نوع الموظف وبقيت الأرقام داخل الدالة، ولم يستخدم Abstract Class ولا وراثة. الناتج صحيح.
### الأمر المهندَس
```
[Task] أنت مهندس برمجيات خبير بـ Python. أعد هيكلة الكود التالي ليصبح كائني التوجه (OOP) بالكامل.

[Context] الكود لحساب رواتب الموظفين، وبدنا نضيف أنواع موظفين جدد لاحقاً (مثل Intern) بدون تعديل الكود القديم.

[References] الكود الحالي:
(الكود الأصلي أعلاه)

[Constraints]
- طبّق مبدأ المسؤولية الواحدة (SRP)
- استخدم Abstract Class اسمه Employee مع دالة abstract اسمها calculate_salary
- FullTimeEmployee و PartTimeEmployee يرثوا منه
- لا تستخدم magic numbers، خلّي الأرقام ثوابت بالـ class
- بدون مكتبات خارجية (غير abc)
- لازم يطلع نفس الناتج الأصلي بالضبط

[Format] الكود أولاً، ثم جدول مقارنة قبل/بعد.
```
- **ملخص الرد:** كتب Abstract Class اسمه Employee، وورّث منه FullTimeEmployee و PartTimeEmployee، ووضع الأرقام كثوابت بالـ class، وأضاف SalaryReport لطباعة التقرير. الناتج مطابق للأصلي مع جدول مقارنة قبل/بعد. 
### الحل ✅
```python
from abc import ABC, abstractmethod


class Employee(ABC):
    def __init__(self, name, hours):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self):
        pass


class FullTimeEmployee(Employee):
    HOURLY_RATE = 25
    BONUS = 500

    def calculate_salary(self):
        return self.hours * self.HOURLY_RATE + self.BONUS


class PartTimeEmployee(Employee):
    HOURLY_RATE = 20

    def calculate_salary(self):
        return self.hours * self.HOURLY_RATE


def print_salaries(employees):
    for emp in employees:
        print(emp.name, emp.calculate_salary())


employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150),
]
print_salaries(employees)
```
**الناتج:**
```
Ahmad 4500
Sarah 1600
Omar 4250
```

### Evaluate → Iterate
- **Evaluate (شو لاحظت؟):**
   رد الأمر الضعيف كان صحيحاً لكن سطحياً: جمع البيانات بـ class واحد وترك if/else والأرقام داخل الدالة، فإضافة نوع جديد مثل Intern ما زالت تحتاج تعديل الكود القديم.
- **Iterate (شو عدّلت؟):**
  أعدت كتابة الأمر بإطار T-C-R-E-I: حدّدت الدور والسياق، وقيّدت الحل بـ Abstract Class ووراثة وثوابت بدل الأرقام المباشرة ونفس الناتج الأصلي، وحدّدت صيغة المخرج. فجاء الحل بالبنية المطلوبة من أول رد.

### ليش صار أفضل ✅
إضافة نوع موظف جديد = class جديد بدون تعديل الكود القديم، وما عاد في `if/else` ولا قوائم متوازية، وكل class مسؤول عن شي واحد.

---

## Prompt 2: Two Sum + مقارنة بين نموذجين (Lab · تمرين 4)

**الكود الأصلي · O(N²):**
```python
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

### الأمر الضعيف
```
خلّي هالكود أسرع
[الكود]
```
- **النموذجين:** ChatGPT و Gemini 
- **ملخص الرد:** النموذجان أعطيا حلاً صحيحاً O(N) بـ dict من أول رد، لكن بدون اختبارات وبدون معالجة للحالات الخاصة، وبشرح مختصر للتعقيد. 

### الأمر المهندَس
```
[Task] أنت خبير خوارزميات. حوّل دالة two_sum من O(N²) إلى O(N).

[Context] الدالة رح تشتغل على قوائم فيها ملايين الأرقام بخادم إنتاج.

[References] الكود الحالي:
(الكود الأصلي أعلاه)
استخدم قاموساً (dict / Hash Map) لتخزين الأرقام اللي مرّت.

[Constraints]
- تعقيد زمني O(N) بمرور واحد
- لا تستخدم نفس العنصر مرتين
- عالج الحالات الخاصة: قائمة فارغة، عنصر واحد، أرقام مكررة، لا يوجد حل
- بدون مكتبات خارجية

[Format] الكود أولاً، ثم assert tests تغطي الحالات الخاصة، ثم شرح التعقيد بـ 3 نقاط.
```

### المقارنة بين نموذجين
جرّبت **نفس الأمر المهندَس** على نموذجين:

| المعيار | النموذج 1: chatgpt | النموذج 2: gemini |
|---|---|---|
| صحة الحل | الحل صحيح، لكن اختبار واحد فيه توقع خاطئ ويفشل | الحل والاختبارات كلها صحيحة |
| التعقيد الزمني | O(N) | O(N) |
| معالجة الحالات الخاصة | 9 اختبارات (سالب، صفر، مكرر، فارغ) | 6 اختبارات، مع خروج مبكر إذا العناصر أقل من |
| جودة الشرح | مفصّل: 3 نقاط وملاحظة إنتاجية | مختصر ومنظم: 3 نقاط |

- **الاستنتاج (أيهم أفضل ولماذا):** ✍️ TODO

### الحل · O(N) ✅
```python
def two_sum(nums, target):
    seen = {}  # القيمة -> الفهرس
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return None


assert two_sum([2, 7, 11, 15], 9) == [0, 1]
assert two_sum([3, 3], 6) == [0, 1]       # أرقام مكررة
assert two_sum([3], 6) is None            # عنصر واحد
assert two_sum([], 5) is None             # قائمة فارغة
assert two_sum([1, 2, 3], 10) is None     # لا يوجد حل
assert two_sum([3, 2, 4], 6) == [1, 2]    # ما يستخدم 3 مرتين
print("All tests passed")
```

**شرح التعقيد ✅:**
1. الوقت O(N): مرور واحد، والبحث بالـ dict O(1) بالمتوسط.
2. المساحة O(N): بنخزّن بالأسوأ كل العناصر.
3. لـ 5000 عنصر: القديم حوالي 12.5 مليون مقارنة، والجديد 5000 بس.

### Evaluate → Iterate
- **Evaluate:** ✍️ TODO
- **Iterate:** ✍️ TODO

### ليش صار أفضل ✅
الأمر الضعيف ما حدّد التعقيد ولا البيئة، فممكن النموذج يحسّن الأسماء بس. الأمر المهندَس حدّد O(N) والـ Hash Map والحالات الخاصة، فطلع حل صحيح مع اختبارات.

---

## Prompt 3: البحث الثنائي (من مادة خوارزميات 1)

**الكود الأصلي · بحث خطي O(N):**
```python
def search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1
```

### الأمر الضعيف
```
اكتب لي binary search
```
- **النموذج:** ✍️ TODO
- **ملخص الرد:** ✍️ TODO

### الأمر المهندَس
```
[Task] أنت أستاذ خوارزميات. حوّل دالة البحث الخطي التالية إلى بحث ثنائي (Binary Search).

[Context] أنا طالب خوارزميات 1. القائمة مرتبة تصاعدياً وفيها ملايين العناصر.

[References] الكود الحالي:
(الكود الأصلي أعلاه)

[Constraints]
- تعقيد O(log N)، بدون recursion (استخدم while)
- احسب mid بشكل يتجنب overflow: left + (right - left) // 2
- عالج: قائمة فارغة، عنصر واحد، العنصر أول أو آخر القائمة، العنصر غير موجود
- بدون مكتبات خارجية (لا bisect)

[Format] الكود أولاً، ثم assert tests، ثم شرح لماذا O(log N) بجملتين.
```
- **ملخص الرد:** ✍️ TODO

### الحل ✅
```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1


assert binary_search([1, 3, 5, 7, 9], 7) == 3
assert binary_search([1, 3, 5, 7, 9], 1) == 0   # أول عنصر
assert binary_search([1, 3, 5, 7, 9], 9) == 4   # آخر عنصر
assert binary_search([1, 3, 5, 7, 9], 4) == -1  # غير موجود
assert binary_search([], 5) == -1               # قائمة فارغة
assert binary_search([5], 5) == 0               # عنصر واحد
print("All tests passed")
```
**شرح ✅:** كل دورة بتنصّف مساحة البحث، فبعد log₂(N) خطوة بتخلص. ولقائمة بمليون عنصر بيكفي حوالي 20 خطوة بدل مليون.

### Evaluate → Iterate
- **Evaluate:** ✍️ TODO
- **Iterate:** ✍️ TODO

### ليش صار أفضل ✅
الأمر الضعيف ممكن يرجع نسخة recursive أو بدون حالات خاصة. الأمر المهندَس حدّد الطريقة والتعقيد والحالات الحدّية والاختبارات.

---

## Prompt 4: Fibonacci وتحسين الـ Recursion (من مادة خوارزميات 1)

**الكود الأصلي · O(2^N):**
```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

### الأمر الضعيف
```
حسّن هالدالة
[الكود]
```
- **النموذج:** ✍️ TODO
- **ملخص الرد:** ✍️ TODO

### الأمر المهندَس
```
[Task] أنت أستاذ خوارزميات. حسّن دالة fibonacci التالية من تعقيد أسّي إلى خطي.

[Context] أنا طالب خوارزميات 1 وبدي أفهم ليش النسخة الأصلية بطيئة. الدالة لازم تشتغل لـ n حتى 10000.

[References] الكود الحالي:
(الكود الأصلي أعلاه)

[Constraints]
- تعقيد زمني O(N) ومساحة O(1)
- بدون recursion (لتجنب RecursionError)
- ارفع ValueError إذا n سالب
- بدون مكتبات خارجية

[Format] الكود أولاً، ثم assert tests، ثم شرح بـ 3 نقاط: ليش الأصلية O(2^N) وليش الجديدة O(N).
```
- **ملخص الرد:** ✍️ TODO

### الحل ✅
```python
def fib(n):
    if n < 0:
        raise ValueError("n must be >= 0")
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a


assert fib(0) == 0
assert fib(1) == 1
assert fib(10) == 55
assert fib(50) == 12586269025
try:
    fib(-1)
    assert False
except ValueError:
    pass
print("All tests passed")
```
**شرح ✅:**
1. الأصلية بتعيد حساب نفس القيم مرات كتير، فـ `fib(30)` لحاله بيعمل حوالي 2.7 مليون استدعاء.
2. الجديدة بتحسب كل قيمة مرة وحدة بحلقة واحدة، يعني 30 خطوة بس.
3. المساحة O(1) لأنها بتخزّن متغيرين فقط.

### Evaluate → Iterate
- **Evaluate:** ✍️ TODO
- **Iterate:** ✍️ TODO

### ليش صار أفضل ✅
الأمر الضعيف ممكن يضيف تعليقات بس. الأمر المهندَس حدّد التعقيد المطلوب ومنع الـ recursion وطلب شرح السبب، فجاء الحل صحيح ومفيد للدراسة.

---

## Prompt 5: Exception Handling و I/O Streams (من مادة برمجة 3 · Java)

**الكود الأصلي:** برنامج بيقرأ أرقام من ملف `numbers.txt` ويجمعها.
```java
import java.io.*;

public class SumFile {
    public static void main(String[] args) {
        try {
            BufferedReader br = new BufferedReader(new FileReader("numbers.txt"));
            String line;
            int sum = 0;
            while ((line = br.readLine()) != null) {
                sum += Integer.parseInt(line);
            }
            System.out.println("Sum = " + sum);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
**المشاكل فيه:** الـ reader ما بينسكّر أبداً، وبيمسك `Exception` العامة، وسطر واحد غلط بيوقّف البرنامج كله.

### الأمر الضعيف
```
حسّن هالكود
[الكود]
```
- **النموذج:** ✍️ TODO
- **ملخص الرد:** ✍️ TODO

### الأمر المهندَس
```
[Task] أنت مهندس برمجيات خبير بـ Java. أعد كتابة الكود التالي ليعالج الاستثناءات ويتعامل مع الملفات بشكل صحيح.

[Context] أنا طالب برمجة 3 وبدرس Exception Handling و I/O Streams. البرنامج بيقرأ أرقام من ملف نصي (رقم بكل سطر) ويجمعها.

[References] الكود الحالي:
(الكود الأصلي أعلاه)

[Constraints]
- استخدم try-with-resources لإغلاق الـ reader تلقائياً
- امسك استثناءات محددة (FileNotFoundException ثم IOException) بدل Exception العامة
- السطر الغلط (غير رقم) يُتجاهل مع رسالة فيها رقم السطر، وما يوقف البرنامج
- تجاهل الأسطر الفارغة
- فصّل منطق الجمع بدالة sumFile(String path) منفصلة عن main
- بدون مكتبات خارجية

[Format] الكود الكامل أولاً، ثم جدول صغير: المشكلة بالكود الأصلي | كيف انحلّت.
```
- **ملخص الرد:** ✍️ TODO

### الحل ✅
```java
import java.io.BufferedReader;
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.io.IOException;

public class SumFile {

    public static int sumFile(String path) throws IOException {
        int sum = 0;
        int lineNumber = 0;
        try (BufferedReader br = new BufferedReader(new FileReader(path))) {
            String line;
            while ((line = br.readLine()) != null) {
                lineNumber++;
                line = line.trim();
                if (line.isEmpty()) {
                    continue;
                }
                try {
                    sum += Integer.parseInt(line);
                } catch (NumberFormatException e) {
                    System.err.println("Skipping invalid line " + lineNumber + ": " + line);
                }
            }
        }
        return sum;
    }

    public static void main(String[] args) {
        try {
            System.out.println("Sum = " + sumFile("numbers.txt"));
        } catch (FileNotFoundException e) {
            System.err.println("File not found: numbers.txt");
        } catch (IOException e) {
            System.err.println("Error reading file: " + e.getMessage());
        }
    }
}
```
**التجربة:** بملف فيه `10 / 20 / abc / (سطر فاضي) / 30` الناتج `Sum = 60` مع رسالة `Skipping invalid line 3: abc`. وإذا الملف مش موجود بتطلع رسالة `File not found`.

### Evaluate → Iterate
- **Evaluate:** ✍️ TODO (مثال: هل النموذج استخدم try-with-resources؟ هل مسك FileNotFoundException قبل IOException؟)
- **Iterate:** ✍️ TODO

### ليش صار أفضل ✅
الأصلي بيسرّب الـ reader وبيمسك كل الاستثناءات بنفس الطريقة وبيوقف عند أول سطر غلط. الأمر المهندَس حدّد try-with-resources والاستثناءات المحددة وسلوك السطر الغلط، فصار الكود أضمن وأوضح.

---

## الخلاصة ✅
الأمر الضعيف بيعطي تخمين، والأمر المهندَس بإطار T-C-R-E-I بيعطي نتيجة دقيقة من أول محاولة، وEvaluate ثم Iterate هنن اللي بيحوّلوا الأمر الجيد لممتاز.
