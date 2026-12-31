# HorizonOS for ETAs: updates / LineageOS for PCs

Bu depo, kurulu bir LineageOS for PCs sisteminin güncellemelerini bulduğu yerdir. 
Sistem Güncellemeleri uygulaması (Ayarlar > Sistem > Sistem Güncellemesi), buradaki updates.json dosyasını okur, 
çalışan sistemle karşılaştırır ve daha yeni bir sürüm varsa kullanıcıya sunar.

## GÜNCELLEME SİSTEMİ NASIL ÇALIŞIR?

İki tür indirme vardır. Her ikisi de proje tarafından imzalanmış tek bir .tar dosyasıdır.

Güncellemeler (Updates): Sistemin tamamını, çekirdeğini (kernel) ve önyükleme dosyalarını değiştirir. 
updates.json dosyasında belirlenmiş güncelleme bağlantılarına göre güncelleme paketi indirilir.

Yamalar (Patches): Belirli bir sürüme yönelik küçük düzeltmelerdir. 
Genellikle bildirilen sorunları çözmek amacıyla hazırlanır ve bu deponun Releases bölümünde paylaşılır. 
Bir yama yalnızca hazırlandığı sürüme uygulanabilir. Yeni bir güncelleme yüklendiğinde tüm yamalar kaldırılır; 
çünkü yama düzeltmeleri yeni sürüme zaten dâhil edilmiş olur.

To update:

1.Ayarlar > Sistem > Sistem Güncellemesi bölümünü veya Sistem Güncellemeleri uygulamasını açın.

2.Güncellemeleri kontrol et seçeneğine dokunun. Uygulama güncelleme dosyasını indirir ve dosyanın boyutunu ve 
sağlama toplamını (checksum) kontrol eder. İsterseniz dosyayı kendiniz indirip Dosyadan yükle (Install from a file) seçeneğini de kullanabilirsiniz.

3.Uygulama dosyanın dijital imzasını kontrol eder ve ardından yeni sistemi mevcut sistemin yanına hazırlar. 
Uygulamalarınıza, dosyalarınıza ve hesaplarınıza dokunulmaz.

4.Bilgisayarı yeniden başlatın. Bilgisayar açılırken ekranda kapibara bulunan ve sistemin 
güncellendiğini gösteren bir ekran belirir. Bu işlem birkaç saniye sürer.

Güncellemeden sonra sistem düzgün çalışmazsa önyükleme menüsünden (boot menu), 
HorizonOS girişinin altındaki diğer seçenekler bölümünden Önceki sistem 
(Previous system) seçeneğini seçebilirsiniz.

## Değişiklikler

### 20270101

## Genel & Sistem
- **LineageOS 24 Güncellemesi**: Sistem tabanı 20261216-1607 tarihli kaynağa geçirildi, [daha fazla bilgi için:](https://github.com/mateusseiboth/lineage-pc-updates)
- **Optik Dokunmatik desteği**: Pardus ETAP kaynak kodlarından alınmış ve Android için çalışabilir hale getirilmiş, Optik dokunmatikli ekranlar için dokunmatik sürücüsü.
- **HorizonOS Güncelleyici**: HorizonOS Updates kütüphanesinden alınan verilerle sistemi güncelleyebileceğiniz, eklentiler kurabileceğiniz, yamalar uygulayabileceğiniz ve başlangıç ayarlarını değiştirebileceğiniz sistem uygulaması.
- **Dil çevirileri**: Arayüz için Türkçe dil çevirisi yaygınlaştırıldı, %45 Tamamlandı.
- **Sistem sesleri**: Sistem ve zil sesleri HorizonOS için güncellendi.
- **Tablet modu**: Ekran klavyesi ve sistem arayüzünün daha kompakt bir hale alması için Tablet modunu etkinleştirebilirsiniz.
## Görsel Efektler & Arayüz
- **HorizonOS Banner**: Cihaz hakkında sayfasında HorizonOS, cihaz adı ve Android sürümünün yazıldığı modern bir banner.
- **Görev çubuğu**: Görev çubuğu artık istediğiniz şekilde kişiselleştirilebiliyor.
- **Uygulamalar listesi düzeni**: Uygulamaları artık klasörlere göre, harflere göre yada yatay bir şekilde kategorilere ayrılmış biçimde görebilirsiniz.
## Uygulamalar
- **Techland Kalem** Ekran üzerinde veya beyaz tahta üzerinde çizim yapabildiğiniz, açık kaynaklı DrawAnywhere'nin Türkçe dile uyumlu hale getirilmiş ve HorizonOS için uyumlaştırılmış bir kalem uygulaması.
- **Aurora Store** Açık kaynaklı, Google Play & GMS kütüphanesine erişebilen Google Play store alternatifi.
## Diğer
- **GPU iyileştirmeleri**: Chrome ve benzeri uygulamalarda cihazın yavaşlaması için ufak iyileştirmeler yapıldı.

### 20261219

- **Türkçe dil desteği**: Çoğu uygulama türkçeye çevirildi.
- **Ayarlar**: Sayfaların değerleri ve kaynakları değiştirildi.
- **4 Sensörlü Dokunmatik**: Pardus Kaynak kodundan OtdTouch.ko ve diğer dokunmatik sürücüleri kernele ve sisteme entegre edildi. (DENEYSEL)

### 20261214

- **BootLog Modifiyesi**: BootLog başlamadan önce önyükleme animasyonu oynatılır.
- **Dokunmatik**: Dokunmatik ekranlar için bir otomatik başlatma scripti eklenildi.
- **GRUB değerleri**: Değerler LineageOS dan HorizonOS'a çevirildi
- **Yeni uygulamalar**:
  - EBA
  - Chrome

## For maintainers

`updates.json`:

```json
{
  "format": 1,
  "updates": {
    "gapps": {"version": "20261127-1218", "build": "1795794498", "url": "https://...", "size": 0, "sha256": "..."}
  },
  "patches": [
    {"name": "two-screens", "version": "20261128-0900", "build": "1795794498",
     "description": "Smoother with two screens", "url": "https://github.com/.../releases/download/...",
     "size": 0, "sha256": "..."}
  ]
}
```

- `updates`: the latest update of each edition (`gapps`, `microg`, `none`). `build` is the new system's
  `ro.system.build.date.utc`: the app offers it when it is newer than the running system's and `url` is set.
- `patches`: fixes for one build (`build`), as release assets of this repository. The app offers the ones
  for the running build that are not applied yet.
- `addons`: optional add-ons (an `addon.zip` made by `make_addon.py`: `addon.img` and `addon.json`), published
  on SourceForge ([capivaos/addon](https://sourceforge.net/projects/capivaos/files/addon/)). After **Check for
  updates** the app lists the ones that are not installed, or installed with an older `version`, and installs
  them from there. Each entry:
  - `name`: the same as `name` in the zip's `addon.json` (the app matches installed add-ons by it);
  - `title` and `description`: a text, or an object per language (`{"en": "...", "pt": "..."}`; the app falls
    back to `en`);
  - `version`: the zip's `addon.json` `version`, compared piece by piece (`1.10` is newer than `1.9`). An
    installed add-on with no version is never offered an update;
  - `url`, `size`, `sha256`: the zip on SourceForge, as for updates;
  - `android` (`17`) and `arch` (`x86_64`): informational, pc-installd checks them again in `addon.json`;
  - `flavors`: optional, `["gapps"]`, `["microg"]` or both; the add-on is shown only on those editions
    (leave it out for every edition).
  Add-ons are not signed: the app checks `size` and `sha256` against this list, so only list files you made.
  Example:

  ```json
  "addons": [
    {
      "name": "example",
      "title": {"en": "Example", "pt": "Exemplo"},
      "description": {"en": "What it adds, in one line.", "pt": "O que ele adiciona, em uma linha."},
      "version": "1.0",
      "url": "https://sourceforge.net/projects/capivaos/files/addon/example-1.0.zip/download",
      "size": 12345678,
      "sha256": "<sha256 of the zip>",
      "android": 17,
      "arch": "x86_64",
      "flavors": ["gapps", "microg"]
    }
  ]
  ```
- `size` and `sha256` are the package file's. The package itself is signed and checked again when applied;
  this list only says where to find it.

`tools/publish_update.sh PACKAGE.tar` (in the build machine's tools) uploads an update to SourceForge and
updates this list.
`tools/publish_addon.sh ADDON.zip [--flavors gapps,microg]` does the same for an add-on: it reads `addon.json`
(`name`, `title`, `version`, optional `description`) from the zip, uploads it to `capivaos/addon` and adds or
replaces its entry in `addons`. The package format is described in the device tree,
[`docs/UPDATES.md`](https://github.com/mateusseiboth/android_device_pc_x86_64/blob/lineage-24.0/docs/UPDATES.md).
Add each published version to the changelog above.

## Menşename
LineageOS 24.0 PC (CapivaOS)'ü açık kaynaklı ve Modifiye hale getirdikleri için mateusseiboth ve ekibine Techland Foundation tarafından teşekkürlerimizi sunarız.
HorizonOS, baştan (AOSP) başlanmış bir Android kostümü değildir, sistemin genel tabanı ve sürücüleri CapivaOS'tur ve bunun aksi iddia edilemez.
Dokunmatik sürücüleri için TÜBİTAK'a teşekkür eder ve saygılarımızı sunarız.

## License

Apache License 2.0, see [LICENSE](LICENSE). Copyright 2026 Mateus Seiboth. Third-party code keeps its own
license (see Credits).
