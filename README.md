# Tugas TAK_API Automation_Resti Noor Fahmi
tugas API Automation

📌 Project Overview

Project ini merupakan tugas API Automation Testing menggunakan Katalon Studio v10.3.2,
dengan studi kasus pengujian API pada https://dummyjson.com(fake REST API).

Fokus pengujian adalah pada endpoint products dengan skenario:
GET All Products
GET Product by ID
POST Create Product
PUT Update Product
DELETE Product

Project ini dibuat secara data-driven (Data Files) dan dilengkapi positive & negative test case,
sehingga bisa dijalankan sebagai satu suite otomatis melalui Test Suite API.

🧩 Project Structure
Tugas TAK_API Automation_Resti Noor Fahmi/
│
├── Object Repository/
│   └── Products/
│       ├── GET_All_Products.rs
│       ├── GET_Product_By_ID.rs
│       ├── POST_Create_Product.rs
│       ├── PUT_Update_Product.rs
│       └── DELETE_Product.rs
│
├── Test Cases/
│   ├── Positive/
│   │   ├── TC01_GET_All_Products
│   │   ├── TC02_GET_Product_By_ID
│   │   ├── TC03_POST_Create_Product
│   │   ├── TC04_PUT_Update_Product
│   │   └── TC05_DELETE_Product
│   │
│   └── Negative/
│       ├── TC06_GET_Invalid_Product_ID
│       ├── TC07_POST_Invalid_Data
│       ├── TC08_PUT_Invalid_ID
│       └── TC09_DELETE_Invalid_ID
│
├── Test Suites/
│   └── Test Suites API
│
├── Data Files/
│   └── data_products.csv
│
└── Profiles/
    └── default.glbl


⚙️ Configuration
🌐 Global Variables

File: Profiles/default.glbl
GlobalVariable.baseUrl = "https://dummyjson.com"
GlobalVariable.productId = ""

📊 Data File

File: Data Files/data_products.csv
title,price,brand,category
Xiaomi 17 Promax,18790999,Resti Phone,Electronics
Xiaomi 17 Ultra,21500000,Resti Max,Electronics
Xiaomi 17 Lite,12500000,Resti Phone,Electronics
Invalid Data,abc,,

🧪 Test Scenario Summary
| No | Test Case                   | Type     | Description                                | Expected Result                |
| -- | --------------------------- | -------- | ------------------------------------------ | ------------------------------ |
| 1  | TC01_GET_All_Products       | Positive | Mendapatkan semua produk                   | Status code 200                |
| 2  | TC02_GET_Product_By_ID      | Positive | Mendapatkan produk berdasarkan ID          | Status code 200                |
| 3  | TC03_POST_Create_Product    | Positive | Membuat produk baru menggunakan data CSV   | Status code 201 & ID tersimpan |
| 4  | TC04_PUT_Update_Product     | Positive | Memperbarui data produk berdasarkan ID     | Status code 200                |
| 5  | TC05_DELETE_Product         | Positive | Menghapus produk berdasarkan ID            | Status code 200                |
| 6  | TC06_GET_Invalid_Product_ID | Negative | Mencoba akses produk dengan ID tidak valid | Status code 404                |
| 7  | TC07_POST_Invalid_Data      | Negative | Mengirim data kosong/invalid               | Status code 400                |
| 8  | TC08_PUT_Invalid_ID         | Negative | Update produk dengan ID tidak valid        | Status code 404                |
| 9  | TC09_DELETE_Invalid_ID      | Negative | Hapus produk dengan ID tidak valid         | Status code 404                |

🔁 Data-Driven Execution

Test case TC03_POST_Create_Product dan TC04_PUT_Update_Product menggunakan data-driven approach
Data diambil dari Data Files/data_products.csv
Setiap baris data dieksekusi sebagai 1 iterasi test

🧱 Assertions

Setiap test case memiliki verifikasi berikut:
✅ Status Code
✅ Response Field (title, brand, category, price)
✅ Product ID disimpan sebagai GlobalVariable
✅ Error message untuk kasus negatif

▶️ How to Run
Buka Katalon Studio v10.3.2
Import project ini (File → Open Project)
Pastikan Data Files/data_products.csv terhubung dengan test case TC03_POST_Create_Product
Jalankan Test Suite:
Test Suites → Test Suites API → Run

Lihat hasil di tab Log Viewer atau di folder:
Reports/

📈 Expected Result

Semua positive case → PASSED
Semua negative case → FAILED as expected (karena memverifikasi error)
Test Suite menghasilkan report HTML & PDF otomatis

🧰 Tools & Version
| Komponen       | Versi                                          |
| -------------- | ---------------------------------------------- |
| Katalon Studio | 10.3.2                                         |
| Base API       | [https://dummyjson.com](https://dummyjson.com) |
| Data Source    | CSV (data_products.csv)                        |
| Language       | Groovy                                         |

👩‍💻 Author
Resti Noor Fahmi
