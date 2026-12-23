<p align="center"><img src="crates/app/assets/brand/arke.svg" width="96" alt="Arke logosu"></p>

<h1 align="center">Arke</h1>

<p align="center"><b>Asla donmayan bir Windows dosya gezgini.</b><br>
GPU hızlandırmalı, Rust ile yazılmış, tek ve küçük bir çalıştırılabilir dosya.</p>

<p align="center">
  <a href="https://github.com/Koimsurai/Arke/releases"><img src="https://img.shields.io/github/v/release/Koimsurai/Arke?label=version&color=c2410c" alt="Son sürüm"></a>
  <a href="https://github.com/Koimsurai/Arke/stargazers"><img src="https://img.shields.io/github/stars/Koimsurai/Arke?style=flat&label=stars&color=c2410c" alt="GitHub yıldızları"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-c2410c" alt="Windows 10 ve 11">
  <a href="#linux-önizleme"><img src="https://img.shields.io/badge/Linux-beta-c2410c" alt="Linux beta"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-c2410c" alt="AGPL-3.0"></a>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/358399"><picture><source media="(prefers-color-scheme: dark)" srcset="https://trendshift.io/api/badge/trendshift/repositories/358399/daily?language=Rust&theme=dark"><img src="https://trendshift.io/api/badge/trendshift/repositories/358399/daily?language=Rust" width="250" height="55" alt="Trendshift: Günün 1 numaralı Rust deposu"></picture></a>
  <a href="https://upstar.dev/r/Koimsurai/Arke"><picture><source media="(prefers-color-scheme: dark)" srcset="https://upstar.dev/badge/Koimsurai/Arke/award/windows-dark.svg"><img src="https://upstar.dev/badge/Koimsurai/Arke/award/windows.svg" width="250" height="55" alt="Upstar, Windows: Haftanın en hızlı yükselen 1. projesi"></picture></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru.md">Русский</a> · <a href="README.fr.md">Français</a> · <a href="README.ko.md">한국어</a> · <b>Türkçe</b></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.webp">
  <img src=".github/assets/hero.webp" alt="Önizleme bölmesi ve bağlam menüsüyle bir klasörü gösteren Arke">
</picture>

<div align="center">

### İndir

| | x64 | ARM64 |
| --- | --- | --- |
| **Kurulum dosyası** | [arke-setup.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-setup.exe) | [arke-arm64-setup.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-arm64-setup.exe) |
| **Taşınabilir (Portable)** | [arke.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke.exe) | [arke-arm64.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-arm64.exe) |

Hangisini seçeceğinizden emin değil misiniz? Çoğu bilgisayar x64 mimarisine sahiptir. Windows 10 sürüm 1809, Windows Server 2019 veya üzeri gereklidir.

[Tüm sürümler](https://github.com/Koimsurai/Arke/releases) · [Scoop](#kurulum) · [Linux önizleme](#linux-önizleme)

</div>

> [!IMPORTANT]
> Arke yalnızca burada, [GitHub Releases](https://github.com/Koimsurai/Arke/releases) üzerinde ve [Scoop bucket](https://github.com/Koimsurai/scoop-bucket) aracılığıyla yayınlanır; [SourceForge](https://sourceforge.net/projects/arke/) üzerinde de bir yansıması bulunur. Diğer indirme siteleri geliştirici tarafından yönetilmez ve dosyaları resmi sürümlerle eşleşmez; `arke-explorer.com` ve `github.com/arke-file-explorer` [kötü amaçlı yazılım dağıtmaktadır](https://github.com/Koimsurai/Arke/issues/1034). Her sürümde doğrulama için SHA-256 sağlama toplamları listelenir ve Arke ilk açılışta hiçbir zaman yönetici izni istemez.

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>22 sn</h3>20.000 küçük dosyayı kopyalama<br><sub>Dosya Gezgini: 3½ dk</sub></td>
    <td align="center" width="25%"><h3>0,2 sn</h3>20.000 dosyalık klasörü Geri Dönüşüm Kutusuna gönderme<br><sub>Dosya Gezgini: 22 sn</sub></td>
    <td align="center" width="25%"><h3>3 sn</h3>C: sürücüsünde herhangi bir dosyayı bulma<br><sub>Dosya Gezgini: 90 sn sonra sonuç yok</sub></td>
    <td align="center" width="25%"><h3>0</h3>telemetri, hesap<br>veya reklam<br><sub>ücretsiz ve açık kaynak</sub></td>
  </tr>
</table>

## Neden Arke?

- **Her zaman akıcı kalır.** Listeleme, sıralama, küçük resimler, arama ve dosya işlemleri UI iş parçacığının dışında çalışır. Çevrimdışı bir ağ paylaşımı veya 100.000 dosyalık bir klasör kaydırmanızı, yazmanızı veya sekme değiştirmenizi engellemez.
- **Dosya işlemlerinde de hızlıdır.** Kopyalama işlemleri aynı anda birden fazla dosya üzerinde çalışır ve bir klasör içinde kaç dosya olursa olsun tek adımda Geri Dönüşüm Kutusuna gider.
- **Her şeyi anında bulur.** Arke yerel sürücülerinizin dosya adı dizinini tutar; açtığınız anda kullanıma hazırdır.
- **Birçok klasörle aynı anda çalışmak için tasarlandı.** Dikey kenar çubuğunda sekmeler, çalışma alanları ve senkronize gezinebilen veya içeriklerini karşılaştırabilen iki bölme.
- **Sisteminiz için güvenlidir.** Siz istemediğiniz sürece Windows'ta hiçbir şey değişmez ([nelerin değişebileceği ve nasıl geri alınacağı](docs/system-changes.md)). Diğer programların kabuk uzantıları ayrı bir süreçte çalışır, böylece hatalı bir uzantı Arke'yi çökertebilir.

Arke işinize yarıyorsa, GitHub'da bir ⭐ bırakmak başkalarının da onu bulmasına yardımcı olur.

## Özellikler

<table>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/layout-editor-dark.webp"><img src=".github/assets/layout-editor.webp" alt="Sil düğmesini araç çubuğundan düzenleyici çöp kutusuna sürükleme"></picture><br><b>Düzenleyici (Layout editor)</b><br>Araç çubuğu düğmelerini ve kenar çubuğu bölümlerini doğrudan pencere üzerinde sürükleyin ve kullanmadıklarınızı gizleyin.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/photos-dark.webp"><img src=".github/assets/photos.webp" alt="Fotoğraflar görünümünde kaydırma, yanında aylar ve yıllar"></picture><br><b>Fotoğraflar görünümü</b><br>Görseller kendi en-boy oranlarında, kırpılmadan ve yanında aylar ve yıllarla birlikte.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/split-view-dark.webp"><img src=".github/assets/split-view.webp" alt="İki bölmeye ayrılmış sekme, solda ayrıntılar ve sağda simgeler"></picture><br><b>Bölünmüş görünüm</b><br>Tek bir sekmede senkronize gezinebilen veya içeriklerini karşılaştırabilen iki bölme.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/quick-look-dark.webp"><img src=".github/assets/quick-look.webp" alt="Bir Markdown dosyasını gösteren Hızlı Bakış"></picture><br><b>Hızlı Bakış (Quick Look)</b><br>Boşluk tuşuyla görselleri, kamera RAW dosyalarını, PDF, Office, Markdown, kod, arşiv, video ve ses dosyalarını önizleyin.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/context-menu-dark.webp"><img src=".github/assets/context-menu.webp" alt="Arke'nin bağlam menüsü"></picture><br><b>Hızlı bağlam menüsü</b><br>Arke'nin kendi menüsü; tam Windows menüsü ise tek tık uzağınızda.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/themes-dark.webp"><img src=".github/assets/themes.webp" alt="Açık ve koyu tema ve vurgu rengi ayarları"></picture><br><b>Kendi renkleriniz</b><br>Açık, koyu ve koyu gri temalar, vurgu renkleri ve arka plan tonu veya görseli.</td>
  </tr>
</table>

- **Arama**: Bir klasörde veya tüm bilgisayarda siz yazdıkça arama; tür, boyut, tarih ve dosya içeriği filtreleri ([arama sözdizimi](docs/search.md)).
- **Görünümler**: Ayrıntılar, Liste, Simgeler, Sütunlar ve Fotoğraflar. Her klasör kendi görünümünü, sıralamasını, gruplamasını ve sütunlarını hatırlar.
- **Dosyalar**: Tek tek duraklatılabilen işlemler, geri alma ve yineleme, toplu yeniden adlandırma ve dosya toplamak için bir raf (shelf).
- **Konumlar**: Çevrimdışı olduğunda hızlıca hata veren ve çok sayıda küçük dosyayı aynı anda alabilen ağ paylaşımları, OneDrive durumu, telefonlar, SFTP, WebDAV ve FTP (deneysel) ve zip, 7z, tar, RAR arşivleri.
- **Windows**: İsteğe bağlı olarak Dosya Gezgini yerine klasörleri açar; betikler ve başlatıcılar onunla iletişim kurabilir ([entegrasyon](docs/integration.md)).
- **Klavye ve ekran okuyucular**: Her şeye klavyeden ulaşılabilir, her kısayol değiştirilebilir ([klavye kılavuzu](docs/keyboard.md)) ve ekran okuyucularla çalışır (NVDA ile test edilmiştir).

[Tüm özellikler](docs/features.md) · [Sorular ve bilinen sınırlamalar](docs/faq.md) · [Tüm belgeler](docs/README.md) · [Değişiklik günlüğü](CHANGELOG.md)

## Performans

<p align="center"><img src=".github/assets/responsive.gif" alt="100.000 dosyalık bir klasörde Arke: listelerken kaydırma, sıralamayı ters çevirme ve arama açma, ardından gezinme sürerken çevrimdışı bir sunucuyu bildirme (gerçek zamanlı)"></p>

Aynı bilgisayarda ve aynı dosyalarda yan yana, her biri tuşa basıldığı andan itibaren ölçülmüştür (sayaçlar gerçek saniyeleri gösterir):

<p align="center"><img src=".github/assets/copy-compare.gif" alt="20.011 dosyalık (154 MB) bir klasörü başka bir klasöre kopyalama: Arke 22,2 sn, Dosya Gezgini 208,1 sn (8× hız)"><br><sub>20.011 dosyanın (154 MB) başka bir klasöre kopyalanması · 8× hız</sub></p>

<p align="center"><img src=".github/assets/delete-compare.gif" alt="20.011 dosyalık bir klasörü Geri Dönüşüm Kutusuna gönderme: Arke 0,2 sn, Dosya Gezgini 22,0 sn (2× hız)"><br><sub>Aynı klasörün Geri Dönüşüm Kutusuna gönderilmesi · 2× hız</sub></p>

<p align="center"><img src=".github/assets/search-compare.gif" alt="Windows Arama'nın dizine eklediği klasörler dışında tüm C: sürücüsünde mintty.exe arama: Arke 3,4 sn'de buluyor, Dosya Gezgini 90 sn sonra sonuç vermiyor (6× hız)"><br><sub>C: üzerinde herhangi bir dosyanın bulunması · 6× hız</sub></p>

| | Arke 0.14 | Karşılaştırma için |
| --- | --- | --- |
| 20.011 dosyayı (154 MB) başka bir klasöre kopyalama | 22,2 sn | Dosya Gezgini: 208,1 sn |
| 20.011 dosyalık klasörü Geri Dönüşüm Kutusuna gönderme | 0,2 sn | Dosya Gezgini: 22,0 sn |
| 20.011 dosyalık klasörü kalıcı olarak silme (Shift+Delete) | 9,1 sn | Dosya Gezgini: 35,3 sn |
| 20.000 dosyayı aynı sürücüde başka klasöre taşıma | 33,6 sn | Dosya Gezgini: 82,1 sn |
| Bir ZIP arşivinden 10.019 dosyayı çıkarma | 7,7 sn | Dosya Gezgini: 120,2 sn |
| 2.050 küçük dosyayı bir ağ paylaşımına kopyalama‡ | 21,8 sn | Dosya Gezgini: 85,5 sn |
| 1 GB metin günlüğünü bir ağ paylaşımına kopyalama‡ | 15,8 sn | Dosya Gezgini: 46,0 sn |
| C: üzerinde herhangi bir dosyayı bulma\* | 3,4 sn | Dosya Gezgini: 90 sn sonra sonuç yok |
| 1.000.000 dosyalık bir klasörü açma† | 2,5 sn, 319 MB | File Pilot 0.8.5: 3,1 sn, 667 MB · Dosya Gezgini: 5,7 sn |
| Bir ReFS sürücüsünü (1,3 milyon öğe) sıfırdan dizinleme | 10,2 sn | Everything 1.4.1: 118 sn |

Tüm testler, her programı yavaşlatan şirket yönetimli antivirüs bulunan tek bir bilgisayarda yapılmıştır. Yalnızca Microsoft Defender ile aradaki fark daha küçüktür: [başka bir bilgisayardan sonuçlar](docs/benchmarks.md#with-microsoft-defender-alone).<br>
\* Windows Arama'nın dizine eklediği klasörlerin dışında; bu klasörlerin içinde Dosya Gezgini çok daha hızlıdır.<br>
† Antivirüs kontrolü sırasında Arke'nin penceresinin açılması her başlangıçta 2 ila 4 saniye sürdü. Pencerenin açılmasından tam listeye kadar: Arke 0,3 sn, File Pilot 2,7 sn, Dosya Gezgini 5,3 sn.<br>
‡ Wi-Fi üzerinden bir dizüstü bilgisayardaki Windows paylaşımı (yaklaşık 20 MB/s). Arke birden fazla dosyayı aynı anda kopyalar ve SMB sıkıştırması ister.<br>
[Bu ölçümler nasıl yapıldı](docs/benchmarks.md)

## Kurulum

İki indirme seçeneği de aynı özelliklere ve güncellemelere sahip aynı Arke'dir:

- **Kurulum dosyası (Installer)**: Arke'yi Başlat menüsüne ve Ayarlar › Uygulamalar bölümüne ekler; yönetici onayı olmadan yalnızca hesabınız için veya tüm kullanıcılar için kurulabilir.
- **Taşınabilir (Portable)**: Herhangi bir klasörden çalışan tek bir `.exe` dosyasıdır. Ayarlar › Hakkında ve güncellemeler › **Arke'yi bu bilgisayardan kaldır** seçeneği ile kaldırılabilir.

Ardından güncel tutan [Scoop](https://scoop.sh) ile kurulum:

```bash
scoop bucket add arke https://github.com/Koimsurai/scoop-bucket
scoop install arke/arke
```

Arke yaklaşık saatte bir GitHub'da yeni sürüm olup olmadığını kontrol eder ve yalnızca kendi anahtarıyla imzalanmış dosyaları yükler. Çalıştırılabilir dosyalar Windows için kod imzalı değildir, bu nedenle SmartScreen ilk açılışta onay isteyebilir.

### Linux önizleme

Arke, şimdilik sürüm adaylarıyla birlikte önizleme olarak Linux'ta da çalışır: X11 ve Wayland, x86_64 ve ARM64. Bu komut root izni olmadan ana dizininize kurar:

```bash
curl -fsSL https://github.com/Koimsurai/Arke/releases/latest/download/install.sh | sh
```

[Paketler, dağıtımlar ve şu ana kadar çalışan özellikler](https://github.com/Koimsurai/Arke/issues/65)

## SSS

<details>
<summary><b>Sadece evde veya işte kullanırsam AGPL lisansı beni etkiler mi?</b></summary>

Hayır. Lisans yalnızca değiştirilmiş bir Arke dağıttığınızda (veya bir ağ üzerinden sunduğunuzda) yükümlülük getirir; şirket içi dahil olmak üzere kullanım herhangi bir yükümlülük doğurmaz.

</details>

<details>
<summary><b>Sistemimde neleri değiştirir ve nasıl kaldırırım?</b></summary>

Siz istemediğiniz sürece hiçbir şeyi. Kurulum dosyası, isteğe bağlı arama hizmeti ve isteğe bağlı "Klasörleri Arke'de aç" ayarı kayıt defterine yazar ve bunları kaldırdığınızda veya kapattığınızda her biri geri alınır.
[Arke'nin sisteminizde değiştirdikleri](docs/system-changes.md) her anahtarı ve dosyayı listeler. Ayarlar › Hakkında ve güncellemeler › **Arke'yi bu bilgisayardan kaldır** hepsini siler.

</details>

<details>
<summary><b>SmartScreen veya antivirüsüm neden uyarı veriyor?</b></summary>

Çalıştırılabilir dosyalar kod imzalı değildir ve yeni, imzasız bir `.exe` dosyasının SmartScreen'de henüz itibarı yoktur. Her sürüm SHA-256 sağlama toplamları ve VirusTotal taraması ile gelir.

</details>

<details>
<summary><b>Linux veya macOS sürümü olacak mı?</b></summary>

Linux [önizleme](#linux-önizleme) aşamasındadır. macOS daha sonra gelecek: ilk araştırmalar Arke'nin orada çalışabileceğini gösteriyor ancak henüz bir tarih yok ([güncel durum](https://github.com/Koimsurai/Arke/discussions/1314)).

</details>

## Arke'nin yapmayacağı şeyler

Bunlar sıkça gündeme gelir ve karara bağlanmıştır; [nedenleri ve yerine ne kullanılacağı](docs/what-arke-wont-do.md).

- **Arke içinde çalışan eklentiler.** Diğer programlar onunla [entegrasyon API'si](docs/integration.md) üzerinden çalışır.
- **Varsayılan olarak diğer programlara kod enjekte etmek.**
- **Kendi kendine yönetici olarak çalışmak.** Yalnızca gerektiren işlem izin ister.
- **Tek bir programa özel destek.**
- **Arke'nin yerine Windows'un kendi bağlam menüsü.** Diğer programların öğeleri Arke'nin menüsünde de bulunur.
- **İstemediğiniz ağ erişimi** veya telemetri.
- **Arke içinde bir web tarayıcısı.**
- **Her tercih için ayrı bir ayar** veya **Arke'yi yavaşlatan herhangi bir şey.**
- **1.0 sürümü civarına kadar pull request kabulü.**

## Geri bildirim

**Ayarlar › Hakkında ve güncellemeler › Sorun bildir** seçeneği; sürümlerinizi, ana ayarları ve son günlük satırlarını (hesap, bilgisayar, sunucu ve dosya adlarınız çıkarılmış olarak) içeren bir sorun kaydı doldurur. Gönderilmeden önce tam metni görürsünüz. Arke açılmıyorsa günlük dosyası `%LOCALAPPDATA%\Arke\arke.log` (Linux'ta `~/.local/state/arke/arke.log`) konumundadır. Fikirler ve metin düzeltmeleri için de [issue](https://github.com/Koimsurai/Arke/issues) açabilirsiniz.

## Arke'yi desteklemek

Arke ücretsiz ve açık kaynaklıdır, ücretli bir sürümü yoktur ve her özellik herkes içindir. Teşekkür etmek isterseniz [Ko-fi](https://ko-fi.com/koimsurai) veya [爱发电 (Afdian)](https://afdian.com/a/koimsurai) üzerinden destek olabilirsiniz.

## Kaynak koddan derleme

Windows 10 veya 11, MSVC derleme araçları ve rustup gereklidir.

```bash
cargo arke                     # çalıştır
cargo nextest run --workspace  # testler
```

[CONTRIBUTING.md](CONTRIBUTING.md) kuralları ve sürüm sürecini, [docs/architecture.md](docs/architecture.md) ise kod yapısını açıklar.

## Lisans

[AGPL-3.0](LICENSE). Üçüncü taraf bildirimleri [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) dosyasında, bağımlılıkların lisans metinleri ise [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) dosyasındadır.

Telif hakkı © 2026 Koimsurai ([NOTICE](NOTICE))
