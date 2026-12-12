# TÜBİTAK 2209-A · Mutfak ortamı erken uyarı sistemi

Bu klasör proje çalışma köküdür. [Başvuru formu](docs/2209-A_arastirma_onerisi_formu_09102025.pdf) araştırma kapsamının kaynağıdır. Güncel kararlar ve çalışma durumu proje notlarında tutulur.

## Her oturumda

1. Bu dosyayı, [notes.md](notes.md) ve [backlog.md](agents_logs/backlog.md) dosyalarını oku. Seçtiğin işin kaynak sayfalarını ve ilgili [changes.md](agents_logs/changes.md) kararlarını aç. Pi işi için [Pi erişim rehberini](docs/pi-erisim.md) oku.
2. İşe başlamadan gerçek sorumluyu, durumu ve varsa dalı veya çalışma kopyasını backlog satırına yaz. Dosyanın güncel hâlini okuyup yalnız kendi satırını düzenle. Sahiplenilmiş işi sorumlusuyla koordine et. Pi yapılandırması, dağıtım ve servis yeniden başlatmayı aynı anda tek sorumlu yürütür.
3. MQTT konularını, mesaj alanlarını, birimleri, WebSocket uç noktasını ve örnek olayları etkilenen hatlarla birlikte kararlaştır. Karar beklerken geçici olduğu açıkça belirtilen ortak örneklerle çalış.
4. Oturum sonunda iş satırına doğrulama kanıtını, varsa engeli ve sonraki adımı yaz. Kabul ölçütü karşılanınca kaydı kanıtıyla [backlog_history.md](agents_logs/backlog_history.md) dosyasına taşı. Tekrar denenmesi zaman kaybettirecek yöntemleri [errors.md](agents_logs/errors.md) dosyasına kaydet.

## Üç paralel yazılım hattı

- **Pi ve LoRaWAN.** Raspberry Pi 5, WM1302, LAN ve SSH, NTP, ChirpStack, MQTT broker ve servis dağıtımı.
- **Backend ve middleware.** Uplink alımı, çözümleme ve doğrulama, kalıcı kayıt, kesinti sonrası aktarım, model entegrasyonu ve ölçüm/uyarı iletimi.
- **Mobil.** React Native ile Android ve iOS, bölge bazlı canlı ölçümler, grafikler, bağlantı durumu, yeniden bağlanma ve uyarılar.

Sensör düğümlerinin donanım yazılımını kullanıcı hazırlar ve yükler. Pi ve backend hattı, firmware tesliminden sonra bağlantı ve payload çözümlemesini doğrular. Sorumlular iş alınırken backlog'a işlenir.

## Karar ve doğrulama

Kullanıcı kısıtlarına uy. Somut bir hata veya daha iyi bir seçenek fark edersen gerekçesiyle paylaş. Servis ve modül sınırlarını, API ve mesaj sözleşmesini, veri modelini, depolamayı, iletişim biçimini veya temel teknolojiyi değiştirmeden önce açık onay al. Bekleyen öneriyi notes.md'ye, onaylı kararı changes.md'ye veya ilgili mimari karar kaydına ekle.

Kaynak kodu eklendiğinde doğrulanmış kurulum, çalıştırma ve test komutlarını burada kaydet. Uyarı ve kesinti provasında sentetik telemetri kullan. Her işin sonucunu kabul ölçütüne göre doğrula.
