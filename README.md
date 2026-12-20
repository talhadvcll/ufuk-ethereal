# Ufuk — yaratıcı portfolyo taslağı

Türkçe, yatay anlatımlı bir konsept portfolyo. Gerçek bir işletme veya kişi adına hazırlanmış değildir; metinler ve örnek işler uyarlama için başlangıç noktasıdır.

![Ufuk masaüstü önizlemesi](screenshots/ufuk-desktop.png)

## Yerel önizleme

Ek yazılım veya paket gerekmez. Depo klasöründe bir terminal açıp çalıştırın:

```sh
python3 -m http.server 8000
```

Tarayıcıda <http://localhost:8000> adresini açın. Sunucuyu durdurmak için `Ctrl+C` tuşlarına basın. `index.html` doğrudan da açılabilir; yerel sunucu göreli yolları daha iyi sınar.

## Tasarım ve uyarlama

Bu çalışma, [HTML5 UP Ethereal](https://html5up.net/ethereal) şablonunun resmî indirmesiyle başlatıldı. İndirilmiş özgün arşiv `html5up-ethereal.zip` olarak kaynak geçmişinden alınmış ve kökte korunmuştur. Ethereal'in özgün `index.html` yapısı, yatay panel düzeni, stilleri ve gezinme davranışı uyarlamanın temelidir. Türkçe içerik, indigo/mercan/altın renk sistemi, erişilebilir gezinme ve özgün SVG illüstrasyonları eklendi; harici Google Fonts isteği kaldırıldı. Taslak, GitHub Pages dâhil göreli yollarla çalışacak şekilde düzenlenmiştir; burada yayın veya Pages kurulumu yapılmamıştır.

Gerçek kullanıma uyarlarken:

1. `index.html` içindeki örnek metinleri, bölüm adlarını ve çağrı bağlantılarını gerçek içerikle değiştirin.
2. `images/ufuk-*.svg` dosyalarını kendi kullanım hakkınız olan illüstrasyonlarla güncelleyin; `alt` açıklamalarını da yeni görsellere göre yazın.
3. Renk, tipografi ve mobil düzen için `assets/css/ufuk.css` dosyasını düzenleyin. Ethereal'in temel stilleri `assets/css/main.css` içindedir.
4. Gerçek iletişim adresi, hizmet kapsamı, marka tonu ve portfolyo içeriği henüz belirlenmedi. Bu taslakta sahte müşteri, başarı iddiası, kişisel bilgi, çalışan iletişim formu veya işlevsiz sosyal bağlantı yoktur.

## Atıf ve lisanslar

Ethereal, AJ / HTML5 UP tarafından hazırlanmıştır ve [Creative Commons Attribution 3.0 Unported (CC BY 3.0)](https://creativecommons.org/licenses/by/3.0/) lisansıyla sunulur. Bu sayfa şablonun Türkçe uyarlaması ve değiştirilmiş bir çalışmadır. Özgün şablonun telif ve lisans bildirimi `LICENSE.txt` içinde korunur; `index.html` altbilgisinde HTML5 UP'ye, Ethereal'e ve lisansa görünür atıf bulunur.

Arşivdeki diğer bileşenlerin kendi koşulları vardır: `README.txt` özgün şablonun kredi listesini içerir; jQuery dosyası lisans bağlantısını, `browser.js` ve `breakpoints.js` dosyaları MIT bildirimlerini taşır. Font Awesome CSS başlığı CSS için MIT, ikonlar için CC BY 4.0 ve yazı tipleri için SIL OFL 1.1 koşullarını belirtir. Bu üçüncü taraf bileşenlerin bildirimleri, şablonun CC BY lisansından ayrıdır; yeniden dağıtımda ilgili dosya başlıklarını ve özgün bildirimleri koruyun. Şablon arşivindeki demo fotoğrafları bu taslakta kullanılmadı; görseller bu proje için oluşturulmuş SVG'lerdir. Dekoratif `images/overlay.png` şablon varlığı olarak korunmuştur.
