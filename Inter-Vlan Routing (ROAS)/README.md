# Inter-VLAN Routing (ROAS) ve Layer 2 Hardening

![Ağ Topolojisi](images/topology.png)

## Mimarinin Özeti
Bu projede, tek bir fiziksel hat üzerinden Router-on-a-Stick (ROAS) yöntemi kullanılarak Inter-VLAN yönlendirme gerçekleştirilmiştir. `router_roas.cfg` yapılandırmasında görüldüğü üzere, Router'ın `GigabitEthernet0/0` arayüzü altında `0.10` (192.168.10.1) ve `0.20` (192.168.20.1) alt arayüzleri (sub-interfaces) oluşturularak 802.1Q kapsüllemesi ile yönlendirme sağlanmıştır. Yönlendirme işlevinin yanı sıra, Core (Switch 3) ve Access (Switch 4, Switch 5) switch'lerinde Layer 2 düzeyinde kapsamlı siber güvenlik sıkılaştırması (hardening) politikaları uygulanmıştır.

## VLAN Envanter Tablosu

| VLAN ID | İsim (Name) | Ağ Adresi / Rol | Açıklama / Konfigürasyon Detayı |
| :--- | :--- | :--- | :--- |
| **VLAN 10** | ACADEMIC | `192.168.10.0/24` | Akademik kullanıcı ağı (Örn: Sw3 `Fa0/3`, Sw5 `Fa0/3` portları). |
| **VLAN 20** | HR | `192.168.20.0/24` | İnsan Kaynakları (HR) ağı (Örn: Sw3 `Fa0/4`, Sw5 `Fa0/4` portları). |
| **VLAN 572**| Native/Dummy | N/A | Trunk hatlarında etiketlenmemiş (untagged) trafik için ayrılmış native VLAN (Örn: `switchport trunk native vlan 572`). |
| **VLAN 573**| Blackhole/Parking| N/A | Ağda kullanılmayan tüm boş portların (Örn: `Fa0/5`'ten `Fa0/24`'e kadar ve `Gig` portları) tecrit edildiği alan. |

## Uygulanan Layer 2 Güvenlik Sıkılaştırmaları
Projedeki `sw3_core.cfg`, `sw4_access.cfg` ve `sw5_access.cfg` dosyaları incelendiğinde aşağıdaki güvenlik adımlarının titizlikle uygulandığı görülmektedir:

*   **Varsayılan VLAN 1'in Terk Edilmesi:** VLAN hopping saldırılarını engellemek amacıyla VLAN 1 tamamen devreden çıkarılmış, `Vlan1` arayüzü tüm cihazlarda kapatılmıştır (`shutdown`).
*   **Statik Trunk ve DTP'nin Engellenmesi:** Trunk bağlantılarında (Örn: `Fa0/1`, `Fa0/2`, `Fa0/3`) dinamik DTP anlaşmaları kapatılmış ve `switchport mode trunk` komutuyla hatlar statik olarak trunk yapılmıştır.
*   **VLAN Budaması (Pruning):** Trunk portlarında `switchport trunk allowed vlan 10,20,572` komutu kullanılarak, gereksiz yayın (broadcast) trafiğini kesmek için sadece yetkili VLAN'ların geçişine izin verilmiştir.
*   **Blackhole (Parking) Uygulaması:** Kullanılmayan tüm portlar (`Fa0/5` - `Fa0/24`, `Gig0/1`, `Gig0/2`) erişim (access) moduna alınmış, VLAN 573'e atanmış ve idari olarak kapatılmıştır (`shutdown`).

## ICMP Doğrulaması (Routing Testi)
ROAS yapılandırmasının başarılı bir şekilde çalıştığı ve farklı VLAN'lar (10 ve 20) arasındaki yönlendirmenin sağlandığı aşağıdaki ICMP (ping) testi ile doğrulanmıştır:

![ICMP Doğrulaması](images/icmp_vericifation.png)

## Packet Tracer Arayüz Yanılsaması ve PVST+ Gerçeği
Packet Tracer yazılımının arayüzündeki bağlantı LED'leri, fiziksel katmanda genellikle varsayılan VLAN 1'i takip eder. Trunk hatlarında VLAN 1 budandığı (pruned) ve sadece VLAN 10, 20 ve 572'ye izin verildiği için, arayüz VLAN 1 trafiğini göremediğinden tüm ışıkları yeşil gösterebilir. Bu durum, Spanning Tree (STP) protokolünün döngüleri (loop) engelleyemediği yanılsamasını yaratır.

Ancak arka planda çalışan **PVST+ (Per-VLAN Spanning Tree Plus)** protokolü (`spanning-tree mode pvst`), yapılandırmalarda da görüldüğü üzere aktiftir. Her bir VLAN (10 ve 20) için ayrı bir Spanning Tree örneği çalıştırılır ve gerekli durumlarda portlar *Blocking (BLK)* veya *Alternate* durumuna çekilir. 

Aşağıdaki CLI çıktıları, yeşil yanan ışıklara rağmen PVST+'ın arka planda portları bloklayarak Layer 2 döngülerini başarıyla engellediğini kanıtlamaktadır:

**Switch 3 (Core) - VLAN 10 ve VLAN 20 STP Durumu:**
![Switch 3 VLAN 10 STP](images/switch3%20spanning-tree%20vlan%2010.png)
![Switch 3 VLAN 20 STP](images/switch3%20spanning-tree%20vlan%2020.png)

**Switch 4 (Access) - VLAN 10 STP Durumu (Bloklanan Portların Görülmesi):**
![Switch 4 VLAN 10 STP](images/switch4%20spanning-tree%20vlan%2010.png)

*(Not: Diğer tüm port ve VLAN STP doğrulama çıktıları `images` klasöründe yer almaktadır).*
