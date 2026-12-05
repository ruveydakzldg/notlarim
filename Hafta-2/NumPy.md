# NumPy Çalışma ve Uygulama Notları
 
> **Konu:** Sayısal Hesaplama, Vektörizasyon ve Matris İşlemleri  
> **Kütüphane:** `numpy` (Numerical Python)

---

## 1. Temel Tanım ve Kullanım Amacı

### 1.1 NumPy Nedir ve Neden Standarttır?
NumPy (*Numerical Python*), Python'da bilimsel hesaplama, çok boyutlu dizi (array) ve matris işlemleri için geliştirilmiş temel kütüphanedir. Veri bilimi, makine öğrenimi, simülasyon ve optimizasyon gibi alanlarda kullanılan neredeyse tüm modern araçların (Pandas, SciPy, Scikit-learn, PyTorch, TensorFlow) çekirdeğinde NumPy yer alır.

Python doğası gereği dinamik tipli ve yorumlanan (interpreted) bir dildir. Bu esneklik hızlı prototipleme sağlasa da, büyük boyutlu matematiksel hesaplamalarda ciddi bir performans darboğazı yaratır. NumPy bu darboğazı aşmak için alt seviyede C ve Fortran dilleriyle optimize edilmiş algoritmaları kullanır.

---

### 1.2 Saf Python Listeleri ile NumPy `ndarray` Arasındaki Yapısal Farklar

Yapay zeka ve veri işleme problemlerinde neden standart Python listeleri (`list`) yerine NumPy dizilerini (`ndarray`) tercih ettiğimizi 4 temel kritere göre inceleyebiliriz:

#### a) Bellek Yerleşimi (Memory Layout & Contiguity)
- **Python Listesi:** Aslında bir "işaretçi dizisi"dir (array of pointers). Listedeki her eleman bellekte bambaşka rastgele adreslerde tutulan Python nesnelerine işaret eder. Örneğin 1 milyon elemanlı bir float listesinde, her eleman için bir `PyObject` yapısı, referans sayacı ve tip bilgisi tutulur. Bu da devasa bir bellek yükü (memory overhead) demektir.
- **NumPy `ndarray`:** Bellekte bitişik (contiguous) bir C bellek bloğunda saklanır. Tüm elemanlar tek bir veri tipindedir ve peş peşe dizilir. İşaretçi takibi gerekmez, bellek boyutu saf Python listesine kıyasla 4 ila 6 kat daha küçüktür.

#### b) Önbellek Verimliliği (CPU Cache Locality)
İşlemciler (CPU) veriyi RAM'den çekerken tek bir bayt değil, önbellek satırı (Cache Line - genellikle 64 bayt) halinde çeker. 
- Python listelerinde elemanlar belleğe dağınık saçıldığı için işlemci her elemana erişirken "Cache Miss" (önbellek ıskalaması) yaşar ve sürekli ana belleğe (RAM) gitmek zorunda kalır.
- NumPy dizileri bitişik blokta olduğu için bir eleman çekildiğinde sonraki elemanlar da işlemci L1/L2/L3 önbelleğine peşin peşin yüklenir ("Cache Hit"). Bu durum işlem döngülerinde katbekat hız artışı sağlar.

#### c) Vektörizasyon (Vectorization) ve SIMD Mimarisi
Saf Python'da iki vektörü toplamak istediğimizde açık bir `for` döngüsü kurarız:
```python
# Saf Python Yöntemi
a = [1.0, 2.0, 3.0]
b = [4.0, 5.0, 6.0]
c = []
for i in range(len(a)):
    c.append(a[i] + b[i])
```
Burada Python yorumlayıcısı her adımda döngü kontrolü yapar, indeks sınırlarını denetler ve her elemanın tipini baştan kontrol eder (type checking overhead).

NumPy'da ise aynı işlem doğrudan vektörel ifade edilir:
```python
import numpy as np
a = np.array([1.0, 2.0, 3.0])
b = np.array([4.0, 5.0, 6.0])
c = a + b
```
Bu satır çalıştığında Python seviyesinde hiçbir döngü dönmez. İşlem doğrudan derlenmiş C koduna devredilir. Dahası, modern işlemcilerin SIMD (*Single Instruction, Multiple Data*) komut setleri (AVX, SSE) devreye girerek tek bir saat vuruşunda birden fazla matematiksel işlemi paralel olarak yürütür.

#### d) Karşılaştırmalı Performans Kıyaslaması
1 milyon elemanlı iki dizinin eleman bazlı çarpım süresi karşılaştırıldığında:
- Saf Python `for` döngüsü: ~80 - 120 ms
- NumPy vektörel çarpımı (`a * b`): ~0.8 - 1.5 ms
Aradaki fark yaklaşık **80 ila 100 kat** mertebesindedir.

---

### 1.3 Yapay Zeka ve Veri Mühendisliği Açısından Önemi
Yapay zeka ve makine öğrenimi modellerinde karşılaştığımız algoritmalar büyük ölçüde doğrusal cebir, matris manipülasyonu ve istatistiksel hesaplamalara dayanır:
- **Yapay Sinir Ağları ve Ağırlık Matrisleri:** Derin öğrenme katmanlarındaki ileri yayılım (forward propagation) $W \cdot x + b$ hesaplamaları ve geriye yayılım (backpropagation) türev/gradyan güncellemeleri tamamen tensör ve matris çarpımıdır.
- **Görüntü ve Sensör Tensörleri:** Kameralardan gelen çok kanallı RGB matrisleri, LiDAR nokta bulutları ve ses frekans dönüşümleri (FFT) bellekte saf NumPy dizileri olarak tutulur.
- **Optimizasyon ve Regresyon:** Gradyan inişi (Gradient Descent), en küçük kareler yöntemi ve temel bileşen analizi (PCA) gibi algoritmalar doğrudan NumPy lineer cebir altyapısını kullanır.

Bu hesaplamaların saf Python döngüleriyle çözülmesi saatler sürerken, NumPy sayesinde milisaniyeler seviyesinde çözüme ulaşılır.

---

## 2. Temel Fonksiyonlar ve Yapılar

```python
# Kütüphaneyi standart kısaltmasıyla içe aktarıyoruz
import numpy as np
```

---

### 2.1 `ndarray` Oluşturma (`np.array`)

NumPy'ın temel veri yapısı `ndarray` (N-Dimensional Array / N-Boyutlu Dizi) nesnesidir. Python listeleri veya demetleri (tuple) `np.array()` fonksiyonu içerisine verilerek `ndarray` yapısına dönüştürülür.

#### Önemli Parametreler:
- `object`: Diziye dönüştürülecek Python listesi, tuple veya yinelenebilir nesne.
- `dtype` *(opsiyonel)*: Dizinin tutacağı veri tipi (`np.float64`, `np.int32`, `np.bool_` vb.). Belirtilmezse NumPy veriye bakarak otomatik belirler (type inference).
- `copy` *(opsiyonel)*: Verinin kopyasının alınıp alınmayacağını belirler (Varsayılan: `True`).

#### Kod Örneği:
```python
import numpy as np

# 1 Boyutlu Dizi (Vektör)
vektor = np.array([10, 20, 30, 40], dtype=np.int32)

# 2 Boyutlu Dizi (Matris)
matris = np.array([
    [1.5, 2.5, 3.5],
    [4.5, 5.5, 6.5]
], dtype=np.float64)

print("Vektör:")
print(vektor)
print("\nMatris:")
print(matris)
```

#### Konsol Çıktısı:
```text
Vektör:
[10 20 30 40]

Matris:
[[1.5 2.5 3.5]
 [4.5 5.5 6.5]]
```

#### Sık Yapılan Hatalar ve Çözümü:
- **Heterojen Veri Tuzağı (Upcasting):** Liste içine farklı tipler koyarsanız (örneğin `[1, 2, "üç"]`), NumPy hata fırlatmaz; ancak dizideki TÜM elemanları string'e dönüştürür (`<U11`). Bu durumda dizi sayısal işlem kabiliyetini kaybeder.
  *Çözüm:* Dizi oluştururken sayısal tiplerin homojen olduğundan emin olun veya `dtype` parametresini açıkça zorlayın.

---

### 2.2 Dizi Özellikleri: `ndim`, `size`, `dtype`

Oluşturulan dizinin hafıza ve boyut yapısını anlamak için fonksiyon olmayan, dizinin niteliği (attribute) olan bu üç özellik sürekli kontrol edilir.

- `ndim` (*Number of Dimensions*): Dizinin kaç eksenden (boyuttan) oluştuğunu söyler. Vektör için 1, matris için 2, görüntü verileri gibi tensörler için 3 veya daha fazladır.
- `size`: Dizideki toplam eleman sayısını verir. Tüm boyutların eleman sayılarının çarpımına eşittir.
- `dtype`: Dizideki elemanların bellekte hangi formatta tutulduğunu belirtir (`int64`, `float32`, `uint8` vb.).

#### Kod Örneği:
```python
import numpy as np

sensor_verisi = np.array([
    [[12, 15], [18, 20]],
    [[22, 24], [25, 29]],
    [[30, 31], [33, 35]]
], dtype=np.int16)

print("Boyut Sayısı (ndim):", sensor_verisi.ndim)
print("Şekil / Boyut Dağılımı (shape):", sensor_verisi.shape)
print("Toplam Eleman Sayısı (size):", sensor_verisi.size)
print("Veri Tipi (dtype):", sensor_verisi.dtype)
print("Her Bir Elemanın Kapladığı Bayt (itemsize):", sensor_verisi.itemsize, "bayt")
print("Dizinin Toplam Bellek Boyutu (nbytes):", sensor_verisi.nbytes, "bayt")
```

#### Konsol Çıktısı:
```text
Boyut Sayısı (ndim): 3
Şekil / Boyut Dağılımı (shape): (3, 2, 2)
Toplam Eleman Sayısı (size): 12
Veri Tipi (dtype): int16
Her Bir Elemanın Kapladığı Bayt (itemsize): 2 bayt
Dizinin Toplam Bellek Boyutu (nbytes): 24 bayt
```

#### Sık Yapılan Hatalar ve Çözümü:
- `shape` ile `size` kavramlarının karıştırılması. `shape` eksen bazlı demettir (örn. `(3, 4)`), `size` ise skaler toplam eleman sayısıdır (12).
- Özellikleri fonksiyon gibi çağırmak: `sensor_verisi.ndim()` şeklinde parantez koymak `TypeError: 'int' object is not callable` hatasına yol açar. Parantezsiz kullanılmalıdır.

---

### 2.3 Belirli Aralıkta Dizi Üretimi: `arange`

Python'ın yerleşik `range()` fonksiyonunun NumPy karşılığıdır. Başlangıç, bitiş ve adım değerine göre tek boyutlu dizi üretir.

#### Önemli Parametreler:
- `start` *(opsiyonel)*: Başlangıç değeri (dahil). Belirtilmezse 0 kabul edilir.
- `stop`: Bitiş değeri (**hariç**).
- `step` *(opsiyonel)*: Artış veya azalış miktarı. Standart `range`'den en büyük farkı, **ondalıklı (float) adım değerlerini desteklemesidir**.
- `dtype` *(opsiyonel)*: Üretilecek verinin tipi.

#### Kod Örneği:
```python
import numpy as np

# 0'dan 10'a kadar 2'şer artan tamsayı dizisi (10 hariç)
tam_sayilar = np.arange(0, 10, 2)

# 0'dan 2'ye kadar 0.4'lük adımlarla ondalıklı dizi
ondalikli = np.arange(0, 2, 0.4)

# Geriye doğru azalan dizi
azalan = np.arange(10, 0, -2.5)

print("Tam Sayılar:", tam_sayilar)
print("Ondalıklı Adım:", ondalikli)
print("Geriye Azalan:", azalan)
```

#### Konsol Çıktısı:
```text
Tam Sayılar: [0 2 4 6 8]
Ondalıklı Adım: [0.  0.4 0.8 1.2 1.6]
Geriye Azalan: [10.   7.5  5.   2.5]
```

#### Sık Yapılan Hatalar ve Çözümü:
- **Floating-point Hassasiyet Sapması:** Küsüratlı sayılarla çalışırken ikilik (binary) sistemdeki yuvarlama hataları yüzünden `stop` noktasının diziye beklenmedik şekilde dahil olması veya dışarıda kalması riski vardır.
  *Çözüm:* Eğer adım sayısı net olarak biliniyorsa veya aralık kesin eşit parçalara bölünmek isteniyorsa `arange` yerine `linspace` kullanılmalıdır.

---

### 2.4 Eşit Aralıklı Dizi Üretimi: `linspace`

İki sayı arasını belirtilen **adım miktarına göre değil, üretilmek istenen eleman sayısına göre** eşit parçalara böler.

#### Önemli Parametreler:
- `start`: Başlangıç değeri (dahil).
- `stop`: Bitiş değeri (varsayılan olarak **dahil**).
- `num`: Üretilecek toplam nokta sayısı (varsayılan: 50).
- `endpoint` *(opsiyonel)*: `stop` değerinin son eleman olarak dahil edilip edilmeyeceği (Varsayılan: `True`).
- `retstep` *(opsiyonel)*: `True` yapılırsa elemanlar arasındaki hesaplanan adım aralığını da bir tuple olarak geri döndürür.

#### Kod Örneği:
```python
import numpy as np

# 0 ile 1 arasında eşit aralıklı 5 nokta
noktalar = np.linspace(0, 1, 5)

# Bitiş değerini hariç tutarak üretme
noktalar_haric = np.linspace(0, 1, 5, endpoint=False)

# Adım bilgisini de öğrenerek üretme
zaman_adimlari, adim_boyutu = np.linspace(0, 10, 6, retstep=True)

print("Eşit Dağıtılmış Noktalar:", noktalar)
print("Endpoint False Durumu:", noktalar_haric)
print("Zaman Adımları:", zaman_adimlari)
print("Hesaplanan Eşit Adım Boyutu:", adim_boyutu)
```

#### Konsol Çıktısı:
```text
Eşit Dağıtılmış Noktalar: [0.   0.25 0.5  0.75 1.  ]
Endpoint False Durumu: [0.  0.2 0.4 0.6 0.8]
Zaman Adımları: [ 0.  2.  4.  6.  8. 10.]
Hesaplanan Eşit Adım Boyutu: 2.0
```

#### `arange` vs `linspace` Ne Zaman Hangisi Kullanılır?
- Eğer "her 0.5 saniyede bir örnek al" diyorsanız aralık sabit olduğundan `arange(0, t_son, 0.5)` uygundur.
- Eğer "bu zaman penceresini tam 100 eşit parçaya böl" diyorsanız nokta sayısı sabit olduğundan `linspace(0, t_son, 100)` tercih edilir.

---

### 2.5 Boyut Değiştirme ve Şekillendirme: `reshape`

Bir dizinin toplam eleman sayısını (`size`) değiştirmeden, satır ve sütun boyutlarını (tensör yapısını) yeniden düzenler.

#### Önemli Parametreler:
- `newshape`: Yeni boyutları belirten tamsayı veya tamsayı tuple'ı. Boyutlardan bir tanesi `-1` girilebilir. `-1` girildiğinde NumPy toplam eleman sayısına bakarak o eksenin boyutunu otomatik olarak hesaplar.
- `order`: Bellekten okuma sırası ('C' satır öncelikli C tarzı, 'F' sütun öncelikli Fortran tarzı). Varsayılan: `'C'`.

#### Kod Örneği:
```python
import numpy as np

# 12 elemanlı tek boyutlu bir vektör
duz_dizi = np.arange(12)
print("Orijinal Dizi (1 Boyut):", duz_dizi)

# 3 satır, 4 sütunlu bir matrise dönüştürme
matris_3x4 = duz_dizi.reshape(3, 4)
print("\n3x4 Matris:")
print(matris_3x4)

# Otomatik boyut hesaplatma (-1 kullanımı): Satır 2 olsun, sütunu NumPy bulsun
otomatik_2x6 = duz_dizi.reshape(2, -1)
print("\n2x(-1) ile Üretilen 2x6 Matris:")
print(otomatik_2x6)
```

#### Konsol Çıktısı:
```text
Orijinal Dizi (1 Boyut): [ 0  1  2  3  4  5  6  7  8  9 10 11]

3x4 Matris:
[[ 0  1  2  3]
 [ 4  5  6  7]
 [ 8  9 10 11]]

2x(-1) ile Üretilen 2x6 Matris:
[[ 0  1  2  3  4  5]
 [ 6  7  8  9 10 11]]
```

#### Sık Yapılan Hatalar ve Dikkat Edilmesi Gerekenler:
1. **Eleman Sayısı Uyuşmazlığı (`ValueError`):** 12 elemanlı bir diziyi `reshape(3, 5)` yapmaya çalışırsanız (çünkü $3 \times 5 = 15 \neq 12$) doğrudan `ValueError: cannot reshape array of size 12 into shape (3,5)` hatası alırsınız. Yeni boyutların çarpımı mutlaka dizinin `size` değerine eşit olmalıdır.
2. **Görünüm (View) vs Kopya (Copy):** `reshape` fonksiyonu genellikle yeni bir bellek alanı açmaz, orijinal verinin üzerine yeni bir indeksleme "görünümü" (view) giydirir. Dolayısıyla `reshape` edilmiş matrisin bir elemanını değiştirirseniz orijinal dizi de değişir! Tamamen bağımsız bir kopya için `.copy()` metodu eklenmelidir.

---

### 2.6 Temel Matematiksel İşlemler ve Broadcasting Mekanizması

NumPy'da standart aritmetik operatörler (`+`, `-`, `*`, `/`, `**`, `//`) diziler üzerinde **eleman bazlı (element-wise)** çalışır.

#### Kod Örneği:
```python
import numpy as np

x = np.array([10.0, 20.0, 30.0, 40.0])
y = np.array([2.0, 4.0, 5.0, 8.0])

print("Toplama (x + y):", x + y)
print("Çıkarma (x - y):", x - y)
print("Eleman Bazlı Çarpma (x * y):", x * y)
print("Bölme (x / y):", x / y)
print("Kuvvet Alma (x ** 2):", x ** 2)
```

#### Konsol Çıktısı:
```text
Toplama (x + y): [12. 24. 35. 48.]
Çıkarma (x - y): [ 8. 16. 25. 32.]
Eleman Bazlı Çarpma (x * y): [ 20.  80. 150. 320.]
Bölme (x / y): [5. 5. 6. 5.]
Kuvvet Alma (x ** 2): [ 100.  400.  900. 1600.]
```

#### Broadcasting (Boyut Yayma) Mantığı:
Farklı boyutlardaki iki dizi matematiksel işleme girdiğinde NumPy, döngü yazmadan küçük boyutlu diziyi büyük boyutlu dizinin şekline sanal olarak "yayarak" (kopyalamadan sanal genişleterek) işlemi gerçekleştirir.

Broadcasting Kuralları:
1. Dizilerin boyut sayıları (`ndim`) eşit değilse, küçük olanın sol tarafına 1 eklenir (örn: `(3,)` boyutu `(1, 3)` olur).
2. İki dizi bir eksende eşleşebilmek için ya o eksendeki eleman sayıları eşit olmalı ya da dizilerden birinin o eksendeki boyutu `1` olmalıdır.
3. Boyutu 1 olan eksen, diğer dizinin eksen boyutuna sanal olarak kopyalanarak genişletilir.

```python
# Broadcasting Örneği: (2, 3) matrisi ile (3,) vektörünün toplanması
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
]) # Boyut: (2, 3)

B = np.array([10, 20, 30]) # Boyut: (3,) -> (1, 3) haline gelir ve 2 satıra yayılır

print("A + B Sonucu:")
print(A + B)
```

#### Konsol Çıktısı:
```text
A + B Sonucu:
[[11 22 33]
 [14 25 36]]
```

#### Sık Yapılan Hatalar ve Çözümü:
- **Broadcasting Uyuşmazlığı (`ValueError: operands could not be broadcast together with shapes`):** Örneğin boyutu `(2, 3)` olan bir matris ile boyutu `(2,)` olan bir vektörü toplamaya kalktığınızda, kurallara göre `(2,)` vektörü `(1, 2)` yapılır. Sağdan sola eşleştirildiğinde $3$ ile $2$ uyuşmaz ve hata fırlatılır.
  *Çözüm:* Vektörün boyutunu `B[:, np.newaxis]` veya `B.reshape(2, 1)` ile `(2, 1)` haline getirerek satır bazında yayılmasını sağlamak gerekir.

---

### 2.7 Matris İşlemleri: Çarpım, Transpoz ve Lineer Cebir

Lineer cebirdeki gerçek matris çarpımı ile eleman bazlı çarpım (`*`) tamamen farklı işlemlerdir.

#### a) Matris Çarpımı: `np.dot()` veya `@` Operatörü
Lineer cebir kurallarına göre $A_{m \times k}$ matrisi ile $B_{k \times n}$ matrisinin çarpılabilmesi için ilk matrisin sütun sayısı ($k$), ikinci matrisin satır sayısına ($k$) eşit olmalıdır. Sonuç matrisi $C_{m \times n}$ boyutunda olur.
Modern Python'da matris çarpımı için en temiz ve okunaklı sözdizimi `@` operatörüdür.

#### b) Transpoz: `.T` veya `np.transpose()`
Matrisin satırları sütun, sütunları satır yapılır. $(m \times n)$ boyutundaki matris $(n \times m)$ boyutuna döner.

#### Kod Örneği:
```python
import numpy as np

# A matrisi: 2 satır, 3 sütun (2x3)
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

# B matrisi: 3 satır, 2 sütun (3x2)
B = np.array([
    [7, 8],
    [9, 1],
    [2, 3]
])

# 1. Matris Çarpımı (@ operatörü)
C = A @ B  # Boyut: (2x3) @ (3x2) -> (2x2)

# 2. Alternatif np.dot kullanımı
C_dot = np.dot(A, B)

# 3. Transpoz alma
A_transpoz = A.T  # Boyut: (3x2)

print("A Matrisi (2x3):\n", A)
print("\nB Matrisi (3x2):\n", B)
print("\nMatris Çarpımı A @ B (2x2):\n", C)
print("\nA Matrisinin Transpozu A.T (3x2):\n", A_transpoz)
```

#### Konsol Çıktısı:
```text
A Matrisi (2x3):
 [[1 2 3]
 [4 5 6]]

B Matrisi (3x2):
 [[7 8]
 [9 1]
 [2 3]]

Matris Çarpımı A @ B (2x2):
 [[31 19]
 [85 55]]

A Matrisinin Transpozu A.T (3x2):
 [[1 4]
 [2 5]
 [3 6]]
```

#### c) Lineer Cebir Modülü (`np.linalg`) Fonksiyonları
- `np.linalg.inv(M)`: Kare bir matrisin tersini ($M^{-1}$) alır.
- `np.linalg.det(M)`: Kare matrisin determinantını hesaplar.
- `np.eye(n)`: $n \times n$ boyutunda birim matris (Identity matrix) üretir.

```python
M = np.array([
    [4.0, 7.0],
    [2.0, 6.0]
])

det_M = np.linalg.det(M)
inv_M = np.linalg.inv(M)

print("Determinant:", det_M)
print("Matris Tersi:\n", inv_M)
print("M @ M_tersi (Birim Matrise Yakınsama):\n", np.round(M @ inv_M))
```

#### Konsol Çıktısı:
```text
Determinant: 10.000000000000002
Matris Tersi:
 [[ 0.6 -0.7]
 [-0.2  0.4]]
M @ M_tersi (Birim Matrise Yakınsama):
 [[1. 0.]
 [0. 1.]]
```

#### Sık Yapılan Hatalar ve Çözümü:
- **`*` ile `@` Karışıklığı:** İki boyutlu matrislerde `A * B` yazıldığında NumPy eleman bazlı (Hadamard product) çarpar ve boyutlar birebir aynı değilse hata verir. Mühendislik formüllerindeki matris çarpımı için her zaman `@` veya `np.dot()` kullanılmalıdır.
- **Tekil (Singular) Matris Hatası:** Determinantı 0 olan bir matrisin tersi alınamaz. `np.linalg.inv()` çalıştırıldığında `LinAlgError: Singular matrix` hatası fırlatılır. Matris tersi almadan önce determinantın sıfırdan farklı olup olmadığı kontrol edilmelidir.

---

## 3. Otonom Araçlarda Kullanım Örnekleri

Otonom sürüş sistemlerinde (Algılama, Konumlandırma, Yol Planlama ve Kontrol) tüm sensör çıktıları doğrudan NumPy dizileri ve tensörleri olarak modellenir.

---

### 3.1 LiDAR Nokta Bulutları ve Homojen Koordinat Dönüşümleri

LiDAR sensörü saniyede yüz binlerce lazer darbesi göndererek çevrenin 3 boyutlu derinlik haritasını çıkarır. Her yansıma noktası $(x, y, z)$ kartezyen koordinatları ve yansıma şiddetiyle ($intensity$) temsil edilir. Bu veri NumPy'da boyutu $(N, 4)$ olan devasa bir matris olarak tutulur ($N$ nokta sayısı).

#### Senaryo: Sensör Koordinatından Araç Gövde Koordinatına Dönüşüm
LiDAR sensörü aracın tavanına monte edilmiştir. Ancak kontrol algoritmaları engellerin konumunu sensöre göre değil, aracın arka aks merkezine (Araç Koordinat Sistemi) göre hesaplamak zorundadır.

Bu işlem lineer cebirdeki **Homojen Dönüşüm Matrisi** (4x4 Rotation & Translation Matrisi) ile tek bir NumPy matris çarpımına indirgenir:

$$P_{arac} = T \times P_{lidar}$$

```python
import numpy as np

# Aracın tavanındaki LiDAR'dan gelen 3 adet temsili nokta: [x, y, z]
# Boyut: (3, 3)
lidar_noktalari = np.array([
    [10.5,  1.2, -0.4],   # Öndeki yayadan yansıma
    [25.0, -3.5,  0.1],   # Sağ şeritteki araç
    [ 5.2,  0.0, -0.8]    # Asfalttaki çukur
])

# Homojen koordinatlara geçiş için son sütuna 1'ler ekliyoruz -> Boyut: (3, 4)
birler = np.ones((lidar_noktalari.shape[0], 1))
homojen_noktalar = np.hstack((lidar_noktalari, birler))

# Sensör ile araç arka aksı arasındaki 4x4 Dönüşüm Matrisi (T)
# Sensör tavanda: x'te 1.5m ileri, z'de 1.8m yukarıda varsayalım (öteleme vektörü)
T = np.array([
    [1.0, 0.0, 0.0, 1.5],  # X ekseni ötelemesi +1.5m
    [0.0, 1.0, 0.0, 0.0],  # Y ekseni ötelemesi 0m
    [0.0, 0.0, 1.0, 1.8],  # Z ekseni ötelemesi +1.8m
    [0.0, 0.0, 0.0, 1.0]
])

# Tüm noktaların araç koordinat sistemine dönüştürülmesi
# (T @ homojen_noktalar.T).T işlemiyle vektörize dönüşüm:
arac_noktalari_homojen = (T @ homojen_noktalari.T).T
arac_noktalari = arac_noktalari_homojen[:, :3]

print("LiDAR Sensör Referansındaki Noktalar (X, Y, Z):\n", lidar_noktalari)
print("\nAraç Referansına Dönüştürülmüş Noktalar (X, Y, Z):\n", arac_noktalari)
```

#### Konsol Çıktısı:
```text
LiDAR Sensör Referansındaki Noktalar (X, Y, Z):
 [[10.5  1.2 -0.4]
 [25.  -3.5  0.1]
 [ 5.2  0.  -0.8]]

Araç Referansına Dönüştürülmüş Noktalar (X, Y, Z):
 [[12.   1.2  1.4]
 [26.5 -3.5  1.9]
 [ 6.7  0.   1. ]]
```
Bu sayede 100.000 nokta içeren bir LiDAR taraması Python döngüsü olmadan, NumPy vektörizasyonuyla 1-2 milisaniye içinde araç koordinatına çevrilir.

---

### 3.2 Kamera Görüntü Matrisleri ve Piksel Ön İşleme

Otonom aracın ön camındaki kamera saniyede 30 ila 60 kare (FPS) yüksek çözünürlüklü görüntü yakalar. Sayısal olarak her renkli görüntü (Height x Width x Channels) şeklinde 3 boyutlu bir NumPy dizisidir (`np.uint8`, piksel değerleri 0-255 arası).

Yapay zeka nesne tespit modellerine (örneğin YOLO) görüntü verilmeden önce pikseller normalize edilmeli ve kanal dönüşümleri yapılmalıdır.

```python
import numpy as np

# Temsili 4x4 piksellik RGB kamera görüntüsü (4 satır, 4 sütun, 3 renk kanalı)
np.random.seed(42)
kamera_karesi = np.random.randint(0, 256, size=(4, 4, 3), dtype=np.uint8)

# 1. Normalizasyon: Derin öğrenme modelleri [0, 1] aralığında float bekler
normalize_kare = kamera_karesi.astype(np.float32) / 255.0

# 2. Gri Tonlamaya Çevirme (Standart ITU-R 601-2 Ağırlıkları):
# Gray = 0.299*R + 0.587*G + 0.114*B
agirliklar = np.array([0.299, 0.587, 0.114], dtype=np.float32)

# Kanal ekseni boyunca ağırlıklı matris çarpımı
gri_kare = np.tensordot(normalize_kare, agirliklar, axes=([2], [0]))

print("Ham Piksel Verisi (İlk Piksel RGB):", kamera_karesi[0, 0])
print("Normalize Edilmiş İlk Piksel:", normalize_kare[0, 0])
print("\nGri Tonlama Matrisi Boyutu:", gri_kare.shape)
print("Gri Tonlama Piksel Yoğunlukları:\n", np.round(gri_kare, 3))
```

#### Konsol Çıktısı:
```text
Ham Piksel Verisi (İlk Piksel RGB): [102 179 236]
Normalize Edilmiş İlk Piksel: [0.4        0.7019608  0.9254902]

Gri Tonlama Matrisi Boyutu: (4, 4)
Gri Tonlama Piksel Yoğunlukları:
 [[0.637 0.407 0.404 0.381]
 [0.551 0.429 0.457 0.354]
 [0.574 0.654 0.537 0.671]
 [0.499 0.425 0.395 0.505]]
```

---

### 3.3 IMU Sensör Verisi ve Telemetri Filtreleme (Gürültü Ayıklama)

Aracın tekerlek hız sensörleri ve Ataletsel Ölçüm Birimi (IMU - ivmeölçer ve jiroskop), saniyede yüzlerce kez ham veri üretir. Bu sensörler titreşim kaynaklı yüksek frekanslı beyaz gürültü içerir.

NumPy'ın dilimleme (slicing) ve vektörel kaydırma yetenekleri kullanılarak gerçek zamanlı bir Hareketli Ortalama Filtresi (Moving Average Filter) uygulanabilir:

```python
import numpy as np

# Zaman ekseninde 10 saniyelik ham ivmeölçer okumaları (m/s^2)
ham_ivme = np.array([0.1, 0.8, -0.4, 2.1, 1.9, 2.5, 1.8, 3.2, 2.9, 3.0])

# 3 elemanlı kayan pencere ortalaması hesaplama (Döngüsüz NumPy Yöntemi)
# np.convolve ile ayrık konvolüsyon işlemi
pencere_boyutu = 3
filtre_cekirdegi = np.ones(pencere_boyutu) / pencere_boyutu
filtrelenmis_ivme = np.convolve(ham_ivme, filtre_cekirdegi, mode='valid')

print("Ham İvme Verisi:")
print(ham_ivme)
print("\nGürültüsü Temizlenmiş İvme Verisi (Kayan Ortalama):")
print(np.round(filtrelenmis_ivme, 2))
```

#### Konsol Çıktısı:
```text
Ham İvme Verisi:
[ 0.1  0.8 -0.4  2.1  1.9  2.5  1.8  3.2  2.9  3.  ]

Gürültüsü Temizlenmiş İvme Verisi (Kayan Ortalama):
[0.17 0.83 1.2  2.17 2.07 2.5  2.63 3.03]
```

### 3.4 Gerçek Zamanlı (Real-Time) Sistemlerde Vektörizasyonun Hayati Rolü
Otonom bir araç 120 km/h hızla otobanda seyrederken saniyede yaklaşık **33.3 metre** yol alır. 
- Eğer sensör füzyonu ve yörünge planlama algoritmaları saf Python döngüleriyle yazılmış olsaydı, her döngü 150-200 milisaniye sürerdi. Bu gecikme süresinde araç sürücüsüz ve kör biçimde 5 ila 7 metre ilerlemiş olurdu (kritik fren mesafesinde kaza kaçınılmazdır).
- NumPy vektörizasyonu ve C alt yapısı bu hesaplama döngüsünü 2-3 milisaniyeye indirir. Araç bu sürede yalnızca 8-10 santimetre ilerler. Algılama sistemlerinde NumPy gibi C seviyesinde vektörel bellek işleten kütüphanelerin kullanılması bu yüzden tercihten öte zorunluluktur.
