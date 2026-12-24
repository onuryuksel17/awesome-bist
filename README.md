[English](README.en.md)

# awesome-bist

[![links](https://github.com/onuryuksel17/awesome-bist/actions/workflows/links.yml/badge.svg)](https://github.com/onuryuksel17/awesome-bist/actions/workflows/links.yml)

Borsa İstanbul ve Türkiye finans verisiyle çalışanlar için derlenmiş, açık kaynak öncelikli bir kaynak listesi: resmi veri kaynakları, Python kütüphaneleri, araçlar ve araştırmalar.

*A curated list of data sources, open-source libraries and research for Borsa Istanbul (BIST) and Turkish financial data. Contributions in Turkish or English are welcome.*

Bir kaynak eksik mi? [Ekleyin](#katkı--contributing): tek satırlık bir PR yeterli.

## İçindekiler

- [Resmi veri kaynakları](#resmi-veri-kaynakları)
- [Python kütüphaneleri](#python-kütüphaneleri)
- [Yapay zekâ ve MCP araçları](#yapay-zekâ-ve-mcp-araçları)
- [Muhasebe ve raporlama standartları](#muhasebe-ve-raporlama-standartları)
- [Araştırma ve replikasyon](#araştırma-ve-replikasyon)

## Resmi veri kaynakları

- [Borsa İstanbul](https://www.borsaistanbul.com) - Günlük bültenler, endeksler, işlem ve piyasa verileri.
- [Hazine ve Maliye Bakanlığı](https://www.hmb.gov.tr) - Kamu maliyesi ve borç istatistikleri.
- [KAP - Kamuyu Aydınlatma Platformu](https://www.kap.org.tr) - Şirket bildirimleri, finansal tablolar, faaliyet raporları.
- [KGK - Kamu Gözetimi Kurumu](https://www.kgk.gov.tr) - TMS/TFRS standartları ve uygulama duyuruları.
- [SPK - Sermaye Piyasası Kurulu](https://www.spk.gov.tr) - Mevzuat, bültenler, izahnameler, sermaye piyasası istatistikleri.
- [TCMB EVDS](https://evds2.tcmb.gov.tr) - Merkez Bankası'nın elektronik veri dağıtım sistemi: faiz, kur, enflasyon, para ve ödemeler dengesi serileri.
- [TEFAS](https://www.tefas.gov.tr) - Yatırım ve emeklilik fonlarının günlük fiyat ve portföy verileri.
- [TÜİK Veri Portalı](https://data.tuik.gov.tr) - TÜFE, ÜFE, büyüme, istihdam ve diğer resmi istatistikler.

## Python kütüphaneleri

- [bistpanel](https://github.com/onuryuksel17/bistpanel) - Borsa İstanbul bültenleri ve KAP mali tablolarından, kottan çıkan şirketleri de içeren (survivorship-bias-free) şirket paneli.
- [borsapy](https://github.com/saidsurucu/borsapy) - yfinance benzeri API ile BIST hisseleri, döviz, kripto, fonlar ve enflasyon verisi.
- [evds](https://github.com/fatihmete/evds) - TCMB EVDS verilerine Python'dan erişim.
- [evdspy](https://github.com/SermetPekin/evdspy-repo) - EVDS için hafif bir Python SDK'sı ve Streamlit arayüzü.
- [isyatirimhisse](https://github.com/urazakgul/isyatirimhisse) - İş Yatırım web sitesinden hisse verisi çeker.
- [pykap](https://github.com/cemsinano/pykap) - KAP verileri için Python sarmalayıcısı.
- [tefas-crawler](https://github.com/burakyilmaz321/tefas-crawler) - TEFAS'taki kamuya açık fon verilerini çeker.
- [tms29](https://github.com/onuryuksel17/tms29) - TL serilerini TÜFE ile TMS 29 (IAS 29) mantığına göre hedef dönemin alım gücüne çeker.
- [yfinance](https://github.com/ranaroussi/yfinance) - Yahoo Finance verisi; BIST hisseleri `.IS` ekiyle çekilir (ör. `THYAO.IS`).

## Yapay zekâ ve MCP araçları

- [borsa-mcp](https://github.com/saidsurucu/borsa-mcp) - Borsa İstanbul, ABD borsaları ve fon verisi için MCP sunucusu.

## Muhasebe ve raporlama standartları

- [KGK TMS/TFRS](https://www.kgk.gov.tr) - Türkiye Muhasebe/Finansal Raporlama Standartlarının resmi metinleri.
- [tms29](https://github.com/onuryuksel17/tms29) - Yüksek enflasyon muhasebesi (TMS 29) düzeltmesinin açık kaynak Python uygulaması.

## Araştırma ve replikasyon

- [bist-temettu-testi](https://github.com/onuryuksel17/bist-temettu-testi) - 2014 ve 2018 krizlerinde kurulan temettü portföylerinin point-in-time backtest'i: temettüler ana paranın ne kadarını reel olarak geri getirdi?
- [qmj-bist](https://github.com/onuryuksel17/qmj-bist) - *Quality Minus Junk* (Asness, Frazzini & Pedersen, 2019) faktörünün Borsa İstanbul replikasyonu: kod ve toplu sonuçlar.

## Katkı / Contributing

Eklemek istediğiniz bir kaynak mı var? Harika! Kurallar kısa:

1. **Her PR'da tek kaynak.** Satır biçimi: `- [Ad](bağlantı) - Kısa açıklama.`
2. **Bölüm içinde alfabetik sıra.** Uygun bölüm yoksa PR'da yeni bölüm önerin.
3. **Çalışan ve güncel kaynaklar.** Kod depoları son 12 ayda güncellenmiş olmalı.
4. **Açık kaynak ve ücretsiz öncelikli.** Ücretli bir kaynak ekliyorsanız açıklamaya `(ücretli)` yazın.
5. **Reklam yok.** Kişisel bloglar ve kurs satış sayfaları yerine kalıcı, kaynak niteliğinde içerikler.
6. **Her iki dosyayı da güncelleyin.** Yeni kaynak eklerken aynı bağlantıyı `README.md` ve `README.en.md` dosyalarına ekleyin.

Bağlantılar her PR'da ve haftalık olarak otomatik kontrol edilir.

Kod katkısı yapmak isterseniz [bistpanel](https://github.com/onuryuksel17/bistpanel)'deki [başlangıç görevlerine](https://github.com/onuryuksel17/bistpanel/labels/good%20first%20issue) bakın.

*One resource per PR, alphabetical within a section, working and maintained links, mark paid resources with `(ücretli)`.*

## Lisans

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): Bu liste kamu malıdır.
