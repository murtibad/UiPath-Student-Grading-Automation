# 🎓 UiPath Öğrenci Not Bildirim Otomasyonu (RPA)

Bu proje, kurum içi otomasyon süreçlerini kavramak ve veri işleme algoritmaları geliştirmek amacıyla tasarlanmış bir **Robotik Süreç Otomasyonu (RPA)** uygulamasıdır. UiPath Studio kullanılarak geliştirilmiştir.

## 🚀 Proje Özellikleri (İş Akışı)

1. **Veri Okuma (Data Extraction):** Yapılandırılmamış Excel verileri (`Read Range`) okunarak bir veri tablosuna (`DataTable`) aktarılır.
2. **Algoritmik Karar Yapıları:** Öğrenci notları, `Else If` ve `For Each Row` gibi karar/döngü yapıları kullanılarak önceden belirlenmiş ağırlıklara göre hesaplanır ve dinamik olarak harf notuna çevrilir.
3. **Veri Yazma:** Hesaplanıp sonuca bağlanan veriler, raporlanmak üzere Excel dosyasına geri yazılır (`Write Range`).
4. **Outlook Entegrasyonu:** İşlem bitiminde her öğrencinin kişisel e-posta adresine, kendi notunu ve sonucunu içeren otomatik bilgilendirme maili (`Send Outlook Desktop Mail Message`) gönderilir.
5. **Hata Ayıklama & Loglama:** İşletme yöneticileriyle yapılan 'Code Review' (Kod İncelemesi) sonrası projeye süreç takibi için `Log Message` mimarisi eklenmiş ve kararlılık artırılmıştır.

## 🛠️ Kullanılan Teknolojiler

* UiPath Studio (RPA)
* Microsoft Excel (Data Management)
* Microsoft Outlook (SMTP/Mail Integration)

---
*Not: Bu proje, yaz stajı kapsamındaki AR-GE ve süreç iyileştirme öğrenimlerinin bir parçası olarak geliştirilmiştir.*
