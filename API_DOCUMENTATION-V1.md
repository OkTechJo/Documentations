# توثيق واجهات برمجة التطبيقات - تطبيق OK Tech

## نظرة عامة

هذا المستند يحتوي على توثيق شامل لجميع واجهات برمجة التطبيقات (APIs) المطلوبة لتطبيق OK Tech. التطبيق عبارة عن نظام إدارة مبيعات ومخازن يدعم الفواتير والإيصالات والطلبات والعملاء مع نظام خصومات متقدم.

## جدول المحتويات

1. [واجهات المصادقة](#واجهات-المصادقة)
2. [واجهات الفواتير](#واجهات-الفواتير)
3. [واجهات الأصناف والمخزون](#واجهات-الأصناف-والمخزون)
4. [واجهات العملاء](#واجهات-العملاء)
5. [واجهات الخصومات](#واجهات-الخصومات)
6. [واجهات فواتير الإرجاع](#واجهات-فواتير-الإرجاع)
7. [واجهات الإيصالات](#واجهات-الإيصالات)
8. [واجهات الطلبات](#واجهات-الطلبات)
9. [واجهات التقارير](#واجهات-التقارير)
10. [رموز الحالة والأخطاء](#رموز-الحالة-والأخطاء)

---

## واجهات المصادقة

### 1. تسجيل الدخول

**URL:** `POST /api/auth/login`

**الوصف:** تسجيل دخول المستخدم للنظام

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response (Success - 200):**

```json
{
  "user": {
    "id": 1,
    "name": "محمد فقها",
    "email": "ok@oktech-jo.com",
    "image": null,
    "email_verified_at": null,
    "role_id": 1,
    "created_at": "2023-01-01T00:00:00.000000Z",
    "updated_at": "2023-01-01T00:00:00.000000Z",
    "role": {
      "id": 1,
      "name": "Web_Admin",
      "created_at": "2023-01-01T00:00:00.000000Z",
      "updated_at": "2023-01-01T00:00:00.000000Z"
    }
  },
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

### 2. تسجيل مستخدم جديد

**URL:** `POST /api/auth/register`

**الوصف:** إنشاء حساب مستخدم جديد

**Request Body:**

```json
{
  "name": "اسم المستخدم",
  "email": "user@example.com",
  "password": "password123",
  "password_confirmation": "password123"
}
```

**Response (Success - 201):**

```json
{
  "user": {
    "id": 1,
    "name": "اسم المستخدم",
    "email": "user@example.com",
    "role_id": 2,
    "created_at": "2023-01-01T00:00:00.000000Z",
    "updated_at": "2023-01-01T00:00:00.000000Z"
  },
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

---

## واجهات الفواتير

### 1. إنشاء فاتورة جديدة

**URL:** `POST /api/invoices`

**الوصف:** إنشاء فاتورة جديدة مع دعم الخصومات والمكافآت

**Headers:**

```
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**

```json
{
  "clientId": "1",
  "clientName": "سوبرماركت سلمى وسر",
  "items": [
    {
      "itemId": "1",
      "name": "هالو بلدا 25غم",
      "unit": "بكيت",
      "price": 0.28,
      "quantity": 5,
      "stockQuantity": 10,
      "originalPrice": 0.35,
      "discountAmount": 0.35,
      "discountDescription": "خصم مباشر 20%",
      "appliedDiscountType": "1",
      "isDiscountApplied": true,
      "quantityOfBonus": 0,
      "notes": ""
    }
  ],
  "subtotal": 1.4,
  "totalAmount": 1.4,
  "paidAmount": 1.4,
  "remainingAmount": 0.0,
  "notes": "ملاحظات الفاتورة",
  "paymentMethod": {
    "typeId": "1",
    "type": "cash",
    "providerName": null,
    "providerKey": null
  },
  "taxAmount": 0.0,
  "discountAmount": 0.0
}
```

**Response (Success - 201):**

```json
{
  "id": "1554",
  "invoiceNumber": "INV-2023-001554",
  "clientId": "1",
  "clientName": "سوبرماركت سلمى وسر",
  "items": [...],
  "subtotal": 1.40,
  "totalAmount": 1.40,
  "paidAmount": 1.40,
  "remainingAmount": 0.0,
  "notes": "ملاحظات الفاتورة",
  "paymentMethod": {
    "typeId": "1",
    "type": "cash"
  },
  "status": "paid",
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

### 2. جلب جميع الفواتير

**URL:** `GET /api/invoices`

**الوصف:** جلب قائمة بجميع الفواتير مع إمكانية التصفية والبحث

**Query Parameters:**

- `page` (optional): رقم الصفحة (افتراضي: 1)
- `perPage` (optional): عدد العناصر لكل صفحة (افتراضي: 20)
- `search` (optional): البحث في رقم الفاتورة أو اسم العميل
- `status` (optional): تصفية حسب الحالة (draft, confirmed, paid, cancelled, partial)
- `dateFrom` (optional): التاريخ من (YYYY-MM-DD)
- `dateTo` (optional): التاريخ إلى (YYYY-MM-DD)
- `clientId` (optional): معرف العميل
- `sortBy` (optional): ترتيب حسب (date, amount, clientName)
- `sortOrder` (optional): اتجاه الترتيب (asc, desc)

**Response (Success - 200):**

```json
{
  "data": [
    {
      "id": "1554",
      "invoiceNumber": "INV-2023-001554",
      "clientId": "1",
      "clientName": "سوبرماركت سلمى وسر",
      "subtotal": 16.9,
      "totalAmount": 16.9,
      "paidAmount": 16.9,
      "remainingAmount": 0.0,
      "status": "paid",
      "paymentMethod": {
        "typeId": "1",
        "type": "cash"
      },
      "createdAt": "2023-01-01T12:00:00.000000Z"
    }
  ],
  "meta": {
    "currentPage": 1,
    "perPage": 20,
    "total": 150,
    "lastPage": 8
  }
}
```

### 3. جلب تفاصيل فاتورة

**URL:** `GET /api/invoices/{invoice_id}`

**الوصف:** جلب تفاصيل فاتورة محددة

**Response (Success - 200):**

```json
{
  "id": "1554",
  "invoiceNumber": "INV-2023-001554",
  "clientId": "1",
  "clientName": "سوبرماركت سلمى وسر",
  "items": [
    {
      "itemId": "1",
      "name": "هالو بلدا 25غم",
      "unit": "بكيت",
      "price": 0.28,
      "quantity": 5,
      "stockQuantity": 10,
      "originalPrice": 0.35,
      "discountAmount": 0.35,
      "discountDescription": "خصم مباشر 20%",
      "appliedDiscountType": "1",
      "isDiscountApplied": true,
      "quantityOfBonus": 0,
      "total": 1.4
    }
  ],
  "subtotal": 1.4,
  "totalAmount": 1.4,
  "paidAmount": 1.4,
  "remainingAmount": 0.0,
  "notes": "ملاحظات الفاتورة",
  "paymentMethod": {
    "paymentId": "1",
    "type": "cash"
  },
  "status": "paid",
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```


---

## واجهات الأصناف والمخزون

### 1. جلب أصناف المتجر مع الكميات

**URL:** `GET /api/store/items`

**الوصف:** جلب جميع أصناف المتجر مع الكميات المتاحة

**Query Parameters:**

- `storeId` (optional): معرف المتجر

**Response (Success - 200):**

```json
[
  {
    "itemNumber": "1_00009",
    "itemName": "ارز الضياء",
    "storeName": "المستودع الرئيسي",
    "price": 1.1,
    "unitDescription": "كيلو",
    "quantity": 442,
    "tax": "0",
    "averageCost": 0,
    "barcode": "1003000029",
    "category": "حبوب",
    "isActive": true
  },
  {
    "itemNumber": "1_00028",
    "itemName": "شومر ناعم",
    "storeName": "المستودع الرئيسي",
    "price": 0.0,
    "unitDescription": "كيلو",
    "quantity": 30.884,
    "tax": "16",
    "averageCost": 0,
    "barcode": "1003000030",
    "category": "بهارات",
    "isActive": true
  }
]
```

### 2. إضافة صنف جديد

**URL:** `POST /api/items`

**الوصف:** إضافة صنف جديد للمخزون

**Request Body:**

```json
{
  "name": "اسم الصنف",
  "barcode": "1003000031",
  "unit": "كيلو",
  "price": 5.5,
  "cost": 4.0,
  "stockQuantity": 100,
  "category": "فئة الصنف",
  "description": "وصف الصنف",
  "taxRate": "16",
  "isActive": true
}
```

**Response (Success - 201):**

```json
{
  "id": "101",
  "name": "اسم الصنف",
  "barcode": "1003000031",
  "unit": "كيلو",
  "price": 5.5,
  "cost": 4.0,
  "stockQuantity": 100,
  "category": "فئة الصنف",
  "description": "وصف الصنف",
  "taxRate": "16",
  "isActive": true,
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

### 3. تحديث كمية صنف

**URL:** `PUT /api/items/{item_id}/quantity`

**الوصف:** تحديث كمية صنف في المخزون

**Request Body:**

```json
{
  "quantity": 500,
  "operation": "add", // add, subtract, set
  "notes": "سبب التعديل"
}
```

**Response (Success - 200):**

```json
{
  "id": "1",
  "quantity": 600,
  "previousQuantity": 100,
  "operation": "add",
  "quantityChanged": 500,
  "notes": "سبب التعديل",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

### 4. جلب الوحدات المتاحة

**URL:** `GET /api/units`

**الوصف:** جلب جميع وحدات القياس المتاحة

**Response (Success - 200):**

```json
[
  {
    "id": 1,
    "name": "كيلو",
    "symbol": "كغ",
    "isActive": true
  },
  {
    "id": 2,
    "name": "قطعة",
    "symbol": "قطعة",
    "isActive": true
  }
]
```

---

## واجهات العملاء

### 1. جلب عملاء مندوب المبيعات

**URL:** `GET /api/salesman/customers/{username}/{user_id}`

**الوصف:** جلب قائمة عملاء مندوب مبيعات محدد

**Response (Success - 200):**

```json
[
  {
    "id": "5",
    "name": "Basem Emad",
    "accountNumber": "3000210005",
    "payType": "",
    "salesman": "002",
    "allowedBalance": "",
    "gpsLocation": "",
    "xLocation": "",
    "yLocation": "",
    "allowCheques": "",
    "currentBalance": 0,
    "type": "",
    "mainPersonName": "",
    "visitDay": "",
    "clientDiscount": 0
  }
]
```

### 2. إضافة عميل جديد

**URL:** `POST /api/clients`

**الوصف:** إضافة عميل جديد للنظام مع دعم أنواع الطلبات والمرفقات

**Request Body:**

```json
{
  "name": "اسم العميل",
  "phone": "0795551234",
  "email": "client@example.com",
  "address": "عنوان العميل",
  "taxNumber": "123456789",
  "type": "individual", // individual, company
  "managerName": "اسم المسؤول", // مطلوب للشركات
  "commercialRegistryImagePath": "/uploads/commercial_registry_123.jpg", // مطلوب للشركات
  "residenceImagePath": "/uploads/residence_123.jpg", // مطلوب للشركات
  "selectedOrderType": "retail", // retail, wholesale, mall
  "salesmanId": "001",
  "payType": "cash", // cash, credit
  "allowedBalance": 1000.0,
  "clientDiscount": 5.0,
  "visitDay": "sunday",
  "mainPersonName": "الشخص المسؤول",
  "allowCheques": true
}
```

**Response (Success - 201):**

```json
{
  "id": "6",
  "name": "اسم العميل",
  "phone": "0795551234",
  "email": "client@example.com",
  "address": "عنوان العميل",
  "taxNumber": "123456789",
  "type": "individual",
  "managerName": null,
  "commercialRegistryImagePath": null,
  "residenceImagePath": null,
  "selectedOrderType": "retail",
  "availableOrderTypes": ["retail"], // يتم حسابها تلقائياً حسب نوع العميل
  "balance": 0.0,
  "isActive": true,
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

**ملاحظات مهمة:**

- **للعملاء الأفراد**: يُسمح فقط بنوع الطلب "مفرق" (retail)
- **للشركات**: يُسمح بجميع أنواع الطلبات (مفرق، جملة، مول)
- **الحقول المطلوبة للشركات**: managerName, commercialRegistryImagePath, residenceImagePath
- **رفع الصور**: يجب رفع الصور أولاً باستخدام endpoint منفصل وإرسال المسار في الطلب

### 3. جلب جميع العملاء

**URL:** `GET /api/clients`

**الوصف:** جلب قائمة بجميع العملاء مع جميع التفاصيل

**Query Parameters:**


**Response (Success - 200):**

```json
{
  "data": [
    {
      "id": "1",
      "name": "سوبرماركت الأمانة",
      "phone": "0795551234",
      "email": "info@alamana.com",
      "address": "عمان - الجبيهة",
      "taxNumber": "123456789",
      "type": "company",
      "managerName": "أحمد محمد",
      "commercialRegistryImagePath": "/uploads/commercial_registry_1.jpg",
      "residenceImagePath": "/uploads/residence_1.jpg",
      "selectedOrderType": "wholesale",
      "availableOrderTypes": ["retail", "wholesale", "mall"],
      "balance": 250.5,
      "isActive": true,
      "createdAt": "2023-01-01T12:00:00.000000Z",
      "updatedAt": "2023-01-15T08:30:00.000000Z"
    },
    {
      "id": "2",
      "name": "محمد أحمد الخطيب",
      "phone": "0791234567",
      "email": null,
      "address": "إربد - البارحة",
      "taxNumber": null,
      "type": "individual",
      "managerName": null,
      "commercialRegistryImagePath": null,
      "residenceImagePath": null,
      "selectedOrderType": "retail",
      "availableOrderTypes": ["retail"],
      "balance": 0.0,
      "isActive": true,
      "createdAt": "2023-01-02T14:20:00.000000Z",
      "updatedAt": "2023-01-02T14:20:00.000000Z"
    }
  ],
  "meta": {
    "currentPage": 1,
    "perPage": 20,
    "total": 150,
    "lastPage": 8
  }
}
```

### 4. رفع صور العملاء

**URL:** `POST /api/clients/upload-image`

**الوصف:** رفع صور السجل التجاري والإقامة للعملاء

**Headers:**

```
Authorization: Bearer {token}
Content-Type: multipart/form-data
```

**Request Body:**

```
Form Data:
- image: [File] (مطلوب)
- type: "commercial_registry" | "residence" (مطلوب)
- client_id: "123" (اختياري للتحديث)
```

**Response (Success - 201):**

```json
{
  "message": "تم رفع الصورة بنجاح",
  "imagePath": "/uploads/commercial_registry_123_20230101.jpg",
  "imageUrl": "https://api.oktech.com/uploads/commercial_registry_123_20230101.jpg"
}
```

### 5. تحديث عميل

**URL:** `PUT /api/clients/{client_id}` _(Assumed)_

**الوصف:** تحديث بيانات عميل مع الحقول الجديدة

**Request Body:** (نفس هيكل إنشاء عميل جديد)

### 6. جلب تفاصيل عميل

**URL:** `GET /api/clients/{client_id}` _(Assumed)_

**الوصف:** جلب تفاصيل عميل محدد مع جميع الحقول

**Response (Success - 200):**

```json
{
  "id": "1",
  "name": "سوبرماركت الأمانة",
  "phone": "0795551234",
  "email": "info@alamana.com",
  "address": "عمان - الجبيهة",
  "taxNumber": "123456789",
  "type": "company",
  "managerName": "أحمد محمد",
  "commercialRegistryImagePath": "/uploads/commercial_registry_1.jpg",
  "commercialRegistryImageUrl": "https://api.oktech.com/uploads/commercial_registry_1.jpg",
  "residenceImagePath": "/uploads/residence_1.jpg",
  "residenceImageUrl": "https://api.oktech.com/uploads/residence_1.jpg",
  "selectedOrderType": "wholesale",
  "availableOrderTypes": ["retail", "wholesale", "mall"],
  "balance": 250.5,
  "isActive": true,
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-15T08:30:00.000000Z"
}
```

### 7. حذف عميل

**URL:** `DELETE /api/clients/{client_id}` _(Assumed)_

**الوصف:** حذف عميل (Soft Delete)

---

## أنواع الطلبات (Order Types)

### نظرة عامة على أنواع الطلبات

يدعم النظام ثلاثة أنواع من الطلبات:

1. **مفرق (Retail)**: للمبيعات الفردية الصغيرة
2. **جملة (Wholesale)**: للمبيعات بالجملة بكميات كبيرة
3. **مول (Mall)**: للمبيعات الخاصة بالمولات والمراكز التجارية

### قواعد أنواع الطلبات

- **العملاء الأفراد (Individual)**: يُسمح لهم فقط بنوع الطلب "مفرق"
- **الشركات (Company)**: يُسمح لهم باختيار أي من الأنواع الثلاثة

### جلب أنواع الطلبات المتاحة

**URL:** `GET /api/order-types`

**الوصف:** جلب جميع أنواع الطلبات المتاحة في النظام

**Response (Success - 200):**

```json
[
  {
    "key": "retail",
    "nameAr": "مفرق",
    "nameEn": "Retail",
    "description": "مبيعات فردية بكميات صغيرة"
  },
  {
    "key": "wholesale",
    "nameAr": "جملة",
    "nameEn": "Wholesale",
    "description": "مبيعات بالجملة بكميات كبيرة"
  },
  {
    "key": "mall",
    "nameAr": "مول",
    "nameEn": "Mall",
    "description": "مبيعات خاصة بالمولات والمراكز التجارية"
  }
]
```

### جلب أنواع الطلبات المتاحة للعميل

**URL:** `GET /api/clients/{client_id}/available-order-types`

**الوصف:** جلب أنواع الطلبات المتاحة لعميل محدد حسب نوعه

**Response (Success - 200):**

```json
{
  "clientId": "1",
  "clientType": "company",
  "availableOrderTypes": [
    {
      "key": "retail",
      "nameAr": "مفرق",
      "isSelected": false
    },
    {
      "key": "wholesale",
      "nameAr": "جملة",
      "isSelected": true
    },
    {
      "key": "mall",
      "nameAr": "مول",
      "isSelected": false
    }
  ]
}
```

---

## واجهات الخصومات

### 1. جلب قواعد خصم صنف

**URL:** `GET /api/discounts/item/{item_id}` _(Assumed)_

**الوصف:** جلب جميع قواعد الخصم المطبقة على صنف محدد

**Response (Success - 200):**

```json
[
  {
    "discountType": 1,
    "itemNumber": "1_00005",
    "description": "خصم مباشر بدون شرط كمية",
    "itemNewPrice": 0.95,
    "itemMinQuantity": null,
    "secondItemNumber": null,
    "secondItemQuantity": null,
    "linkedItemNumber": null,
    "linkedItemNewPrice": null
  },
  {
    "discountType": 2,
    "itemNumber": "1_00006",
    "description": "خصم السعر عند الوصول للحد الأدنى",
    "itemMinQuantity": 10,
    "itemNewPrice": 0.9,
    "secondItemNumber": null,
    "secondItemQuantity": null,
    "linkedItemNumber": null,
    "linkedItemNewPrice": null
  },
  {
    "discountType": 3,
    "itemNumber": "1_00007",
    "description": "اشتري أ واحصل على ب مجاناً",
    "itemMinQuantity": 10,
    "itemNewPrice": null,
    "secondItemNumber": "1_00101",
    "secondItemQuantity": 2,
    "linkedItemNumber": null,
    "linkedItemNewPrice": null
  },
  {
    "discountType": 4,
    "itemNumber": "1_00009",
    "description": "خصم صنف مرتبط عند الوصول لكمية محددة",
    "itemMinQuantity": 10,
    "itemNewPrice": null,
    "secondItemNumber": null,
    "secondItemQuantity": null,
    "linkedItemNumber": "1_00028",
    "linkedItemNewPrice": 0.75
  }
]
```

### 2. إنشاء قاعدة خصم جديدة

**URL:** `POST /api/discounts` _(Assumed)_

**الوصف:** إنشاء قاعدة خصم جديدة

**Request Body:**

```json
{
  "discountType": 1, // 1=مباشر, 2=مشروط, 3=مكافأة, 4=مرتبط
  "itemNumber": "1_00005",
  "description": "وصف الخصم",
  "itemNewPrice": 0.95, // للنوع 1 و 2
  "itemMinQuantity": 10, // للنوع 2, 3, 4
  "secondItemNumber": "1_00101", // للنوع 3
  "secondItemQuantity": 2, // للنوع 3
  "linkedItemNumber": "1_00028", // للنوع 4
  "linkedItemNewPrice": 0.75, // للنوع 4
  "startDate": "2023-01-01",
  "endDate": "2023-12-31",
  "isActive": true
}
```

**Response (Success - 201):**

```json
{
  "id": "D001",
  "discountType": 1,
  "itemNumber": "1_00005",
  "description": "وصف الخصم",
  "itemNewPrice": 0.95,
  "itemMinQuantity": null,
  "secondItemNumber": null,
  "secondItemQuantity": null,
  "linkedItemNumber": null,
  "linkedItemNewPrice": null,
  "startDate": "2023-01-01",
  "endDate": "2023-12-31",
  "isActive": true,
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

### 3. تحديث قاعدة خصم

**URL:** `PUT /api/discounts/{discount_id}` _(Assumed)_

**الوصف:** تحديث قاعدة خصم موجودة

**Request Body:** (نفس هيكل إنشاء قاعدة خصم جديدة)

**Response (Success - 200):**

```json
{
  "id": "D001",
  "discountType": 1,
  "itemNumber": "1_00005",
  "description": "وصف الخصم المحدث",
  "itemNewPrice": 0.85,
  "itemMinQuantity": null,
  "secondItemNumber": null,
  "secondItemQuantity": null,
  "linkedItemNumber": null,
  "linkedItemNewPrice": null,
  "startDate": "2023-01-01",
  "endDate": "2023-12-31",
  "isActive": true,
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-02T10:30:00.000000Z"
}
```

### 4. حذف قاعدة خصم

**URL:** `DELETE /api/discounts/{discount_id}` _(Assumed)_

**الوصف:** حذف قاعدة خصم (Soft Delete)

**Response (Success - 200):**

```json
{
  "message": "تم حذف قاعدة الخصم بنجاح"
}
```

---

## واجهات فواتير الإرجاع

### 1. إنشاء فاتورة إرجاع

**URL:** `POST /api/return-invoices` _(Assumed)_

**الوصف:** إنشاء فاتورة إرجاع جديدة

**Request Body:**

```json
{
  "clientId": "1",
  "clientName": "سوبرماركت سلمى وسر",
  "originalInvoiceId": "1554",
  "originalInvoiceNumber": "INV-2023-001554",
  "returnReason": "damaged", // damaged, expired, customer_request, quality_issue
  "items": [
    {
      "itemId": "1",
      "name": "هالو بلدا 25غم",
      "unit": "بكيت",
      "price": 0.35,
      "returnedQuantity": 2,
      "originalQuantity": 5,
      "returnReason": "damaged",
      "notes": "تالف أثناء النقل"
    }
  ],
  "subtotal": 0.7,
  "totalAmount": 0.7,
  "refundAmount": 0.7,
  "notes": "ملاحظات فاتورة الإرجاع"
}
```

**Response (Success - 201):**

```json
{
  "id": "RI001",
  "returnInvoiceNumber": "RET-2023-001",
  "clientId": "1",
  "clientName": "سوبرماركت سلمى وسر",
  "originalInvoiceId": "1554",
  "originalInvoiceNumber": "INV-2023-001554",
  "returnReason": "damaged",
  "status": "pending", // pending, approved, rejected
  "items": [
    {
      "itemId": "1",
      "name": "هالو بلدا 25غم",
      "unit": "بكيت",
      "price": 0.35,
      "returnedQuantity": 2,
      "originalQuantity": 5,
      "returnReason": "damaged",
      "notes": "تالف أثناء النقل",
      "total": 0.7
    }
  ],
  "subtotal": 0.7,
  "totalAmount": 0.7,
  "refundAmount": 0.7,
  "notes": "ملاحظات فاتورة الإرجاع",
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

### 2. جلب فواتير الإرجاع

**URL:** `GET /api/return-invoices` _(Assumed)_

**Query Parameters:**

- `originalInvoiceId` (optional): معرف الفاتورة الأصلية
- `returnReason` (optional): سبب الإرجاع
- `status` (optional): حالة فاتورة الإرجاع

**Response (Success - 200):**

```json
{
  "data": [
    {
      "id": "RI001",
      "returnInvoiceNumber": "RET-2023-001",
      "clientId": "1",
      "clientName": "سوبرماركت سلمى وسر",
      "originalInvoiceId": "1554",
      "originalInvoiceNumber": "INV-2023-001554",
      "returnReason": "damaged",
      "status": "approved",
      "refundAmount": 0.7,
      "createdAt": "2023-01-01T12:00:00.000000Z"
    }
  ],
  "meta": {
    "currentPage": 1,
    "perPage": 20,
    "total": 25,
    "lastPage": 2
  }
}
```

### 3. تحديث فاتورة إرجاع

**URL:** `PUT /api/return-invoices/{return_invoice_id}` _(Assumed)_

**الوصف:** تحديث فاتورة إرجاع موجودة

**Request Body:** (نفس هيكل إنشاء فاتورة إرجاع جديدة)

**Response (Success - 200):**

```json
{
  "id": "RI001",
  "returnInvoiceNumber": "RET-2023-001",
  "clientId": "1",
  "clientName": "سوبرماركت سلمى وسر",
  "originalInvoiceId": "1554",
  "originalInvoiceNumber": "INV-2023-001554",
  "returnReason": "damaged",
  "status": "pending",
  "items": [...],
  "subtotal": 0.7,
  "totalAmount": 0.7,
  "refundAmount": 0.7,
  "notes": "ملاحظات محدثة",
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-02T09:30:00.000000Z"
}
```

### 4. الموافقة على فاتورة إرجاع

**URL:** `POST /api/return-invoices/{return_invoice_id}/approve` _(Assumed)_

**الوصف:** الموافقة على فاتورة إرجاع وإرجاع الكميات للمخزون

**Request Body:**

```json
{
  "approvedBy": "مدير المتجر",
  "notes": "تمت الموافقة"
}
```

**Response (Success - 200):**

```json
{
  "id": "RI001",
  "returnInvoiceNumber": "RET-2023-001",
  "status": "approved",
  "approvedBy": "مدير المتجر",
  "approvedAt": "2023-01-02T10:15:00.000000Z",
  "notes": "تمت الموافقة",
  "message": "تمت الموافقة على فاتورة الإرجاع وإعادة الكميات للمخزون"
}
```

---

## واجهات الإيصالات

### 1. إنشاء سند قبض

**URL:** `POST /api/receipts` _(Assumed)_

**الوصف:** إنشاء سند قبض جديد

**Request Body:**

```json
{
  "clientId": "1",
  "receiptType": "cash", // cash, cheque, bank_transfer
  "amount": 500.0,
  "date": "2023-01-01",
  "notes": "دفعة من العميل",
  // للشيكات فقط
  "chequeNumber": "123456",
  "bankName": "البنك الأهلي",
  "chequeMaturityDate": "2023-02-01"
}
```

**Response (Success - 201):**

```json
{
  "id": "R001",
  "receiptNumber": "REC-2023-001",
  "client": {
    "id": "1",
    "name": "سوبرماركت سلمى وسر"
  },
  "receiptType": "cash",
  "amount": 500.0,
  "date": "2023-01-01",
  "status": "confirmed",
  "notes": "دفعة من العميل",
  "chequeNumber": null,
  "bankName": null,
  "chequeMaturityDate": null,
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

### 2. جلب الإيصالات

**URL:** `GET /api/receipts` _(Assumed)_

**Query Parameters:**

- `clientId` (optional): معرف العميل
- `receiptType` (optional): نوع الإيصال
- `status` (optional): حالة الإيصال
- `dateFrom` (optional): التاريخ من
- `dateTo` (optional): التاريخ إلى

**Response (Success - 200):**

```json
{
  "data": [
    {
      "id": "R001",
      "receiptNumber": "REC-2023-001",
      "client": {
        "id": "1",
        "name": "سوبرماركت سلمى وسر"
      },
      "receiptType": "cash",
      "amount": 500.0,
      "date": "2023-01-01",
      "status": "confirmed",
      "createdAt": "2023-01-01T12:00:00.000000Z"
    },
    {
      "id": "R002",
      "receiptNumber": "REC-2023-002",
      "client": {
        "id": "2",
        "name": "محمد أحمد الخطيب"
      },
      "receiptType": "cheque",
      "amount": 1200.0,
      "date": "2023-01-02",
      "status": "pending",
      "chequeNumber": "123456",
      "bankName": "البنك الأهلي",
      "chequeMaturityDate": "2023-02-01",
      "createdAt": "2023-01-02T14:30:00.000000Z"
    }
  ],
  "meta": {
    "currentPage": 1,
    "perPage": 20,
    "total": 45,
    "lastPage": 3
  }
}
```

### 3. تحديث إيصال

**URL:** `PUT /api/receipts/{receipt_id}` _(Assumed)_

**الوصف:** تحديث إيصال موجود

**Request Body:** (نفس هيكل إنشاء إيصال جديد)

**Response (Success - 200):**

```json
{
  "id": "R001",
  "receiptNumber": "REC-2023-001",
  "client": {
    "id": "1",
    "name": "سوبرماركت سلمى وسر"
  },
  "receiptType": "cash",
  "amount": 600.0,
  "date": "2023-01-01",
  "status": "confirmed",
  "notes": "دفعة محدثة من العميل",
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-02T09:15:00.000000Z"
}
```

### 4. حذف إيصال

**URL:** `DELETE /api/receipts/{receipt_id}` _(Assumed)_

**الوصف:** حذف إيصال (Soft Delete)

**Response (Success - 200):**

```json
{
  "message": "تم حذف الإيصال بنجاح"
}
```

---

## واجهات الطلبات

### 1. إنشاء طلب مبيعات

**URL:** `POST /api/sales-requests` _(Assumed)_

**الوصف:** إنشاء طلب مبيعات جديد

**Request Body:**

```json
{
  "clientId": "1",
  "date": "2023-01-01",
  "items": [
    {
      "itemId": "1",
      "name": "هالو بلدا 25غم",
      "barcode": "1003000029",
      "unit": "بكيت",
      "price": 0.35,
      "quantity": 10,
      "availableQuantity": 50,
      "specialPrice": 0.3,
      "description": "وصف الصنف"
    }
  ],
  "subtotal": 3.0,
  "discount": 0.5,
  "totalAmount": 2.5,
  "notes": "ملاحظات الطلب"
}
```

**Response (Success - 201):**

```json
{
  "id": "SR001",
  "requestNumber": "SALES-2023-001",
  "type": "sales",
  "clientId": "1",
  "clientName": "سوبرماركت سلمى وسر",
  "date": "2023-01-01",
  "status": "pending", // pending, approved, rejected
  "items": [
    {
      "itemId": "1",
      "name": "هالو بلدا 25غم",
      "barcode": "1003000029",
      "unit": "بكيت",
      "price": 0.35,
      "quantity": 10,
      "availableQuantity": 50,
      "specialPrice": 0.3,
      "total": 3.0
    }
  ],
  "subtotal": 3.0,
  "discount": 0.5,
  "totalAmount": 2.5,
  "notes": "ملاحظات الطلب",
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

### 2. إنشاء طلب تحميل

**URL:** `POST /api/load-requests` _(Assumed)_

**الوصف:** إنشاء طلب تحميل جديد

**Request Body:**

```json
{
  "date": "2023-01-01",
  "items": [
    {
      "itemId": "1",
      "name": "هالو بلدا 25غم",
      "barcode": "1003000029",
      "unit": "بكيت",
      "price": 0.35,
      "quantity": 100,
      "availableQuantity": 500
    }
  ],
  "notes": "ملاحظات طلب التحميل"
}
```

**Response (Success - 201):**

```json
{
  "id": "LR001",
  "requestNumber": "LOAD-2023-001",
  "type": "load",
  "date": "2023-01-01",
  "status": "pending", // pending, approved, rejected
  "items": [
    {
      "itemId": "1",
      "name": "هالو بلدا 25غم",
      "barcode": "1003000029",
      "unit": "بكيت",
      "price": 0.35,
      "quantity": 100,
      "availableQuantity": 500,
      "total": 35.0
    }
  ],
  "totalAmount": 35.0,
  "notes": "ملاحظات طلب التحميل",
  "createdAt": "2023-01-01T12:00:00.000000Z",
  "updatedAt": "2023-01-01T12:00:00.000000Z"
}
```

### 3. جلب الطلبات

**URL:** `GET /api/requests` _(Assumed)_

**Query Parameters:**

- `type` (optional): نوع الطلب (sales, load)
- `status` (optional): حالة الطلب
- `dateFrom` (optional): التاريخ من
- `dateTo` (optional): التاريخ إلى

**Response (Success - 200):**

```json
{
  "data": [
    {
      "id": "SR001",
      "requestNumber": "SALES-2023-001",
      "type": "sales",
      "clientId": "1",
      "clientName": "سوبرماركت سلمى وسر",
      "date": "2023-01-01",
      "status": "approved",
      "totalAmount": 2.5,
      "createdAt": "2023-01-01T12:00:00.000000Z"
    },
    {
      "id": "LR001",
      "requestNumber": "LOAD-2023-001",
      "type": "load",
      "date": "2023-01-01",
      "status": "pending",
      "totalAmount": 35.0,
      "createdAt": "2023-01-01T14:30:00.000000Z"
    }
  ],
  "meta": {
    "currentPage": 1,
    "perPage": 20,
    "total": 30,
    "lastPage": 2
  }
}
```

### 4. الموافقة على طلب

**URL:** `POST /api/requests/{request_id}/approve` _(Assumed)_

**الوصف:** الموافقة على طلب مبيعات أو تحميل

**Request Body:**

```json
{
  "approvedBy": "مدير المبيعات",
  "notes": "تمت الموافقة"
}
```

**Response (Success - 200):**

```json
{
  "id": "SR001",
  "requestNumber": "SALES-2023-001",
  "status": "approved",
  "approvedBy": "مدير المبيعات",
  "approvedAt": "2023-01-02T10:00:00.000000Z",
  "notes": "تمت الموافقة",
  "message": "تمت الموافقة على الطلب بنجاح"
}
```

### 5. رفض طلب

**URL:** `POST /api/requests/{request_id}/reject` _(Assumed)_

**الوصف:** رفض طلب مبيعات أو تحميل

**Request Body:**

```json
{
  "rejectionReason": "سبب الرفض",
  "notes": "ملاحظات الرفض"
}
```

**Response (Success - 200):**

```json
{
  "id": "SR001",
  "requestNumber": "SALES-2023-001",
  "status": "rejected",
  "rejectedBy": "مدير المبيعات",
  "rejectedAt": "2023-01-02T11:30:00.000000Z",
  "rejectionReason": "سبب الرفض",
  "notes": "ملاحظات الرفض",
  "message": "تم رفض الطلب"
}
```

---

## واجهات التقارير

### 1. تقرير المبيعات

**URL:** `GET /api/reports/sales` _(Assumed)_

**Query Parameters:**

- `dateFrom`: التاريخ من (مطلوب)
- `dateTo`: التاريخ إلى (مطلوب)
- `clientId` (optional): معرف العميل
- `salesmanId` (optional): معرف مندوب المبيعات
- `itemId` (optional): معرف الصنف

**Response (Success - 200):**

```json
{
  "summary": {
    "totalSales": 15750.50,
    "totalInvoices": 125,
    "averageInvoiceValue": 126.00,
    "topSellingItems": [
      {
        "itemId": "1_00009",
        "itemName": "ارز الضياء",
        "totalQuantitySold": 442,
        "totalRevenue": 485.20
      }
    ]
  },
  "salesByDay": [
    {
      "date": "2023-01-01",
      "totalSales": 1250.75,
      "invoiceCount": 8
    },
    {
      "date": "2023-01-02", 
      "totalSales": 980.25,
      "invoiceCount": 6
    }
  ],
  "salesByClient": [
    {
      "clientId": "1",
      "clientName": "سوبرماركت الأمانة",
      "totalSales": 2500.00,
      "invoiceCount": 15
    }
  ]
}
```

### 2. تقرير المخزون

**URL:** `GET /api/reports/inventory` _(Assumed)_

**Query Parameters:**

- `category` (optional): فئة الأصناف
- `lowStock` (optional): الأصناف منخفضة المخزون

**Response (Success - 200):**

```json
{
  "summary": {
    "totalItems": 1250,
    "totalValue": 45750.25,
    "lowStockItems": 25,
    "outOfStockItems": 5
  },
  "items": [
    {
      "itemNumber": "1_00009",
      "itemName": "ارز الضياء",
      "category": "حبوب",
      "currentQuantity": 442,
      "unitPrice": 1.1,
      "totalValue": 486.20,
      "lastUpdated": "2023-01-01T12:00:00.000000Z"
    },
    {
      "itemNumber": "1_00028",
      "itemName": "شومر ناعم",
      "category": "بهارات",
      "currentQuantity": 30.884,
      "unitPrice": 0.0,
      "totalValue": 0.0,
      "lastUpdated": "2023-01-01T12:00:00.000000Z"
    }
  ],
  "lowStockAlerts": [
    {
      "itemNumber": "1_00050",
      "itemName": "صنف منخفض المخزون",
      "currentQuantity": 5,
      "minimumQuantity": 20
    }
  ]
}
```

### 3. تقرير العملاء

**URL:** `GET /api/reports/customers` _(Assumed)_

**Query Parameters:**

- `balanceType` (optional): نوع الرصيد (positive, negative, zero)
- `clientType` (optional): نوع العميل

**Response (Success - 200):**

```json
{
  "summary": {
    "totalClients": 150,
    "activeClients": 125,
    "totalBalance": 12500.75,
    "positiveBalance": 8750.25,
    "negativeBalance": -1250.50
  },
  "clients": [
    {
      "id": "1",
      "name": "سوبرماركت الأمانة",
      "type": "company",
      "balance": 250.5,
      "totalPurchases": 15750.00,
      "lastPurchaseDate": "2023-01-15T08:30:00.000000Z",
      "status": "active"
    },
    {
      "id": "2",
      "name": "محمد أحمد الخطيب",
      "type": "individual",
      "balance": 0.0,
      "totalPurchases": 1200.00,
      "lastPurchaseDate": "2023-01-10T14:20:00.000000Z",
      "status": "active"
    }
  ]
}
```

### 4. تقرير الخصومات

**URL:** `GET /api/reports/discounts` _(Assumed)_

**Query Parameters:**

- `dateFrom`: التاريخ من
- `dateTo`: التاريخ إلى
- `discountType` (optional): نوع الخصم

**Response (Success - 200):**

```json
{
  "summary": {
    "totalDiscountsApplied": 45,
    "totalDiscountAmount": 1250.75,
    "averageDiscountPerInvoice": 27.79,
    "mostUsedDiscountType": 1
  },
  "discountsByType": [
    {
      "discountType": 1,
      "description": "خصم مباشر",
      "timesApplied": 20,
      "totalAmount": 650.25
    },
    {
      "discountType": 2,
      "description": "خصم مشروط بالكمية",
      "timesApplied": 15,
      "totalAmount": 400.50
    }
  ],
  "discountsByItem": [
    {
      "itemNumber": "1_00005",
      "itemName": "صنف مخفض",
      "discountType": 1,
      "timesApplied": 8,
      "totalDiscountAmount": 280.00,
      "originalPrice": 0.35,
      "discountedPrice": 0.28
    }
  ]
}
```

---

## رموز الحالة والأخطاء

### رموز الحالة الناجحة

- `200 OK`: العملية نجحت
- `201 Created`: تم إنشاء المورد بنجاح
- `204 No Content`: العملية نجحت بدون محتوى

### رموز أخطاء العميل

- `400 Bad Request`: طلب غير صحيح
- `401 Unauthorized`: غير مصرح
- `403 Forbidden`: ممنوع
- `404 Not Found`: المورد غير موجود
- `422 Unprocessable Entity`: خطأ في التحقق من البيانات

### رموز أخطاء الخادم

- `500 Internal Server Error`: خطأ داخلي في الخادم
- `503 Service Unavailable`: الخدمة غير متاحة

### هيكل رسائل الخطأ

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "status_code": 400,
    "message": "فشل في التحقق من البيانات",
    "details": {
      "email": ["حقل البريد الإلكتروني مطلوب"],
      "password": ["كلمة المرور يجب أن تكون 8 أحرف على الأقل"]
    }
  }
}
```

---

## ملاحظات مهمة للفريق

### 1. المصادقة والأمان

- جميع APIs (عدا تسجيل الدخول والتسجيل) تتطلب رمز JWT في Header

### 2. نظام الخصومات

- دعم 4 أنواع من الخصومات كما هو موضح
- تطبيق الخصومات تلقائياً عند إضافة الأصناف
- التحقق من صحة قواعد الخصم قبل التطبيق

### 3. إدارة المخزون

- تحديث الكميات تلقائياً عند إنشاء الفواتير
- إرجاع الكميات عند فواتير الإرجاع
- تنبيهات للأصناف منخفضة المخزون

### 4. التواريخ والأوقات

- استخدام ISO 8601 format (YYYY-MM-DDTHH:mm:ss.sssZ)
- التوقيت المحلي للمنطقة الزمنية

### 5. Pagination

- استخدام المعايير المعتادة: page, per_page, total, last_page
- الحد الأقصى للعناصر لكل صفحة: 100

### 6. الفئات والتصنيفات

- إنشاء lookup tables للفئات والوحدات
- استخدام Foreign Keys للحفاظ على سلامة البيانات

### 7. إدارة العملاء وأنواع الطلبات

- **أنواع العملاء**: دعم كل من العملاء الأفراد والشركات
- **أنواع الطلبات**: ثلاثة أنواع (مفرق، جملة، مول) مع قواعد محددة حسب نوع العميل
- **الحقول الإضافية للشركات**: اسم المسؤول، صورة السجل التجاري، صورة الإقامة
- **رفع الصور**: استخدام multipart/form-data مع تخزين آمن للصور
- **التحقق من صحة البيانات**: التأكد من وجود الحقول المطلوبة حسب نوع العميل


---

**آخر تحديث:** Aug 2025  
