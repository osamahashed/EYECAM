# 🔍 تحليل شامل لمشروع Eye Mouse Control (AMC)

## 📌 نظرة عامة على المشروع

**Eye Mouse Control** هو تطبيق سطح مكتب لنظام Windows يتيح التحكم الكامل بمؤشر الماوس باستخدام حركة العين والرأس عبر كاميرا الويب. يعمل **محلياً بالكامل** دون الحاجة لأي خدمات سحابية.

### التقنيات المستخدمة
| التقنية | الاستخدام |
|---------|-----------|
| Python 3.10 | لغة البرمجة الأساسية |
| MediaPipe | تتبع الوجه والعين والقزحية (478 نقطة رئيسية) |
| OpenVINO | نماذج تتبع إضافية (غير مستخدمة فعلياً) |
| PyQt6 / PySide6 | واجهة المستخدم (دعم مزدوج) |
| OpenCV | معالجة الصورة وتغذية الكاميرا |
| NumPy / SciPy | العمليات الرياضية وDelaunay Triangulation |
| pynput | التحكم بالماوس والكيبورد |

---

## 🏗️ بنية المشروع

```
Eyes-main/
├── src/                    ← الكود الأساسي للتطبيق
│   ├── main.py             ← نقطة الدخول الرئيسية
│   ├── app_controller.py   ← المتحكم المركزي (قلب التطبيق)
│   ├── gaze_estimator.py   ← استخراج بيانات العين والرأس
│   ├── calibration_manager.py ← إدارة المعايرة 9 نقاط
│   ├── cursor_mapper.py    ← تحويل بيانات النظر → إحداثيات الشاشة
│   ├── gesture_engine.py   ← كشف الرمش والغمزة والتمرير
│   ├── smoothing_filter.py ← فلتر One Euro للتنعيم
│   ├── interaction_layer.py ← طبقة التحسين (Smart Snap + Fixation Lock)
│   ├── interaction_overlay.py ← التراكب البصري
│   ├── qml_bridge.py       ← الجسر بين Python وQML (المستخدم)
│   ├── ui_controller.py    ← واجهة Qt القديمة + CalibrationOverlay
│   ├── camera_manager.py   ← إدارة الكاميرا
│   └── ...
├── qml/                    ← واجهة QML الحديثة
│   ├── main.qml            ← واجهة المستخدم الرئيسية (78KB)
│   ├── main.py             ← الواجهة الأمامية لـ QML
│   ├── i18n.py             ← نظام الترجمة (عربي/إنجليزي)
│   └── assets.py           ← أيقونات وأصول
├── config/
│   ├── default_config.json ← الإعدادات الافتراضية
│   └── calibration.json    ← بيانات المعايرة المحفوظة
└── models/                 ← نماذج OpenVINO (غير مستخدمة)
```

---

## ✅ نقاط القوة

### 1. معمارية متقدمة للمعايرة
- نظام معايرة **9 نقاط** ذكي مع ترتيب "center-out"
- **3 نماذج رياضية** للتعيين: Affine, Affine-Pose-Compensated, Quadratic
- **Thin Plate Spline (TPS)** و**Barycentric Mesh** للدقة العالية
- **Cross-Validation** تلقائي لاختيار أفضل نموذج
- حذف القيم الشاذة بـ 1.5 std بشكل تلقائي
- اكتشاف تباين الرأس أثناء المعايرة يرفض العينات غير المستقرة

### 2. محرك تحكم هجين متطور (HybridCursorEngine)
- **ثلاثة أوضاع ديناميكية**: Fixation (ثبات)، Precision (دقة)، Velocity (سرعة)
- نظام Friction + Anti-Overshoot لمنع التجاوز
- منع الانجراف عند الحواف (Edge Collision)

### 3. نظام تجميد ذكي عند الرمش والغمزة
- تجميد المؤشر فوراً عند أي إغلاق للعين (`blink_freeze_until`)
- التمييز بين: رمش طبيعي (كلتا العينين) vs غمزة (عين واحدة)
- الغمزة اليمنى = نقر يسار | الغمزة اليسرى = نقر يمين
- مقاومة الرمش بتعويض الـ pitch على مؤشر EAR

### 4. طبقة التفاعل الذكي (InteractionLayer v4)
- **Smart Snap**: جذب المؤشر للعناصر القابلة للنقر (120px radius)
- **Fixation Lock**: تثبيت المؤشر عند 4 إطارات متتالية دون حركة
- **Dynamic Precision Mode**: إبطاء المؤشر تلقائياً عند الاقتراب من هدف
- **Taskbar Mode**: تعامل خاص مع شريط المهام Windows

### 5. فلتر التنعيم One Euro
- فلتر احترافي يوازن بين: تقليل الارتعاش ✦ سرعة الاستجابة
- معاملات قابلة للضبط (`min_cutoff`, `beta`, `d_cutoff`)

### 6. دعم ثنائي لـ Qt
- يعمل مع **PyQt6** أو **PySide6** بفضل ملف `qt_compat.py`
- احتياط تلقائي في حالة عدم توفر أحدهما

### 7. نظام الكاميرا المنفصل (TrackingWorker Thread)
- معالجة الإطارات في خيط منفصل لمنع تجميد الواجهة
- آلية اكتشاف انقطاع الكاميرا وإعادة الاتصال

### 8. نظام ترجمة ثنائي (i18n)
- دعم **عربي وإنجليزي** بشكل كامل في الواجهة
- ملف `i18n.py` يحتوي على ترجمات شاملة

---

## ⚠️ نقاط الضعف

### 1. 🔴 تكرار الكلاس `HybridCursorEngine` مرتين!
**في `app_controller.py`** — الكلاس معرَّف مرتين! (السطر 60-77 و السطر 79-192)
```python
# النسخة الأولى — تعريف ناقص، يُلغى فوراً
class HybridCursorEngine:  # سطر 60
    ...
# النسخة الثانية — تستبدل الأولى
class HybridCursorEngine:  # سطر 79
    ...
```
هذا خطأ برمجي خطير — Python يستخدم النسخة الثانية فقط لكنه يُربك القراءة.

### 2. 🔴 إعدادات الواجهة لا تتصل بالنظام الخلفي
إعدادات `qml_bridge.py` (حساسية الحركة، نبضات التوقف، الصوت...إلخ) **لا تُرسَل** إلى `app_controller.py` أو `config.data`. تُحفظ في JSON منفصل لكنها لا تؤثر على سلوك التتبع الفعلي.

### 3. 🟠 دالة `_save_settings()` فارغة تماماً
```python
def _save_settings(self):
    # UIController is gone, making settings purely backend controlled.
    pass  # لا تفعل شيئاً
```

### 4. 🟠 إشكالية في `update()` في `qml_bridge.py`
```python
if "fps" in state and ...:
    self._fps = state["fps"]
    self.fpsChanged.emit()
    # bug: هذا داخل if fps، لكن last_action يُحدَّث دائماً؟
    self._lastAction = state["last_action"]  # تحديث مشروط بـ fps!
    self.lastActionChanged.emit()
```
`last_action` لا يُحدَّث إلا إذا تغير `fps` — خطأ منطقي.

### 5. 🟠 `UIController` الضخمة (1110 سطراً) غير مستخدمة جزئياً
كلاس `UIController` الكاملة (واجهة Qt القديمة) لا تُنشأ في `app_controller.py` — فقط `CalibrationOverlay` و`GridValidationOverlay` منسوخان منها مباشرةً. الكود المتبقي من UIController ميت.

### 6. 🟡 تحرير ذاكرة الكاميرا يتم في الـ main thread
تحويل الإطار إلى QImage يتم داخل `_tick()` في الـ main thread — قد يسبب تأخيراً خصوصاً مع دقة عالية.

### 7. 🟡 نماذج OpenVINO محملة لكن لا تُستخدم
مجلد `models/` يحتوي على نماذج كاملة لكن `model_runner.py` و`face_tracker.py` لا يُستدعيان بتاتاً في التطبيق (MediaPipe يقوم بكل العمل).

### 8. 🟡 `CameraWorker` القديم في `qml_bridge.py` لا يُستخدم
```python
class CameraWorker(QThread):  # موجود لكن لا يُنشأ ولا يُستخدم
```

---

## 🗑️ الملفات والأكواد غير المستخدمة

### ملفات كاملة غير مستخدمة:
| الملف | السبب |
|-------|--------|
| `src/qml_bridge_new.py` (27KB) | نسخة قديمة لـ `qml_bridge.py` — **CyberStoneLogic** لا يُستخدم |
| `src/temp_logic.py` (54KB) | ملف مؤقت ضخم جداً — اسمه يدل على أنه مؤقت |
| `src/model_runner.py` | OpenVINO pipeline — **لا يُستخدم** (MediaPipe يحل محله) |
| `src/face_tracker.py` | كلاس تتبع قديم — **لا يُستخدم** |
| `src/landmark_head_pose.py` | كلاس استخراج pose قديم — **لا يُستخدم** |
| `cam_test.py` | سكريبت اختبار يدوي — مفيد للتطوير فقط |
| `cam_test2.py` | نسخة ثانية لسكريبت اختبار الكاميرا |
| `scratch_merge.py` | سكريبت مؤقت لدمج الكود — **لا يُستخدم في الإنتاج** |
| `UIUX_EYCAM-main/` (مجلد كامل) | مشروع الواجهة الأصلي المنفصل |

### أكواد غير مستخدمة داخل ملفات:
| الملف | الكود |
|-------|-------|
| `app_controller.py` | `HybridCursorEngine` التعريف الأول (سطر 60-77) |
| `qml_bridge.py` | `CameraWorker` كلاس كامل (سطر 54-76) |
| `ui_controller.py` | كلاس `UIController` الكامل (سطر 451-1110) |
| `src/config.py` | إعدادات `dwell_click` ربما غير مكتملة الربط |
| `qml/output.txt` | ملف مخرجات مؤقت |

---

## 🐛 المشاكل التقنية الموثقة

### 1. تضارب الإعدادات بين طبقتين
- `BackendBridge` في `qml_bridge.py` يحفظ إعدادات في `user_settings.json`
- `Config` في `src/config.py` يقرأ من `default_config.json`
- **لا يوجد تزامن** بين الملفين — الإعدادات منفصلة تماماً

### 2. حساسية `_cursorText` تعتمد على `hasattr`
```python
if "cursor_text" in state and hasattr(self, "_cursorText") and ...
```
استخدام `hasattr` مع خصائص معلنة بـ `getattr(..., 'n/a')` يشير لعدم اتساق في التهيئة.

### 3. Signal مكرر في `qml_bridge.py`
```python
cameraFrameUpdated = Signal()  # سطر 83
cameraConnectedChanged = Signal()  # سطر 84
# ...
cameraFrameUpdated = Signal()  # سطر 95 — مكرر!
cameraConnectedChanged = Signal()  # سطر 107 — مكرر!
```
تعريف أربعة signals مكررة يُلغي الأول منها.

### 4. import داخل دالة `_tick()`
```python
def _tick(self):
    ...
    import cv2  # import داخل الحلقة الرئيسية — يضر بالأداء
    import logging
```

### 5. استخدام `pyautogui` في المستقبل غير مثبَّت
`triggerAction()` في `qml_bridge.py` يستخدم `pyautogui` لكنه **غير موجود في requirements.txt** — سيُفشِل عمليات النقر من الواجهة.

### 6. دعم Barycentric / TPS محدود
في `_models_to_try()`:
```python
if "barycentric_mapping" in models_to_try and len(gaze_points) >= 16:
```
يتطلب 16+ نقطة معايرة، لكن المعايرة الافتراضية فقط 9 نقاط — لن يُفعَّل أبداً بالإعداد الافتراضي.

---

## 📊 ملخص الجودة

| المعيار | التقييم | الملاحظة |
|---------|---------|---------|
| بنية المعايرة | ⭐⭐⭐⭐⭐ | متقدمة جداً، ridge regression + cross-validation |
| التتبع الأساسي | ⭐⭐⭐⭐ | MediaPipe ممتاز، خوارزميات الدمج جيدة |
| إدارة التزامن | ⭐⭐⭐ | TrackingWorker جيد، لكن إشكاليات في الـ main thread |
| ربط الواجهة بالخلفية | ⭐⭐ | منقطع — الإعدادات لا تُطبَّق على التتبع |
| نظافة الكود | ⭐⭐ | كثير من الملفات والأكواد الميتة |
| التوثيق | ⭐⭐⭐ | README جيد، تعليقات داخلية متوسطة |
| الاختبارات | ⭐⭐ | 3 ملفات اختبار، غير مكتملة |

---

## 💡 التوصيات

### أولوية عالية (يجب الإصلاح):
1. **حذف التعريف المكرر** لـ `HybridCursorEngine`
2. **إصلاح خطأ `update()`** — `last_action` يجب ألا يكون مشروطاً بـ fps
3. **ربط إعدادات الواجهة** بـ `config.data` الفعلي
4. **إضافة `pyautogui`** لـ requirements.txt أو إزالته

### أولوية متوسطة (تحسين):
5. **حذف الملفات الميتة**: `qml_bridge_new.py`, `temp_logic.py`, `model_runner.py`, `face_tracker.py`, `landmark_head_pose.py`, `scratch_merge.py`
6. **نقل `import cv2`** من داخل `_tick()` لرأس الملف
7. **إصلاح Signals المكررة** في `qml_bridge.py`

### أولوية منخفضة (مستقبلي):
8. **تكامل OpenVINO** أو حذف النماذج غير المستخدمة
9. **توحيد ملفات الإعدادات** (`user_settings.json` مع `default_config.json`)
10. **توسيع الاختبارات** لتغطي المكونات الحرجة
