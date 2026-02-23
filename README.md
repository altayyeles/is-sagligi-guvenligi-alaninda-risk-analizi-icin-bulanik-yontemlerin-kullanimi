# İş Sağlığı ve Güvenliği Alanında Risk Analizi İçin Bulanık Yöntemlerin Kullanımı

Bu repo, Yıldız Teknik Üniversitesi Matematik Mühendisliği Bölümü kapsamında hazırlanmış olan **Çok Disiplinli Tasarım Projesi** çalışmasına ait PDF dokümanını içermektedir.

Çalışmada, iş sağlığı ve güvenliği (İSG) alanında kullanılan geleneksel risk analiz yöntemlerinin sınırlılıkları ele alınmış ve bu sınırlılıkları aşmak amacıyla **bulanık mantık tabanlı, 4 parametreli bir risk analiz modeli** önerilmiştir.

---

## 📌 Çalışmanın Amacı

İSG risk analizlerinde uzman görüşlerinin belirsizliğini ve sözel değerlendirmelerini matematiksel olarak daha doğru temsil edebilmek amacıyla:

- Klasik (crisp) yöntemlerin yetersizliklerini göstermek  
- Bulanık mantık yaklaşımını İSG risk analizine uyarlamak  
- Ergonomik riskleri de kapsayan bütüncül bir model geliştirmek  

---

## 🧠 Önerilen Yöntem

Çalışmada, literatürde yaygın olarak kullanılan olasılık–şiddet–frekans parametrelerine ek olarak **Ergonomik Yük** faktörü dahil edilmiştir.

### Model Özellikleri:
- **4 Girdi Parametresi**
  - Olasılık
  - Şiddet
  - Frekans
  - Ergonomik Yük
- **5 seviyeli bulanık ölçek**
- **625 kuraldan oluşan Mamdani tipi Bulanık Çıkarım Sistemi**
- **Durulaştırma yöntemi:** Ağırlık Merkezi (Center of Area – CoA)
- **Çıktı:** 0–100 aralığında Risk Öncelik Puanı (RÖP)

---

## 🏭 Uygulama Senaryosu

Model, literatürde görece az çalışılmış olan **lojistik depo ortamı** için uygulanmıştır.

- Ağır yük kaldırma
- Tekrarlı hareketler
- Forklift trafiği
- Ergonomik zorlanmalar

Bulanık model sayesinde, geleneksel yöntemlerle düşük öncelikli görülebilecek **kümülatif ve ergonomik risklerin** daha doğru şekilde önceliklendirildiği gösterilmiştir.

---

## 📊 Elde Edilen Bulgular

- Ergonomik yük parametresi, uzun vadeli meslek hastalıklarını görünür hale getirmiştir.
- Model, ani kazalar ile kümülatif riskleri aynı ölçekte değerlendirebilmiştir.
- Python ile üretilen kural tabanı ve MATLAB simülasyon sonuçları birbiriyle tutarlı bulunmuştur.

---

## 🛠 Kullanılan Araçlar

- **Python** – Kural tabanı otomatik üretimi  
- **MATLAB Fuzzy Logic Toolbox** – Bulanık çıkarım sistemi ve simülasyon  

> Bu repoda yalnızca çalışmanın **PDF çıktısı** paylaşılmaktadır.

---

## 📄 Dosya İçeriği

- `İŞ SAĞLIĞI GÜVENLİĞİ ALANINDA RİSK ANALİZİ İÇİN BULANIK YÖNTEMLERİN KULLANIMI.pdf`  
  → Projenin tamamını içeren sunum ve teknik açıklamalar

---

## 👩‍🏫 Danışman

- **Prof. Dr. Nazmiye Yahnioğlu**

---

## 👨‍🎓 Hazırlayanlar

- **Altay Yeles**  
- **Alper Güner**

Yıldız Teknik Üniversitesi  
Matematik Mühendisliği Bölümü

---

## 📚 Anahtar Kelimeler

İş Sağlığı ve Güvenliği, Risk Analizi, Bulanık Mantık, Fuzzy Logic, Ergonomi, Mamdani, MATLAB, Python
