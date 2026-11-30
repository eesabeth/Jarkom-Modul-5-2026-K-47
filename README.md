# Jarkom-Modul-5-2026-K-47

| No | Nama | NRP |
|:---:|---|---|
| 1 | Elisabeth La Satta Sitorus | 5027251039 |
| 2 | Farrel Muhammad Athasyah Enrizy | 5027251100 |

### Topologi dan pengalamatan IP

Jaringan internal menggunakan prefix `10.87.0.0/21`. Alokasi LAN mengikuti kebutuhan host pada soal; setiap LAN juga menyediakan satu alamat untuk gateway. Link point-to-point antar-router menggunakan prefix `/30`. Gateway LAN ditetapkan sebagai alamat usable pertama, sedangkan alamat host berikutnya mengikuti urutan node pada topologi.

<img src="assets/Modul5_Topologi.png" width="450">

#### Soal 1 (Elisabeth)

Pembagian mengikuti [spreadsheet VLSM kelompok](https://docs.google.com/spreadsheets/d/1wkeT5VihSDtPz_rd0WQAYQZj_dqpDwsaXu1NV8W4qQk/edit?usp=sharing): alokasi dimulai dari kebutuhan host terbesar, satu alamat usable pertama dipakai sebagai gateway, dan alamat setelahnya diberikan ke node sesuai urutan pada topologi. Jumlah IP terpakai pada tabel menghitung alamat gateway dan node; sisa adalah alamat usable yang tidak dipakai. Setelah 17 LAN, sisa blok dialokasikan untuk 16 link antar-router dengan masing-masing dua alamat endpoint.

Contoh perhitungan Switch-Quarters: 500 host + 1 gateway = 501 alamat. Prefix `/23` menyediakan 510 alamat usable, sedangkan `/24` hanya menyediakan 254; oleh karena itu subnet yang dipilih adalah `10.87.0.0/23`. Broadcast-nya `10.87.1.255`, dan sisa alamat usable adalah 510 − 501 = 9.

**Alokasi 17 LAN**

| No. | Subnet | Network | Prefix & netmask | Gateway | IP node | Broadcast | Terpakai | Sisa |
|---:|---|---|---|---|---|---|---:|---:|
| 1 | Switch-Quarters | `10.87.0.0` | `/23` (`255.255.254.0`) | `10.87.0.1` (Rei) | `10.87.0.2–10.87.1.245` (Quarters: 500) | `10.87.1.255` | 501 | 9 |
| 2 | Switch-Comm | `10.87.2.0` | `/24` (`255.255.255.0`) | `10.87.2.1` (Hikari) | `10.87.2.2–10.87.2.201` (Comm-Net: 200) | `10.87.2.255` | 201 | 53 |
| 3 | Switch-Hangar | `10.87.3.0` | `/25` (`255.255.255.128`) | `10.87.3.1` (Yui) | `10.87.3.2–10.87.3.101` (Hangar-Crew: 100) | `10.87.3.127` | 101 | 25 |
| 4 | Switch-Bunker | `10.87.3.128` | `/26` (`255.255.255.192`) | `10.87.3.129` (Kensuke) | `10.87.3.130–10.87.3.184` (Sachiel: 55) | `10.87.3.191` | 56 | 6 |
| 5 | Switch-Medic | `10.87.3.192` | `/27` (`255.255.255.224`) | `10.87.3.193` (Maya) | `10.87.3.194` (Pen-Pen: 1), `10.87.3.195–10.87.3.219` (Medic-Bay: 25) | `10.87.3.223` | 27 | 3 |
| 6 | Switch-Relay | `10.87.3.224` | `/27` (`255.255.255.224`) | `10.87.3.225` (Kaworu) | `10.87.3.226–10.87.3.250` (Relay-Node: 25) | `10.87.3.255` | 26 | 4 |
| 7 | Switch-Garden | `10.87.4.0` | `/27` (`255.255.255.224`) | `10.87.4.1` (Shinji) | `10.87.4.2–10.87.4.15` (Garden-Staff: 14) | `10.87.4.31` | 15 | 15 |
| 8 | Switch-Dock | `10.87.4.32` | `/28` (`255.255.255.240`) | `10.87.4.33` (Mari) | `10.87.4.34–10.87.4.45` (Dock-Crew: 12) | `10.87.4.47` | 13 | 1 |
| 9 | Switch-Lab | `10.87.4.48` | `/29` (`255.255.255.248`) | `10.87.4.49` (Ritsuko) | `10.87.4.50–10.87.4.52` (Entry-Plug: 3), `10.87.4.53–10.87.4.54` (Dummy-Plug: 2) | `10.87.4.55` | 6 | 0 |
| 10 | Switch-Terminal | `10.87.4.56` | `/29` (`255.255.255.248`) | `10.87.4.57` (Fuyutsuki) | `10.87.4.58` (Casper), `10.87.4.59` (Balthasar), `10.87.4.60` (Melchior) | `10.87.4.63` | 4 | 2 |
| 11 | Switch-Cage | `10.87.4.64` | `/29` (`255.255.255.248`) | `10.87.4.65` (Misato) | `10.87.4.66` (Unit-01), `10.87.4.67` (Unit-02), `10.87.4.68` (Unit-00) | `10.87.4.71` | 4 | 2 |
| 12 | Switch-Dogma | `10.87.4.72` | `/29` (`255.255.255.248`) | `10.87.4.73` (Toji) | `10.87.4.74` (Lilith), `10.87.4.75` (Adam) | `10.87.4.79` | 3 | 3 |
| 13 | Switch-Monolith | `10.87.4.80` | `/29` (`255.255.255.248`) | `10.87.4.81` (Shigeru) | `10.87.4.82` (Zeruel), `10.87.4.83` (Armisael) | `10.87.4.87` | 3 | 3 |
| 14 | Switch-Radar | `10.87.4.88` | `/29` (`255.255.255.248`) | `10.87.4.89` (Makoto) | `10.87.4.90–10.87.4.93` (Radar-Array: 4) | `10.87.4.95` | 5 | 1 |
| 15 | Switch-Archive | `10.87.4.96` | `/30` (`255.255.255.252`) | `10.87.4.97` (Asuka) | `10.87.4.98` (Archive-Vault: 1) | `10.87.4.99` | 2 | 0 |
| 16 | Switch-Intel | `10.87.4.100` | `/30` (`255.255.255.252`) | `10.87.4.101` (Kaji) | `10.87.4.102` (Spy: 1) | `10.87.4.103` | 2 | 0 |
| 17 | Switch-Cmd | `10.87.4.104` | `/30` (`255.255.255.252`) | `10.87.4.105` (Gendou) | `10.87.4.106` (Tokyo3-Core: 1) | `10.87.4.107` | 2 | 0 |

**Alokasi 16 link antar-router**

| Link | Network | Prefix & netmask | Ujung 1 | Ujung 2 | Broadcast | Terpakai | Sisa |
|---|---|---|---|---|---|---:|---:|
| Gendou–Yui | `10.87.4.108` | `/30` (`255.255.255.252`) | `10.87.4.109` (Gendou) | `10.87.4.110` (Yui) | `10.87.4.111` | 2 | 0 |
| Yui–Rei | `10.87.4.112` | `/30` (`255.255.255.252`) | `10.87.4.113` (Yui) | `10.87.4.114` (Rei) | `10.87.4.115` | 2 | 0 |
| Yui–Mari | `10.87.4.116` | `/30` (`255.255.255.252`) | `10.87.4.117` (Yui) | `10.87.4.118` (Mari) | `10.87.4.119` | 2 | 0 |
| Yui–Shinji | `10.87.4.120` | `/30` (`255.255.255.252`) | `10.87.4.121` (Yui) | `10.87.4.122` (Shinji) | `10.87.4.123` | 2 | 0 |
| Gendou–Hikari | `10.87.4.124` | `/30` (`255.255.255.252`) | `10.87.4.125` (Gendou) | `10.87.4.126` (Hikari) | `10.87.4.127` | 2 | 0 |
| Hikari–Kaworu | `10.87.4.128` | `/30` (`255.255.255.252`) | `10.87.4.129` (Hikari) | `10.87.4.130` (Kaworu) | `10.87.4.131` | 2 | 0 |
| Gendou–Asuka | `10.87.4.132` | `/30` (`255.255.255.252`) | `10.87.4.133` (Gendou) | `10.87.4.134` (Asuka) | `10.87.4.135` | 2 | 0 |
| Asuka–Kensuke | `10.87.4.136` | `/30` (`255.255.255.252`) | `10.87.4.137` (Asuka) | `10.87.4.138` (Kensuke) | `10.87.4.139` | 2 | 0 |
| Asuka–Ritsuko | `10.87.4.140` | `/30` (`255.255.255.252`) | `10.87.4.141` (Asuka) | `10.87.4.142` (Ritsuko) | `10.87.4.143` | 2 | 0 |
| Gendou–Kaji | `10.87.4.144` | `/30` (`255.255.255.252`) | `10.87.4.145` (Gendou) | `10.87.4.146` (Kaji) | `10.87.4.147` | 2 | 0 |
| Gendou–Misato | `10.87.4.148` | `/30` (`255.255.255.252`) | `10.87.4.149` (Gendou) | `10.87.4.150` (Misato) | `10.87.4.151` | 2 | 0 |
| Gendou–Shigeru | `10.87.4.152` | `/30` (`255.255.255.252`) | `10.87.4.153` (Gendou) | `10.87.4.154` (Shigeru) | `10.87.4.155` | 2 | 0 |
| Shigeru–Makoto | `10.87.4.156` | `/30` (`255.255.255.252`) | `10.87.4.157` (Shigeru) | `10.87.4.158` (Makoto) | `10.87.4.159` | 2 | 0 |
| Gendou–Fuyutsuki | `10.87.4.160` | `/30` (`255.255.255.252`) | `10.87.4.161` (Gendou) | `10.87.4.162` (Fuyutsuki) | `10.87.4.163` | 2 | 0 |
| Fuyutsuki–Maya | `10.87.4.164` | `/30` (`255.255.255.252`) | `10.87.4.165` (Fuyutsuki) | `10.87.4.166` (Maya) | `10.87.4.167` | 2 | 0 |
| Fuyutsuki–Toji | `10.87.4.168` | `/30` (`255.255.255.252`) | `10.87.4.169` (Fuyutsuki) | `10.87.4.170` (Toji) | `10.87.4.171` | 2 | 0 |

Setiap link `/30` menyediakan tepat dua alamat usable, satu untuk tiap router. Pohon alokasi yang menandai jalur dari Dummy-Plug menuju Armisael tersedia di [assets/pohontabel.jpg](assets/pohontabel.jpg).

### Babak 1 — Membangun Geofront

#### Soal 2 (Elisabeth)
Memasang alamat sesuai tabel VLSM, mengaktifkan interface, dan mengatur `net.ipv4.ip_forward=1` pada router. Gendou terhubung ke NAT1 melalui `eth0`; interface lainnya memakai alamat statis pada link dan LAN masing-masing. Soal meminta alamat Gendou di sisi NAT1 diperoleh melalui DHCP, tetapi [scripts/4.sh](scripts/4.sh) saat ini menetapkan `192.168.122.2/24` dan gateway `192.168.122.1` secara eksplisit. Agar laporan dan implementasi sepenuhnya sesuai soal, konfigurasi ini perlu disesuaikan dengan DHCP NAT1 pada project GNS3.

```sh
# Gendou
sysctl -w net.ipv4.ip_forward=1
ip link set eth0 up
ip addr replace 10.87.4.109/30 dev eth1 && ip link set eth1 up
ip addr replace 10.87.4.125/30 dev eth2 && ip link set eth2 up
ip addr replace 10.87.4.133/30 dev eth3 && ip link set eth3 up
ip addr replace 10.87.4.145/30 dev eth4 && ip link set eth4 up
ip addr replace 10.87.4.149/30 dev eth5 && ip link set eth5 up
ip addr replace 10.87.4.153/30 dev eth6 && ip link set eth6 up
ip addr replace 10.87.4.161/30 dev eth7 && ip link set eth7 up
ip addr replace 10.87.4.105/30 dev eth8 && ip link set eth8 up

# Contoh cabang Yui: tiga link router dan LAN Hangar
sysctl -w net.ipv4.ip_forward=1
ip addr replace 10.87.4.110/30 dev eth0 && ip link set eth0 up
ip addr replace 10.87.4.121/30 dev eth1 && ip link set eth1 up
ip addr replace 10.87.4.113/30 dev eth2 && ip link set eth2 up
ip addr replace 10.87.4.117/30 dev eth3 && ip link set eth3 up
ip addr replace 10.87.3.1/25 dev eth4 && ip link set eth4 up
```

Cek atau Tes Ping:

```sh
ip -br a
ping -c 2 <alamat-router-sebelah>
```

Ping dilakukan pada kedua ujung setiap link point-to-point untuk memastikan konektivitas langsung.

Hasil:  
<img src="assets/Modul5_2.1.png" width="450">  
<img src="assets/Modul5_2.2.png" width="450">  
<img src="assets/Modul5_2asuka.png" width="450">  
<img src="assets/Modul5_2fuyutsuki.png" width="450">  
<img src="assets/Modul5_2gendou.png" width="450">  
<img src="assets/Modul5_2gendou2.png" width="450">  
<img src="assets/Modul5_2hikari.png" width="450">  
<img src="assets/Modul5_2shigeru.png" width="450">  
<img src="assets/Modul5_2yui.png" width="450">  
<img src="assets/Modul5_2yui2.png" width="450">  
<img src="assets/Modul5_2yui3.png" width="450">

#### Soal 3 (Elisabeth)
Memasang alamat sementara pada Armisael, Lilith, Sachiel, dan Comm-Net untuk pengujian. Skrip [scripts/2.sh](scripts/2.sh) memasang routing statis: router selain Gendou menggunakan default route ke arah induk serta rute eksplisit menuju cabang di bawahnya; Gendou menggunakan rute ke cabang dan default route ke NAT1. Prefix tujuan yang berurutan dalam satu cabang diringkas bila dapat direpresentasikan tepat oleh satu CIDR.

```sh
# Gendou: cabang Yui
ip route replace 10.87.0.0/23 via 10.87.4.110
ip route replace 10.87.3.0/25 via 10.87.4.110
ip route replace 10.87.4.0/27 via 10.87.4.110
ip route replace 10.87.4.32/28 via 10.87.4.110
ip route replace 10.87.4.112/29 via 10.87.4.110
ip route replace 10.87.4.120/30 via 10.87.4.110

# Yui
ip route replace default via 10.87.4.109
ip route replace 10.87.4.0/27 via 10.87.4.122
ip route replace 10.87.0.0/23 via 10.87.4.114
ip route replace 10.87.4.32/28 via 10.87.4.118
```

Uji konektivitas dari Armisael:

```sh
# IP sementara dan gateway untuk node uji (scripts/3.sh)
ip addr replace 10.87.4.83/29 dev eth0 && ip link set eth0 up
ip route replace default via 10.87.4.81
ip addr replace 10.87.4.74/29 dev eth0 && ip link set eth0 up
ip route replace default via 10.87.4.73
ip addr replace 10.87.3.130/26 dev eth0 && ip link set eth0 up
ip route replace default via 10.87.3.129
ip addr replace 10.87.2.2/24 dev eth0 && ip link set eth0 up
ip route replace default via 10.87.2.1

# Uji konektivitas dari Armisael
ping -c 3 10.87.4.74  # Lilith
ping -c 3 10.87.3.130 # Sachiel
ping -c 3 10.87.2.2   # Comm-Net
```

Hasil:  
<img src="assets/Modul5_3.1.png" width="450">  
<img src="assets/Modul5_3.2.png" width="450">  
<img src="assets/Modul5_3.3.png" width="450">

#### Soal 4 (Elisabeth)
Menetapkan default route Gendou ke gateway NAT1, mengisi resolver DNS, dan menambahkan MASQUERADE untuk sumber internal `10.87.0.0/21` yang keluar melalui `eth0`. Karena NAT dibatasi pada interface keluar menuju NAT1, komunikasi antar-LAN tidak ikut diterjemahkan. MASQUERADE menggunakan alamat interface keluar saat ini, tetapi alamat statis yang ditetapkan skrip tidak otomatis mengikuti perubahan DHCP; sesuaikan konfigurasi interface dengan DHCP NAT1 agar persyaratan perubahan alamat tanpa konfigurasi ulang benar-benar terpenuhi.

```sh
GW_NAT1="192.168.122.1"
IP_ETH0="192.168.122.2/24"

ip addr flush dev eth0
ip addr replace "$IP_ETH0" dev eth0 && ip link set eth0 up
ip route replace default via "$GW_NAT1"
echo -e "nameserver 8.8.8.8\nnameserver 1.1.1.1" > /etc/resolv.conf
iptables -t nat -F
iptables -t nat -A POSTROUTING -s 10.87.0.0/21 -o eth0 -j MASQUERADE
```

Pemeriksaan dari Armisael dan Lilith:

```sh
ping -c 3 8.8.8.8
ping -c 3 deb.debian.org
iptables -t nat -L POSTROUTING -v -n
```

Hasil:  
<img src="assets/Modul5_4.1.png" width="450">  
<img src="assets/Modul5_4.2.png" width="450">  
<img src="assets/Modul5_4.3.png" width="450">  
<img src="assets/Modul5_4.4.png" width="450">

#### Soal 5 (Elisabeth)
Menetapkan policy `INPUT` dan `FORWARD` ke `DROP`, sementara `OUTPUT` tetap `ACCEPT`. Aturan kemudian mempertahankan loopback dan DHCP dari NAT1, menerima koneksi `ESTABLISHED,RELATED`, mengizinkan LAN ke internet dan antar-LAN, serta mengizinkan sumber internal mengakses Gendou. Tidak ada aturan untuk koneksi baru yang masuk dari sisi NAT1.

```sh
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -s 10.87.0.0/21 -o eth0 -j ACCEPT
iptables -A FORWARD -s 10.87.0.0/21 -d 10.87.0.0/21 ! -i eth0 -j ACCEPT
iptables -A INPUT -s 10.87.0.0/21 ! -i eth0 -j ACCEPT
```

Cek dan Uji Konektivitas:

```sh
iptables -S
ping -c 3 8.8.8.8 # dari Armisael
```

Hasil:  
<img src="assets/Modul5_5.1.png" width="450">  
<img src="assets/Modul5_5.2.png" width="450">

#### Soal 6 (Elisabeth)
Mengatur IP, netmask, gateway, dan resolver pada node non-router, serta menuliskan konfigurasi persisten ke `/etc/network/interfaces`. Alamat gateway pada tiap LAN tetap menggunakan usable pertama.

Contoh konfigurasi permanen Unit-01 dari [scripts/6.sh](scripts/6.sh):

```sh
cat << 'EOF' > /etc/network/interfaces
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.87.4.66
    netmask 255.255.255.248
    gateway 10.87.4.65
    up echo -e "nameserver 8.8.8.8\nnameserver 1.1.1.1" > /etc/resolv.conf
EOF

ip addr replace 10.87.4.66/29 dev eth0 && ip link set eth0 up
ip route replace default via 10.87.4.65
```

| LAN | Node dan alamat |
|---|---|
| Quarters | Quarters `10.87.0.2/23`, gateway `10.87.0.1` |
| Comm | Comm-Net `10.87.2.2/24`, gateway `10.87.2.1` |
| Hangar | Hangar-Crew `10.87.3.2/25`, gateway `10.87.3.1` |
| Bunker | Sachiel `10.87.3.130/26`, gateway `10.87.3.129` |
| Medic | Pen-Pen `10.87.3.194/27`, Medic-Bay `10.87.3.195/27`, gateway `10.87.3.193` |
| Relay | Relay-Node `10.87.3.226/27`, gateway `10.87.3.225` |
| Garden | Garden-Staff `10.87.4.2/27`, gateway `10.87.4.1` |
| Dock | Dock-Crew `10.87.4.34/28`, gateway `10.87.4.33` |
| Lab | Entry-Plug `10.87.4.50/29`, Dummy-Plug `10.87.4.51/29`, gateway `10.87.4.49` |
| Terminal | Magi-Casper `10.87.4.58/29`, Magi-Balthasar `10.87.4.59/29`, Magi-Melchior `10.87.4.60/29`, gateway `10.87.4.57` |
| Cage | Unit-01 `10.87.4.66/29`, Unit-02 `10.87.4.67/29`, Unit-00 `10.87.4.68/29`, gateway `10.87.4.65` |
| Dogma | Lilith `10.87.4.74/29`, Adam `10.87.4.75/29`, gateway `10.87.4.73` |
| Monolith | Zeruel `10.87.4.82/29`, Armisael `10.87.4.83/29`, gateway `10.87.4.81` |
| Radar | Radar-Array `10.87.4.90/29`, gateway `10.87.4.89` |
| Archive | Archive-Vault `10.87.4.98/30`, gateway `10.87.4.97` |
| Intel | Spy `10.87.4.102/30`, gateway `10.87.4.101` |
| Cmd | Tokyo3-Core `10.87.4.106/30`, gateway `10.87.4.105` |

Verifikasi pada Unit-01 sebelum dan sesudah restart node:
```sh
ip -br a
ping -c 2 10.87.4.65
```

Hasil:  
<img src="assets/Modul5_6before1.png" width="450">
<img src="assets/Modul5_6after1.png" width="450">  
<img src="assets/Modul5_6before2.png" width="450">  
<img src="assets/Modul5_6after2.png" width="450">

#### Soal 7 (Elisabeth)

Memasang `iptables` dan `netcat-traditional` serta menjalankan listener berulang sesuai port layanan:

| Node | Port TCP |
|---|---|
| Magi-Casper | 5000 |
| Magi-Balthasar | 5000, 5001 |
| Magi-Melchior | 5000 |

Listener MAGI dibuat berulang agar tetap menerima koneksi:

```sh
(while true; do nc.traditional -l -p 5000 >> /tmp/casper.log 2>&1; done) </dev/null >/dev/null 2>&1 &
(while true; do nc.traditional -l -p 5000 >> /tmp/balthasar_5000.log 2>&1; done) </dev/null >/dev/null 2>&1 &
(while true; do nc.traditional -l -p 5001 >> /tmp/balthasar_5001.log 2>&1; done) </dev/null >/dev/null 2>&1 &
(while true; do nc.traditional -l -p 5000 >> /tmp/melchior.log 2>&1; done) </dev/null >/dev/null 2>&1 &

# Kirim pesan dari Lilith
echo "Halo Casper (5000) dari Lilith" | nc -w 1 10.87.4.58 5000
echo "Halo Balthasar (5000) dari Lilith" | nc -w 1 10.87.4.59 5000
echo "Halo Balthasar (5001) dari Lilith" | nc -w 1 10.87.4.59 5001
echo "Halo Melchior (5000) dari Lilith" | nc -w 1 10.87.4.60 5000

# Periksa log penerima
cat /tmp/casper.log
head -n 5 /tmp/balthasar_5000.log /tmp/balthasar_5001.log
cat /tmp/melchior.log
```

Hasil:  
<img src="assets/Modul5_7.1.png" width="450">  
<img src="assets/Modul5_7.2.png" width="450">  
<img src="assets/Modul5_7.3.png" width="450">  
<img src="assets/Modul5_7.4.png" width="450">

#### Soal 8 (Elisabeth)

Menyiapkan listener TCP 80 pada Pen-Pen dan Tokyo3-Core, serta TCP 8080 pada Tokyo3-Core. Port 80 membalas `Welcome to <hostname>` dan port 8080 Tokyo3-Core membalas `syifa imutz`.

Potongan perintah pembuatan listener di Pen-Pen dan Tokyo3-Core:

```sh
# Pen-Pen
printf '#!/bin/sh\necho "Welcome to $(hostname)"\n' > /usr/local/bin/reply80.sh
chmod +x /usr/local/bin/reply80.sh
(while true; do nc.traditional -l -p 80 -e /usr/local/bin/reply80.sh; done) </dev/null >/dev/null 2>&1 &

# Tokyo3-Core
printf '#!/bin/sh\necho "Welcome to $(hostname)"\n' > /usr/local/bin/reply80.sh
printf '#!/bin/sh\necho "syifa imutz"\n' > /usr/local/bin/reply8080.sh
chmod +x /usr/local/bin/reply80.sh /usr/local/bin/reply8080.sh
(while true; do nc.traditional -l -p 80 -e /usr/local/bin/reply80.sh; done) </dev/null >/dev/null 2>&1 &
(while true; do nc.traditional -l -p 8080 -e /usr/local/bin/reply8080.sh; done) </dev/null >/dev/null 2>&1 &
```

Cek di Lilith:
```sh
nc 10.87.3.194 80
nc 10.87.4.106 80
nc 10.87.4.106 8080
```

Port yang tidak dilayani, misalnya TCP 22, diuji dengan `nc -v` dan harus gagal langsung, bukan menunggu timeout.

Hasil:  
<img src="assets/Modul5_8.png" width="450">

### Babak 2 — Sabotase dan Hantu MAGI

#### Soal 9 (Elisabeth)

Menjalankan simulasi kerusakan routing pada Shigeru, kemudian memeriksa forwarding, route, policy rule, dan tabel routing tambahan. Kerusakan yang dipulihkan meliputi:

- IP forwarding dinonaktifkan;
- rute `blackhole` menuju subnet Dogma `10.87.4.72/29` ditambahkan;
- policy rule dari interface LAN Shigeru diarahkan ke tabel 100 yang memiliki default `unreachable`.


```sh
# Penyebab: forwarding dimatikan, subnet Dogma dibuang,
# dan trafik masuk dari LAN diarahkan ke tabel unreachable
echo 0 > /proc/sys/net/ipv4/ip_forward
ip route add blackhole 10.87.4.72/29
ip route add unreachable default table 100
ip rule add iif "$LANIF" lookup 100 priority 90

# Pemulihan
while ip rule del priority 90 2>/dev/null; do :; done
ip route flush table 100 2>/dev/null
ip route del blackhole 10.87.4.72/29 2>/dev/null
/root/shigeru.sh
ping -c 3 10.87.4.83
```

Hasil:  
<img src="assets/Modul5_9.1.png" width="450">  
<img src="assets/Modul5_9.2.png" width="450">  
<img src="assets/Modul5_9.3.png" width="450">

#### Soal 10 (Elisabeth)

Mensimulasikan dua penyebab kegagalan akses internet Cage: Misato menerjemahkan sumber subnet Cage menjadi `172.31.99.1`, dan Gendou memiliki aturan `RETURN` lebih awal yang melewati MASQUERADE untuk sumber dari subnet Cage. Jika salah satu penyimpangan itu terjadi sendiri, sumber paket di jalur keluar tidak diterjemahkan menjadi alamat WAN Gendou dengan benar sehingga balasan tidak kembali ke Unit-01. Intel tidak terdampak karena bukan bagian dari subnet Cage.

```sh
# Di Misato: aturan SNAT yang salah
iptables -t nat -A POSTROUTING -s "$CAGE" ! -d "$P.0.0/16" \
  -o "$UPIF" -j SNAT --to-source 172.31.99.1

# Di Gendou: aturan RETURN yang mendahului MASQUERADE
iptables -t nat -I POSTROUTING 1 -s "$CAGE" -o "$WAN" -j RETURN

# Pemulihan
iptables -t nat -F
/root/gendo.sh
ping -c 3 8.8.8.8
```

Pemulihan menghapus aturan NAT yang salah di Misato, kemudian menjalankan ulang `/root/gendo.sh` agar aturan MASQUERADE internal di Gendou dipasang kembali. Penerjemahan sumber untuk koneksi keluar ke internet dilakukan di Gendou.

Hasil:  
<img src="assets/Modul5_10.1.png" width="450">  
<img src="assets/Modul5_10.2.png" width="450">  
<img src="assets/Modul5_10.3.png" width="450">

#### Soal 11 (Elisabeth)

Memblokir ping masuk ke Casper, sementara `OUTPUT ACCEPT` membolehkan Casper memulai ping ke node lain. Listener TCP 5000 yang dibuat pada soal 7 tetap berjalan.

Aturan dan pengujian ICMP dari [scripts/11.sh](scripts/11.sh):

```sh
iptables -F
iptables -X
iptables -P INPUT ACCEPT
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP

# Jalankan di Lilith: ping ke Casper harus gagal
ping -c 2 10.87.4.58
# Jalankan di Balthasar: ping ke Casper juga harus gagal
ping -c 2 10.87.4.58
# Jalankan di Casper: kedua ping harus berhasil
ping -c 2 10.87.4.59 && ping -c 2 10.87.4.74
```

Uji yang diminta: ping dari Balthasar dan Lilith ke Casper gagal; ping dari Casper ke keduanya berhasil. Layanan TCP 5000 diuji dari Unit-00 dan isi `/tmp/casper.log` diperiksa untuk memastikan listener tetap menerima pesan.

Hasil:  
<img src="assets/Modul5_11.1.png" width="450">  
<img src="assets/Modul5_11.2.png" width="450">

#### Soal 12 (Elisabeth)

Menerapkan ulang konfigurasi Casper dengan policy `INPUT DROP`, mempertahankan penolakan ICMP masuk, dan membuka hanya TCP 5000 untuk layanan. Loopback dan koneksi `ESTABLISHED,RELATED` diizinkan agar balasan koneksi keluar dapat diterima; `OUTPUT ACCEPT` memungkinkan Casper melakukan ping dan mengunduh paket. Dengan demikian, akses masuk yang tidak diizinkan tetap diblokir tanpa menutup koneksi balasan yang dibutuhkan.

```sh
# Magi-Casper
cat << 'EOF' > /tmp/break_fw.sh
#!/bin/sh
if [ "$FORCE" != 1 ]; then case "$(hostname)" in *[Cc]asper*) ;; *) echo "Script ini hanya untuk Magi-Casper."; exit 1;; esac; fi
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }
command -v iptables >/dev/null 2>&1 || { echo "iptables belum terpasang (soal 7)."; exit 1; }
iptables -P INPUT ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F INPUT
iptables -F OUTPUT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -p icmp -j DROP
iptables -A OUTPUT -p udp --dport 53 -j DROP
iptables -P INPUT DROP
echo "Script sudah dirusak"
EOF
sh /tmp/break_fw.sh

# Perbaikan di Magi-Casper
cat << 'EOF' > /root/casper.sh
#!/bin/bash
grep -q 8.8.8.8 /etc/resolv.conf || echo -e "nameserver 8.8.8.8\nnameserver 1.1.1.1" > /etc/resolv.conf
pkill -f "nc.traditional" 2>/dev/null
: > /tmp/casper.log
(while true; do nc.traditional -l -p 5000 >> /tmp/casper.log 2>&1; done) </dev/null >/dev/null 2>&1 &

iptables -F
iptables -X
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
iptables -A INPUT -p tcp --dport 5000 -j ACCEPT
EOF
chmod +x /root/casper.sh && /root/casper.sh

# Cek Keberhasilan Hardening
iptables -S
ping -c 2 8.8.8.8
apt-get update

# Cek ping dari Lilith ke Casper
ping -c 2 10.87.4.58

# Cek nc dari Unit-00 ke Casper
echo "Koneksi dari Unit-00 berhasil" | nc -w 1 10.87.4.58 5000

# Cek pesan di casper.log
cat /tmp/casper.log
```

Validasi dilakukan menggunakan `iptables -S`, `ping -c 2 8.8.8.8`, `apt-get update`, uji ping masuk ke Casper, serta koneksi dari Unit-00 ke TCP 5000. Ping masuk tetap gagal sesuai tujuan, sedangkan koneksi TCP 5000 dan pembaruan paket harus berhasil.

Hasil:  
<img src="assets/Modul5_12.1.png" width="450">  
<img src="assets/Modul5_12.2.png" width="450">  
<img src="assets/Modul5_12.png" width="450">  
<img src="assets/Modul5_12Tes.png" width="450">

