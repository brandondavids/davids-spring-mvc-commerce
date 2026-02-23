# Spring MVC Lab

## Latihan 1: Membuat Web App dengan @Controller & Thymeleaf

### Eksperimen 1: @Controller vs @RestController
- `/test/view` → Nama template
- `/test/text` → Data langsung
**Kesimpulan:** `@Controller` tanpa `@ResponseBody` → return *nama template*. Dengan @ResponseBody → return *data langsung*.

### Eksperimen 2: Template Tidak Ada
- HTTP Status: 500
- Error: 
```
org.thymeleaf.exceptions.TemplateInputException: Error resolving template [product/halaman-tidak-ada], template might not exist or might not be accessible by any of the configured Template Resolvers
```
**Kesimpulan:** Jika Controller return nama view yang tidak ada, Spring akan mengembalikan error TemplateInputException karena template tidak ada/ tidak accessible.

### Eksperimen 3: @RequestParam vs @PathVariable
| URL                          | Hasil                      |
|------------------------------|----------------------------|
| /greet                       | "Selamat Pagi, Mahasiswa!" |
| /greet?name=Budi             | "Selamat Pagi, Budi!"      |
| /greet?name=Budi&waktu=Siang | "Selamat Siang, Budi!"     |
| /greet/Ani                   | "Halo, Ani!"               |
| /greet/Ani/detail            | "Halo, Ani!"               |
| /greet/Ani/detail?lang=EN    | "Hello, Ani!"              |
\
**Pertanyaan:**
- URL mana yang pakai `@RequestParam`? **/greet**
- URL mana yang pakai `@PathVariable`? **/greet/{name}**
- URL mana yang pakai keduanya? **/greet/{name}/detail**

### Pertanyaan Refleksi
1. **Apa perbedaan antara `@Controller` dan `@RestController`? Dalam kasus apa kamu pakai masing-masing?** \
   `@Controller` digunakan untuk mengembalikan view (HTML), sedangkan `@RestController` langsung mengembalikan data seperti JSON untuk API.
2. **Perhatikan bahwa template `product/list.html` dipakai oleh 3 endpoint berbeda (list all, filter by category, search). Apa keuntungannya membuat template yang reusable seperti ini?** \
   Template reusable memudahkan maintenance karena satu file bisa dipakai banyak endpoint tanpa duplikasi kode.
3. **Kenapa Controller inject `ProductService` (bukan langsung akses data di ArrayList)? Apa yang terjadi kalau Controller langsung manage data?** \
   Controller inject `ProductService` supaya mengikuti prinsip separation of concerns dan jika Controller langsung kelola data maka kode jadi berantakan dan sulit di-maintain. 
4. **Apa perbedaan `model.addAttribute("products", products)` dengan return `products` langsung seperti di `@RestController`?** \
   `model.addAttribute("products", products)` mengirim data ke template HTML, sedangkan return products langsung akan mengembalikan data sebagai JSON.
5. **Jika kamu buka `http://localhost:8080/products/abc` (ID bukan angka), apa yang terjadi? Kenapa?** \
   Jika buka /products/abc, akan terjadi error karena Spring gagal mengubah "abc" menjadi tipe angka sesuai parameter ID.
6. **Apa keuntungan pakai `@RequestMapping("/products")` di level class dibanding menulis full path di setiap `@GetMapping`?** \
   `@RequestMapping("/products")` di level class membuat path lebih rapi dan tidak perlu menulis ulang prefix yang sama di setiap method.
7. **Dalam lab ini, kata "Model" muncul dalam beberapa konteks berbeda. Sebutkan minimal 2 arti yang berbeda dan jelaskan perbedaannya.** \
      "Model" bisa berarti objek Model untuk mengirim data ke view dan juga bisa berarti class seperti Product yang merepresentasikan data atau entitas dalam aplikasi.

## Latihan 2

### Eksperimen 1: Fragment Tidak Ada
- Error message:
```
org.thymeleaf.exceptions.TemplateInputException: Error resolving fragment: "~{'fragments/layout' :: navbar-yang-salah}": template or fragment could not be resolved (template: "home" - line 12, col 6)
```
**Kesimpulan:** Jika nama fragment salah, Thymeleaf akan throw TemplateInputException karena fragment tidak bisa ditemukan.

### Eksperimen 2: Static Resource
- CSS **masih bekerja** saat menghapus `th:` dari href.
- Halaman **tidak error** saat file CSS memiliki path yang salah. Namun, CSS tidak diterapkan.
**Kesimpulan:** `th:href="@{}"` lebih baik karena akan otomatis menyesuaikan path. Jika file CSS tidak ada, halaman tetap tampil tapi tanpa styling.

### Pertanyaan Refleksi
1. **Apa keuntungan menggunakan Thymeleaf Fragment untuk navbar dan footer?** \
   Thymeleaf Fragment membuat navbar dan footer bisa dipakai ulang sehingga tidak perlu menulis kode yang sama di banyak halaman.
2. **Apa bedanya file di `static/` dan `templates/`? Kenapa CSS ada di `static/` bukan `templates/`?** \
   Folder `static/` untuk file statis seperti CSS dan JS yang langsung diakses browser, sedangkan `templates/` untuk file HTML yang diproses oleh Thymeleaf sebelum dikirim ke browser.
3. **Apa yang dimaksud dengan `th:replace` dan bagaimana bedanya dengan `th:insert`?** \
   `th:replace` mengganti seluruh tag dengan fragment, sedangkan `th:insert` hanya memasukkan isi fragment ke dalam tag tersebut.
4. **Kenapa kita pakai `@{}` untuk URL di Thymeleaf, bukan langsung tulis path?** \
   Kita pakai `@{}` supaya URL otomatis menyesuaikan context path dan lebih aman saat deploy.
5. **Perhatikan bahwa `ProductController` inject `ProductService` melalui Constructor Injection (konsep dari Week 3). Apa jadinya kalau Controller tidak pakai DI dan langsung `new ProductService()` di dalam Controller?** \
   Jika Controller langsung `new ProductService()`, maka kode jadi tidak fleksibel, sulit diuji, dan tidak mengikuti prinsip Dependency Injection.