<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../branding/xtrim-dark.png">
    <img src="../../branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center" dir="ltr"><a href="../../README.md">English</a> · <a href="../../docs/lang/zh-Hans.md">简体中文</a> · <a href="../../docs/lang/zh-Hant.md">繁體中文</a> · <a href="../../docs/lang/ja.md">日本語</a> · <a href="../../docs/lang/ko.md">한국어</a> · <a href="../../docs/lang/ru.md">Русский</a> · <strong>Türkçe</strong> · <a href="../../docs/lang/vi.md">Tiếng Việt</a> · <a href="../../docs/lang/ar.md">العربية</a> · <a href="../../docs/lang/fa.md">فارسی</a></p>

Mac’inizde proxy ile VPN arasında geçiş yapın, trafiği anlık izleyin ve ağın nerede yavaşladığını bulun.

Apple çipli Mac · macOS 14 veya üzeri

<a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>Mac için indir (DMG)</strong></a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">Sürüm notları ve sağlama toplamları</a> · <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">Sorun bildir</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../docs/images/hud-dark.png">
  <img src="../../docs/images/hud-light.png" alt="Son 30 saniyedeki gönderme ve alma hızları, el sıkışmalar ve bağlantının yeniden kurulması">
</picture>

<p align="center"><a href="../../docs/images/hud-motion.mp4">10 saniyelik tanıtımı izle</a> · Örnek veriler kullanılmıştır</p>

## Başlarken

> **Kurulumdan önce** — Bu sürüm Apple Developer ID ile imzalanmamış ve Apple tarafından noter onayı almamıştır. Yerel denetim arayüzü çağrı yapanın kimliğini doğrulamaz. Mac’teki diğer kullanıcılar veya işlemler bağlantıyı yönetebilir. Yalnızca güvendiğiniz kişisel Mac’inizde kullanın.

**Pro v63’de bağımsız AXIS profilleri ve Mesh için [Mac’e yönelik Xtrim v65 komut satırı aracını](https://github.com/Zichao-xu/Xtrim/releases/download/v65/xtrim-darwin-arm64.zip) ayrıca kurun.** Güncellemeden önce eski bağlantıyı kesip Pro’dan çıkın. [Sağlama toplamını](https://github.com/Zichao-xu/Xtrim/releases/download/v65/SHA256SUMS) doğrulayın, arşivi açın ve dosyaları çıkardığınız klasörde `sudo ./xtrim install` komutunu çalıştırın. Yalnızca mihomo kullanıyorsanız bu adımı atlayın.

1. DMG dosyasını açıp **Xtrim.app** dosyasını Uygulamalar klasörüne sürükleyin. İlk açılışta arka plan hizmetinin kurulmasına izin verin.
2. Aşağıdan bir bağlantı yöntemi seçin. Kendi proxy yapılandırmanıza veya AXIS ağınıza ihtiyacınız var.
3. VPN bölümünde bağlanıp hedef siteye veya cihaza erişmeyi deneyin. Çalıştığını doğruladıktan sonra isterseniz otomatik bağlantıyı açın.

| Mevcut kurulum | Bağlanma yöntemi |
| --- | --- |
| Yönlendiricide mihomo, OpenClash veya Nikki | Panel → Ayarlar → Yönlendirici bölümünde ayarları SSH ile eşitleyin. VPN bölümünde mihomo’yu seçin. |
| Eşleştirilmiş AXIS tüneli | Profiller bölümünde `.conf` dosyasını içe aktarın. VPN bölümünde AXIS’i seçin. Kullanıcı alanı modunda çekirdek uzantısı gerekmez. |
| AXIS örgü ağı (deneysel) | [Aynı v65 sürümünün çekirdek uzantısını](https://github.com/Zichao-xu/Xtrim/releases/download/v65/axis-kext-darwin-arm64.zip) kurmak için Mac’in güvenlik düzeyini düşürmeniz gerekir. Önce paketteki yönergeleri okuyun. VPN → AXIS bölümünde cihazlara erişin veya izin verilen bir cihazı internet çıkışı olarak seçin. |

AXIS ve mihomo aynı anda çalışamaz. AXIS ağ çıkışı IPv4 trafiğini ve sistem DNS sorgularını yönlendirir. IPv6 yerel bağlantınızı kullanmaya devam eder.

<details open>
<summary>v60’ın yerleşik Mesh ağından Pro v63’e geçiş</summary>

Ayrı kurduğunuz Xtrim ile ağa zaten katıldıysanız üyeliğinizi koruyabilirsiniz. Yalnızca Pro v60’ın yerleşik Mesh ağını kullandıysanız yöneticiden yeni bir davet isteyin ve Xtrim ile yeniden katılın. Eski ağın yöneticisiyseniz Xtrim’de ağı yeniden oluşturun ve cihazları davet edin.

Bir ağ oluşturduğunuzda veya ağa katıldığınızda Xtrim otomatik olarak bağlanır. Pro ile bağlanmadan önce Xtrim’de normal bağlantıyı kesin veya `sudo /Library/Xtrim/xtrim down` komutunu çalıştırın. Pro devraldıktan sonra siz tekrar başlatana kadar normal bağlantı, Mac yeniden başlatıldığında da kapalı kalır.

</details>

## Özellikler

| Araç | İşlev |
| --- | --- |
| Bağlantı sahnesi | Son 30 saniyedeki trafiği, el sıkışmaları ve yeniden bağlantıları inceleyin. Bir ölçümü sabitlemek için grafiğe tıklayın. |
| Panel | Proxy düğümlerini değiştirin, ilke gruplarını, abonelikleri ve alan adı kurallarını inceleyin. |
| Hız testi | Mac, yönlendirici veya SSH sunucusundan test başlatın. İki cihaz arasındaki veri aktarım hızını iperf3 ile karşılaştırın. |
| Koruma | Güvenilir ağlarda bağlantı kapalı kalır. Diğer ağlarda ayarlarınıza göre otomatik bağlantı kurulur. |
| Purity | Çıkışı değiştirirken fiziksel ağ arabirimlerini korur. Doğrudan erişim istisnası yalnızca proxy’nin çalıştığı doğrulanan güvenilir ağ geçitleri için geçerlidir. |
| Dosya aktarımı | LocalSend uyumlu cihazlarla dosya alışverişi yapın. Gelen dosyalar için onayınız gerekir. |

## Sık sorulan sorular

<details>
<summary>Uygulamadan çıkınca bağlantı neden sürüyor?</summary>

Arka plan hizmeti bağımsız çalışır. Bağlantıyı kesmek ve korumayı kapatmak için çıkmadan önce Durdur’a tıklayın. Bağlantı durumunu Xtrim Pro’da görebilirsiniz.

</details>

<details>
<summary>Nasıl güncellerim veya kaldırırım?</summary>

- **Güncelleme** — Durdur’a tıklayıp çıkın. Uygulamalar klasöründeki Xtrim.app dosyasını yeni sürümle değiştirin. Yeniden açıp arka plan hizmetini güncellemek için yönergeleri izleyin.
- **Kaldırma** — Bağlantıyı kesin, Ayarlar → Arka Plan Hizmeti → Kaldır’ı seçin ve uygulamayı silin. Ayarlarınız ve aldığınız dosyalar kalır.

</details>

<details>
<summary>Mac’imden hangi veriler dışarı gönderilir?</summary>

Ayarlar Mac’te saklanır. Xtrim belirttiğiniz sunuculara ve denetleyicilere bağlanır. Proxy özeti varsayılan olarak genel IP adresinizi ve bağlantıyı harici hizmetlerle denetler. Otomatik denetimi kapatabilirsiniz. Cihazlar yerel ağda aranır. Ayarlardan dosya alımını kapatabilirsiniz.

Sorun bildirirken uygulama ve macOS sürümlerini, sorunu tekrarlama adımlarını ekleyin. Günlüklerden özel anahtarları, denetleyici kimlik bilgilerini ve kişisel adresleri çıkarın. Yapılandırmanın tamamını paylaşmayın.

</details>

## Bağlantılar

[Önceki sürümler](../../docs/releases/README.md) · [Eski ve yeni sorun numaraları](../../docs/issues.md) · [Üçüncü taraf lisansları ve kaynak kodları](../../components/README.md) · [Diğer platformlar için Xtrim](https://github.com/Zichao-xu/Xtrim)

Xtrim Pro kapalı kaynaklı bir uygulamadır. Bu depodan uygulamayı indirebilir, sorun bildirebilir ve açık kaynaklı bileşenlerin koduna erişebilirsiniz.
