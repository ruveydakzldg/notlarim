# Matplotlib Çalışma ve Uygulama Notları

> **Konu:** Bilimsel Veri Görselleştirme, Çoklu Grafik Mimarisi ve Raporlama  
> **Kütüphane:** `matplotlib.pyplot`

---

## 1. Temel Tanım ve Kullanım Amacı

### 1.1 Matplotlib Nedir ve Hangi Problemleri Çözer?
Matplotlib, Python programlama dilinde 2 boyutlu (ve temel 3 boyutlu) statik, hareketli veya etkileşimli grafikler oluşturmak için geliştirilmiş en köklü görselleştirme kütüphanesidir. 2003 yılında John D. Hunter tarafından, MATLAB ortamının grafik çizim araçlarını açık kaynaklı Python dünyasına kazandırmak amacıyla başlatılmıştır.

Veri analizinde, yapay zeka ve robotik sistemlerde ham sayılar tek başlarına bir anlam ifade etmez. Yüz binlerce satırlık sensör logu, telemetri kayıtları veya model ağırlıkları sadece tablolarda incelendiğinde:
- Gizli kalmış desenler (patterns),
- Zaman içindeki döngüsel dalgalanmalar (seasonality/trends),
- Kritik güvenlik sınırlarını aşan aykırı değerler (anomalies / outliers),
- Değişkenler arasındaki doğrusal veya eğrisel ilişkiler (korelasyon)

kolayca gözden kaçar. Matplotlib, ham sayı dizilerini insan beyninin anında kavrayabileceği geometrik çizgilere, renk haritalarına ve dağılım grafiklerine dönüştürerek karar vericilere somut analitik kanıtlar sunar.

---

### 1.2 Neden Öğrenmemiz Gerekiyor ve Mimarisi Nasıldır?
Python ekosisteminde Seaborn, Plotly veya Bokeh gibi daha üst seviye kütüphaneler bulunsa da bunların tamamı arka planda Matplotlib'in temel nesne mimarisini kullanır veya ona dayanır. Matplotlib'i kavramadan diğer görselleştirme araçlarını özelleştirmek veya karmaşık mühendislik şablonları tasarlamak mümkün değildir.

Matplotlib iki farklı programlama arayüzü (API) sunar:
1. **Pyplot (MATLAB Stili Durum Bilgili Arayüz):** `plt.plot()`, `plt.title()` gibi doğrudan fonksiyon çağrılarıyla çalışır. Hızlı karalamalar ve basit tekil grafikler için uygundur.
2. **Nesne Yönelimli Arayüz (Object-Oriented / OO API):** `fig, ax = plt.subplots()` kalıbıyla grafik penceresi (`Figure`) ve çizim alanlarının (`Axes`) açıkça nesne olarak tanımlandığı yöntemdir. Çoklu panelli gösterge panelleri (dashboards), karmaşık eksen kontrolleri ve profesyonel mühendislik raporları için **kesinlikle tercih edilmesi gereken yöntemdir.**

---

### 1.3 Yapay Zeka ve Veri Bilimi Açısından Önemi
- **Model Performansı ve Kayıp Eğrileri (Loss Curves):** Yapay zeka ve derin öğrenme modellerinin eğitim/doğrulama döngülerindeki hata oranlarının zaman ekseninde görselleştirilmesi.
- **Kalıntı ve Hata Dağılımları:** Regresyon ve sınıflandırma modellerinin tahmin başarılarının, doğruluk eğrilerinin ve hata histogramlarının incelenmesi.
- **Sensör Füzyonu ve Telemetri Takibi:** Otonom sistemlerden gelen çok boyutlu sinyallerin (kamera, LiDAR, radar, IMU) anlık değişimlerinin ve gecikme dağılımlarının görsel olarak izlenmesi.

---

## 2. Temel Fonksiyonlar ve Yapılar

```python
# Kütüphanelerin standart içe aktarımı
import matplotlib.pyplot as plt
import numpy as np
```

---

### 2.1 Mimarinin Temeli: `Figure` ve `Axes` Mantığı

Matplotlib'de başarılı çizim yapmanın anahtarı hiyerarşik nesne yapısını doğru kavramaktır. Bu yapı bir ressamın atölyesine benzer:
- **`Figure` (Tuval / Çerçeve):** Çizimin yapılacağı ana penceredir. Sayfanın kendisidir. Boyutu (`figsize`), çözünürlüğü (`dpi`) ve arka plan rengi buraya aittir. İçinde bir veya birden fazla bağımsız grafik alanı barındırabilir.
- **`Axes` (Çizim / Koordinat Düzlemi):** Figure üzerindeki her bir bağımsız grafik alanıdır. $X$ ve $Y$ eksenlerini, ızgarayı, başlığı, çizgileri ve verinin kendisini bu nesne yönetir. (Dikkat: Çoğul gibi görünse de tek bir çizim alanına tekil olarak `ax` denir).
- **`Axis` (Eksen Çizgisi):** Sayı doğrusunu, eksen üzerindeki çentikleri (ticks) ve sınırları belirler.

#### Kod Örneği (Nesne Yönelimli Yaklaşım):
```python
import matplotlib.pyplot as plt
import numpy as np

# 1. Tuval (Figure) ve Çizim Alanı (Axes) oluşturma
fig, ax = plt.subplots(figsize=(8, 4), dpi=100)

x = np.linspace(0, 10, 100)
y = np.sin(x)

# 2. Doğrudan 'ax' nesnesi üzerinden çizim yapma
ax.plot(x, y, color="royalblue", linewidth=2.0, label="Sensör Sinyali")

# 3. 'ax' üzerinden grafik özelliklerini belirleme
ax.set_title("Otonom Araç Direksiyon Açısı Sinüs Dalgası", fontsize=12, pad=10)
ax.set_xlabel("Zaman (saniye)", fontsize=10)
ax.set_ylabel("Açı (radyan)", fontsize=10)
ax.grid(True, linestyle="--", alpha=0.6)
ax.legend(loc="upper right")

# Grafiğin ekranda gösterilmesi
plt.show()
```

#### Konsol Çıktısı / Grafik Sonucu:
```text
[Açılan pencerede genişliği 8, yüksekliği 4 inç olan, 0-10 saniye aralığında 
kesintisiz mavi sinüs dalgası, kesikli ızgaraları ve sağ üst köşesinde 
'Sensör Sinyali' etiketi bulunan profesyonel bir grafik penceresi oluşturulur.]
```

#### Sık Yapılan Hatalar ve Çözümü:
- **`plt.` ile `ax.` Metotlarının Karıştırılması:** Pyplot arayüzünde `plt.xlabel("...")` yazılırken, OO arayüzde `ax.set_xlabel("...")` yazılır. `ax.xlabel()` yazmak `AttributeError: 'Axes' object has no attribute 'xlabel'` hatası üretir. `set_` önekine dikkat edilmelidir.

---

### 2.2 Çizgi Grafiği: `plot()`

Sürekli verileri, telemetri akışlarını ve zaman serilerini göstermek için en sık başvurulan grafiktir. Verilen $(x, y)$ noktalarını düz çizgilerle birbirine bağlar.

#### Önemli Parametreler:
- `x`, `y`: Çizilecek verilerin dizi veya listeleri.
- `color` / `c`: Çizgi rengi (`'red'`, `'#FF5733'`, `'blue'`, `'green'`).
- `linestyle` / `ls`: Çizgi stili (`'-'` düz, `'--'` kesikli, `':'` noktalı, `'-.'` çizgi-nokta).
- `linewidth` / `lw`: Çizgi kalınlığı (float değer, örn: `2.5`).
- `marker`: Veri noktalarına konulacak işaretçi (`'o'` daire, `'s'` kare, `'^'` üçgen, `'x'` çarpı).
- `markersize` / `ms`: İşaretçilerin piksel boyutu.
- `label`: Grafiğin lejantında (legend) görünecek isim.

#### Kod Örneği:
```python
import matplotlib.pyplot as plt
import numpy as np

zaman = np.arange(0, 10, 1) # 0'dan 9'a saniyeler
hiz = np.array([0, 15, 35, 50, 65, 75, 80, 80, 75, 60])

fig, ax = plt.subplots(figsize=(7, 4))

ax.plot(
    zaman, hiz,
    color="crimson",
    linestyle="--",
    linewidth=2.2,
    marker="o",
    markersize=6,
    markerfacecolor="yellow",
    markeredgecolor="black",
    label="Araç Hızı (km/h)"
)

ax.set_title("0-100 Hızlanma ve Seyir Profili")
ax.set_xlabel("Süre (s)")
ax.set_ylabel("Hız (km/h)")
ax.grid(True)
ax.legend()
plt.show()
```

#### Konsol Çıktısı / Grafik Sonucu:
```text
[Kırmızı kesikli çizgi üzerinde, sarı dolgulu ve siyah kenarlıklı dairelerle 
işaretlenmiş 10 ölçüm noktası olan hız-zaman grafiği ekrana basılır.]
```

---

### 2.3 Saçılım (Nokta) Grafiği: `scatter()`

İki sürekli değişken arasındaki korelasyonu, kümelenmeleri ve anormallikleri gözlemlemek için kullanılır. `plot()` gibi noktaları birbirine bağlamaz; her gözlemi uzayda bağımsız bir nokta olarak çizer.

#### Önemli Parametreler:
- `x`, `y`: Noktaların koordinatları.
- `s`: Nokta boyutu (tek bir sayı veya her nokta için ayrı bir dizi verilebilir).
- `c`: Nokta rengi (tek bir renk veya üçüncü bir değişkene göre renk gradyanı oluşturacak sayı dizisi).
- `cmap`: Renk haritası (`'viridis'`, `'plasma'`, `'coolwarm'`, `'jet'`).
- `alpha`: Saydamlık derecesi (0.0 tamamen şeffaf, 1.0 opak). Çakışan yoğun noktaları görmede kritiktir.
- `edgecolors`: Noktaların dış çerçeve rengi.

#### Kod Örneği:
```python
import matplotlib.pyplot as plt
import numpy as np

np.random.seed(42)
ornek_sayisi = 60

# LiDAR tespit verisi simülasyonu
engel_mesafesi = np.random.uniform(5, 50, ornek_sayisi) # X ekseni (metre)
arac_hizi = np.random.uniform(20, 110, ornek_sayisi)    # Y ekseni (km/h)
# Çarpışma riski puanı (mesafe az ve hız yüksekse risk büyük)
risk_puani = (arac_hizi / engel_mesafesi) * 5

fig, ax = plt.subplots(figsize=(8, 5))

sacilim = ax.scatter(
    engel_mesafesi, arac_hizi,
    s=risk_puani * 8,            # Nokta boyutu riske göre büyür
    c=risk_puani,                # Renk riske göre değişir
    cmap="plasma",
    alpha=0.8,
    edgecolors="black"
)

# Renk çubuğu (Colorbar) ekleme
cbar = fig.colorbar(sacilim, ax=ax)
cbar.set_label("Hesaplanan Çarpışma Riski Katsayısı")

ax.set_title("Engel Mesafesi - Hız ve Çarpışma Riski Dağılımı")
ax.set_xlabel("LiDAR Mesafe (metre)")
ax.set_ylabel("Hız (km/h)")
ax.grid(True, linestyle=":")
plt.show()
```

#### Konsol Çıktısı / Grafik Sonucu:
```text
[Sol üst köşede (düşük mesafe, yüksek hız) büyük ve sarı/parlak renkte yüksek riskli 
noktaların, sağ alt köşede ise küçük ve mor renkte güvenli noktaların kümelendiği, 
yanında renk ölçeği bulunan bir saçılım grafiği üretilir.]
```

---

### 2.4 Sütun (Bar) Grafiği: `bar()`

Kategorik değişkenlerin metriklerini, sınıflar arası karşılaştırmaları veya ayrık zaman periyotlarındaki toplamları kıyaslamak için dikey dikdörtgen sütunlar çizer. (Yatay sütunlar için `barh()` kullanılır).

#### Önemli Parametreler:
- `x`: Kategorilerin isimleri veya ayrık koordinatları.
- `height`: Sütunların yükseklikleri (sayısal değerler).
- `width`: Sütun genişliği (Varsayılan: 0.8).
- `color`: Sütunların dolgu rengi.
- `edgecolor`: Sütun kenarlık rengi.
- `yerr`: Sütun tepesine hata çubuğu (standart hata / sapma) eklemek için kullanılır.

#### Kod Örneği:
```python
import matplotlib.pyplot as plt
import numpy as np

sensorler = ["Ön Kamera", "Sağ Radar", "Sol Radar", "Tavan LiDAR", "Arka Ultrasonik"]
ortalama_gecikme_ms = [32.4, 12.1, 11.8, 48.6, 8.5]
standart_sapma = [3.2, 1.1, 0.9, 5.4, 0.7]

fig, ax = plt.subplots(figsize=(8, 4.5))

cubuklar = ax.bar(
    sensorler,
    ortalama_gecikme_ms,
    yerr=standart_sapma,
    capsize=5, # Hata çubuklarının ucundaki yatay çizgi boyutu
    color="steelblue",
    edgecolor="navy",
    width=0.6
)

# Sütunların tepesine sayısal değerleri yazdırma
for cubuk in cubuklar:
    yükseklik = cubuk.get_height()
    ax.annotate(f"{yükseklik:.1f} ms",
                xy=(cubuk.get_x() + cubuk.get_width() / 2, yükseklik),
                xytext=(0, 8), textcoords="offset points",
                ha="center", va="bottom", fontsize=9, fontweight="bold")

ax.set_title("Otonom Araç Sensör Veri İletim Gecikmeleri (Latency)")
ax.set_ylabel("Gecikme Süresi (milisaniye)")
ax.set_ylim(0, 65) # Yazıların sığması için üst sınırı esnettik
ax.grid(axis="y", linestyle="--", alpha=0.7)
plt.show()
```

#### Konsol Çıktısı / Grafik Sonucu:
```text
[5 farklı sensörün gecikme sürelerini gösteren, tepelerinde standart sapma 
çentikleri ve kesin milisaniye değerleri etiketlenmiş sütun grafiği çizilir.]
```

---

### 2.5 Histogram Grafiği: `hist()`

Sürekli bir sayısal değişkenin frekans dağılımını (olasılık yoğunluğunu) görselleştirmek için kullanılır. Veri aralığını eşit genişlikte "sepetlere" (bins) böler ve her sepete kaç adet gözlem düştüğünü sayarak dikey çubuklar halinde çizer.

#### Önemli Parametreler:
- `x`: Dağılımı incelenecek tek boyutlu sayısal veri dizisi.
- `bins`: Verinin kaç eşit aralığa bölüneceği (tamsayı) veya aralık sınırlarının listesi.
- `density`: `True` yapılırsa y ekseni gözlem sayısını değil, olasılık yoğunluğunu (alanı 1'e normalize ederek) gösterir.
- `cumulative`: `True` yapılırsa birikimli frekans (Kümülatif dağılım) çizer.
- `edgecolor`: Çubukların birbirine karışmaması için kenar çizgisi rengi (genellikle `'black'`).

#### Kod Örneği:
```python
import matplotlib.pyplot as plt
import numpy as np

# Şerit takip kamerasının merkez çizgiden milimetre cinsinden sapma ölçümleri
# Normal dağılım simülasyonu: Ortalama 0 mm, Standart Sapma 15 mm, 1000 örnek
np.random.seed(101)
serit_sapmalari = np.random.normal(loc=0.0, scale=15.0, size=1000)

fig, ax = plt.subplots(figsize=(8, 4.5))

n, bins, patches = ax.hist(
    serit_sapmalari,
    bins=30,
    color="mediumseagreen",
    edgecolor="black",
    alpha=0.75,
    density=False
)

# Kritik güvenlik sınır çizgilerini grafiğe ekleme (+- 30 mm tolerans)
ax.axvline(-30, color="red", linestyle="--", linewidth=2, label="Alt Tolerans Sınırı (-30 mm)")
ax.axvline(30, color="red", linestyle="--", linewidth=2, label="Üst Tolerans Sınırı (+30 mm)")
ax.axvline(0, color="black", linestyle="-", linewidth=1.2, label="Hedef Merkez")

ax.set_title("Otonom Sürüş Şerit İçi Konum Sapma Histogramı (N=1000)")
ax.set_xlabel("Merkezden Sapma Miktarı (mm)")
ax.set_ylabel("Gözlem Sayısı (Frekans)")
ax.legend(loc="upper right")
ax.grid(True, linestyle=":", alpha=0.6)
plt.show()
```

#### Konsol Çıktısı / Grafik Sonucu:
```text
[0 mm merkezli çan eğrisi şeklinde 30 çubuklu bir histogram oluşur; 
-30 mm ve +30 mm noktalarındaki kırmızı kesikli dikey sınırlar tolerans aşımı 
yapan aykırı değerleri net biçimde ayırır.]
```

---

### 2.6 Grafik Başlığı, Eksen Etiketleri ve Izgara Yönetimi

Bir mühendislik grafiği birimler, başlıklar ve referans çizgileri olmadan hiçbir değer taşımaz.

- `ax.set_title("Başlık", fontsize=..., fontweight=..., pad=...)`: Grafiğin ana başlığını belirler. `pad` başlık ile grafik arasındaki piksel boşluğudur.
- `ax.set_xlabel("Ad (Birim)")`, `ax.set_ylabel("Ad (Birim)")`: Eksenlerin neyi temsil ettiğini ve fiziksel birimini açıklar.
- `ax.grid(True, which='both', linestyle='--', alpha=0.5)`: Izgara ekler. `axis='x'` veya `axis='y'` ile sadece tek bir yöne ızgara konulabilir.
- `ax.legend()`: Çizimlerde belirtilen `label` parametrelerini bir kutu içinde gösterir. `loc='best'`, `'upper left'`, `'lower right'` ile konumu ayarlanır.
- `ax.set_xlim(min, max)` / `ax.set_ylim(min, max)`: Eksen sınırlarını manuel sabitlemek için kullanılır.

#### Sık Yapılan Hatalar ve Çözümü:
- **Birim Belirtmeme Hatası:** Y eksenine sadece `Hız` yazmak kabul edilemez bir mühendislik hatasıdır (`km/h` mi yoksa `m/s` mi?). Mutlaka `Hız (km/h)` formatında birim yazılmalıdır.
- **Lejantın Grafiği Örtmesi:** Lejant kutusu çizginin üzerine binerse `ax.legend(loc='upper right')` ile boş bir köşeye taşınmalı veya `bbox_to_anchor=(1.05, 1)` ile grafik dışına çıkarılmalıdır.

---

### 2.7 Çoklu Grafik Mimarisi: `subplot()` ve `subplots()`

Aynı pencere içinde alt alta veya yan yana birden çok grafik çizmek için `plt.subplots(nrows, ncols)` yapısı kullanılır.

#### Önemli Parametreler:
- `nrows`: Satır sayısı.
- `ncols`: Sütun sayısı.
- `sharex` / `sharey`: Eksenleri ortak kilitleme (Zaman serilerinde `sharex=True` yapmak zoom ve kaydırmada iki grafiği senkronize tutar).
- `figsize`: Toplam pencere boyutu `(genişlik, yükseklik)`.

#### İndeksleme Mantığı:
- `plt.subplots(2, 1)` çağrıldığında `ax` tek boyutlu 2 elemanlı bir dizidir (`ax[0]`, `ax[1]`).
- `plt.subplots(2, 2)` çağrıldığında `ax` 2x2 boyutlu bir matristir (`ax[0, 0]`, `ax[0, 1]`, `ax[1, 0]`, `ax[1, 1]`).

#### Kod Örneği:
```python
import matplotlib.pyplot as plt
import numpy as np

t = np.linspace(0, 5, 200)
hiz = 20 * np.exp(-0.4 * t) * np.sin(3 * t) + 50
direksiyon_acisi = 15 * np.cos(2 * t)

# 2 Satır, 1 Sütunluk senkronize çizim alanı
fig, axes = plt.subplots(nrows=2, ncols=1, figsize=(9, 6), sharex=True)

# Üst Panel: ax[0]
axes[0].plot(t, hiz, color="firebrick", linewidth=1.8)
axes[0].set_title("Otonom Araç Dinamikleri Telemetri Ekranı")
axes[0].set_ylabel("Hız (km/h)")
axes[0].grid(True)

# Alt Panel: ax[1]
axes[1].plot(t, direksiyon_acisi, color="darkorange", linewidth=1.8, linestyle="-.")
axes[1].set_xlabel("Zaman (saniye)")
axes[1].set_ylabel("Direksiyon Açısı (°)")
axes[1].grid(True)

# Grafikler arasındaki etiketlerin birbirine girmesini engelleyen sihirli komut
plt.tight_layout()
plt.show()
```

#### Konsol Çıktısı / Grafik Sonucu:
```text
[Tek bir pencerede dikey olarak alt alta yerleşmiş, X eksenleri senkronize, 
üstte hız salınımını, altta direksiyon manevrasını gösteren iki panelli dashboard üretilir.]
```

#### Sık Yapılan Hatalar ve Çözümü:
- **`plt.tight_layout()` Unutulması:** Çoklu grafiklerde üstteki grafiğin X ekseni yazıları ile alttaki grafiğin başlığı üst üste biner. Çizim tamamlanıp `plt.show()` demeden hemen önce `plt.tight_layout()` çağrılmalıdır.
- **`plt.savefig()` Tuzağı:** Grafiği dosyaya kaydederken `plt.show()` komutundan SONRA `plt.savefig("grafik.png")` çağrılırsa boş beyaz bir resim kaydedilir! Çünkü `show()` pencere kapandığında çizim hafızasını temizler. Doğru sıralama: Önce `savefig`, sonra `show` olmalıdır.

---

## 3. Otonom Araçlarda Kullanım Örnekleri

---

### 3.1 Kuş Bakışı (Bird's Eye View - BEV) LiDAR Haritalama

LiDAR sensörünün tespit ettiği engeller, aracın merkezde bulunduğu $(0,0)$ koordinat düzleminde `scatter()` ile iki boyutlu kuş bakışı haritaya dökülür:

```python
import matplotlib.pyplot as plt
import numpy as np

np.random.seed(42)
# Sensörün gördüğü 80 adet engel yansıması
radyal_mesafe = np.random.uniform(3, 40, 80) # metre
aci_derece = np.random.uniform(-60, 60, 80)   # aracın ön görüş açısı (-60° ile +60° arası)
aci_rad = np.deg2rad(aci_derece)

# Kutupsal koordinattan Kartezyen (X, Y) koordinatına geçiş
x_kordinat = radyal_mesafe * np.sin(aci_rad) # Yanal konum (sağ-sol)
y_kordinat = radyal_mesafe * np.cos(aci_rad) # İleri mesafe

fig, ax = plt.subplots(figsize=(7, 7))

# Engelleri mesafeye göre renklendirerek çizme
harita = ax.scatter(x_kordinat, y_kordinat, c=y_kordinat, cmap="RdYlGn_r", s=50, edgecolors="black")

# Aracın kendi gövdesini (orijin) temsil etme
ax.plot(0, 0, marker="s", markersize=14, color="blue", label="Otonom Araç Gövdesi")

# Güvenlik acil fren çemberi (10 metre yarıçap)
guvenlik_cemberi = plt.Circle((0, 0), 10, color="red", fill=False, linestyle="--", linewidth=1.5, label="Acil Frenleme Çemberi (10m)")
ax.add_patch(guvenlik_cemberi)

ax.set_title("LiDAR Kuş Bakışı (BEV) Engel Tespit Radarı")
ax.set_xlabel("Yanal Sapma X (m)")
ax.set_ylabel("İleri Mesafe Y (m)")
ax.set_xlim(-30, 30)
ax.set_ylim(-5, 45)
ax.grid(True, linestyle=":")
ax.legend(loc="upper left")
plt.colorbar(harita, ax=ax, label="İleri Uzaklık (m)")
plt.show()
```

#### Konsol Çıktısı:
```text
[Aracın mavi kare ile merkezde olduğu, 10 metre yarıçaplı kırmızı acil fren 
çemberinin bulunduğu ve engellerin yakınlığına göre kırmızıdan yeşile 
renklendirildiği 2D radar ekranı oluşturulur.]
```

---

### 3.2 Planlanan Referans Rota ile Gerçekleşen Yörünge Kıyaslaması

Yol planlama (Path Planning) algoritmasının hesapladığı ideal eğri ile aracın Model Öngörülü Kontrol (MPC) sonrasında tekerleklerinin izlediği gerçek yörünge `plot()` ile üst üste bindirilerek sapma analizi yapılır:

```python
import matplotlib.pyplot as plt
import numpy as np

x_yol = np.linspace(0, 100, 200)
# İdeal şerit değiştirme S-eğrisi yörüngesi
y_ideal = 3.5 / (1 + np.exp(-0.1 * (x_yol - 50)))

# Gerçekleşen araç yörüngesi (hafif eylemsizlik gecikmesi ve sensör gürültüsüyle)
np.random.seed(7)
y_gercek = 3.5 / (1 + np.exp(-0.09 * (x_yol - 52))) + np.random.normal(0, 0.05, 200)

fig, ax = plt.subplots(figsize=(10, 4))

ax.plot(x_yol, y_ideal, "k--", linewidth=2.0, label="İdeal Planlanan Rota (Hedef)")
ax.plot(x_yol, y_gercek, "b-", linewidth=1.5, label="Gerçekleşen Araç Konumu (GPS/Odometri)")

# İki rota arasındaki yanal sapmayı gölgelendirme
ax.fill_between(x_yol, y_ideal, y_gercek, color="gray", alpha=0.3, label="Yanal Takip Hatası (Cross-Track Error)")

ax.set_title("Otonom Şerit Değiştirme Yörünge Takip Analizi")
ax.set_xlabel("Boyuna İlerleme Mesafesi (metre)")
ax.set_ylabel("Yanal Konum (metre)")
ax.set_ylim(-0.5, 4.5)
ax.grid(True)
ax.legend()
plt.tight_layout()
plt.show()
```

---

### 3.3 Sensör Füzyonu Çevrim Süresi (Loop Latency) Histogramı

Otonom sürüş bilgisayarı her döngüde sensörleri okur, haritalar ve direksiyon kararı verir. Bu döngü süresinin 50 ms (20 Hz) altında kalması hedeflenir:

```python
import matplotlib.pyplot as plt
import numpy as np

np.random.seed(99)
# Normal çalışma zamanları + arada işletim sistemi kaynaklı gecikmeler (outliers)
gecikmeler = np.concatenate([
    np.random.normal(loc=28, scale=4, size=1800),
    np.random.uniform(45, 62, size=50) # Beklenmedik gecikme tepe noktaları
])

fig, ax = plt.subplots(figsize=(8, 4.5))

ax.hist(gecikmeler, bins=40, color="darkcyan", edgecolor="white", alpha=0.85)
ax.axvline(50, color="crimson", linestyle="--", linewidth=2.5, label="Maksimum Kabul Edilebilir Limit (50 ms)")

ax.set_title("Otonom Kontrol Döngüsü İşlem Süresi Dağılımı (N=1850)")
ax.set_xlabel("Döngü Süresi (ms)")
ax.set_ylabel("Tekrar Sayısı")
ax.legend()
ax.grid(axis="y", linestyle="--", alpha=0.6)
plt.show()
```
Bu histogram sayesinde sistem mühendisleri 50 milisaniyeyi aşan kritik gecikmelerin tüm döngülerin yüzde kaçını oluşturduğunu görsel olarak anında tespit edip gerçek zamanlı işletim sistemi (RTOS) çekirdeğini optimize eder.
