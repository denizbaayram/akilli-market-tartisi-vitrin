# Akıllı Market Tartısı

Kefeye konan meyve ve sebzeyi kamerayla tanıyan, tartan ve fiyatını hesaplayan bir market tartısı. Tek bir **Arduino UNO Q** kartı üzerinde çalışır: ağırlığı kartın mikrodenetleyicisi okur, görüntüyü ve arayüzü aynı karttaki Linux işlemcisi yönetir. Bulut yok; model de cihazın üstünde çalışacak.

> **Durum (Kasım 2026): geliştirme sürüyor.** Tartı çekirdeği, kamera hattı ve web arayüzü yazıldı; kamera hattı kartta çalışıyor. Yapay zekâ modeli Aralık'ta eğitilecek. Proje **Robotistan** yarışmasına ("Yapay Zeka" ve "Endüstriyel Uygulamalar" kategorileri) **30 Aralık 2026**'da teslim edilecek.

<!-- Görseller img/ klasörüne eklenecek: tezgâh fotoğrafı, web arayüzü ekran görüntüsü -->

## Nasıl çalışır

1. Ürün kefeye konur.
2. Mikrodenetleyici ağırlığı okur, filtreler ve okumanın kararlı olduğunu bildirir.
3. Ağırlık ve sahne kararlıysa Linux tarafı bir kare yakalar.
4. Kare, kefenin tam üstten görünüşüne düzeltilir (homografi).
5. Model ürünü ve güven skorunu verir.
6. Fiyat = ağırlık × birim fiyat; sonuç telefondaki ya da tabletteki web sayfasında görünür. Güven düşükse kullanıcı ürünü listeden seçer.
7. ONAY butonu işlemi kapatır.

Ağırlık ile görüntü aynı kararlı andan gelir; ürün kefede kıpırdarken çekilen kare kullanılmaz.

## Mimari

UNO Q'da iki işlemci var ve iş, zamanlama ihtiyacına göre bölündü:

| Taraf | İşlemci | Yaptığı iş |
|---|---|---|
| MCU | STM32U585 (Zephyr tabanlı Arduino çekirdeği, 3,3 V) | HX711 okuma, filtre, kararlılık, dara, kalibrasyon, butonlar, buzzer, LED. Ağ ya da Linux çökse de tartı çekirdeği ve TARE butonu çalışır. |
| Linux | Qualcomm QRB2210 (4× Cortex-A53, Debian) | Kamera, görüntü işleme, kare yakalama, veri toplama, web arayüzü, ileride model çıkarımı. |
| Bridge | Arduino RouterBridge (RPC) | İki taraf arasındaki tek kanal. |

```mermaid
flowchart LR
  LC[Yük hücresi 20 kg] --> HX[HX711<br/>24 bit ADC]
  HX --> MCU
  BTN[TARE / ONAY butonları] --> MCU
  subgraph Q[Arduino UNO Q]
    MCU[STM32U585 MCU<br/>tartı çekirdeği]
    LNX[QRB2210 Linux<br/>kamera, görüntü, web]
    MCU <-->|Bridge RPC| LNX
  end
  MCU --> BUZ[Buzzer]
  MCU --> LED[LED halka + difüzör]
  CAM[Pi Camera V2 NoIR<br/>IMX219] -->|CSI| LNX
  LNX -->|Wi-Fi hotspot| PH[Telefon / tablet<br/>tarayıcı]
```

Mekanik olarak: 320 × 380 mm taban, ortasında yük hücresi, 280 × 280 mm mat gri kefe; arkadaki direğin üstünde kamera kafası (kart, kamera ve LED halka) kefeye eğik bakar. Taban ile kafa arasında ~80 cm ekranlı sinyal kablosu var.

**Tartım hedefleri:** kapasite 20 kg · bölüntü 5 g · doğruluk ±5 g (0–5 kg), ±10 g (5–20 kg) · kararlı okuma ≤ 1,5 s · uçtan uca ≤ 2 s.

## Karşılaştığım sorunlar ve çözümleri

**Gürültülü ağırlığı hızlı ve kararlı göstermek.** Ham HX711 okuması 10 örnek/s ve gürültülü. Son 5 örneğin medyanı aykırı değerleri atar; ardından uyarlamalı bir üstel ortalama gelir: medyan ortalamadan 3 bölüntüden fazla uzaklaşırsa (yeni ürün kondu) ortalama doğrudan medyana atlar, yoksa α = 0,3 ile yavaşça yaklaşır. Kararlılık ölçütü: son 8 çıktının max − min farkı < 1 bölüntü. Simülasyonda 2 kg'lık adımda kararlı okuma süresi sabit filtreyle 2,6 s, uyarlamalı filtreyle 1,0 s (kartta henüz ölçülmedi).

**Kendi HX711 sürücüsü.** DOUT'un düşmesini bekle → kesmeleri kapat → 24 veri darbesi + kanal/kazanç seçen 25. darbe → kesmeleri aç → 24 bitten 32 bite işaret genişletme. Kesmeler kapalı tutuluyor, çünkü saat hattı 60 µs'den uzun yüksek kalırsa HX711 uykuya giriyor.

**İki işlemci arasında kaybolan bayt.** Linux tarafı ~13 saniyede bir `can't decode byte 0x90` hatasıyla bağlantıyı koparıyordu. Sondalama, MCU'nun `weight_stable` çağrısını `weght_stable` olarak aldığını gösterdi: UART'ta bir bayt düşüyordu. Kök neden: HX711 takılı değilken DOUT hattı boşta LOW kalıyor, sürücü her milisaniye "veri hazır" sanıp kesmeleri kapatıyor ve gelen bayt kaçıyordu. DOUT'a pull-up eklenince hata kesildi. HX711 takılıyken aynı kaybın seyrek de olsa görülüp görülmediği henüz ölçülmedi.

**Kamera hattını konteyner dışından kurmak.** Uygulama, root yetkisi ve `media-ctl` olmayan bir konteynerde çalışıyor. Hattı host'ta küçük bir systemd kullanıcı servisi kuruyor; uygulama hattı ve sensör ayarlarını doğrudan V4L2 ioctl çağrılarıyla denetliyor. Bir de gizli sorun çıktı: masaüstünün PipeWire/libcamera servisi açılıştan birkaç saniye sonra sensör biçimini değiştiriyordu. Bu yüzden uygulama, kamerayı açmadan önce altı pad'in biçimini kendisi yazıyor ve sürücünün geri yazdığı değeri karşılaştırıyor. Sonuç kartta görüldü: kart yeniden başlatılınca kamera tıklamadan açılıyor.

**Ham görüntüyü kendim işlemek.** Kamera RAW10 Bayer veriyor; açma, debayer, beyaz dengesi ve renk işleme yazılımda. Pozlama, kazanç ve beyaz dengesi kilitli, çünkü model her karede aynı renkleri görmeli. NoIR kamerada kızılötesi filtre olmadığı için veri setine doğrudan güneş ve akkor ışıkta kare alınmıyor (renkleri pembeye kaydırıyor).

**Eğik kameradan tam üstten görüntü.** Kefeye köşelerinde 4 ArUco işareti olan bir şablon konuyor; işaretlerin merkezlerinden perspektif dönüşümü hesaplanıp her kare 1024 × 1024 px'lik kefe karesine düzeltiliyor. Yapay karelerle yapılan testte en büyük köşe sapması 0,8 px.

**Veri setinin kendini kandırmaması.** Ardışık kareler neredeyse aynı olduğundan eğitim/doğrulama/test bölmesi kare bazlı değil, çekim oturumu bazlı yapılacak; yoksa test doğruluğu şişer. Her oturum bir gri kart karesiyle başlıyor; ileride kamera değişirse renk düzeltmesi bu karelerden ölçülecek. Her sınıfın %20–30'u ince şeffaf poşet içinde çekilecek.

## Test yaklaşımı

Kod test-önce yazıldı: önce test, sonra kalmasını görmek, sonra kod. Tartı mantığı Arduino'dan bağımsız bir C++ çekirdeğinde olduğu için testleri kart gerekmeden bilgisayarda koşuyor.

| Test takımı | Sonuç (24 Kasım 2026) |
|---|---|
| C++: tartı çekirdeği, HX711 sürücüsü, buton debounce, buzzer, LED | 67 / 67 geçti |
| Python: kamera, görüntü işleme, homografi, kare yakalama, veri toplama, arayüz komutları | 411 / 411 geçti |

Bilgisayardaki testler kartın yerini tutmaz; ayrıca planlanmış bir donanım test turu var (doğruluk, köşe yükü, 30 dk sıfır kayması, aydınlatma düzgünlüğü, ısınma, güç). Doğruluk iddiaları yalnız nihai yük hücresiyle (Zemic L6N-C3) ölçülecek; geliştirmede kullanılan ucuz hücrenin değerleri "geçici" etiketiyle gösteriliyor.

| Kartta doğrulandı | Henüz denenmedi |
|---|---|
| Bridge çağrıları (ping, ağırlık, durum) | HX711 bağlıyken tartım ve doğruluk |
| Kamera hattı, canlı önizleme, ayarların kaydı | Kalibrasyon, tartım ve toplama ekranlarının kartta kullanımı |
| Kart açılışında uygulamanın ve kameranın kendiliğinden açılması | Kamera açılamazsa otomatik yeniden deneme |
| Konteynerde OpenCV ve ArUco'nun bulunması | Nihai yük hücresiyle donanım test turu |

## Yol haritası

- **Kasım 2026:** mekanik stand, güç kartları, geometrinin dondurulması.
- **Aralık 2026:** 18 sınıf meyve ve sebze ile veri toplama; MobileNetV3 ile transfer öğrenme; int8 quantization; LiteRT ile cihaz üstü çıkarım; fiyat akışı.
- **30 Aralık 2026:** teslim.

## Kullanılan teknolojiler

C++ (Arduino, Zephyr) · Python · OpenCV · NumPy · V4L2 · systemd · HTML/CSS/JavaScript (Socket.IO) · ArUco · ileride TensorFlow/Keras ve LiteRT

## Nasıl çalıştım

Kod yazımında yapay zekâ asistanıyla (Claude Code) eşli çalıştım; tasarım kararları, donanım montajı ve kart üstü testler benim. Projenin kuralı, her kararın gerekçesini ve arkasındaki matematiği anlatabilmem.

## Kod neden gizli?

Yarışma bitene kadar kaynak kod gizli bir depoda duruyor. Teslimden sonra açmayı planlıyorum.

---

## English summary

**Smart Market Scale:** a retail scale that weighs fruit and vegetables, recognizes them with a camera and computes the price, all on a single Arduino UNO Q, with no cloud. The STM32 microcontroller runs the weighing core (my own HX711 driver, median plus adaptive exponential filter, stability detection, tare and calibration); the Linux side handles the camera pipeline (RAW10 processing, ArUco-based homography), data collection and a web UI served over the board's Wi-Fi hotspot. An on-device MobileNetV3 classifier (int8, LiteRT) comes in December 2026. The code is test-first: 67 C++ and 411 Python tests run on a PC without the board. The project is in progress for the Robotistan competition (deadline 30 December 2026); the source stays private until then. I paired with an AI assistant (Claude Code) for writing code; design decisions, hardware assembly and on-board testing are mine.

GitHub: [@denizbaayram](https://github.com/denizbaayram)
