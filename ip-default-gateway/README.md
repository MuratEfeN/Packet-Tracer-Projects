# Layer 2 Switch'lerde IP Default-Gateway Yapılandırması

Bu laboratuvar çalışmasının ana amacı, **Layer 2 bir Switch'in farklı bir ağdan (farklı bir subnet'ten) yönetilebilmesi için (Telnet/SSH veya Ping ile erişilebilmesi için) Default Gateway tanımlamasının ne kadar kritik olduğunu** uygulamalı olarak göstermektir.

Layer 2 Switch'ler normalde yönlendirme (routing) yapamazlar. Switch'in sadece kendi bulunduğu yerel ağdaki cihazlarla iletişim kurmaya ihtiyacı vardır. Ancak, switch'i yöneten yöneticinin bilgisayarı (Admin PC) farklı bir ağda bulunuyorsa, switch kendisine gelen paketlere cevap (Echo Reply vb.) dönebilmek için paketi hangi yönlendiriciye (Router) göndereceğini bilmelidir. İşte `ip default-gateway` komutu tam olarak bu işe yarar.

## 🗺️ Topoloji ve Senaryo

Aşağıdaki topolojide iki farklı yerel ağ bulunmaktadır:
1. **Yönetim Ağı (Network A):** `192.168.1.0/24` - Switch_2 bu ağda bulunmaktadır.
2. **Kullanıcı/Admin Ağı (Network B):** `192.168.2.0/24` - Switch_1 ve yönetici bilgisayarı (Admin PC) bu ağda yer almaktadır.

![Topoloji Görünümü](images/topology.png)

### IP Adresleme Tablosu

| Cihaz Adı | Arayüz (Interface) | IP Adresi | Alt Ağ Maskesi (Subnet) |
| --- | --- | --- | --- |
| **Router_1** | GigabitEthernet0/1 | `192.168.1.1` | `255.255.255.0` |
| **Router_1** | GigabitEthernet0/0 | `192.168.2.1` | `255.255.255.0` |
| **Switch_2** | VLAN 1 (Management) | `192.168.1.254` | `255.255.255.0` |
| **Admin PC** | NIC (FastEthernet) | `192.168.2.x` | `255.255.255.0` |

---

## ⚙️ Yapılandırma Adımları

Switch'i uzak bir ağdan yönetmek için öncelikle Switch'in bir yönetim IP'sine (VLAN 1 IP'si) ve Telnet/SSH erişimi için VTY yapılandırmasına ihtiyacı vardır.

### 1. VLAN 1 ve VTY Yapılandırması (Switch_2)
Switch_2'de VLAN 1'e IP adresi verilir ve uzaktan yönetim (Telnet) için `vty` şifresi belirlenir.
```text
Switch_2(config)# interface Vlan1
Switch_2(config-if)# ip address 192.168.1.254 255.255.255.0
Switch_2(config-if)# no shutdown
Switch_2(config-if)# exit
Switch_2(config)# line vty 0 4
Switch_2(config-line)# password quartz491
Switch_2(config-line)# login
```

### 2. Hata Durumu: Default Gateway Olmadan Test
Bu aşamada, farklı ağdaki (192.168.2.0/24) Admin PC'den Switch_2'ye (192.168.1.254) Ping attığımızda **başarısız** olduğunu görürüz. Çünkü paket Switch_2'ye ulaşsa bile, Switch_2 pakete geri dönüş yaparken (Reply), 192.168.2.0 ağının nerede olduğunu bilmediği için paketi düşürür.

![Default Gateway Tanımlamadan Önce](images/default-gateway-tanımlamadan-önce.png)

> **💡 Neden?** Layer 2 Switch'in routing table'ı (yönlendirme tablosu) yoktur. Sadece kendi bulunduğu ağı bilir.

### 3. IP Default Gateway Tanımlaması
Switch_2'ye, bilmediği tüm ağlar için paketleri nereye göndermesi gerektiğini söylüyoruz (Router'ın o ağa bakan bacağı: `192.168.1.1`).

```text
Switch_2(config)# ip default-gateway 192.168.1.1
```

Aşağıdaki görselde bu komutun uygulanışı gösterilmektedir:

![IP Default Gateway Tanımı](images/ip-default-gateway-tanımı.png)

---

## ✅ Test ve Doğrulama (Verification)

### 1. Ping Testi (Başarılı)
Gateway tanımlandıktan sonra Admin PC üzerinden Switch_2'ye tekrar Ping atıyoruz. Artık ping paketlerinin başarıyla gidip geldiğini (Reply) görebiliyoruz.

![IP Default Gateway Tanımlandıktan Sonra](images/ip-default-gateway-tanımlandıktan-sonra.png)

### 2. Telnet ile Uzaktan Yönetim
Ping testi başarılı olduktan sonra, asıl amacımız olan "Switch'i uzaktan yönetme" adımına geçiyoruz. Admin PC komut satırından `telnet 192.168.1.254` komutu ile Switch_2'nin arayüzüne başarılı bir şekilde ulaşıyoruz ve yapılandırdığımız şifreyi girerek yönetime başlıyoruz.

![Admin PC - Switch 2 Telnet Bağlantısı](images/admin_pc-switch_2-telnet-bağlantısı.png)

---

## 🛠️ Nasıl Kullanılır?

Bu projeyi uygulamalı olarak test etmek için:
1. Depoda bulunan `ip-default-gateway.pkt` dosyasını **Cisco Packet Tracer** programı ile açın.
2. Bilgisayar (Admin PC) üzerinden `Command Prompt`'a girerek ping ve telnet komutlarını test edin.
3. Switch_2 üzerindeki `ip default-gateway 192.168.1.1` komutunu silerek (`no ip default-gateway 192.168.1.1`) bağlantının nasıl koptuğunu gözlemleyin ve laboratuvarın ana fikrini pekiştirin.
