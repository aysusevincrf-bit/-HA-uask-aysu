# Otonom Ortofoto ve Arazi Haritalama İHA Projesi

## 1. Proje Tanıtımı
* **Drone Türü:** Döner Kanat (Quadcopter)
* **Amacı ve Çözdüğü Problem:** Geleneksel yersel haritalama yöntemleri engebeli, sarp veya geniş arazilerde hem çok zaman almakta hem de iş güvenliği riski oluşturmaktadır. Bu proje, belirlenen bir arazi sınırının üzerinden otonom olarak uçup yüksek çözünürlüklü hava fotoğrafları çekerek ortofoto harita ve 3 boyutlu arazi modeli üretimi için veri toplayan otonom bir drone sistemidir.
* **Çalışma Mantığı:** Yer istasyonunda harita üzerinde taranacak alan işaretlenir. Drone otonom olarak kalkış yapar, belirlenen irtifada paralel tarama hatları (grid) boyunca ilerler, belirli aralıklarla kamera tetikleyerek fotoğraf çeker ve görev bitiminde kalkış noktasına geri dönüp iner.

## 2. MVP (Minimum Uygulanabilir Ürün) Özellikleri
1. **Otonom Kalkış ve İniş:** Drone tek bir komutla motorlarını başlatıp belirlenen güvenli irtifaya (örneğin 30 metre) yükselebilmeli ve görev sonunda kalktığı noktaya inebilmelidir. *Gerekliliği:* Pilot hatasını sıfıra indirmek için şarttır. *Yazılımsal Yaklaşım:* ArduPilot uçuş yazılımının `GUIDED` modu ve `TAKEOFF` / `RTL` komutları kullanılarak gerçekleştirilir.
2. **GPS Tabanlı Rota Takibi (Waypoint Navigation):** Harita üzerinde belirlenen koordinat noktalarına sırasıyla otonom gidebilmelidir. *Gerekliliği:* Arazinin eksiksiz taranması için gereklidir. *Yazılımsal Yaklaşım:* Yer istasyonundan (Mission Planner) oluşturulan koordinat listesinin MAVLink protokolü ile uçuş kartına aktarılmasıyla sağlanır.
3. **Otomatik Kamera Tetikleme:** Uçuş sırasında belirli mesafe aralıklarında (örneğin her 15 metrede bir) kameraya fotoğraf çekme sinyali göndermelidir. *Gerekliliği:* Fotoğrafların birbirini %70 oranında örtmesi (bindirme oranı) harita üretimi için zorunludur. *Yazılımsal Yaklaşım:* Uçuş kartının PWM çıkış pini üzerinden `DO_SET_CAM_TRIGG_DIST` komutu tanımlanarak yapılır.
4. **Canlı Telemetri Takibi:** Uçuş süresince pil durumu, konum ve yükseklik bilgileri yer istasyonunda canlı izlenebilmelidir. *Gerekliliği:* Uçuş güvenliğini denetlemek için gereklidir. *Yazılımsal Yaklaşım:* 433 MHz telemetri modülleri ve MAVLink veri paketleri ile sağlanır.
5. **Acil Durum Eve Dönüş (Failsafe RTL):** Batarya %20'nin altına düştüğünde veya bağlantı koptuğunda görevi yarıda kesip eve dönmelidir. *Gerekliliği:* Aracın düşmesini veya kaybolmasını önler. *Yazılımsal Yaklaşım:* ArduPilot içerisindeki `BATT_LOW_ACTION` ve `FS_THR_ENABLE` parametrelerinin yapılandırılmasıyla çözülür.

## 3. Flowchart (Akış Şeması)
![Flowchart](flowchart.drawio.png)

## 4. Pseudocode (Sözde Kod)
```text
BAŞLA
  Sistem ve sensör kontrollerini yap (GPS, Batarya, Kamera)
  EĞER sensörlerde hata varsa VEYA pil < %50 ise:
    Uyarı ver ve uçuşu iptal et -> BİTİR
  DEĞİLSE:
    Yer istasyonundan görev koordinat listesini al
    Motorları başlat (ARM) ve 30 metre irtifaya yüksel (TAKEOFF)
    
    LİSTEDEKİ her bir hedef nokta İÇİN:
      Hedef noktaya doğru ilerle
      HER 15 metrede bir kamerayı tetikle ve fotoğraf çek
      
      EĞER batarya < %20 ise VEYA kumanda sinyali koptuysa:
        Döngüyü kır (BREAK)
        Acil durum moduna geç ve kalkış noktasına dön (RTL) -> BİTİR
        
    Tüm noktalar tamamlandığında kalkış noktasına dön (RTL)
    Yere güvenli iniş yap ve motorları durdur (DISARM)
BİTİR
```
## 5. Sistem ve Veri Akış Diyagramı 
![Sistem Diyagramı](sistem.drawio.png)
GPS & Pusula -> Uçuş Kontrol Kartı: Konum (enlem/boylam) ve yön bilgisi (UART/I2C).

IMU & Barometre -> Uçuş Kontrol Kartı: Eğim açısı ve irtifa bilgisi.

Uçuş Kontrol Kartı -> ESC & Motorlar: Motor dönüş hızı sinyalleri (PWM).

Uçuş Kontrol Kartı -> Kamera: Fotoğraf çekme tetikleme sinyali (PWM).

Uçuş Kontrol Kartı <-> Yer Kontrol İstasyonu: Telemetri verileri ve otonom görev komutları (MAVLink / Radyo Frekansı).

## 6. Olası Sorunlar ve Çözüm Önerileri
Uçuş Sırasında GPS Sinyalinin Zayıflaması: Nedeni: Yüksek binalar veya atmosferik parazitler. Etkisi: Drone konumunu kaybedip rüzgarla sürüklenebilir. Çözüm: GPS uydu sayısı 8'in altına düştüğünde yazılımın otomatik olarak AltHold (irtifa sabitleme) moduna geçip yer istasyonuna sesli uyarı vermesi.

Bataryanın Beklenenden Hızlı Tükenmesi: Nedeni: Şiddetli karşı rüzgar veya soğuk hava. Etkisi: Görev bitmeden drone'un havada enerjisinin bitip düşmesi. Çözüm: Voltaj bazlı dinamik Failsafe ayarlayarak pil %25'e indiğinde görevi durdurup eve dönüş (RTL) başlatmak.

Kamera Tetikleme Gecikmesi (Bulanık Fotoğraf): Nedeni: Drone'un çok hızlı uçarken fotoğraf çekmesi. Etkisi: Harita üretiminde fotoğrafların birleştirilememesi. Çözüm: Görev planlamasında uçuş hızını 5 m/s ile sınırlandırmak veya fotoğraf çekim anında drone'u 1 saniye yavaşlatmak.

Telemetri Bağlantısının Kopması: Nedeni: Menzil dışına çıkılması veya araya tepe/engel girmesi. Etkisi: Yer istasyonundan aracın takip edilememesi. Çözüm: 10 saniye boyunca yer istasyonundan sinyal alınamazsa GCS Failsafe özelliğini aktif edip aracı eve döndürmek.

Pusula (Manyetometre) Sapması: Nedeni: Motor kablolarının yarattığı manyetik alan. Etkisi: Drone'un düz çizgi yerine kendi etrafında daireler çizerek savrulması. Çözüm: GPS/Pusula modülünü gövdeden uzaklaştıracak yüksek bir ayak (mast) üzerine monte etmek ve uçuş öncesi kalibrasyon yapmak.
