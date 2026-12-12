# Hafta 4 Çalışma Notları

---

## 1. Docker

### Docker Nedir ve Neden Kullanılır?
Docker, uygulamaları ve o uygulamaların çalışması için gereken tüm bağımlılıkları (kütüphaneler, sistem araçları, ayar dosyaları vb.) tek bir izole paket haline getiren **konteynerleştirme (containerization)** platformudur.

Günlük geliştirme sürecinde en sık yaşanan problemlerden biri *"benim bilgisayarımda çalışıyordu"* sorunudur. Docker bunu ortadan kaldırır:
- **Ortam Tutarlılığı:** Geliştirme ortamında nasıl çalışıyorsa testte, sunucuda ya da başka bir arkadaşının bilgisayarında da birebir aynı şekilde çalışır.
- **Bağımlılık Çakışmalarını Önler:** Örneğin bir projede Python 3.8 ve ROS Noetic, başka bir projede farklı sürümler gerekiyorsa birbirini bozmadan yan yana çalıştırabilirsin.
- **Hafif ve Hızlıdır:** Sanal makineler (VM) gibi her seferinde sıfırdan ayrı bir işletim sistemi çekirdeği ayağa kaldırmaz; ana makinenin (host) işletim sistemi çekirdeğini paylaşır. Bu yüzden saniyeler içinde açılır ve çok daha az RAM/CPU tüketir.
- **Taşınabilirlik ve Kurulum Kolaylığı:** Yeni bir geliştirici projeye katıldığında saatlerce kurulum yapmak yerine tek komutla hazır ortamı ayağa kaldırabilir.

### Docker Image ve Container Nedir? Aralarındaki Fark Nedir?

- **Docker Image (İmaj):** Bir uygulamanın çalışması için gereken kodları, kütüphaneleri ve ortam ayarlarını içeren **salt okunur (read-only) şablondur**. Çalışan bir şey değildir; sadece tarif/kalıp gibidir. Genellikle bir `Dockerfile` üzerinden adım adım oluşturulur.
- **Docker Container (Konteyner):** Bir Docker imajının **çalışan canlı örneğidir (instance)**. İmajın üzerine ince, yazılabilir bir katman eklenerek oluşturulur. Aynı imajdan birden fazla birbirinden izole container ayağa kaldırılabilir.

> **Kısa Özet**  
> `Image` bir sınıf (`class`) ya da yemek tarifidir; `Container` ise o sınıftan üretilmiş nesne (`object`) ya da tarife göre pişirilmiş yemeğin kendisidir. Image durağandır, Container ise aktif çalışan süreçtir.


---

## 2. Sensörler ve ROS

### Otonom Araçlarda ve Robotikte Temel Sensörler

Otonom bir aracın çevresini anlayabilmesi ve güvenli karar verebilmesi için tek bir sensör yetmez; farklı sensörler birbirinin eksiğini kapatacak şekilde birlikte kullanılır (**sensör füzyonu**).

- **3D LiDAR (Light Detection and Ranging):**
  - Çevresine sürekli lazer ışınları gönderip bu ışınların nesnelere çarpıp geri dönme süresini ölçer.
  - Sonuç olarak çevrenin 3 boyutlu **nokta bulutu (point cloud)** haritasını çıkarır.
  - **Ne işe yarar?** Mesafe ölçümünde çok hassastır. Işıktan (gece/gündüz farkından) etkilenmez. Engel tespiti, şerit/kaldırım kenarı algılama, haritalama ve SLAM (konumlandırma + haritalama) için kritik öneme sahiptir.

- **ZED 2 Kamera (Stereo / Derinlik Kamerası):**
  - İnsan gözü gibi yan yana yerleştirilmiş iki lensten oluşan bir stereo kameradır. Ayrıca içinde dahili IMU, barometre gibi yardımcı sensörler de barındırır.
  - İki görüntü arasındaki farktan (disparity) derinlik hesaplar.
  - **Ne işe yarar?** Hem normal RGB görüntü (renk, trafik ışığı, tabela, şerit çizgisi okuma) hem de derinlik/3D mesafe bilgisi verir. LiDAR'a göre çok daha uygun maliyetlidir ve görsel nesne tanıma (yapay zeka modelleriyle yaya, araç tespiti) işlerinde çok etkilidir.

- **GPS / GNSS (Global Positioning System):**
  - Uydulardan gelen sinyalleri kullanarak aracın dünya üzerindeki mutlak konumunu (enlem, boylam, yükseklik) belirler.
  - **Ne işe yarar?** Uzun menzilli rota planlama ve aracın haritada genel olarak nerede olduğunu bulma işini yapar.
  - *Sınırı:* Açık alanda birkaç metre (RTK desteği yoksa) hata payı vardır; tünel, kapalı otopark veya yüksek binaların arasında sinyali zayıflar ya da kesilir.

- **IMU (Inertial Measurement Unit - Ataletsel Ölçüm Birimi):**
  - İçinde ivmeölçer (accelerometer) ve jiroskop (gyroscope) — bazen manyetometre de — bulunan sensördür.
  - Aracın doğrusal ivmelenmesini ve açısal hızını (dönüş/eğim hareketlerini) çok yüksek frekansta ölçer.
  - **Ne işe yarar?** GPS sinyalinin kesildiği anlarda (tünel gibi) kısa süreli konum ve yönelim takibini sürdürür, ani sarsıntıları ve dönüşleri algılar. Tek başına uzun süre kullanıldığında hata birikimi (**drift**) yapar; bu yüzden GPS, odometri veya LiDAR ile birleştirilir.

### ROS, RViz ve Gazebo Kavramları

- **ROS (Robot Operating System):**
  - Adında "Operating System" geçse de aslında başlı başına bir işletim sistemi değildir; genellikle Linux (Ubuntu) üzerinde çalışan, robot yazılımları geliştirmek için tasarlanmış bir **ara katman (middleware) ve çerçevedir (framework)**.
  - **Ne işe yarar?** Sensör sürücüleri, donanım iletişimi, paket yönetimi ve farklı yazılım modüllerinin birbiriyle haberleşmesi için standart bir altyapı sunar. Böylece her projede iletişimi sıfırdan yazmak zorunda kalmazsın.

- **RViz (ROS Visualization):**
  - ROS içindeki verileri **görselleştirme** aracıdır.
  - **Ne işe yarar?** Robotun sensörlerinden gelen canlı veya kayıtlı verileri (LiDAR nokta bulutları, kamera görüntüleri, robotun 3D modeli, planlanan rota, TF koordinat eksenleri) ekranda görmemizi sağlar. Kısacası *"robot şu an dünyayı nasıl görüyor?"* sorusunun cevabıdır.

- **Gazebo:**
  - Gerçek fizik kurallarına (yerçekimi, sürtünme, çarpışma, sensör gürültüsü vb.) sahip **3D robot simülasyon ortamıdır**.
  - **Ne işe yarar?** Kodumuzu gerçek araca veya robota yüklemeden önce sanal bir dünyada güvenli şekilde test etmemizi sağlar. Aracı sanal bir piste koyup LiDAR ve kamera sensörlerini simüle ederek algoritma geliştirebiliriz.

> **RViz vs Gazebo Farkı:** Gazebo fizik motoruyla dünyayı ve sensörleri *simüle eder* (veri üretir). RViz ise fizik simülasyonu yapmaz, sadece ROS üzerinden akan mevcut verileri *görselleştirir*.

### ROS Mimarisinde Node ve Topic Nedir?

ROS dağıtık bir mimariye sahiptir; yani her iş tek bir dev program yerine küçük, bağımsız parçalara bölünür.

- **Node (Düğüm):**
  - Tek bir belirli görevi yerine getiren çalışan yazılım sürecidir (process).
  - Örnek: Bir node sadece kameradan görüntü okur, başka bir node bu görüntüde şerit tespit eder, bir diğer node ise direksiyon/gaz komutunu motora iletir. Bu sayede bir modül çökse bile tüm sistem karmaşaya dönmez ve parçalar tekrar kullanılabilir.

- **Topic (Konu / Başlık):**
  - Node'ların birbiriyle asenkron olarak veri paylaşmak için kullandığı isimlendirilmiş iletişim kanallarıdır (**Publish / Subscribe** modeli).
  - Bir node belirli bir topic'e veri yayınlar (**Publisher**), bu veriye ihtiyacı olan diğer node'lar da o topic'e abone olur (**Subscriber**).
  - Örnek: Kamera node'u `/camera/image_raw` topic'ine görüntü basar; şerit takip node'u ve RViz aynı anda bu topic'e abone olup görüntüyü alabilir. Birbirlerini doğrudan tanımak zorunda değillerdir.


---

## 3. rosbag Araştırması

### rosbag Nedir ve Ne İçin Kullanılır?
`rosbag`, ROS sisteminde topic'ler üzerinden akan mesajları zaman damgalarıyla (timestamp) birlikte bir `.bag` dosyasına **kaydetmeye** ve daha sonra bu kayıtları sanki sensörler o an çalışıyormuş gibi **tekrar oynatmaya** yarayan araçtır.

**Neden çok önemlidir?**
- Gerçek bir otonom araçla her test için sahaya çıkmak maliyetli ve zordur. Sahadan bir kez veri toplanır, ofiste/evde bilgisayar başında algoritmalar bu kayıt üzerinde defalarca test edilir.
- Hata ayıklamayı (debugging) kolaylaştırır: Araçta bir sorun çıktığında o anki sensör verileri birebir tekrar oynatılarak hatanın nedeni bulunur.
- Takım içi veri paylaşımı ve veri seti (dataset) oluşturma için standart bir yöntemdir.

### Terminalden Kayıt Alma (`rosbag record`) ve Oynatma (`rosbag play`)

#### Kayıt Alma (`rosbag record`)
```bash
# Sistemdeki tüm aktif topic'leri kaydetme (otomatik tarihli isim verir)
rosbag record -a

# Sadece belirli topic'leri kaydetme (disk tasarrufu için en yaygın yöntem)
rosbag record /velodyne_points /zed2/rgb/image_raw /imu/data

# Çıktı dosyasının adını kendimiz belirleyerek kaydetme (-O parametresi)
rosbag record -O test_surusu.bag /velodyne_points /imu/data
```

#### Kayıt Bilgisi Görme ve Oynatma (`rosbag play`)
```bash
# Kayıt dosyasının içeriğini (süre, boyut, topic'ler, mesaj sayıları) inceleme
rosbag info test_surusu.bag

# Kaydı normal hızda tekrar oynatma
rosbag play test_surusu.bag

# Kaydı döngüye alarak (loop) sürekli oynatma (-l)
rosbag play -l test_surusu.bag

# Kaydı yarı hızda (0.5x) oynatma (-r) ve simülasyon saati yayınlama (--clock)
rosbag play -r 0.5 --clock test_surusu.bag
```
> **Not:** Kaydı durdurmak için terminalde `Ctrl + C` kullanmak gerekir; yoksa `.bag.active` uzantılı dosya kapanmaz.

---

## 4. NumPy ve Pandas Arka Planı

### NumPy Dizisi (Array) Standart Python Listesinden Neden Daha Hızlı Çalışır?

Python listeleri çok esnektir ama bu esneklik ciddi bir performans maliyeti getirir. NumPy'ın hızı temel olarak iki mimari farktan gelir:

1. **Bellek Düzeni (Contiguous Memory vs Dağınık Referanslar):**
   - **Python Listesi:** Elemanların kendisini yan yana tutmaz; bunun yerine bellekte farklı yerlere dağılmış Python nesnelerine (`PyObject`) giden **işaretçileri (pointer)** tutar. CPU bir elemana erişmek istediğinde önce pointer'ı okur, sonra belleğin başka bir adresine atlar. Bu da CPU önbelleğini (cache) verimsiz kullanır.
   - **NumPy Array:** Tüm verileri bellekte **bitişik (contiguous)** tek bir blok halinde yan yana saklar. CPU veriyi önbelleğe tek seferde blok olarak çekebilir (**cache locality**), bu da erişimi katbekat hızlandırır.

2. **Veri Tipleri ve Döngü Maliyeti (Homojen vs Heterojen):**
   - **Python Listesi:** Aynı listede hem `int`, hem `str`, hem `float` tutabilir. Bu yüzden Python her işlemde *"bu eleman hangi tipte?"* diye tek tek tip kontrolü yapar ve her eleman için tip bilgisi + referans sayacı gibi ekstra bellek yükü taşır.
   - **NumPy Array:** Homojendir; dizideki tüm elemanlar **aynı ve sabit boyutlu** veri tipindedir. Bu sayede tip kontrolüne gerek kalmaz ve işlemler Python yorumlayıcısı yerine arka planda derlenmiş **C/C++** kodlarıyla **vektörel (SIMD)** olarak topluca çalıştırılır.

### `int8`, `int64` ve `float64` Veri Tipleri ve Sondaki Sayıların Anlamı

Veri tipinin sonundaki **8** ve **64** sayıları, tek bir elemanın bellekte kapladığı **bit sayısını** ifade eder (1 byte = 8 bit):

- **`int8`:** 8 bitlik (1 byte) işaretli tam sayıdır.
  - Sadece $2^8 = 256$ farklı değer tutabilir: **-128 ile 127** arası.
  - Görüntü işleme (örneğin 0-255 piksel değerleri için `uint8`) veya küçük tam sayılarda bellekten ciddi tasarruf sağlar.
- **`int64`:** 64 bitlik (8 byte) işaretli tam sayıdır.
  - Çok geniş bir tam sayı aralığını temsil edebilir (yaklaşık $\pm 9.22 \times 10^{18}$). Modern 64-bit sistemlerde NumPy'ın varsayılan tam sayı tipidir, ancak `int8`'e göre **8 kat daha fazla RAM** harcar.
- **`float64`:** 64 bitlik (8 byte) kayan noktalı (ondalıklı) sayıdır (çift duyarlıklı / *double precision*).
  - Bilimsel hesaplamalarda, sensör koordinatlarında ve yüksek hassasiyet gereken ondalıklı işlemlerde kullanılır.

> **Önemli Nokta:** Büyük veri setlerinde (örneğin milyonlarca LiDAR noktası veya büyük tablolar) gereksiz yere `int64` / `float64` yerine `int8` veya `float32` seçmek bellek kullanımını yarıya ya da sekizde birine düşürebilir.

### Pandas ile NumPy Arasındaki İlişki Nedir?

Kısaca özetlersek: **Pandas, NumPy'ın üzerine inşa edilmiş bir veri analizi kütüphanesidir.**
- **NumPy** saf sayısal hesaplama motorudur; çok boyutlu diziler (`ndarray`) ve hızlı matris/vektör matematiği sunar, ancak satır-sütun etiketleri yoktur ve tüm dizi tek tip olmak zorundadır.
- **Pandas** (`Series` ve `DataFrame`), arka planda sütun verilerini yüksek hızla saklamak ve işlemek için **NumPy dizilerini kullanır**. Bunun üzerine tablo yapısı, okunabilir satır/sütun isimleri (index), eksik veri (`NaN`) yönetimi, gruplama ve CSV/SQL gibi kaynaklardan kolay veri okuma yeteneklerini ekler.
- Bir Pandas `DataFrame`'inin her sütunu farklı veri tipinde (`int64`, `float64`, `object/string` vb.) olabilir; ama o sütunların kendi içi aslında birer NumPy dizisi mantığıyla çalışır (hatta `.to_numpy()` ile doğrudan altındaki NumPy dizisini alabiliriz).

### Basit Python Örneği: Yapı ve Hız Farkı

Aşağıdaki kısa örnek hem NumPy ile Python listesi arasındaki hız/bellek farkını, hem de Pandas `DataFrame` ile NumPy arasındaki doğrudan bağlantıyı gösterir:

```python
import time
import numpy as np
import pandas as pd

# 1. HIZ FARKI: 1 milyon elemanlı toplama işlemi
boyut = 1_000_000
py_liste = list(range(boyut))
np_dizi = np.arange(boyut, dtype=np.int64)

# Python listesi ile her elemana 5 ekleme
basla = time.perf_counter()
py_sonuc = [x + 5 for x in py_liste]
py_sure = time.perf_counter() - basla

# NumPy dizisi ile vektörel olarak 5 ekleme
basla = time.perf_counter()
np_sonuc = np_dizi + 5
np_sure = time.perf_counter() - basla

print(f"Python listesi süresi : {py_sure:.5f} sn")
print(f"NumPy dizisi süresi   : {np_sure:.5f} sn")

# 2. BELLEK FARKI: int8 vs int64
dizi_int8 = np.arange(100, dtype=np.int8)
dizi_int64 = np.arange(100, dtype=np.int64)
print(f"100 elemanlı int8 bellek  : {dizi_int8.nbytes} byte")   # 100 byte
print(f"100 elemanlı int64 bellek : {dizi_int64.nbytes} byte")  # 800 byte

# 3. PANDAS VE NUMPY İLİŞKİSİ
df = pd.DataFrame({
    "hiz_kmh": np.array([40, 55, 70], dtype=np.int8),
    "mesafe_m": np.array([12.5, 18.2, 25.0], dtype=np.float64)
})

print("\nPandas DataFrame:")
print(df)

# DataFrame sütunlarının arka planda NumPy dizisi tuttuğunu görme
hiz_numpy = df["hiz_kmh"].to_numpy()
print("\nSütunun altındaki yapı:", type(hiz_numpy), "| Tipi:", hiz_numpy.dtype)
```
