Markdown

# Enterprise Inter-VLAN Routing & Hardened WAN/LAN Architecture

Bu laboratuvar çalışması; kurumsal ağlarda sıklıkla kullanılan **Router-on-a-Stick (Inter-VLAN Routing)** mimarisini, **Layer 2 güvenlik sıkılaştırma (Hardening)** uygulamalarını ve simetrik **Statik/Varsayılan Yönlendirme (Static/Default Routing)** tekniklerini simüle etmek amacıyla Cisco Packet Tracer üzerinde sıfırdan tasarlanmıştır.

## 📌 Topoloji Şeması

Aşağıdaki şema, laboratuvarın mantıksal ve fiziksel bağlantı yapısını göstermektedir:

![Ağ Topolojisi](docs/topology.png)

## 🎯 Projenin Temel Amaçları ve Kazanımları

1. **VLAN Segmentasyonu ve Trunking:** İç ağ trafiğinin mantıksal olarak ayrıştırılması (VLAN 10 ve VLAN 20) ve switch'ler arasında IEEE 802.1Q trunk bağlantılarının kurulması.
2. **Layer 2 Sıkılaştırma (Switch Hardening):**
   * Varsayılan Native VLAN'in güvenlik amacıyla VLAN 1'den çıkarılıp **VLAN 660**'a taşınması.
   * Trunk portlar üzerinde sadece izin verilen VLAN'ların (`10, 20, 660`) geçişine yetki verilmesi (`switchport trunk allowed vlan`).
   * Kullanılmayan tüm boş access/gigabit portlarının bir "blackhole" (ölü) ağ olan **VLAN 666**'ya alınarak administrativ olarak kapatılması (`shutdown`).
3. **Inter-VLAN Routing (Router-on-a-Stick):** Kenar router (`Router_1`) üzerinde alt arayüzler (Sub-interfaces: `Gig0/0.10` ve `Gig0/0.20`) oluşturularak farklı VLAN'lar arası 802.1Q kapsüllemeli haberleşmenin sağlanması.
4. **WAN & LAN Yönlendirme Mimarisi:**
   * **Kenar Router (`Router_1`):** Bilinmeyen tüm dış ağ trafiği için ISP'ye yönlendirilmiş Varsayılan Rota (**Default Route** - `0.0.0.0/0`).
   * **Servis Sağlayıcı (`Router_2`):** Müşteri iç ağlarına (`192.168.10.0/24` ve `192.168.20.0/24`) ve uzak sunucu simülasyonu olan Loopback arayüzlerine (`172.16.0.0/16`) doğru tanımlanmış **Statik Rotalar**.
   * **Uzak Sunucu / Şube (`Router_3`):** Simüle edilmiş sunucu ağları (Loopback arayüzleri) ve geriye doğru simetrik trafik akışı için tanımlanmış Varsayılan Rota.
5. **DCE/DTE Saatleme ve Kapsülleme:** Noktadan noktaya (Point-to-Point) seri WAN bağlantısında saat hızının (`clock rate 2000000`) DCE tarafında fiziksel olarak yapılandırılması.

---

## 🛠️ Ağ Adresleme ve VLAN Planlama Tablosu

| Cihaz / Ağ | Arayüz / VLAN | IP Adresi | Alt Ağ Maskesi | Varsayılan Ağ Geçidi | Açıklama |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC_1 / PC_3** | VLAN 10 | `192.168.10.x` | `255.255.255.0` | `192.168.10.100` | Kırmızı Ağ (Subnet 10) |
| **PC_2 / PC_4** | VLAN 20 | `192.168.20.x` | `255.255.255.0` | `192.168.20.100` | Yeşil Ağ (Subnet 20) |
| **Router_1** | `Gig0/0.10` | `192.168.10.100` | `255.255.255.0` | - | VLAN 10 Ağ Geçidi |
| **Router_1** | `Gig0/0.20` | `192.168.20.100` | `255.255.255.0` | - | VLAN 20 Ağ Geçidi |
| **Router_1 - R2** | `Serial0/0/0` - `0/1` | `12.0.0.0 / 24` | `255.255.255.0` | - | WAN Noktadan Noktaya Link |
| **Router_2 - R3** | `Gig0/0` - `Gig0/1`| `23.0.0.0 / 24` | `255.255.255.0` | - | Metro-Ethernet / LAN Link |
| **Router_3** | `Loopback 1 - 2` | `172.16.1.1`, `2.1`| `255.255.255.0` | - | Sanal Uzak Sunucular |

---

## 🔒 Güvenlik (Hardening) ve Routing Yapılandırma Özetleri

### Switch L2 Sıkılaştırma Örneği (S1, S2, S3)
```cisco
! Native VLAN değiştirildi ve sadece aktif VLAN'lara izin verildi
interface range FastEthernet0/23 - 24
 switchport trunk native vlan 660
 switchport trunk allowed vlan 10,20,660
 switchport mode trunk
!
! Boş portlar Blackhole VLAN'a alınarak kapatıldı
interface range FastEthernet0/3 - 22, GigabitEthernet0/1 - 2
 switchport access vlan 666
 switchport mode access
 shutdown

### Yönlendirme Tablosu Entegrasyonu (Router_1 & Router_2)

```cisco
! Router_1 (Edge Router) - Tüm dış trafik ISP'ye gönderiliyor
ip route 0.0.0.0 0.0.0.0 Serial0/0/0

! Router_2 (ISP Router) - İç ağlara ve Loopback sunucularına rota tanımlımı
ip route 192.168.10.0 255.255.255.0 Serial0/0/1 
ip route 192.168.20.0 255.255.255.0 Serial0/0/1 
ip route 172.16.1.0 255.255.255.0 23.0.0.3 
ip route 172.16.2.0 255.255.255.0 23.0.0.3
```

## 🧪 Doğrulama ve Test Adımları (Verification)

Yapılandırmanın hatasız çalıştığı hem katman 2 (Inter-VLAN) hem de katman 3 (Uzak Ağlar) seviyesinde test edilmiştir.

### 1. Inter-VLAN İletişim Testi (ICMP Ping)
VLAN 10 içerisindeki PC_1 cihazından, farklı bir ağdaki VLAN 20 üyesi PC_4 cihazına gönderilen ICMP paketlerinin başarıyla iletildiği simülasyon modunda doğrulanmıştır. Paketler switch'lerden geçip Router_1 üzerindeki alt arayüzlerde yönlendirilerek hedefe ulaşmaktadır.

### 2. Uçtan Uca Rota İzleme (Traceroute)
VLAN 20 içerisindeki PC_4 (192.168.20.2) cihazından, ağın en ucunda yer alan Router_3 üzerindeki sanal sunucuya (172.16.2.1) yapılan tracert testi; paketlerin sırasıyla ağ geçidine, ISP router'ına ve son hedefe kayıpsız ulaştığını kanıtlamaktadır.

```plaintext
C:\>tracert 172.16.2.1

Tracing route to 172.16.2.1 over a maximum of 30 hops:

  1     0 ms     0 ms     0 ms     192.168.20.100  (Router_1 - Gateway)
  2     0 ms     1 ms     2 ms     12.0.0.2        (Router_2 - ISP)
  3     0 ms     6 ms     1 ms     172.16.2.1      (Router_3 - Loopback 2)

Trace complete.
```

## 📁 Depo Dizin Yapısı

```plaintext
├── configs/
│   ├── Router_1.cfg
│   ├── Router_2.cfg
│   ├── Router_3.cfg
│   ├── Switch_1.cfg
│   ├── Switch_2.cfg
│   └── Switch_3.cfg
├── docs/
│   ├── topology.png
│   ├── ping_verification_PC1_to_PC4.png
│   └── tracert_PC4_to_172.16.2.1.png
├── inter_vlan_static_routing_lab.pkt
└── README.md
```

## 🚀 Kurulum ve Çalıştırma

- `inter_vlan_static_routing_lab.pkt` dosyasını Cisco Packet Tracer (v8.x veya üzeri) ile açın.
- Cihaz konfigürasyonlarını manuel olarak incelemek isterseniz `configs/` klasöründeki yapılandırma dosyalarını referans alabilirsiniz.
- CLI üzerinden yönlendirme tablolarını kontrol etmek için router'larda `show ip route` veya switch'lerde VLAN durumları için `show vlan brief` komutlarını kullanabilirsiniz.