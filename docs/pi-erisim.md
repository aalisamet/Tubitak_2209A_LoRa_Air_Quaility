# Raspberry Pi 5 erişimi

İş takibi [PI-01 ve PI-02](../agents_logs/backlog.md) üzerinden yürür. SSH kullanıcısı **iotnefes**. Aynı proje klasörüne erişimi olan yetkili kişiler parolayı yerel [.env](../.env) dosyasındaki PI_SSH_PASSWORD alanından alır ve SSH isteminde kullanır. Ayrı makinelerde yerel dosyayı yetkili ekip içi gizli paylaşım yoluyla oluştur. Parolayı komuta, Git'e veya iş kayıtlarına yazma.

1. Ağ arayüzünü ve doğrudan bağlı yetkili LAN alt ağını doğrula. Linux'ta **ip -br address** ve **ip route** kullanılabilir.
2. Her oturumda Pi'nin adresini yeniden bul. DHCP istemci listesini ve **ip neigh** çıktısını kontrol et. Gerekiyorsa yalnız yetkili alt ağda cihaz keşfi yap (örneğin **nmap -sn &lt;LAN-CIDR&gt;**).
3. Adayı cihaz adı, DHCP/MAC kaydı veya cihaz konsolundan doğrula. İlk bağlantıda SSH sunucu anahtar izini güvenilir kaynaktan karşılaştır. Anahtar değişirse cihaz kimliğini tekrar doğrula. Yalnız doğrulanan adrese **ssh iotnefes@&lt;Pi-IP&gt;** ile bağlan.
4. İlk girişte cihaz adı, işletim sistemi, ağ, saat senkronizasyonu ve WM1302/ChirpStack/MQTT durumunu gözlemle. Ayar değiştirmeden önce backlog'da canlı Pi işini kimin yürüttüğünü kontrol et. Değişikliği, geri dönüş bilgisini ve doğrulama sonucunu iş satırına yaz.

Firmware yüklemesi kullanıcıda. LAN dışı erişim kararı [notes.md](../notes.md) üzerinden takip edilir.
