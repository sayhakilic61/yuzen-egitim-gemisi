<div align="center">

# 🚢 Yüzen Eğitim Gemisi

**Hurdaya çıkmış İstanbul simit gemilerinden uyarlanan; kütüphaneleri, oyun salonları ve ücretsiz çay bahçesi olan gezici bir okul ve etkinlik gemisi.**

[![Lisans: MIT](https://img.shields.io/badge/Kod-MIT-D19A4C.svg)](LICENSE)
[![İçerik: CC BY-SA 4.0](https://img.shields.io/badge/İçerik-CC%20BY--SA%204.0-0C3A44.svg)](#-lisans)
[![Katkıya Açık](https://img.shields.io/badge/Katkı-Açık-14545E.svg)](CONTRIBUTING.md)
[![Durum: Konsept](https://img.shields.io/badge/Durum-Konsept-A8402A.svg)](#)

*"Bazı insanlar limandır: kalmasalar da yön verirler."*

</div>

---

## 📖 İçindekiler

- [Proje Hakkında](#-proje-hakkında)
- [İthaf](#-ithaf)
- [Vizyon](#-vizyon)
- [Güverteler](#-güverteler)
- [Derslikler](#-derslikler)
- [Teknoloji Demosu](#-teknoloji-demosu)
- [Görsel & Site](#-görsel--site)
- [Proje Yapısı](#-proje-yapısı)
- [GitHub'da Yayınlama](#-githubda-yayınlama)
- [Katkı](#-katkı)
- [Lisans](#-lisans)

---

## 🌊 Proje Hakkında

**Yüzen Eğitim Gemisi**, ömrünü tamamlayıp hurdaya çıkarılan İstanbul simit gemilerinin sökülüp eritilmek yerine onarılıp yeniden hayata döndürülmesi fikrine dayanan kavramsal bir eğitim ve topluluk projesidir.

Aynı çeliğin altında bir zamanlar simit taşıyan gemi, revizyondan sonra kitap, oyun ve sohbet taşır. Gemi bir mahalleye yanaşır, güvertelerini açar; **kütüphanesi, oyun salonu ve ücretsiz çay bahçesiyle** herkese ait bir kamusal alana dönüşür — sonra demir alır, bir sonraki iskeleye gider.

Bu depo; projenin vizyonunu, gemi mimarisini, tarihçesini ve **ortaokul, lise ve üniversite** için hazırlanmış ders programlarını bir araya getirir.

---

## 💛 İthaf

> Bu proje; maneviyatıyla yolumu aydınlatan, hayatıma dokunup geçen ve bir daha dönmeyecek bir dosta ithaf edilmiştir.
>
> Kaldığın kadar değil, yön verdiğin kadar kıymetlisin. Bu gemi senin adına yüzüyor. **İyi ki vardın.**

> 📝 *Dostunun adını burada anmak istersen bu satırı dilediğin gibi düzenleyebilirsin.*

---

## 🎯 Vizyon

Eğitimi bir binaya kilitlemek yerine kıyıdan kıyıya gezdirmek.

- **Yeniden kullanım:** Yıkıp yeniden yapmak yerine var olanı onarmak. Uyarlamalı yeniden kullanım (*adaptive reuse*) fikrini denizin üstünde somutlaştırmak.
- **Erişim:** Kütüphane, oyun ve çay bahçesi herkese açık ve ücretsiz. Öğrenmenin ve buluşmanın kapısını kimseye kapatmamak.
- **Topluluk:** Gemi yalnızca bir okul değil; yanaştığı her iskelenin sahnesi, buluşma noktası ve mahalle salonu.
- **Sürdürülebilirlik:** Bir geminin ikinci ömrü, bir çevre dersinin en canlı hâli.

Detaylı vizyon metni için: [`docs/vizyon.md`](docs/vizyon.md)

---

## ⚓ Güverteler

| # | Güverte | Ne sunar? |
|---|---------|-----------|
| 01 | **Kütüphane** | Ambar katından dönüştürülmüş sessiz okuma alanları; ödünç alma serbest, gecikme cezası yok. |
| 02 | **Oyun Salonları** | Masa oyunlarından dijital oyun tasarımı atölyelerine, her yaşa açık ortak alanlar. |
| 03 | **Ücretsiz Çay Bahçesi** | Geminin kalbi. Çay her zaman ikram; tek şart yan masayla tanışmaya açık olmak. |
| 04 | **Etkinlik Alanı** | Söyleşi, konser, sergi ve mahalle buluşmaları için çok amaçlı güverte. |

Gemi mimarisi ve güverte yerleşimi: [`docs/mimari.md`](docs/mimari.md)

---

## 🎓 Derslikler

Aynı gemi, üç kademeye farklı derinlikte açılır. Her program geminin kendi dünyasından beslenir.

| Kademe | Güverte Adı | Program |
|--------|-------------|---------|
| **Ortaokul** (11–14) | Merak Güvertesi | [`derslikler/ortaokul`](derslikler/ortaokul/README.md) |
| **Lise** (14–18) | Pusula Güvertesi | [`derslikler/lise`](derslikler/lise/README.md) |
| **Üniversite** | Ufuk Güvertesi | [`derslikler/universite`](derslikler/universite/README.md) |

---

## ⚡ Teknoloji Demosu

Gemi yalnızca bir metafor değil; iskeleye yanaştığında yolcuları teknolojiyle karşılar. Tarayıcıda çalışan canlı demo: [`demo.html`](demo.html)

| Sistem | Ne yapar? | Teknoloji |
|--------|-----------|-----------|
| **Gemi Kartı** | Ada ve güverte erişimine göre QR'lı biniş kartı üretir, PNG indirir. | Canvas + QRCode |
| **Yüz Tanıma Kapısı** | Kameradan canlı yüz algılar; kaydet-ve-tanı ile turnikeyi açar. | face-api.js (TensorFlow.js) |
| **Gemi Panosu** | Yolcu, doluluk, çay ve radar göstergeli canlı gösterge paneli. | Saf JS/CSS |

> 🔒 **Gizlilik:** Tüm işlem tarayıcıda çalışır; yüz görüntüsü veya kart verisi hiçbir sunucuya gönderilmez.
>
> 📷 **Kamera notu:** Yüz tanıma bölümü yalnızca güvenli adreste (yayınlanmış **GitHub Pages** sürümü veya `localhost`) açılır. Modeller yüklenemez veya kamera izni verilmezse sayfa otomatik olarak **Demo Modu**'na geçer ve yine de denenebilir.

---

## 🖼️ Görsel & Site

Proje, gemi illüstrasyonunu içeren tek dosyalık bir tanıtım sayfasıyla gelir: [`index.html`](index.html).

Yerelde açmak için dosyaya çift tıklaman yeterli. GitHub üzerinde canlı yayınlamak için aşağıdaki **GitHub Pages** adımlarını izle.

---

## 📁 Proje Yapısı

```
yuzen-egitim-gemisi/
├── index.html                 # Görsel tanıtım sayfası (gemi illüstrasyonu)
├── demo.html                  # Teknoloji demosu (gemi kartı + yüz tanıma + pano)
├── README.md                  # Bu dosya
├── LICENSE                    # MIT lisansı
├── CONTRIBUTING.md            # Katkı rehberi
├── CODE_OF_CONDUCT.md         # Topluluk kuralları
├── docs/
│   ├── vizyon.md              # Vizyon metni
│   ├── mimari.md              # Gemi mimarisi ve güverteler
│   └── tarihce.md             # Simit gemisinden okula
└── derslikler/
    ├── ortaokul/README.md     # Ortaokul programı
    ├── lise/README.md         # Lise programı
    └── universite/README.md   # Üniversite programı
```

---

## 🚀 GitHub'da Yayınlama

Depoyu GitHub'a yüklemek için (terminalde, proje klasörünün içinde):

```bash
git init
git add .
git commit -m "İlk sürüm: Yüzen Eğitim Gemisi"
git branch -M main
git remote add origin https://github.com/KULLANICI-ADIN/yuzen-egitim-gemisi.git
git push -u origin main
```

> `KULLANICI-ADIN` yerine kendi GitHub kullanıcı adını yaz. Depoyu önce GitHub'da **New repository → yuzen-egitim-gemisi** adıyla oluşturmayı unutma.

### Tanıtım sayfasını canlı yayınlama (GitHub Pages)

1. Depo sayfasında **Settings → Pages** bölümüne gir.
2. **Source** olarak `Deploy from a branch` seç.
3. Branch: `main`, klasör: `/ (root)` → **Save**.
4. Birkaç dakika içinde siten `https://KULLANICI-ADIN.github.io/yuzen-egitim-gemisi/` adresinde yayında olur.

---

## 🤝 Katkı

Bu bir konsept projesidir ve büyümesine katkılar memnuniyetle karşılanır: yeni ders modülleri, çeviriler, görseller veya mimari fikirler. Başlamadan önce [`CONTRIBUTING.md`](CONTRIBUTING.md) dosyasına göz at.

---

## 📜 Lisans

- **Kod ve site** (`index.html`, yapı): [MIT Lisansı](LICENSE) — özgürce kullan, değiştir, dağıt.
- **Eğitim içerikleri** (`docs/`, `derslikler/`): [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.tr) — kaynak göstererek ve aynı lisansla paylaşmak koşuluyla serbestçe uyarla.

Bu ikili yaklaşım, hem yazılımın hem de eğitim malzemesinin ruhuna en uygun olanıdır. Tamamını tek bir lisansta toplamak istersen `LICENSE` dosyasını sadeleştirebilirsin.

<div align="center">

---

*Sevgiyle hazırlandı. 🌊*

</div>
