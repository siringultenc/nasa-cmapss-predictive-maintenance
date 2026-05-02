Makine Öğrenmesi Tabanlı Kestirimci Bakım Uygulaması

Bu proje, endüstriyel motor ve havacılık sistemlerindeki arızaları önceden tespit edebilmek amacıyla makine öğrenmesi algoritmaları kullanılarak geliştirilmiş bir kestirimci bakım (predictive maintenance) çalışmasıdır.

Kullanılan Veri Seti: NASA CMAPSS (FD001) Turbofan Motor Veri Seti.

Metodoloji ve İşlem Adımları:

Veri Ön İşleme: Çoklu sensör verilerinden motorların "Kalan Faydalı Ömür (RUL)" değerleri hesaplanmış ve endüstriyel alarm mantığına uygun şekilde "Sağlam (0)" ve "Kritik Arıza (1)" olarak etiketlenmiştir. Varyansı olmayan (sabit) ölü sensörler temizlenmiştir.

Makine Öğrenmesi Modeli: Geliştirilen ikili sınıflandırma problemi için Random Forest Classifier algoritması kullanılmıştır. Eğitim esnasında veri sızıntısını (Data Leakage) önlemek adına RUL sütunu özellik matrisinden tamamen izole edilmiştir.

Performans ve Sensör Analizi: Model test verisi üzerinde doğruluk metrikleriyle değerlendirilmiş, ayrıca 'Feature Importance' (Özellik Önem Derecesi) analizi yapılarak arızayı en çok tetikleyen kritik sensörler tespit edilmiştir.

Temel Bulgular:

Geliştirilen model, motorun kritik arıza evresine yaklaştığını %96 doğruluk (accuracy) oranıyla başarıyla tespit etmiştir.

Analiz sonucunda, sistemdeki en yüksek anormalliklerin belirli sıcaklık ve basınç sensörlerinde yoğunlaştığı görülmüştür.

Zaman serisi simülasyonlarında, fiziksel hasar henüz gözle görülür bir boyuta ulaşmadan önce modelin başarılı bir şekilde erken uyarı ürettiği doğrulanmıştır.
