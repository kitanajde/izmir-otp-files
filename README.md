# izmir-otp-files

İzmir Ulaşım projesinin **büyük ikili dosyalarını barındıran depo.** Kod yok —
dosya ağacı bilerek boş; içerik [Releases](../../releases) altındadır.

İki dosya burada duruyor çünkü ikisi de GitHub'ın 100 MB'lık dosya sınırının
üstünde ve git geçmişine girmeleri anlamsız: biri üçüncü taraf bir derleme
çıktısı, diğeri her veri tazelemesinde yeniden üretilen bir yapı dosyası.

| Dosya | Boyut | Nedir |
|-------|-------|-------|
| `otp-shaded-2.8.1.jar` | 168 MB | OpenTripPlanner 2.8.1 çalıştırılabilir derlemesi |
| `graph.obj` | 70–80 MB | İzmir GTFS + OSM verisinden kurulmuş OTP rotalama graph'ı |

## Sürümler

| Etiket | İçerik |
|--------|--------|
| `v1` | OTP jar + ilk graph |
| `v2` | Bisiklet taşıma (`bikes_allowed` yaması) ve bisikletli aktarma tablosunu içeren graph |

## Nasıl kullanılıyor

Backend'in Dockerfile'ı imaj derlenirken bu dosyaları çekiyor
([izmir_backend](https://github.com/betulalpaslan/izmir_backend)):

```dockerfile
RUN wget -q https://github.com/betulalpaslan/izmir-otp-files/releases/download/v1/otp-shaded-2.8.1.jar
RUN wget -q https://github.com/betulalpaslan/izmir-otp-files/releases/download/v2/graph.obj
```

## Var olan bir etiketin üstüne dosya yüklemeyin

Yeni graph üretildiğinde **yeni bir etiket açılır**, eskisinin üstüne yazılmaz.

Sebebi Docker'ın katman önbelleği: yukarıdaki `RUN wget` satırı URL'e göre
önbelleğe alınıyor. Aynı etiketin altındaki dosyayı değiştirirseniz URL
değişmediği için katman yeniden çalışmaz — hata da vermez, imaj sessizce
**eski graph'la** derlenir. Bu yüzden URL'de `latest` gibi sabit bir ad değil,
sürüm etiketi kullanılıyor.

## graph.obj nasıl üretilir

```bash
# 1) GTFS ve OSM verisini bir dizine koyun
# 2) bikes_allowed yamasını UYGULAYIN  <-- atlanırsa bisiklet modları boş döner
node izmir_backend/tools/gtfs-bisiklet-yamasi.js
# 3) graph'ı kurun
java -Xmx8G -jar otp-shaded-2.8.1.jar --build --save /veri/dizini
```

İkinci adım isteğe bağlı değil. İzmir GTFS feed'inde `trips.bikes_allowed`
alanı ters girilmiş: otobüsler "bisiklet alınır" olarak işaretli, bisiklet
alan üç sistem (metro, tramvay, İZBAN) sessiz. Yama uygulanmadan kurulan
graph'ta bisikletli aktarma güzergâhları hiç üretilmez. Yama **her feed
tazelemesinde**, graph kurulmadan önce yeniden uygulanmalıdır.

## İlgili depolar

| | |
|---|---|
| [izmir_backend](https://github.com/betulalpaslan/izmir_backend) | Express API + OTP köprüsü, GBFS ve otopark feed'leri |
| İzmir Ulaşım (mobil + web) | React Native uygulaması ve web arayüzü |
