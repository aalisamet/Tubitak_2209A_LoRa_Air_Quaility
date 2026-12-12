# Raspberry Pi 5 erişimi

İş takibi [Açık Pi işleri](../agents_logs/backlog.md) ve [tamamlanan kontroller](../agents_logs/backlog_history.md) üzerinden yürür. SSH kullanıcısı **iotnefesPi**. 2026-12-12 tarihinde Wi-Fi üzerinden doğrulanan son adres **192.168.43.56**. Aynı proje klasörüne erişimi olan yetkili kişiler parolayı yerel [.env](../.env) dosyasındaki PI_SSH_PASSWORD alanından alır ve SSH isteminde kullanır. Ayrı makinelerde yerel dosyayı yetkili ekip içi gizli paylaşım yoluyla oluştur. Parolayı komuta, Git'e veya iş kayıtlarına yazma.

1. Ağ arayüzünü ve doğrudan bağlı yetkili LAN alt ağını doğrula. Linux'ta **ip -br address** ve **ip route** kullanılabilir.
2. Her oturumda Pi'nin adresini yeniden bul. DHCP istemci listesini ve **ip neigh** çıktısını kontrol et. Gerekiyorsa yalnız yetkili alt ağda cihaz keşfi yap (örneğin **nmap -sn &lt;LAN-CIDR&gt;**).
3. Adayı cihaz adı, DHCP/MAC kaydı veya cihaz konsolundan doğrula. İlk bağlantıda SSH sunucu anahtar izini güvenilir kaynaktan karşılaştır. Anahtar değişirse cihaz kimliğini tekrar doğrula. Yalnız doğrulanan adrese **ssh iotnefesPi@&lt;Pi-IP&gt;** ile bağlan.
4. İlk girişte cihaz adı, işletim sistemi, ağ, saat senkronizasyonu ve WM1302/ChirpStack/MQTT durumunu gözlemle. Ayar değiştirmeden önce backlog'da canlı Pi işini kimin yürüttüğünü kontrol et. Değişikliği, geri dönüş bilgisini ve doğrulama sonucunu iş satırına yaz.

## Tailscale üzerinden Ubuntu RDP

Pi, Tailscale ağına kayıtlıdır. Ubuntu bilgisayarı aynı Tailscale ağına bağla. Remmina'da **RDP**, sunucu **100.120.44.127:3389**, kullanıcı **iotnefesPi**. xrdp oturum ekranı sorarsa **Xorg** seç. Uzak oturum LXDE kullanır.

Pi'de tailscaled ve xrdp açılışta etkin. xrdp, TLS ile yalnız 127.0.0.1:3389'u dinler. Arka planda çalışan Tailscale Serve, TCP 3389'u yalnız tailnet içinden bu yerel adrese iletir. Kontrol için `systemctl is-enabled tailscaled xrdp`, `sudo tailscale serve status` ve `sudo ss -lntp 'sport = :3389'` çalıştır.

## WM1302 doğrulaması

2026-12-12 tarihinde Pi 5 üzerinde WM1302, SPI üzerinden doğrulandı. `/dev/spidev0.0` ve `/dev/i2c-1` açılışta etkin. SX1302 çip sürümü 0x10, kart sıcaklık sensörü adresi 0x39 ve Gateway EUI **0016c001f11185d7** okundu.

Semtech HAL v2.1.0 ve paket iletici `/opt/iotnefes/wm1302` altında. EU868 profilini `/etc/iotnefes/wm1302/eu868.json`, SPI ve I²C öncesi Pi önyükleme ayarı yedeğini `/boot/firmware/config.txt.before-wm1302` altında bulabilirsin. Paket iletici, Gateway Bridge, izole yerel MQTT, ChirpStack, PostgreSQL ve Redis servisleri açılışta etkin. Pi yeniden başlatıldıktan sonra gateway istatistikleri tekrar ChirpStack’e ulaştı.

Gateway Bridge yalnız 127.0.0.1:1700/UDP, ChirpStack yönetim arayüzü yalnız 127.0.0.1:8080/TCP dinler. LoRaWAN servisleri için özel broker 127.0.0.1:1884. Gateway **WM1302-Pi5** adıyla ChirpStack'e kayıtlı ve gateway istatistiği **ONLINE** durumunu doğruladı. Gerçek uç cihaz uplink'i PI-03 kapsamında.

Servis ve istatistik kontrolü:

```bash
systemctl is-active iotnefes-wm1302 chirpstack-gateway-bridge iotnefes-lora-mqtt chirpstack
sudo journalctl -u iotnefes-wm1302 -n 40 --no-pager
mosquitto_sub -h 127.0.0.1 -p 1884 -t 'eu868/gateway/0016c001f11185d7/event/stats' -C 1 -W 40 -N | wc -c
```

[Seeed WM1302 kılavuzu](https://wiki.seeedstudio.com/WM1302_module/) · [ChirpStack gateway doğrulaması](https://www.chirpstack.io/docs/guides/connect-gateway.html)

## IoT düğümünü bağlama

1. Ubuntu'da `ssh -N -L 18080:127.0.0.1:8080 iotnefesPi@100.120.44.127` çalıştır. Aynı LAN'daysan doğrulanmış yerel Pi adresiyle de tünel açabilirsin. Tarayıcıda `http://127.0.0.1:18080` aç. Yönetici adı ve parolası proje kökündeki yerel [.env](../.env) dosyasındaki CHIRPSTACK_ADMIN_USER ve CHIRPSTACK_ADMIN_PASSWORD alanlarında.
2. **IoT Nefes** tenant'ında bir **Device profile** oluştur. Bölge **EU868**, aktivasyon **OTAA**. LoRaWAN MAC ve Regional Parameters sürümlerini LILYGO firmware'indeki değerlerle eşleştir. Cihaz tipine göre sınıfı belirle (örneğin Class A).
3. **Mutfak telemetrisi** uygulamasında her cihazın benzersiz **DevEUI** değerini ve profilini kaydet. OTAA anahtarını cihaz ve ChirpStack'te aynı ayarla. LoRaWAN 1.1 kullanılıyorsa **NwkKey** değerini de doldur. Cihazın **JoinEUI** ayarını firmware ve join-server planına göre kullan. Donanım yazılımı ve cihaz anahtarları kullanıcıda.
4. Firmware önce OTAA join yapar, sonra kararlaştırılan **FPort** ve payload biçimiyle RF üzerinden bir uplink gönderir. Cihazın **LoRaWAN frames** sekmesinde JoinRequest ve JoinAccept, **Device data** sekmesinde Join ve Up olaylarını kontrol et. Codec eklenirse ölçümler MQTT olayındaki object alanında, ham veri ise data alanında görülür.

Backend abonesi Pi üzerinde:

```bash
mosquitto_sub -h 127.0.0.1 -p 1884 -v \
  -t 'application/b83de6d6-1d67-456f-9462-676256760f5c/device/+/event/up'
```

Konu içindeki UUID, Mutfak telemetrisi uygulamasının ChirpStack kimliğidir. DevEUI, JoinEUI ve LoRaWAN anahtarları firmware tesliminde teyit edilir.

[ChirpStack cihaz ekleme](https://www.chirpstack.io/docs/guides/connect-device.html) · [ChirpStack MQTT entegrasyonu](https://www.chirpstack.io/docs/chirpstack/integrations/mqtt.html)

## İlk test düğümü

**iotnefes-test-01**, Mutfak telemetrisi uygulamasında kayıtlı. DevEUI `0261c149f4c5e4a9`, JoinEUI `0000000000000000`, **EU868**, **OTAA**, **Class A**, **LoRaWAN 1.0.3 / RP A**. FPort **10** ilk test için seçildi. AppKey, yerel [.env](../.env) dosyasındaki LORAWAN_TEST_01_APP_KEY alanında.

Firmware başarılı OTAA katılımının ardından FPort 10 ile örnek bir ölçüm gönderir. Örneğin tek bayt 0x01 gönderilirse MQTT olayındaki data alanı AQ== olur. İlk test için kart açılmadan önce Pi'de dinlemeyi başlat:

```bash
mosquitto_sub -h 127.0.0.1 -p 1884 -v -t \
  'application/b83de6d6-1d67-456f-9462-676256760f5c/device/0261c149f4c5e4a9/event/+'
```

Gerçek radyo testi için join ve up olayları bekleniyor.
