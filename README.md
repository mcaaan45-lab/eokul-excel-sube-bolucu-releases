# 📊 e-Okul Excel Şube Bölücü

**Güncel Sürüm:** 1.0.0 (İlk Kararlı Sürüm)

---

## 🎯 Ne İşe Yarar?

e-Okul sisteminden tek parça halinde alınan **tüm okul öğrenci listesi Excel dosyasını** (.xls veya .xlsx) otomatik olarak şubelere ayırır ve her şube için ayrı klasör oluşturarak içine standart **LİSTE.xlsx** dosyasını hazırlar.

### Temel Özellikler
- **Otomatik Şube Tanıma:** Excel başlıklarında şube adı yazıyorsa (9-A, 10-B, AMP-9-G vb.) klasörleri doğrudan o isimle oluşturur.
- **Başlıksız Blok Desteği:** Şube başlığı okunamayan blokları otomatik olarak Şube-1, Şube-2... şeklinde adlandırır (klasör adlarını sonrasında dilediğiniz gibi değiştirebilirsiniz).
- **Standart Çıktı (LİSTE.xlsx):** Her şube klasörünün içine Numara | AD SOYAD sütunlarından oluşan temiz Excel listesi üretir.
- **ORJ Alt Klasörü Seçeneği:** İsteğe bağlı olarak seçilen klasörün içinde ORJ/<Şube>/LİSTE.xlsx yapısıyla da çıktı oluşturabilir.
- **Kurulumsuz Kullanım:** Tek dosya .exe olarak çalışır; Python veya ek program kurulumu gerektirmez.

---

## 📦 Sürüm Bilgisi & İndirme

| Sürüm | Durum | Açıklama | İndirme |
| :--- | :--- | :--- | :--- |
| **1.0.0** | Kararlı (Latest) | İlk kararlı sürüm: .xls/.xlsx tüm okul Excel'ini şubelere bölme ve LİSTE.xlsx oluşturma | [v1.0.0 İndir](https://github.com/mcaaan45-lab/eokul-excel-sube-bolucu-releases/releases/tag/v1.0.0) |

---

## 🚀 Nasıl Kullanılır?

1. [**Releases**](https://github.com/mcaaan45-lab/eokul-excel-sube-bolucu-releases/releases/latest) sayfasından **eOkul_Excel_Sube_Bolucu.exe** (veya .zip) dosyasını indirin.
2. Programı açın ve **1. Tüm Okul Excel Dosyası** bölümünden e-Okul listenizi (.xls / .xlsx) seçin.
3. **2. Hedef Klasör** bölümünden şubelerin oluşturulacağı klasörü seçin.
4. **🚀 Şubelere Böl ve Klasörleri Oluştur** butonuna tıklayın; işlem bitince **📂 Klasörü Aç** ile oluşan şube klasörlerini görüntüleyebilirsiniz.
