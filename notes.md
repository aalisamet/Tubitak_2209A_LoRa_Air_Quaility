# Proje notları

Ana kaynak [TÜBİTAK 2209-A araştırma önerisi](docs/2209-A_arastirma_onerisi_formu_09102025.pdf). Sayfa numaraları PDF'deki numaralardır.

## Amaç ve başvuru kapsamı

Restoran ve otel mutfaklarında CO, CO₂, sıcaklık ve bağıl nemi bölge bazında izlemek, olağandışı ölçümleri Raspberry Pi 5 üzerinde analiz etmek ve mobil erken uyarı göstermek.

| Bileşen | Başvuruda tanımlanan iş | Kaynak |
| --- | --- | --- |
| Sensör ağı | Üç bölgede LILYGO/TTGO LoRa32, MQ-7 (CO), MH-Z14 (CO₂), DHT22 (sıcaklık ve nem), WM1302 ağ geçidi ve 868 MHz | s. 6–7 |
| Pi ve middleware | Ethernet, NTP, ChirpStack, MQTT, doğrulama, zaman damgası, kayıt, TLS ve kesinti sonrası tampon verinin aktarımı | s. 6–7, 11–12 |
| Model | Pi üzerinde Isolation Forest skoru, SHAP ile baskın değişken ve risk açıklaması, Precision/Recall/F1 ile değerlendirme | s. 8–9, 11, 15 |
| Mobil | React Native, Android/iOS, canlı grafikler, bağlantı izleme ve yeniden abonelik, uyarılar ve bildirimler | s. 9–13, 16–17 |
| İzleme ve kontrol | Harici bilgisayarda Java/Spring CLI ve ağ geçidi ajanı, cihaz ve broker durumunun izlenmesi, yetkili kontrol | s. 10–13 |

Başvuru hedefleri Pi üzerinde model çalışması için **<2 saniye**, Pi'de işlenen verinin mobil uyarıya dönüşmesi için **<1 saniye**. Testlerde ölçümün başlangıç ve bitiş noktalarını kaydet. Android/iOS doğrulaması ve beş kullanıcılı deneyim testi de öngörülüyor (s. 15–17). Başvuru takvimi tarihsel plandır, güncel ekip takvimi doğrulanmadı.

## Kullanıcı kararları

- Öncelik Pi yapılandırması, backend ve middleware ile mobil uygulamadır. Kullanıcı sensör donanımının firmware'ini hazırlayıp yükler.
- Her Pi oturumunda güncel adres yetkili LAN'da bulunur ve SSH bağlantısı açılır. [Erişim rehberi](docs/pi-erisim.md).
- Üç kişi paralel çalışır. İş sahipleri, bağımlılıklar ve doğrulama kanıtları [backlog.md](agents_logs/backlog.md) üzerinden izlenir.

## Açık kararlar

- **Mobil taşıma ve format.** Form canlı telemetri için MQTT over WebSocket ve Base64 (s. 10), model uyarısı için JSON WebSocket (s. 12) tarif ediyor. Kanalların ayrımı, payload sözleşmesi ve çözümleme noktası kararlaştırılacak.
- **Firmware teslimi.** Örnek uplink, LoRaWAN bölge profili, cihaz-bölge eşlemesi, FPort, byte düzeni ve ölçekler ile gönderim aralığı doğrulanacak. Cihaz anahtarları gizli kanaldan alınacak.
- **Platform ve erişim.** Pi işletim sistemi, WM1302 arayüzü ve mevcut servisler cihazda doğrulanacak. Backend depolaması, tampon davranışı, servis dağıtımı, LAN dışı erişim ve arka plan bildirimi için karar gerekiyor.
- **Model ve izleme.** Eğitilmiş modelin teslimi ve giriş/çıkış sözleşmesi ile Java/Spring izleme aracının ilk sürüm kapsamı doğrulanacak.

İlk entegrasyon önerisi, geçerli ve hatalı sentetik uplink ile middleware'i çalıştırmak, mobilde canlı ölçümü göstermek ve örnek uyarıyı iletmektir. Firmware teslimi sonrası üç bölge gerçek uplink ile doğrulanır.
