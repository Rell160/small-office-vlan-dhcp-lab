# Small Office Network: VLAN, Router on a Stick, and DHCP

> Simulated small-office LAN in Cisco Packet Tracer: two departments segmented with VLANs (VLSM from one /24 block), 802.1Q trunking, inter-VLAN routing with Router on a Stick, and per-VLAN DHCP pools on the router.

Proyek ini mensimulasikan jaringan kantor kecil dengan dua departemen di Cisco Packet Tracer. Jaringan dibagi menjadi dua VLAN dengan teknik VLSM dari satu blok alamat, dihubungkan lewat satu link trunk 802.1Q, dirutekan dengan metode Router on a Stick, dan setiap PC mendapat alamat IP otomatis dari server DHCP di router.

Dikerjakan sebagai tugas mandiri mata kuliah Jaringan Komputer dan Internet, Universitas Putera Batam. Seluruh pengujian dilakukan lewat simulasi.

## Daftar isi

1. [Tujuan](#tujuan)
2. [Ringkasan desain](#ringkasan-desain)
3. [Topologi](#topologi)
4. [Rencana pengalamatan (VLSM)](#rencana-pengalamatan-vlsm)
5. [Alokasi port switch](#alokasi-port-switch)
6. [Konfigurasi](#konfigurasi)
7. [Verifikasi konfigurasi](#verifikasi-konfigurasi)
8. [Hasil pengujian konektivitas](#hasil-pengujian-konektivitas)
9. [Analisis hasil](#analisis-hasil)
10. [Cara menjalankan simulasi](#cara-menjalankan-simulasi)
11. [Struktur repo](#struktur-repo)
12. [Keterbatasan](#keterbatasan)
13. [Pengembangan lanjutan](#pengembangan-lanjutan)
14. [Keterampilan yang dilatih](#keterampilan-yang-dilatih)
15. [Referensi](#referensi)

## Tujuan

1. Membagi jaringan kantor kecil menjadi dua VLAN sesuai kebutuhan host tiap departemen, dengan pembagian alamat yang efisien.
2. Menghubungkan kedua VLAN dengan inter-VLAN routing memakai metode Router on a Stick.
3. Membagikan alamat IP secara otomatis per VLAN lewat DHCP di router.
4. Memverifikasi hasil konfigurasi dengan perintah `show` dan pengujian ping.

## Ringkasan desain

| Komponen | Detail |
|---|---|
| Router | Cisco 2911 |
| Switch | Cisco 2960-24TT |
| Host | 6 PC (3 di VLAN 10, 3 di VLAN 20) |
| Kabel | Copper straight-through |
| Blok alamat | 192.168.10.0/24, dibagi dengan VLSM |
| VLAN 10 | ADMINISTRASI, kebutuhan 25 host |
| VLAN 20 | KEUANGAN, kebutuhan 10 host |
| Inter-VLAN routing | Router on a Stick (subinterface dot1Q) |
| DHCP | Pool terpisah per VLAN di router, DNS 8.8.8.8 |

Kebutuhan host (25 dan 10) adalah asumsi untuk kantor fiktif.

## Topologi

Router terhubung ke switch lewat satu kabel dari GigabitEthernet0/0 (router) ke GigabitEthernet0/1 (switch). Link ini dikonfigurasi sebagai trunk dan membawa lalu lintas kedua VLAN.

```
                    +------------------------+
                    |   Router Cisco 2911    |
                    |  Gi0/0.10   Gi0/0.20   |
                    +-----------+------------+
                                | Gi0/0
                                | trunk 802.1Q (VLAN 10 dan 20)
                                | Gi0/1
                    +-----------+------------+
                    |  Switch Cisco 2960-24TT |
                    +-----+-------------+-----+
                          |             |
          Fa0/1 - Fa0/3   |             |   Fa0/6 - Fa0/8
         (VLAN 10)        |             |   (VLAN 20)
                +---------+--+       +--+---------+
                | 3 PC       |       |  3 PC      |
                | Administrasi|      |  Keuangan  |
                +------------+       +------------+
```

![Topologi jaringan](screenshots/01-topologi.png)

## Rencana pengalamatan (VLSM)

Seluruh alamat diambil dari satu blok 192.168.10.0/24. Pembagian dimulai dari departemen dengan kebutuhan host terbesar.

1. **Administrasi (25 host).** Lima bit host menyediakan 2^5 - 2 = 30 alamat, jadi prefix-nya /27 atau 255.255.255.224.
2. **Keuangan (10 host).** Empat bit host menyediakan 2^4 - 2 = 14 alamat, jadi prefix-nya /28 atau 255.255.255.240.
3. Blok /27 berukuran 32 alamat, sehingga VLAN 10 menempati 192.168.10.0 sampai .31 dan VLAN 20 dimulai dari 192.168.10.32.

| VLAN | Nama | Network | Subnet mask | Rentang host | Broadcast | Gateway |
|---|---|---|---|---|---|---|
| 10 | ADMINISTRASI | 192.168.10.0/27 | 255.255.255.224 | .1 sampai .30 | .31 | 192.168.10.1 |
| 20 | KEUANGAN | 192.168.10.32/28 | 255.255.255.240 | .33 sampai .46 | .47 | 192.168.10.33 |

Rentang 192.168.10.48 sampai .255 belum dipakai dan bisa dialokasikan untuk departemen baru.

## Alokasi port switch

| Port | Mode | VLAN | Keterangan |
|---|---|---|---|
| Fa0/1 sampai Fa0/5 | Access | 10 | PC terpasang di Fa0/1 sampai Fa0/3 |
| Fa0/6 sampai Fa0/10 | Access | 20 | PC terpasang di Fa0/6 sampai Fa0/8 |
| Gi0/1 | Trunk | 10 dan 20 | Link ke router, hanya VLAN 10 dan 20 yang diizinkan |

Port access dipakai untuk perangkat pengguna dan hanya menjadi anggota satu VLAN. Port trunk membawa lalu lintas beberapa VLAN dengan tagging IEEE 802.1Q.

## Konfigurasi

Perintah di bawah adalah ringkasan konfigurasi. Konfigurasi lengkap hasil `show running-config` ada di folder [`configs/`](configs/).

### Switch

```
vlan 10
 name ADMINISTRASI
vlan 20
 name KEUANGAN

interface range FastEthernet0/1 - 5
 switchport mode access
 switchport access vlan 10

interface range FastEthernet0/6 - 10
 switchport mode access
 switchport access vlan 20

interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```

![Konfigurasi switch](screenshots/02-konfigurasi-switch.png)

### Router (Router on a Stick)

Interface fisik Gi0/0 diaktifkan tanpa IP, lalu dibagi menjadi dua subinterface. Setiap subinterface memakai enkapsulasi dot1Q sesuai VLAN ID dan menjadi default gateway untuk VLAN-nya.

```
interface GigabitEthernet0/0
 no shutdown

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.224

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.10.33 255.255.255.240
```

![Konfigurasi subinterface](screenshots/05-subinterface-router.png)

### DHCP di router

Satu pool untuk tiap VLAN. Alamat gateway dikecualikan dari pool supaya tidak ikut dibagikan ke PC.

```
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.10.33

ip dhcp pool ADMINISTRASI
 network 192.168.10.0 255.255.255.224
 default-router 192.168.10.1
 dns-server 8.8.8.8

ip dhcp pool KEUANGAN
 network 192.168.10.32 255.255.255.240
 default-router 192.168.10.33
 dns-server 8.8.8.8
```

![Konfigurasi DHCP pool](screenshots/07-dhcp-pool.png)

Seluruh PC kemudian diatur ke mode DHCP.

## Verifikasi konfigurasi

| Perintah | Perangkat | Yang diperiksa |
|---|---|---|
| `show vlan brief` | Switch | VLAN 10 ADMINISTRASI aktif di Fa0/1 sampai Fa0/5, VLAN 20 KEUANGAN aktif di Fa0/6 sampai Fa0/10 |
| `show interfaces trunk` | Switch | Gi0/1 berstatus trunking, enkapsulasi 802.1q, VLAN 10 dan 20 diizinkan |
| `show ip interface brief` | Router | Subinterface Gi0/0.10 dan Gi0/0.20 berstatus up/up |
| `show ip dhcp binding` | Router | Enam alamat dibagikan otomatis ke enam PC |
| `ipconfig` | PC | Alamat IP, subnet mask, dan gateway sesuai VLAN |

Hasil DHCP: VLAN 10 mendapat 192.168.10.2 sampai .4 dan VLAN 20 mendapat 192.168.10.34 sampai .36. Alamat VLAN 20 dimulai dari .34 karena .33 dikecualikan untuk gateway.

![show vlan brief](screenshots/03-show-vlan-brief.png)
![show interfaces trunk](screenshots/04-show-interfaces-trunk.png)
![show ip interface brief](screenshots/06-show-ip-interface-brief.png)
![show ip dhcp binding](screenshots/08-show-ip-dhcp-binding.png)
![ipconfig pada salah satu PC](screenshots/09-ipconfig-pc.png)

## Hasil pengujian konektivitas

Pengujian memakai perintah `ping` dari Command Prompt PC, dengan lima skenario yang mencakup satu VLAN dan antar VLAN.

| No | Asal | Tujuan | Jenis uji | Paket diterima | Loss | TTL |
|---|---|---|---|---|---|---|
| 1 | PC0 (192.168.10.2) | Gateway 192.168.10.1 | Satu VLAN | 4 dari 4 | 0% | 255 |
| 2 | PC5 (192.168.10.36) | Gateway 192.168.10.33 | Satu VLAN | 4 dari 4 | 0% | 255 |
| 3 | PC0 | PC 192.168.10.3 | Satu VLAN | 4 dari 4 | 0% | 128 |
| 4 | PC0 | PC 192.168.10.34 | Antar VLAN | Percobaan 1: 3 dari 4. Percobaan 2: 4 dari 4 | 25% lalu 0% | 127 |
| 5 | PC5 | PC 192.168.10.2 | Antar VLAN | 4 dari 4 | 0% | 127 |

Semua skenario berhasil.

![Ping ke gateway VLAN 10](screenshots/10-ping-gateway-vlan10.png)
![Ping antar PC satu VLAN](screenshots/11-ping-satu-vlan.png)
![Ping antar VLAN percobaan 1](screenshots/12-ping-antar-vlan-percobaan1.png)
![Ping antar VLAN percobaan 2](screenshots/13-ping-antar-vlan-percobaan2.png)
![Ping ke gateway VLAN 20](screenshots/14-ping-gateway-vlan20.png)
![Ping antar VLAN dari PC5](screenshots/15-ping-antar-vlan-pc5.png)

## Analisis hasil

- **Ping ke gateway berhasil.** Ini membuktikan IP, subnet mask, dan subinterface sudah dikonfigurasi dengan benar.
- **Ping antar VLAN berhasil.** Router mampu meneruskan paket antar VLAN lewat satu trunk, sesuai cara kerja Router on a Stick.
- **Timeout pada paket pertama (skenario 4).** Percobaan pertama kehilangan satu paket, lalu percobaan kedua langsung 0% loss. Penyebab yang paling mungkin adalah proses ARP yang memetakan alamat IP ke alamat MAC sebelum paket data bisa dikirim. Pola yang sama juga dilaporkan pada penelitian lain yang menguji ping antar VLAN di Packet Tracer.
- **Nilai TTL menunjukkan jalur paket.**
  - TTL 128 pada ping dalam satu VLAN: paket tidak melewati router.
  - TTL 127 pada ping antar VLAN: TTL turun satu karena paket melewati satu router.
  - TTL 255 pada ping ke gateway: nilai bawaan router Cisco.

## Cara menjalankan simulasi

1. Pasang Cisco Packet Tracer (versi yang dipakai: `8.2.2.0400`).
2. Unduh repo ini, lalu buka file `.pkt` di folder [`packet-tracer/`](packet-tracer/).
3. Pastikan semua PC berada dalam mode DHCP, lalu tunggu beberapa saat sampai alamat IP terbagi.
4. Buka Command Prompt di salah satu PC dan jalankan `ipconfig` untuk melihat alamat yang didapat.
5. Jalankan `ping` ke gateway dan ke PC di VLAN lain untuk mengulang pengujian.
6. Buka CLI router dan switch untuk menjalankan perintah verifikasi pada bagian di atas.

## Struktur repo

```
small-office-vlan-dhcp-lab/
  README.md
  packet-tracer/     file simulasi .pkt
  configs/           hasil show running-config router dan switch
  screenshots/       topologi, konfigurasi, dan hasil pengujian
```

## Keterbatasan

- Hasil diperoleh dari simulasi dan fungsinya baru diuji lewat ping.
- Kualitas jaringan seperti latency, jitter, dan throughput tidak diukur.
- Packet Tracer hanya mensimulasikan sebagian fitur Cisco IOS, sehingga hasilnya belum tentu sama persis jika diterapkan di perangkat fisik.
- Pada Router on a Stick, seluruh trafik antar VLAN lewat satu interface router sehingga berpotensi menjadi bottleneck.

## Pengembangan lanjutan

1. Menambah **Access Control List** untuk membatasi akses antar VLAN, misalnya VLAN Administrasi tidak boleh menjangkau VLAN Keuangan.
2. Mengukur kinerja jaringan (latency, jitter, packet loss) pada kondisi trafik normal dan padat.
3. Menambah jumlah VLAN dan perangkat, serta membandingkan Router on a Stick dengan **Switch Virtual Interface** pada switch layer 3.
4. Mencoba konfigurasi yang sama di perangkat jaringan fisik.
5. Mengamankan perangkat: enable secret, password pada line console dan VTY, akses SSH, service password-encryption, dan menonaktifkan port yang tidak terpakai (Fa0/11 sampai Fa0/24 dan Gi0/2).

## Keterampilan yang dilatih

- Perencanaan alamat IP dan subnetting dengan VLSM
- Konfigurasi VLAN, port access, dan trunk 802.1Q di Cisco IOS
- Inter-VLAN routing dengan subinterface (Router on a Stick)
- Konfigurasi DHCP server dan pengecualian alamat di router
- Verifikasi dan troubleshooting dengan `show`, `ipconfig`, dan `ping`
- Dokumentasi teknis dan analisis hasil pengujian

## Referensi

- Wijoyo, R. P., & Asri, S. D. (2024). Perancangan infrastruktur jaringan di kantor dengan simulasi menggunakan Packet Tracer (studi kasus di V2 Service Center). *JATI (Jurnal Mahasiswa Teknik Informatika)*, 8(4), 7864-7871. https://ejournal.itn.ac.id/jati/article/view/10489
- Rahman, M., & Dasuki, M. (2026). Evaluasi kinerja inter virtual local area network (VLAN) routing menggunakan arsitektur router on a stick (ROAS). *CoSciTech*, 7(2), 324-335. https://doi.org/10.37859/coscitech.v7i2.113667
- Marsel, & Mulyani, A. (2026). Network security optimization using VLAN, firewall, and ACL at PT. Andalan Niaga Expressindo. *Jurnal Pilar Nusa Mandiri*, 22(2), 183-193. https://doi.org/10.33480/pilar.v22i2.9023
- Fahrezi, Z., & Sudaryana, I. K. (2024). Komparasi metode inter-VLAN routing: Studi kasus penggunaan SVI dan router on a stick berdasarkan simulasi pada Cisco Packet Tracer. *Jurnal Elektronik dan Teknik Informatika Terapan*, 2(4), 32-42. https://doi.org/10.59061/jentik.v2i4.822
