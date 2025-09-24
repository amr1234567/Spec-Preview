# 📦 API Response Documentation

## ✅ Status
- **statusCode**: `200`
- **key**: `"success"`
- **message**: `null`

---

## 📊 Data Structure

The `data` property is an array of specifications.  
Each specification contains:

- **id**: Unique identifier of the specification  
- **name**: Name of the specification  
- **values**: List of available options -القيم المتاحة للخاصية- (can be `null` if none exist)

---

## 📝 Example Breakdown

### 1. الماركه (Brand)
```json
{
  "id": 92,
  "name": "الماركه",
  "values": [...]
}
```

#### Values:
- **تويوتا**
  - **id**: 161  
  - **spec** (nested specification for "تويوتا"):
    - specId: 93  
    - specName: "تويوتا"  
    - specType: 3  
    - isRequired: false  
    - isMultiSelect: false  
    - values:
      - { id: 162, name: "كامري" }  
      - { id: 163, name: "لاند كروز" }
      يعني الخاصية اللي اسمها كامري ليها خاصية اسمها تويوتا، هل الخاصية ديه ليها ابن؟، الاجابة اه

- **هوندا**
  - **id**: 164  
  - **spec** (nested specification for "هوندا"):
    - specId: 94  
    - specName: "هوندا"  
    - specType: 3  
    - isRequired: false  
    - isMultiSelect: false  
    - values:
      - { id: 165, name: "اكورد" }  
      - { id: 166, name: "اكورد ١" }
      كذلك هنا

---

### 2. الحالة (Condition)
```json
{
  "id": 90,
  "name": "الحالة",
  "values": [
    { "id": 153, "name": "جديد" },
    { "id": 154, "name": "مستعمل " }
  ]
}
```

- Options:  
  - جديد (New)  
  - مستعمل (Used)  
  هنا علي خلاف اللي فات ، الخاصية ليها ابنين (اوبشنين) كل اوبشن ملهوش ابن ف يبقوا دول اخر حاجة في السلسلة ديه

---

### 3. عدد الكيلومترات (Mileage)
```json
{
  "id": 87,
  "name": "عدد الكيلومترات",
  "values": null
}
```

- No predefined values available.

---

### 4. سنة الصنع (Year of Manufacture)
```json
{
  "id": 82,
  "name": "سنة الصنع",
  "values": null
}
```

- No predefined values available.

---

## 📐 Data Model (Simplified)

```yaml
Response:
  statusCode: number
  key: string
  message: string | null
  data: Specification[]

Specification:
  id: number
  name: string
  values: Value[] | null

Value: ``` اللي هو الاوبشنز ```
  id: number
  name: string
  spec?: Specification
```

---

## 🗂️ Summary

- The response represents **product specifications** such as **Brand, Condition, Mileage, Year**.
- **Nested specifications** exist (e.g., Brand → Model).  
- Some specifications have **predefined values**, while others (`عدد الكيلومترات`, `سنة الصنع`) expect free input.
