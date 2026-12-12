# 3D Dizüstü Bilgisayar: Donanım Tanıtımı

Bilgisayar Donanımı dersi projesi. Kendi dizüstü bilgisayarımın üç boyutlu bir modelini yaptım. Parçalara tıklayınca ne işe yaradığı ve bu bilgisayardaki gerçek modeli görünüyor.

**Canlı proje:** https://naz081231.github.io/laptop-3d/

**Hazırlayan:** Azra Naz Özan

## Özellikler

- Fare ile döndürülebilen, yakınlaştırılabilen 3D dizüstü bilgisayar modeli
- Ekran, klavye ve dokunmatik yüzeye tıklayınca bilgi paneli
- "Kasanın içini göster" düğmesiyle iç donanımın görünmesi
- Her parça için görevi ve bu bilgisayardaki gerçek özelliği

## Ekran görüntüleri

![Kapalı hali](images/kapali.png)

![Kasa içi](images/acik.png)

## Gösterilen parçalar

| Parça | Bu bilgisayardaki model |
|---|---|
| İşlemci | Intel Core i7-8565U (4 çekirdek, 8 mantıksal işlemci) |
| RAM | 16 GB DDR4, 2400 MHz, SODIMM |
| Ekran kartı | NVIDIA GeForce MX230 ve Intel UHD Graphics 620 |
| SSD | 239 GB, SATA (HFS256G39TNH-73A0A) |
| HDD | 932 GB, SATA (ST1000LM035-1RK172) |
| Wi-Fi | Intel Wireless-AC 9462 |
| Anakart, batarya, fan | Görev ve çalışma şekli açıklandı |

## Kullanılan teknolojiler

- HTML ve JavaScript
- Three.js (3D grafik kütüphanesi)
- GitHub Pages (yayınlama)

## Çalıştırma

Canlı bağlantıya tıklamak yeterli. Kendi bilgisayarında çalıştırmak için projeyi indirip `index.html` dosyasını VS Code'da Live Server eklentisiyle aç. Three.js internetten yüklendiği için internet bağlantısı gerekir.

## Kullanım

- Sürükle: modeli döndür
- Fare tekerleği: yakınlaş / uzaklaş
- Parçaya tıkla: bilgi panelini aç
- "Kasanın içini göster" düğmesi: iç donanımı göster