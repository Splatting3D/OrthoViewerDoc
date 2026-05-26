[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: Ortofoto, Ortomozaik ve Raster Haritalar için Hızlı Tarayıcı GeoTIFF Görüntüleyici

**OrthoViewer**, büyük jeo-uzamsal raster görüntüleri açmak, incelemek, işaretlemek, ölçmek ve sunmak isteyenler için oluşturulmuş yerel öncelikli, tarayıcı tabanlı bir GeoTIFF görüntüleyicidir. Ağır bir masaüstü GIS paketi başlatmadan çalışabilirsiniz.

Platformu buradan açın: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Drone haritalama çıktıları, UAV ortomozaikleri, hava ölçüm görüntüleri, uydu sahneleri, tiled GeoTIFF dosyaları, BigTIFF rasterları veya yerel ortofoto arşivleriyle çalışıyorsanız OrthoViewer, dosyayı tarayıcıda doğrudan görüntülemenize, veriyi makinenizde tutmanıza ve incelemeden iletişime hızla geçmenize olanak tanır.

## Tanıtım Videosunu İzleyin

Aşağıdaki kısa video OrthoViewer iş akışını tanıtır: büyük bir raster açmak, haritada gezinmek, yararlı bağlam eklemek ve jeo-uzamsal bir görüntüyü incelemesi ve paylaşımı daha kolay hale getirmek.

[![OrthoViewer tanıtım videosunu izleyin](https://img.youtube.com/vi/GVZg_SMNAHM/maxresdefault.jpg)](https://www.youtube.com/watch?v=GVZg_SMNAHM)

Doğrudan video bağlantısı: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## OrthoViewer Neden Var

Birçok GIS iş akışı güçlüdür ama ağırdır. Bazen tam bir masaüstü GIS projesine, uzak bir tile sunucusuna veya uzun bir içe aktarma sürecine ihtiyacınız yoktur. Yalnızca şu sorulara yanıt vermek istersiniz:

- Bu büyük GeoTIFF veya BigTIFF dosyasını hızlıca açabilir miyim?
- Bu ortomozaik hizalı, eksiksiz ve görsel olarak temiz mi?
- Bir nokta işaretleyip, çizgi çekip, alan çevirip sonucu GeoJSON olarak dışa aktarabilir miyim?
- Müşteri, ekip arkadaşı veya paydaş için kısa bir rehberli harita turu veya tarayıcıda oluşturulan video yapabilir miyim?
- Tam bir GIS projesi kurmadan bu incelemeyi hafif tutabilir miyim?

OrthoViewer bu pratik görüntüleme ve inceleme döngüsüne odaklanır. Yerel dosyalar için hızlı bir çevrimiçi GeoTIFF görüntüleyici, büyük raster çıktıları için ortofoto görüntüleyici, hızlı QA için raster harita görüntüleyici ve açıklama ile sunum için hafif bir Web GIS çalışma alanıdır.

## Temel Ürün Vaadi

**Yerel öncelikli dosya işleme.** Tarayıcıdan yerel bir `.tif` veya `.tiff` dosyası açarsınız. Ürün, görüntülemeden önce yükleme gerektirmek yerine tarayıcı-yerel işleme etrafında kurulmuştur.

**Büyük raster gezintisi.** Görüntüleyici tiled rendering, Worker tarafı GeoTIFF işleme, cache warming ve MapLibre pan/zoom kullanarak devasa görüntülerin masaüstü tarzı bir harita hissiyle keşfedilmesini sağlar.

**Görüntülemeden sonraki eylem.** OrthoViewer, DOM görüntüleri üzerinde nokta, çizgi ve poligon açıklama, pratik ölçüm araçları, GeoJSON vektör dışa aktarımı, rehberli harita turları ve yerel video dışa aktarımını vurgular.

## Ana Özellikler

### Tarayıcıda Büyük GeoTIFF ve Ortofoto Dosyalarını Açma

Bir GeoTIFF dosyasını sürükleyip bırakın veya ana sayfadan yerel bir dosya seçin. OrthoViewer TIFF indeksini ayrıştırır, kaynak görüntü seviyelerini algılar ve rasterı harita tarzı bir çalışma alanına yerleştirir. İnceleme için tek dosya açabilir veya karşılaştırma moduna girmek için hizalı iki `.tif` / `.tiff` dosyası seçebilirsiniz.

### Akıcı Tiled Raster Gezintisi

Dosya açıldıktan sonra OrthoViewer onu etkileşimli bir raster harita olarak sunar. Tanıdık bir harita arayüzünde pan, zoom yapabilir ve görüntüyü inceleyebilirsiniz. Altyapıda OrthoViewer özel `geotiff://` tile protokolü, MapLibre render, görünür viewport tile önceliği, arka plan cache warming ve tarayıcıda oluşturulan WebP raster tile kullanır.

### Hizalı İki GeoTIFF Karşılaştırması

Dosyalar uyumlu CRS ve transform metadata içerdiğinde OrthoViewer iki yerel GeoTIFF dosyasını aynı anda görsel karşılaştırma için açabilir. Karşılaştırma modu senkronize harita kameraları, sol/sağ veya üst/alt yan yana düzenler ve yatay veya dikey yönde sürüklenebilir swipe karşılaştırmasını destekler.

Önce/sonra ölçümleri, tasarım-yapılmış kontrolleri, tekrarlanan drone uçuşları, mevsimsel görüntüler, inşaat ilerlemesi ve iki raster çıktısı arasında kalite incelemesi için kullanışlıdır. Swipe modunda tur keyframe'leri swipe konumunu da hatırlayabilir; böylece rehberli bir sunum oynatma sırasında aynı karşılaştırma durumunu gösterebilir.

### Metadata, Genel Bakış ve Görüntü Görünümünü İnceleme

Çalışma alanında dosya boyutu, TIFF formatı, depolama düzeni, görüntü boyutları, tile boyutu, sıkıştırma, GeoKeys, model transform alanları, kaynak seviyeleri, NoData ve varsa ilgili belge etiketleri için bir GeoTIFF metadata iletişim kutusu bulunur. Küçük bir genel bakış haritası, gezinirken tam raster kapsamını ve mevcut viewport'u gösterebilir.

Görsel inceleme için görüntü iyileştirme paneli kontrast, parlaklık, doygunluk ve keskinlik için ön ayarlar ve manuel kontroller sunar. Bu ayarlar tarayıcı tarafı görüntüleme yardımlarıdır; düşük kontrastlı ortofotolar, soluk saha görüntüleri veya yoğun raster ayrıntılarını orijinal dosyayı değiştirmeden incelemeye yardımcı olur.

### DOM Görüntüleri Üzerinde Nokta, Çizgi ve Poligon Alan Açıklama ve Ölçümü

OrthoViewer özel bir DOM açıklama ve ölçüm çalışma alanı içerir. DOM genellikle jeo-uzamsal üretim iş akışlarında **Digital Orthophoto Map** anlamına gelir: harita benzeri bir raster referans olarak kullanılabilen düzeltilmiş bir ortofoto veya ortomozaik.

- **Nokta açıklamaları** konumlar, kusurlar, kontrol noktaları, saha notları veya inceleme hedefleri için.
- **Çizgi açıklamaları** yollar, sınırlar, kesitler, hatlar, erişim rotaları ve mesafe kontrolleri için.
- **Poligon açıklamaları** parseller, çalışma bölgeleri, çatı bölümleri, tarla alanları, kazı/dolgu bölgeleri veya ilgi alanları için.

İş akışı saha incelemesi ve müşteriye yönelik QA için yeterince hızlıdır: nokta, çizgi veya poligon aracını seçin, DOM rasterı üzerinde tıklayın, sonucu etiketleyin ve çizmeye devam edin. Ölçümler gösterilebilir veya gizlenebilir; desteklenen veri kümeleri jeodezik veya kartezyen ölçüm modlarını kullanabilir.

### GeoJSON Vektör Verisini İçe Aktarma, Bindirme ve Dışa Aktarma

DOM, ortofoto veya ortomozaik üzerinde nokta, çizgi ve poligon açıklamaları çizdikten sonra sonucu GIS yazılımı, raporlar, otomasyon hatları veya issue takibi için GeoJSON vektör dosyası olarak dışa aktarabilirsiniz. Bağımsız açıklama çalışma alanı GeoJSON özelliklerini içe aktarabilir, raster gerekli jeoreferans metadata içerdiğinde bunları haritaya yerleştirebilir, açıklamaları geometri türüne göre gruplayabilir, etiketleri ve ölçümleri gösterebilir ve güncellenmiş seti yeniden dışa aktarabilir.

Harita turu düzenleyicisi proje sınırları, bilinen özellikler, planlanan çalışma alanları veya issue katmanları için GeoJSON overlay içe aktarmayı da destekler. İçe aktarılan overlay özellikleri tur düzenleme sırasında gösterilebilir ve tur açıklama GeoJSON dışa aktarımında isteğe bağlı olarak dahil edilebilir. GeoJSON yerleştirme ve dışa aktarım, GeoTIFF'in gerekli model transform ve koordinat referans bilgilerini içermesine bağlıdır.

### Rehberli Harita Turları Oluşturma ve Video Dışa Aktarma

OrthoViewer, bir GeoTIFF boyunca kaydedilmiş harita görünümleri için bir harita turu düzenleyicisi içerir. Keyframe ekleyin, durakları yeniden adlandırın, zamanlamayı ayarlayın, açıklama metni ekleyin, nokta/çizgi/poligon callout geometrisi seçin, açıklama metin kutularını yeniden boyutlandırın, yatay 16:9 veya dikey 9:16 seçin, intro/outro markasını yapılandırın, oynatmayı önizleyin ve tur JSON dışa aktarın.

Düzenleyici onboarding walkthrough, tur JSON içe/dışa aktarma, yeniden sıralanabilir keyframe rayı, video dışa aktarımı için yapılandırılabilir çözünürlük ve kare hızı ön ayarları ve iki raster açıkken karşılaştırma farkındalığı kontrolleri içerir. Karşılaştırma iş akışlarında birincil ve ikincil haritalar aynı nokta, çizgi veya poligon geometrisini paylaşırken bağımsız açıklama metnine sahip olabilir.

Tarayıcı seçilen video kodlama ayarlarını desteklediğinde OrthoViewer tur karelerini yerel olarak render edebilir ve rehberli harita dizisinden video dışa aktarabilir. Müşteri güncellemeleri, drone haritalama ilerleme raporları, saha inceleme açıklamaları ve jeo-uzamsal raster görüntülerden sunum klipleri için kullanışlıdır.

### Yerelleştirilmiş Arayüz

Platformda dil seçici ve İngilizce, Basitleştirilmiş Çince, Japonca, Korece, Türkçe, Almanca, Rusça, Fransızca, İspanyolca, İtalyanca, Arapça ve Brezilya Portekizcesi için yerelleştirilmiş arayüz metinleri bulunur. Seçilen dilden bağımsız olarak görüntüleyici tarayıcı-yerel kalır.

## Tipik İş Akışları

1. **Hızlı GeoTIFF inceleme:** tiled GeoTIFF veya BigTIFF açın, pan/zoom yapın, metadata ve genel bakış panellerini kullanın, görüntü iyileştirmesini ayarlayın, paylaşılabilir çıktı gerektiğinde açıklama veya tur araçlarını açın.
2. **İki raster karşılaştırması:** hizalı iki GeoTIFF açın, swipe ve yan yana görünümler arasında geçiş yapın, sol/sağ veya üst/alt düzenleri karşılaştırın ve karşılaştırma durumlarını harita turu keyframe'lerinde yakalayın.
3. **DOM / ortomozaik QA:** dikişleri, boşlukları, bulanıklığı, kenarları, çatı ayrıntılarını, tarla alanlarını veya ölçüm kapsamını kontrol edin; nokta, çizgi veya poligon açıklamaları ekleyin; jeodezik veya kartezyen ölçümleri gösterin; GeoJSON dışa aktarın.
4. **GeoJSON overlay karşılaştırması:** proje sınırlarını veya bilinen özellikleri içe aktarın, rasterla karşılaştırın ve yeni açıklamalar veya tur açıklama verilerini dışa aktarın.
5. **Müşteri dostu harita turu ve video:** keyframe kaydedin, açıklayıcı açıklama metni ve geometri ekleyin, oynatmayı önizleyin ve tarayıcınız seçilen ayarları destekliyorsa video dışa aktarın.

## Desteklenen Raster Kavramları

OrthoViewer yerel tiled GeoTIFF iş akışları için oluşturulmuştur; Classic TIFF ve BigTIFF indeksleme, IFD ve subIFD seviye keşfi, tiled TIFF block erişimi, mevcut TIFF piramit seviyelerinden genel bakış seçimi, Worker tabanlı ayrıştırma ve kod çözme, tarayıcı cache yönetimi ve tarayıcı desteğinin izin verdiği yaygın TIFF sıkıştırma türlerini içerir.

Önemli uyumluluk notu: OrthoViewer **tiled GeoTIFF** dosyalarını hedefler. Stripped TIFF depolaması mevcut görüntüleyicide desteklenmez; açmadan önce tiled GeoTIFF'e dönüştürülmelidir.

İki dosya karşılaştırması ayrıca ikincil rasterı birincil harita alanına yerleştirebilecek jeoreferans metadata gerektirir. Eksik CRS, desteklenmeyen CRS, eksik transform metadata veya uyuşmayan koordinat referans sistemine sahip dosyalar mevcut tarayıcı görüntüleyicide karşılaştırılamaz.

## Dokümantasyon, Geri Bildirim ve Özellik İstekleri

Bu depo OrthoViewer platformu için dokümantasyon, ürün geri bildirimi ve gereksinim toplama alanı olarak kullanılır. Bir sorun bulursanız, iş akışı iyileştirmesi önermek isterseniz, belirli bir GeoTIFF veya DOM üretim senaryosu için destek gerekiyorsa veya daha iyi bir açıklama, ölçüm, GeoJSON veya video tur deneyimi fikriniz varsa issue açabilirsiniz.

Genel depo: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Yararlı issue raporları tarayıcı ve işletim sistemi, ilgili raster türü, tamamlamaya çalıştığınız iş akışı, paylaşılabilir ekran görüntüleri veya örnek dosyalar ve açıklama ölçümü, vektör dışa aktarımı, tur düzenleme veya video dışa aktarımı için beklenen davranışı içerir.

## Deneyin

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Bir tiled GeoTIFF, BigTIFF, ortofoto veya ortomozaik dosyası getirip doğrudan tarayıcınızda keşfedin.

## Anahtar kelimeler

GeoTIFF görüntüleyici, çevrimiçi GeoTIFF görüntüleyici, tarayıcı GeoTIFF görüntüleyici, TIF görüntüleyici, ortofoto görüntüleyici, ortomozaik görüntüleyici, DOM görüntüleyici, DOM açıklama, DOM ölçüm, jeo-uzamsal raster görüntüleyici, raster harita görüntüleyici, drone haritalama QA, UAV ortofoto inceleme, GeoTIFF karşılaştırma, ortomozaik karşılaştırma, swipe karşılaştırma, yan yana raster karşılaştırma, görüntü iyileştirme, GeoTIFF metadata, genel bakış haritası, nokta açıklama, çizgi açıklama, poligon açıklama, mesafe ölçümü, alan ölçümü, jeodezik ölçüm, kartezyen ölçüm, GeoJSON içe aktarma, GeoJSON overlay, GeoJSON vektör dışa aktarımı, Web GIS açıklama, rehberli harita turu, tarayıcı video dışa aktarımı, yerel öncelikli GIS.
