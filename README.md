# UASK-proje
Tarlalarda ekinlere günlük durum/ihtiyaç analizi yapan sabit kanat.

B.1) Proje Tanıtımı:
   Tarlada otomatik sulama sistemleriyle birlikte çalışacak, hava durumunu analiz eden ve ekimden geçen gün sayısına göre tarlanın görüntü (çoğunlukla ekinin rengine göre) analizi yaparak bitkinin/toprağın su/mineral/fertilizer tarzı ihtiyaçlarını belirleyen sabit kanat İHA.

B.2) MVP Özellikleri:
1. Yetenek
- Drone ne yapabilmeli? : Otonom kalkış ve iniş yapabilmeli.
- Neden gerekli? : Ekstra bir uğraşa gerek olmadan günlük olarak belirlenen saatte kendi kendine yapmalı.
- Yazılımsal olarak nasıl gerçekleştirilebilir? : FC içinde bulunan kalkış ve iniş yazılımlarıyla birlikte sensörlerden (GPS ve barometre) gelen verileri kullanarak gerçekleştirilebilir.
  
2. Yetenek
- Drone ne yapabilmeli? : Belirlenen rotayı otonom uçabilmeli.
- Neden gerekli? : GCS'te pilot kumandası gibi manuel desteğe ihtiyacı olmadan önceden belirlenen rotayı takip etmesi sağlanır.
- Yazılımsal olarak nasıl gerçekleştirilebilir? : GCS'te görev planlayıcısıyla oluşturulan tarama görevi FC'ye yüklenir.
  
3. Yetenek
- Drone ne yapabilmeli? : Görüntü kaydı ve aktarım.
- Neden gerekli? : Uçuşun asıl amacı olan ekin görüntülerinin analizi, görüntülerin kaydedilmesini gerektirir.
- Yazılımsal olarak nasıl gerçekleştirilebilir? : Kalkış ve iniş protokolleri aktif değilken kamera aktifleştirilir, görüntü kaydı GPS sensörüyle birlikte kaydedilir ve uçuş sonunda GCS'e aktarılır.

4. Yetenek
- Drone ne yapabilmeli? : Batarya ve hava durumuna bağlı failsafe.
- Neden gerekli? : İHA'nın zarar görmemesi dolayısıyla sonraki günlerde bakıma veya yenilenmeye ihtiyaç duymadan tekrardan kullanılabilmesi için gerekli.
- Yazılımsal olarak nasıl gerçekleştirilebilir? : Uçuşta kalan (t) süresine bağlı, hem kalan batarya hem de yaklaşan İHA'yı kötü etkileyebilecek hava durumları için yazılan denklemleri FC devamlı kontrol eder, kritik noktanın altına düştüğünde uçuşu/görevi ani sonlandırıp iniş protokolüne geçer.
  
5. Yetenek
- Drone ne yapabilmeli? : Bitki renk analizi ve sulama sistemine komut gönderimi yapabilmeli.
- Neden gerekli? : İşlenen görüntüleri bitkinin büyümesinin optimizasyonunu ve su israfının önlenmesini sağlamak için gereklidir.
- Yazılımsal olarak nasıl gerçekleştirilebilir? : Görüntü işleme algoritması ile yeşil/sarı piksel oranları hesaplanır, eşik değer aşıldığında kablosuz haberleşme üzerinden sulama kontrol ünitesine başla veya bekle sinyali gönderilir.




B.4) Pseudocode:

BAŞLA 


Hava durumu verisini ve ekimden geçen gün sayısını al 

EĞER hava durumu uçuşa uygun DEĞİL İSE: 
Kullanıcıya bildirim gönder ve uçuşu iptal et 

DEĞİLSE: 
Motorları çalıştır ve kalkış yap 

Tarla taraması bitmediği SÜRECE: 
Belirlenen rota üzerinde ilerleyerek görüntü kaydı yap 

EĞER batarya seviyesi %20'nin altında İSE: 
Acil iniş sürecini başlat 
Görevi sonlandır (BİTİR adımına git) 

DEĞİLSE: 
Tarla taramasının bitip bitmediğini kontrol et 

Tarla taraması tamamlandığında başlangıç noktasına dönüş yap ve iniş yap 
Kaydedilen görüntüleri, ekim gün sayısına ve son ayın hava durumuna göre analiz et 

EĞER bitkide su, gübre veya mineral ihtiyacı tespit edilirse: 
Kullanıcıya analiz raporu sun ve otomatik sulama/gübreleme sistemlerine "AÇ" komutu gönder 

DEĞİLSE: 
Kullanıcıya analiz raporu sun ve otomatik sistemlere "BEKLE" komutu gönder 


BİTİR


B.6) Sorun ve Çözüm Önerileri:









