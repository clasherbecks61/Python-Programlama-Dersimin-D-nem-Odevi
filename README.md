

Ödevimizin Özellikleri

Bu betik (script) içerisinde aşağıdaki işlemler gerçekleştiriliyor:

* **Tekil Müşteri Kontrolü:** Müşteriye rastgele bir ID atanarak (Örneğin; `IST-2026-8938`), aylık fatura tutarı ve sadakat süresine göre "VIP" olup olmadığı kontrol edilir ve sisteme tanımlanır.
* **Veri Tekilleştirme:** Şirket hizmetlerinin tutulduğu bir listedeki tekrarlayan veriler (Örn: "İnternet", "Mobil"), `set()` (küme) veri yapısı kullanılarak filtrelenir ve benzersiz hizmetler listesi oluşturulur.
* **Dinamik KDV Hesaplama:** Özelleştirilmiş bir fonksiyon (`tutar_hesapla`) yardımıyla, net fatura tutarlarına **%20 KDV** eklenir.
* **Toplu Müşteri Analizi (Döngüler ile):** Birden fazla müşterinin verilerini içeren bir sözlük (dictionary) listesi üzerinde gezinilerek her bir müşteri için:
* Sistemden o anki güncel fatura tarihi çekilir (GG-AA-YYYY formatında).
* KDV dahil edilmiş tutar `math.ceil()` ile yukarı yuvarlanarak net ödenecek miktar belirlenir.
* Abonelik durumu pasif olan ve sadakat süresi 6 aydan kısa olan müşteriler için algoritmik olarak **Yüksek Risk (İptal Eğilimi)** veya **Normal** etiketi atanır.



---


 Kullanılan Teknolojiler ve Modüller

Proje tamamen Python ile geliştirilmiş olup aşağıdaki standart kütüphanelerden faydalanmaktadır:

* **`random`:** Müşteriler için 4 haneli rastgele benzersiz ID numaraları üretmek amacıyla kullanılmıştır.
* **`math`:** KDV hesaplaması sonucu ortaya çıkan ondalıklı fatura değerlerini bir üst tam sayıya yuvarlamak için kullanılmıştır.
* **`datetime`:** Fatura oluşturma anındaki güncel tarihi formatlayarak (`strftime`) çekmek için kullanılmıştır.
