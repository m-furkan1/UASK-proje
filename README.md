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


B.3) Flowchart: (PNG dosyası olarak ekledim.)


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


B.5) Sistem ve Veri Akışı Diyagramı: (PNG dosyası olarak ekledim.)


B.6) Sorun ve Çözüm Önerileri:
1. Sorun: RGB Kamera Kısıtı: Güneş ışığındaki anlık değişimler (bulut gölgesi vb.) renk analizini yanıltır.
   Çözüm Önerisi           : Bitki sağlığı ve su stresi analizi için standart renk yerine NDVI (Normalize Edilmiş Fark Bitki Örtüsü İndeksi) ve multispektral/kızılötesi kameralar kullanılabilir.
   
2. Sorun: Toprak Analiz Yanılgısı: Havadan çekilen görüntü ile bitkinin su/mineral ihtiyacı (yaprak renginden) dolaylı olarak anlaşılabilir ancak toprağın doğrudan mineral yapısını havadan görüntüyle kesin olarak belirlemek mümkün değildir.
   Çözüm Önerisi                 : Bunun için yerdeki toprak nem/EC sensörlerinden veri çekilmesi gerekir.
   
3. Sorun: Anlık İşleme Gereksizliği: Drone uçarken yüksek çözünürlüklü görüntüleri eşzamanlı işleyip karar vermesi, drone üzerinde güçlü bir işlemci gerektirir; bu da ağırlığı artırıp uçuş süresini kısaltır.
   Çözüm Önerisi: Uçarken sadece yüksek çözünürlükte görüntü kaydı ve düşük çözünürlükte GCS'e yayın yapıp görüntü işleme ve optimizasyon analizinin uçuş sonrası GCS'te kaydedilen video üzerinden yapılması anlık işleme sorununu ortadan kaldırır.
   
4. Sorun: Geniş Arazilerde Bağlantı Kopukluğu: Geniş boyutlu tarım arazilerinde drone yer istasyonundan uzaklaştıkça standart telemetri modüllerinin radyo sinyali mesafe sınırına ulaşarak zayıflar. Ayrıca tarla çevresindeki yüksek ağaçlar, arazi engebeleri ve tarım yapıları verici ile alıcı arasındaki doğrudan görüş hattını keserek sinyal kaybına yol açar; buna ek olarak arazi yakınından geçen yüksek gerilim hatları ve çevresel elektromanyetik parazitler de veri paketlerinin bozulmasına ve bağlantının tamamen kopmasına neden olabilir.
   Çözüm Önerisi                             : Donanımsal olarak yer istasyonu antenini yüksek bir direk veya tripod üzerine konumlandırarak ağaç ve arazi engebelerinin yarattığı görüş hattı kaybı önlenebilir; radyo frekansı menzilinin kesinlikle yetmediği devasa tarlalarda ise drone üzerindeki yardımcı bilgisayara 4G/LTE hücresel modem entegre edilerek telemetri haberleşmesi internet ağı üzerinden kesintisiz hale getirilebilir.
   
5. Sorun: Haşere İstilası Semptomlarının Geç Yansıması ve Yanlış Teşhis Riski: Tarlada ilaçlamaya rağmen başlayan zararlı haşere veya hastalık yayılımının fiziksel belirtileri (yaprak sararması veya kuruması) havadan İHA kamerasıyla fark edilebilecek düzeye geç ulaşır. Ayrıca semptomlar görüntülendiğinde bile, analiz yazılımı bu renk bozulmasını haşere zararı yerine "su veya mineral eksikliği" olarak yorumlayıp gereksiz sulama başlatabilir (ve aşırı nem haşere/mantar yayılımını daha da hızlandırabilir).
   Çözüm Önerisi                                                             : Bitki örtüsü indeksindeki normal dışı ve bölgesel ani düşüşlerde sistemin doğrudan sulama açmak yerine kullanıcıya "Olası Haşere/Hastalık Şüphesi - Saha Kontrolü Gerekli" uyarısı göndermesi sağlanabilir; ayrıca (daha pahalı bir çözüm önerisi:) yaprak alt yüzeylerini ve gövdeyi izleyen sabit saha kameraları veya feromon tuzak sensörlerinden gelen veriler karar destek yazılımına entegre edilebilir.
