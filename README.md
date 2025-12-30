Cihaz Özellikleri Uygulaması (Device Features App)

Bu proje, React Native (Expo) kullanılarak geliştirilmiş çok ekranlı bir mobil uygulamadır.  
Uygulama, mobil cihazın yerel donanım özelliklerine (kamera, galeri, GPS, bildirimler ve dokunsal geri bildirim) erişimi göstermeyi amaçlamaktadır.

Proje kapsamında, izin yönetimi, asenkron yerel API çağrıları ve kullanıcı etkileşimi içeren temel mobil uygulama senaryoları uygulanmıştır.


Öğrenci Bilgileri:

- Öğrenci Adı: Mehmet Yiğit 
- Öğrenci Soyadı: Polat
- Öğrenci Numarası: 230404801 


Kullanılan Teknolojiler:

- React Native (Expo)
- Expo Image Picker
- Expo Location
- Expo Notifications
- Expo Haptics
- React Navigation (Native Stack)


Uygulama Özellikleri:

- Kamera kullanarak fotoğraf çekme
- Galeriden fotoğraf seçme
- Seçilen fotoğrafın ekranda görüntülenmesi
- Mevcut GPS konumunun alınması
- Enlem ve boylam bilgilerinin gösterilmesi
- Konum alındığında yerel bildirim tetiklenmesi
- Başarılı işlemlerde dokunsal geri bildirim (Haptics)
- Kamera, galeri ve konum izinlerinin güvenli şekilde yönetilmesi
- Asenkron Expo API çağrılarının kullanımı
- Çok ekranlı yapı (Home, Camera, Location)


Veri ve Gizlilik:

Bu uygulama test amaçlıdır ve "hiçbir kullanıcı verisini kalıcı olarak saklamaz".

- Çekilen veya seçilen fotoğraflar yalnızca uygulama açıkken state içinde tutulur
- Konum bilgisi sadece anlık olarak alınır ve saklanmaz
- AsyncStorage, veritabanı veya uzak sunucu kullanılmamaktadır
- Uygulama kapatıldığında tüm veriler bellekten silinir


Expo Go Bildirim Uyarısı Hakkında Bilgilendirme:

Expo SDK 53 itibarıyla, "Android üzerinde Expo Go uygulaması yerel bildirim (expo-notifications) desteğini kısıtlamıştır".

Bu nedenle uygulama çalıştırıldığında aşağıdaki bilgilendirici uyarı loglarda görülebilir:

> Android Push notifications functionality was removed from Expo Go

Bu durum:
- Uygulamanın çalışmasını engellemez
- Bildirim mantığı doğru şekilde implemente edilmiştir


Kurulum ve Çalıştırma:

Projeyi klonlayın:

```bash
git clone https://github.com/Myp230404801/Lab-Projesi-12-Cihaz-zellikleri-Uygulamas-.git
cd DeviceFeaturesApp
npm install
npx expo start

