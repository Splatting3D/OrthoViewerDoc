[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: Ortofoto, DOM, Ortomozaik ve Raster Haritalar için Tarayıcı GeoTIFF Görüntüleyici

**OrthoViewer**, büyük jeo-uzamsal raster görüntüleri tarayıcıda açmak, incelemek, işaretlemek, ölçmek ve sunmak için tasarlanmış yerel öncelikli bir GeoTIFF görüntüleyicidir. Ağır bir masaüstü GIS uygulaması başlatmadan hızlı inceleme yapmanızı sağlar.

Platform: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Drone haritalama çıktıları, UAV ortomozaikleri, hava görüntüleri, uydu sahneleri, tiled GeoTIFF, BigTIFF veya yerel ortofoto arşivleriyle çalışıyorsanız OrthoViewer dosyayı makinenizde tutarak doğrudan tarayıcıda görüntülemenize yardımcı olur.

## Tanıtım Videosu

Bu kısa video OrthoViewer iş akışını gösterir: büyük raster dosyayı açma, haritada gezinme, açıklama ekleme ve görüntüyü inceleme ya da paylaşım için kullanılabilir hale getirme.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Video bağlantısı: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Neden OrthoViewer

Birçok GIS aracı güçlüdür, ancak hızlı bir raster incelemesi için gereğinden ağır olabilir. OrthoViewer şu işleri kolaylaştırır:

- Büyük GeoTIFF veya BigTIFF dosyalarını hızlı açmak.
- DOM veya ortomozaik görüntülerde hizalama, eksik alan, bulanıklık ve kapsama kontrolü yapmak.
- Nokta, çizgi ve poligon açıklamaları ekleyip mesafe veya alan ölçmek.
- Açıklama sonuçlarını GeoJSON vektör dosyası olarak dışa aktarmak.
- Ekip veya müşteri için kısa bir harita turu ya da tarayıcıda oluşturulan video üretmek.

OrthoViewer bir online GeoTIFF viewer, orthophoto viewer, DOM annotation and measurement tool, raster map viewer ve hafif Web GIS çalışma alanıdır.

## Temel Özellikler

**Yerel öncelikli dosya işleme.** Tarayıcıdan yerel `.tif` veya `.tiff` dosyasını açarsınız. İş akışı, önce sunucuya yükleme gerektirmez.

**Büyük raster gezintisi.** Tile render, Worker tarafı GeoTIFF işleme, cache warming ve MapLibre pan/zoom ile büyük görüntüler harita gibi gezilebilir.

**Görüntülemeden çıktıya.** DOM üzerinde nokta, çizgi ve poligon açıklama ölçümü, GeoJSON vektör dışa aktarımı, rehberli harita turları ve yerel video dışa aktarımı desteklenir.

## Ana İşlevler

### Büyük GeoTIFF ve ortofoto dosyalarını tarayıcıda açma

GeoTIFF dosyasını sürükleyip bırakın veya ana sayfadan yerel dosya seçin. OrthoViewer TIFF indeksini okur, kaynak seviye bilgilerini algılar ve rasterı harita çalışma alanına yerleştirir.

### Akıcı tiled raster gezintisi

Dosya açıldığında OrthoViewer onu etkileşimli raster harita olarak gösterir. Özel `geotiff://` tile protokolü, MapLibre render, görünen ekran öncelikli yükleme, arka plan cache warming ve tarayıcıda üretilen WebP tile kullanır.

### DOM üzerinde nokta, çizgi ve poligon açıklama ölçümü

DOM, jeo-uzamsal üretimde genellikle **Digital Orthophoto Map** anlamına gelir. OrthoViewer DOM, ortofoto veya ortomozaik üzerinde doğrudan vektör geometri çizmenizi sağlar.

- **Nokta açıklamaları**: hata, kontrol noktası, saha notu, inceleme hedefi.
- **Çizgi açıklamaları**: yol, sınır, kesit, hat, erişim rotası, mesafe ölçümü.
- **Poligon açıklamaları**: parsel, çalışma alanı, çatı bölgesi, tarla, alan ölçümü.

İş akışı hızlıdır: araç seçilir, DOM rasterı üzerinde tıklanır, etiket girilir ve çizime devam edilir. Açıklamalar gösterilebilir, gizlenebilir, ölçülebilir, silinebilir, düzenlenebilir ve dışa aktarılabilir.

### Vektör dosyası dışa aktarımı

Nokta, çizgi ve poligon sonuçları GeoJSON vektör dosyası olarak dışa aktarılabilir. Bu dosya GIS yazılımlarında, raporlarda, otomasyon akışlarında veya issue takip süreçlerinde kullanılabilir. Doğru konumlandırma için GeoTIFF içinde gerekli model dönüşümü ve koordinat referans bilgisi bulunmalıdır.

### Harita turu ve video dışa aktarımı

Harita turu düzenleyicisi, geçerli harita görünümünü keyframe olarak kaydetmenizi sağlar. Durakları adlandırabilir, süreleri ayarlayabilir, açıklama metni ve nokta/çizgi/poligon çağrıları ekleyebilir, 16:9 ya da 9:16 yön seçebilir, intro/outro markasını ayarlayabilir ve Tour JSON içe/dışa aktarabilirsiniz.

Tarayıcı seçilen kodlama ayarlarını desteklediğinde OrthoViewer tur karelerini yerel olarak render edip video dışa aktarabilir. Müşteri güncellemeleri, drone haritalama raporları, saha inceleme anlatımları ve sunum klipleri için uygundur.

## Tipik İş Akışları

1. **Hızlı GeoTIFF inceleme**: tiled GeoTIFF veya BigTIFF açın, pan/zoom yapın, gerekirse annotation veya tour panelini açın.
2. **DOM / ortomozaik QA**: dikiş, eksik alan, bulanıklık, sınır, çatı, tarla ve kapsama kontrolü yapın; nokta/çizgi/poligon ekleyip GeoJSON dışa aktarın.
3. **GeoJSON overlay karşılaştırması**: proje sınırlarını veya bilinen objeleri içe aktarın, rasterla karşılaştırın ve yeni açıklamaları dışa aktarın.
4. **Müşteri dostu tur videosu**: keyframe, açıklama ve geometri ekleyin, oynatmayı kontrol edin, destekleniyorsa video dışa aktarın.

## Desteklenen Raster Kavramları

OrthoViewer yerel tiled GeoTIFF iş akışları için tasarlanmıştır: Classic TIFF ve BigTIFF indeksleme, IFD/subIFD seviye algılama, tiled TIFF block erişimi, mevcut pyramid seviyelerini seçme, Worker tarafı parse/decode, tarayıcı cache yönetimi ve tarayıcının desteklediği TIFF sıkıştırma türleri.

Önemli not: OrthoViewer şu anda **tiled GeoTIFF** hedefler. Stripped TIFF desteklenmez; açmadan önce tiled GeoTIFF'e dönüştürülmelidir.

## Dokümantasyon, Geri Bildirim ve İstekler

Bu depo OrthoViewer platformu için dokümantasyon, ürün geri bildirimi ve gereksinim toplama alanıdır. Sorun, iyileştirme isteği, belirli GeoTIFF veya DOM üretim senaryosu, annotation measurement, GeoJSON ya da video tour önerileri için issue açabilirsiniz.

Public repository: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Yararlı issue raporları tarayıcı ve işletim sistemi, raster türü, tamamlamak istediğiniz iş akışı, paylaşılabilir ekran görüntüsü veya örnek dosya ve beklenen annotation measurement, vector export, tour editing veya video export davranışını içerir.

## Deneyin

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Bir tiled GeoTIFF, BigTIFF, ortofoto veya ortomozaik dosyası getirip doğrudan tarayıcıda keşfedin.

## Anahtar kelimeler

GeoTIFF görüntüleyici, çevrimiçi GeoTIFF görüntüleyici, tarayıcı GeoTIFF görüntüleyici, TIF görüntüleyici, ortofoto görüntüleyici, ortomozaik görüntüleyici, DOM görüntüleyici, DOM açıklama, DOM ölçüm, jeo-uzamsal raster görüntüleyici, raster harita görüntüleyici, drone haritalama QA, UAV ortofoto inceleme, nokta açıklama, çizgi açıklama, poligon açıklama, mesafe ölçümü, alan ölçümü, GeoJSON vektör dışa aktarımı, Web GIS açıklama, rehberli harita turu, tarayıcı video dışa aktarımı, yerel öncelikli GIS.
