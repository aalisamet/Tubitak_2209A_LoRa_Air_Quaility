# Açık işler

Durumlar Açık, Sürüyor, Bekliyor ve İncelemede. Sorumlu ve çalışma dalı işe başlanırken kaydedilir. Sayfalar [başvuru PDF'sine](../docs/2209-A_arastirma_onerisi_formu_09102025.pdf) aittir.

| Kimlik | Hedef | Sorumlu / dal | Durum ve son doğrulama | Bağımlılık veya engel | Sonraki adım ve kabul ölçütü | Kaynak |
| --- | --- | --- | --- | --- | --- | --- |
| PI-01 | Pi erişimi ve envanteri | Atanmadı | Açık. Pi durumu bilinmiyor. | Yetkili LAN | Pi'yi bul, SSH kimliğini doğrula ve işletim sistemi, WM1302 arayüzü, ağ, NTP ve servis envanterini kaydet. | [Erişim](../docs/pi-erisim.md), s. 6–7 |
| PI-02 | ChirpStack ve MQTT | Atanmadı | Açık. | PI-01 | WM1302 ve ChirpStack ile MQTT broker'ı yapılandır. Ağ geçidi kaydını, yetkili aboneliği ve yeniden açılışta servislerin durumunu doğrula. | s. 6–7, 14–15 |
| PI-03 | Gerçek LoRaWAN uplink | Atanmadı | Bekliyor. Canlı akış doğrulanmadı. | PI-02, kullanıcı firmware teslimi | Cihazları bölgelerle eşle. Üç bölgeden uplink'i ChirpStack ve broker'da doğrula, örnek payload'ı ekiple paylaş. | s. 6–7, 14 |
| INT-01 | Ölçüm ve uyarı sözleşmesi | Atanmadı | Açık. Mobil taşıma seçimi bekliyor. | Firmware ayrıntıları, ekip kararı | Topic, cihaz/bölge, zaman, ölçüm birimleri, şema sürümü, risk çıktısı ve hata davranışı için ortak örnek hazırla. Taşıma ve kodlama kararını kaydet. | s. 7, 10–12 |
| BCK-01 | Uplink alımı ve depolama | Atanmadı | Açık. | INT-01 taslağı | MQTT olayını çözümle, doğrula ve zaman damgasıyla kaydet. Geçerli, eksik, hatalı ve yinelenen örnekleri test et. | s. 7, 11 |
| BCK-02 | Kesinti ve yeniden aktarım | Atanmadı | Açık. | BCK-01 | Bağlantı kesintisini simüle et, tamponun toparlandığını ve tekrar eden olayların ölçüm veya uyarıyı çoğaltmadığını doğrula. | s. 7, 11–12 |
| BCK-03 | Pi'de model entegrasyonu | Atanmadı | Açık. Model teslimi bilinmiyor. | BCK-01, eğitilmiş model | Örnek modelle akışı doğrula. Isolation Forest ve SHAP çıktısını Pi'ye bağla, model gecikmesini ölç (<2 sn hedef). | s. 8–9, 11, 15 |
| BCK-04 | Mobil ölçüm ve uyarı iletimi | Atanmadı | Açık. | INT-01, BCK-01 | Ölçüm ve uyarıyı onaylı kanal üzerinden yetkili istemciye ilet, bağlantı kopması ve yinelenen olayları test et. | s. 10–12, 16 |
| BCK-05 | İzleme ve kontrol kapsamı | Atanmadı | Açık. İlk sürüm kapsamı belirsiz. | Ekip kararı | Java/Spring CLI ve Pi ajanının ilk kapsamını, durum kaynaklarını ve yetkili kontrol sınırlarını doğrula. | s. 10–13 |
| MOB-01 | Canlı ölçüm ve grafikler | Atanmadı | Açık. | INT-01 taslağı | React Native'de dört ölçümü bölge ve birimleriyle göster. Android ve iOS'ta bağlantı, yeniden abonelik ve eski veri davranışını doğrula. | s. 9–11, 16–17 |
| MOB-02 | Uyarı ve bildirim | Atanmadı | Açık. | INT-01, BCK-04, arka plan kararı | Örnek risk olayının bölge, zaman ve açıklamasını göster. Ön plan, arka plan ve yeniden bağlanmayı iki platformda test et. | s. 11–13, 16 |
| INT-02 | Uçtan uca kabul | Atanmadı | Açık. | PI-03, BCK-01–04, MOB-01–02 | Önce sentetik, sonra gerçek uplink ile zinciri doğrula. İşlenen ölçümden mobil uyarıya gecikmeyi ölç (<1 sn hedef), kesinti provası ve beş kullanıcılı testi kaydet. | s. 13, 15–17 |
