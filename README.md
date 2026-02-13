# week08-homework
การบ้าน week08 วิชา dstoolbox - Data Science Toolbox

## � รายการงานที่ทำ

### 1. แก้ไขไฟล์ HTML (แก้ไขหน้า 29.html)

**ปัญหา:** Slide ที่ 28 ไม่แสดงผล

**การแก้ไข:** 
- บรรทัดที่ 709
- เปลี่ยนจาก `currentSlide === 20` เป็น `currentSlide === 28`

**สาเหตุ:** มีการเขียนหน้าซ้ำทำให้ script หาหน้า 28 ไม่เจอ

---

### 2. วิเคราะห์ผลลัพธ์ PyCaret ด้วย AI

**ไฟล์:** `dstoolbox/pycaretflow.py`

#### ผลการรัน compare_models()

| Model | Accuracy | AUC | Recall | Prec. | F1 | Kappa | MCC | TT (Sec) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Logistic Regression (lr)** | **0.7689** | 0.8047 | 0.5602 | 0.7208 | 0.6279 | 0.4641 | 0.4736 | 0.573 |
| Ridge Classifier | 0.7670 | 0.8060 | 0.5497 | 0.7235 | 0.6221 | 0.4581 | 0.4690 | 0.008 |
| Linear Discriminant Analysis | 0.7670 | 0.8055 | 0.5550 | 0.7202 | 0.6243 | 0.4594 | 0.4695 | 0.007 |

#### การวิเคราะห์ด้วย AI

**โมเดลที่ดีที่สุด:** Logistic Regression

**จุดเด่น:**
- Accuracy สูงสุดที่ 76.89%
- AUC = 0.8047 แสดงว่าแยกแยะได้ดี
- โมเดล Linear ทำงานได้ดีกว่า Tree-based models

**จุดที่ควรปรับปรุง:**
- Recall ต่ำ (56%) อาจพลาดผู้ป่วยจริง
- ควรปรับ class_weight='balanced' เพื่อลด False Negative

**พารามิเตอร์ของโมเดล:**
```python
LogisticRegression(C=1.0, class_weight=None, dual=False, 
                   fit_intercept=True, max_iter=1000,
                   penalty='l2', random_state=123, 
                   solver='lbfgs')
```

---

### 3. สร้าง PyCaret MCP Server

**โครงสร้างโปรเจค:**

```
pycaret-mcp-server/
├── server.py              # MCP server หลัก
├── requirements.txt       # Dependencies
├── README.md             # คู่มือ
├── .gitignore
└── core/
    ├── __init__.py
    ├── config.py         # ตั้งค่า
    ├── execution.py      # รันโค้ดปลอดภัย
    └── evaluation.py     # ประเมินโมเดล
```

**เครื่องมือ 4 ตัว:**
1. `setup_experiment` - เริ่มต้น PyCaret
2. `compare_models` - เปรียบเทียบโมเดล
3. `run_pycaret_code` - รันโค้ดกำหนดเอง
4. `evaluate_model` - ประเมินและสร้างกราฟ

**ดัดแปลงจาก:** pandas-mcp-server

---

## 🚀 วิธีใช้งาน

### ติดตั้ง Dependencies

```bash
cd pycaret-mcp-server
pip install -r requirements.txt
```

### ทดสอบ Server

```bash
python server.py
```

---

## 📦 Dependencies

- pycaret >= 3.0.0
- pandas >= 2.0.0
- fastmcp >= 1.0.0
- scikit-learn >= 1.0.0

---

## 👨‍💻 ผู้จัดทำ

งานนี้เป็นส่วนหนึ่งของการบ้าน Week 08 วิชา Data Science Toolbox
