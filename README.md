# UASK-proje
Tarlalarda ekinlere günlük durum/ihtiyaç analizi yapan sabit kanat.

Pseudocode:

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
