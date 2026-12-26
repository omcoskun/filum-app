# Filum

Mac'ini iPhone'undan ve iPad'inden kullan. Bu sayfada Filum'un **bilgisayara kurulan** uygulaması yayınlanır.

*[English below](#english)*

## İndir

| Bilgisayar | Durum |
|---|---|
| Mac (macOS 26 ya da üstü) | **[Son sürümü indir](https://github.com/omcoskun/filum-app/releases/latest)** |
| Windows | Henüz yok |

Bütün sürümler [Sürümler](https://github.com/omcoskun/filum-app/releases) sayfasında; en üstteki en yenisidir. Apple çipli Mac'te
denendi, Intel işlemcili Mac'te denenmedi.

Filum'u kullanmak için telefonunda ya da iPad'inde de Filum olmalı. iPhone ve iPad uygulaması henüz herkese açık değil.

## Mac'e kurulum

1. `Filum-….dmg` dosyasını indir ve aç.
2. **Filum**'u yanındaki **Applications** klasörüne sürükle ve oradan aç.
3. Açılan pencerede Ekran Kaydı ve Erişilebilirlik izinlerini ver. macOS 27.3 ve sonrasında Erişilebilirlik izninin sayfası
   **Sistem ve Uygulama Korumasını Geçersiz Kılma** adını taşır. Filum seni oraya götürür ve adımları gösterir.
4. Menü çubuğundaki Filum simgesine tıkla, **Başlat**'a bas. Sonra **Yeni cihaz eşle…** ile telefonunu bir kez eşle.

## Yeni sürüme geçmek

Filum, 0.3.0'dan beri kendini günceller: menü çubuğundaki Filum simgesine, sonra **Güncellemeleri Denetle…**'ye tıkla. Filum günde
bir kez kendisi de bu sayfaya bakar ve yeni sürümü haber verir; sen tıklamadan hiçbir şey kurulmaz. Bunu Ayarlar'dan kapatabilirsin.

0.2.0 kullanıyorsan yeni sürümü bir kez elle kur: Filum'dan çık, yeni dosyadaki Filum'u eskisinin yerine koy. Eşleşmiş cihazların
kalır.

## Dosya gerçekten bizden mi?

Her sürüm Apple'ın verdiği geliştirici kimliğiyle imzalanır ve Apple'ın otomatik güvenlik taramasından geçer. İçindeki
uygulama değiştirilirse macOS onu açmaz.

İstersen kendin de bakabilirsin. Her dosyanın yanında bir `.sha256` dosyası, yani dosyanın parmak izi durur. İkisini aynı
klasöre indir, Terminal'de o klasöre geç ve şunu yaz:

```bash
shasum -a 256 -c Filum-*.dmg.sha256
```

Sonunda `OK` yazıyorsa dosya aynı dosyadır. Yayınlanan bir dosya sonradan değiştirilemez, düzeltme yeni bir sürümle gelir.

---

## English

Use your Mac from your iPhone and iPad. This page is where the **computer app** of Filum is published.

| Computer | Status |
|---|---|
| Mac (macOS 26 or later) | **[Download the latest version](https://github.com/omcoskun/filum-app/releases/latest)** |
| Windows | Not yet |

All versions are on the [Releases](https://github.com/omcoskun/filum-app/releases) page; the newest is at the top. Tried on Macs with
Apple silicon, not on Intel Macs.
You also need Filum on your iPhone or iPad. That app is not publicly available yet.

**Install:** open `Filum-….dmg`, drag **Filum** onto **Applications** and open it from there. Allow Screen Recording and
Accessibility, press **Start** in the menu bar, then pair your phone once with **Pair a new device…**. From macOS 27.3 the page of the
Accessibility permission is called **System & App Protection Override**. Filum takes you there and shows the steps.

**Updates:** since 0.3.0 Filum updates itself. Click the Filum icon in the menu bar, then **Check for Updates…**. Filum also looks at
this page once a day and only tells you; nothing is installed before you click, and you can turn this off in Settings. If you have
0.2.0, install the new version once by hand: quit Filum and replace it with the new one. Paired devices stay.

**Is the file genuine?** Every version is signed with an Apple Developer ID and has passed Apple's automated security scan
(notarization). If somebody changes the app inside, macOS does not open it. A `.sha256` file with the checksum is next to each
download: `shasum -a 256 -c Filum-*.dmg.sha256`. A published file cannot be changed later; a fix comes as a new version.

---

© Ömer Mert Coşkun
