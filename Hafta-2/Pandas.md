# Pandas Çalışma ve Uygulama Notları
 
> **Konu:** Yapılandırılmış Veri Analizi, Zaman Serileri ve Veri Manipülasyonu  
> **Kütüphane:** `pandas` (Python Data Analysis Library)

---

## 1. Temel Tanım ve Kullanım Amacı

### 1.1 Pandas Nedir ve Hangi Problemleri Çözer?
Pandas, Python ekosisteminde yapılandırılmış (structured / tabular) ve zaman serisi (time-series) verilerini analiz etmek, temizlemek, dönüştürmek ve keşfetmek için kullanılan en yaygın veri manipülasyon kütüphanesidir. İsmi, ekonometrideki *"Panel Data"* (Panel Verisi) teriminden ve *"Python Data Analysis"* ifadesinden türetilmiştir.

Sayısal hesaplamada NumPy mükemmel olsa da pratik veri bilimi ve yapay zeka projelerinde veriler saf sayılardan ibaret değildir. Veriler genellikle:
- Sütun başlıklarına (ad, soyad, sensör_tipi, sıcaklık vb.) sahiptir.
- Satır indeksleri taşır (tarih-zaman damgaları, ürün kimlik kodları vb.).
- Farklı veri tiplerini (aynı tabloda metin, tamsayı, ondalıklı sayı, boolean) bir arada barındırır.
- Boşluklar, sensör arızalarından kaynaklanan eksik (`NaN`/`None`) gözlemler içerir.

NumPy dizileri homojen (tek veri tipi) olmak zorunda olduğundan ve sütun isimleriyle doğrudan semantik ilişki kuramadığından bu tip karmaşık tablosal işlerde hantal kalır. Pandas, SQL tablolarının ve Excel sayfalarının esnekliğini NumPy'ın işlemci seviyesindeki hesaplama hızıyla birleştirerek bu problemi çözer.

---

### 1.2 Saf Python ve NumPy'a Göre Avantajları

1. **Etiketli Eksen İndekslemesi (Label-based Indexing):**  
   NumPy'da 3. sütunu almak için hafızada onun indeksini (`data[:, 2]`) bilmek zorundasınız. Pandas'ta ise veriye doğrudan sütun adı üzerinden (`df["motor_sicakligi"]`) erişilir. Bu, kodun okunabilirliğini ve hata ayıklama kolaylığını artırır.
2. **Heterojen Veri Yönetimi:**  
   Tek bir veri çerçevesinde (DataFrame) bir sütun `string` (araç plakası), diğeri `int` (araç hızı), bir diğeri `datetime` (log zamanı) ve sonuncusu `bool` (otonom_mod_aktif) olabilir. Bellek yönetimi her sütun için arka planda en uygun NumPy `dtype` dizisiyle ayrı ayrı optimize edilir.
3. **Kayıp Veri Yönetimi (Missing Data Handling):**  
   Sensör arızası veya ağ kopması nedeniyle kaydedilemeyen gözlemleri tespit etmek, silmek (`dropna`) ya da bilimsel yöntemlerle doldurmak (`fillna`, enterpolasyon) saf Python'da satırlarca kod gerektirirken Pandas'ta tek satırlık vektörel metotlarla halledilir.
4. **İlişkisel Veri Birleştirme (Join/Merge/Concat):**  
   Tıpkı SQL'deki `INNER JOIN`, `LEFT JOIN` mantığı gibi birden çok tablodan gelen verileri ortak bir anahtar (Primary Key / Foreign Key) üzerinden saniyeler içinde birleştirebilir.

---

### 1.3 Yapay Zeka ve Veri Analitiği Perspektifinden Önemi
Yapay zeka modellerinin başarısı, beslendikleri verinin kalitesine ve doğru yapılandırılmasına bağlıdır:
- **Öznitelik Mühendisliği (Feature Engineering):** Makine öğrenimi algoritmalarına girdi sağlamak için zaman serisi kaydırmaları (`shift`), fark alma (`diff`) ve istatistiksel dönüşümlerin uygulanması.
- **Model Öncesi Veri Temizleme:** Sensör arızalarından kaynaklanan gürültülü ve eksik gözlemlerin ayıklanması, kategorik değişkenlerin dönüştürülmesi ve anomali tespiti.
- **Zaman Serisi ve Telemetri Analizi:** Otonom sistemlerden, robotik sensörlerden ve test araçlarından akan milyonlarca satırlık zaman damgalı verinin performans metriklerine dönüştürülmesi.

Bu analitik süreçlerde veriyi hızlıca filtrelemek, özet tablolar (pivot table) üretmek ve eksik verileri ayıklamak için Pandas temel standarttır.

---

## 2. Temel Fonksiyonlar ve Yapılar

```python
# Kütüphanelerin standart içe aktarımı
import pandas as pd
import numpy as np
```

---

### 2.1 `DataFrame` ve `Series` Arasındaki Fark

Pandas iki temel veri yapısına dayanır:
- **`Series` (Seri):** Tek boyutlu, homojen etiketli dizi nesnesidir. Tek bir sütundan oluşur. Hem bir değerler listesi (NumPy dizisi) hem de bunlara karşılık gelen bir indeks (`index`) taşır.
- **`DataFrame` (Veri Çerçevesi):** İki boyutlu, sütunları heterojen veri tipleri tutabilen, satır ve sütun etiketlerine sahip tablosal veri yapısıdır. Aslında aynı indeksi paylaşan birden çok `Series` nesnesinin yan yana gelmesinden oluşan bir koleksiyondur.

#### Kod Örneği:
```python
import pandas as pd

# 1. Tek Boyutlu Series Oluşturma
hiz_serisi = pd.Series([55.4, 62.1, 58.7, 70.2], name="arac_hizi", index=["t0", "t1", "t2", "t3"])
print("Pandas Series Nesnesi:")
print(hiz_serisi)
print("Veri Tipi:", type(hiz_serisi))

# 2. İki Boyutlu DataFrame Oluşturma (Sözlük kullanarak)
surus_verisi = {
    "zaman_sn": [0, 1, 2, 3],
    "hiz_kmh": [55.4, 62.1, 58.7, 70.2],
    "engel_mesafesi_m": [45.0, 38.5, 31.2, 22.0],
    "otonom_aktif": [True, True, True, False]
}
df_surus = pd.DataFrame(surus_verisi)
print("\nPandas DataFrame Nesnesi:")
print(df_surus)

# DataFrame'den tek sütun çekildiğinde Series elde edilir:
tek_sutun = df_surus["hiz_kmh"]
print("\nDataFrame'den çekilen sütunun tipi:", type(tek_sutun))
```

#### Konsol Çıktısı:
```text
Pandas Series Nesnesi:
t0    55.4
t1    62.1
t2    58.7
t3    70.2
Name: arac_hizi, dtype: float64
Veri Tipi: <class 'pandas.core.series.Series'>

Pandas DataFrame Nesnesi:
   zaman_sn  hiz_kmh  engel_mesafesi_m  otonom_aktif
0         0     55.4              45.0          True
1         1     62.1              38.5          True
2         2     58.7              31.2          True
3         3     70.2              22.0         False

DataFrame'den çekilen sütunun tipi: <class 'pandas.core.series.Series'>
```

#### Sık Yapılan Hatalar ve Çözümü:
- **Tek Köşeli vs Çift Köşeli Parantez:**  
  `df['hiz_kmh']` çağrısı tek boyutlu bir `Series` döndürürken, `df[['hiz_kmh']]` çağrısı tek sütunlu bir `DataFrame` döndürür. Boyut uyuşmazlığına dikkat edilmelidir; matris işlemi veya sütun bazlı manipülasyonlarda bu ayrım çok önemlidir.

---

### 2.2 Veri Okuma: `read_csv()` ve `read_excel()`

Disk üzerindeki yapılandırılmış dosyaları doğrudan Pandas DataFrame nesnesine yükler.

#### Önemli Parametreler:
- `filepath_or_buffer`: Dosya yolu (`str`).
- `sep` / `delimiter`: Sütun ayırıcı karakter (Varsayılan: `,`). Türkiye bölgesel ayarlarında Excel dosyaları noktalı virgül (`;`) ürettiği için `sep=';'` belirtmek hayat kurtarır.
- `header`: Hangi satırın sütun ismi olarak kabul edileceği (Varsayılan: `0`). Başlık yoksa `header=None` verilir.
- `index_col`: Tablonun satır indeksi yapılacak sütunun adı veya indeksi.
- `usecols`: Bellekten tasarruf etmek için yalnızca belirli sütunları okumayı sağlar (örn: `usecols=["zaman", "hiz"]`).
- `parse_dates`: Zaman damgalarını string yerine `pd.Timestamp` nesnesine dönüştürmek için kullanılır.
- `sheet_name` *(sadece `read_excel`)*: Okunacak Excel sayfasının adı veya sıra numarası.

#### Kod Örneği:
```python
import pandas as pd
import io

# Örnek CSV içeriği (Can Bus telemetri kütüğü simülasyonu)
csv_icerik = """timestamp,vites,direksiyon_acisi,hata_kodu
2026-11-21 14:00:00,D,1.2,0
2026-11-21 14:00:01,D,0.8,0
2026-11-21 14:00:02,N,-3.5,102
"""

# io.StringIO ile disk yerine bellekten okuma simülasyonu
df_telemetri = pd.read_csv(
    io.StringIO(csv_icerik),
    sep=",",
    parse_dates=["timestamp"],
    usecols=["timestamp", "vites", "direksiyon_acisi"]
)

print(df_telemetri)
print("\nSütun Tipleri:")
print(df_telemetri.dtypes)
```

#### Konsol Çıktısı:
```text
            timestamp vites  direksiyon_acisi
0 2026-11-21 14:00:00     D               1.2
1 2026-11-21 14:00:01     D               0.8
2 2026-11-21 14:00:02     N              -3.5

Sütun Tipleri:
timestamp           datetime64[ns]
vites                       object
direksiyon_acisi           float64
dtype: object
```

#### Sık Yapılan Hatalar ve Çözümü:
- **`FileNotFoundError`:** Dosya yolunu yazarken Windows ters eğik çizgilerini (`\`) doğrudan kullanmak (`C:\data\test.csv`) kaçış dizisi (escape character) hatasına yol açar.  
  *Çözüm:* Yolun başına `r` koyarak raw string yapın (`r"C:\data\test.csv"`) veya düz eğik çizgi (`"C:/data/test.csv"`) kullanın.
- **Karakter Kodlaması (`UnicodeDecodeError`):** Türkçe karakterler içeren dosyalarda `encoding='utf-8'` veya `encoding='iso-8859-9'` parametresi verilmelidir.

---

### 2.3 İndeksleme ve Filtreleme: `loc` ve `iloc`

Pandas'ta verilere erişirken ve filtreleme yaparken kullanılan iki temel indeksleyici vardır:
- `loc` (*Label-based*): **Etiket / İsim bazlıdır.** Satır ve sütun isimlerine göre arama yapar. En önemli özelliği: Dilimleme (slicing) yapıldığında **bitiş değeri de DAHİLDİR!**
- `iloc` (*Integer position-based*): **Tamsayı pozisyon bazlıdır.** NumPy gibi 0'dan başlayan indeks sıralamasına göre çalışır. Dilimleme yapıldığında **bitiş değeri HARİÇTİR!**

#### Kod Örneği:
```python
import pandas as pd

df = pd.DataFrame({
    "hiz": [45, 60, 85, 110, 30],
    "mesafe": [120, 95, 45, 18, 150],
    "durum": ["normal", "normal", "uyari", "acil_fren", "normal"]
}, index=["arac_A", "arac_B", "arac_C", "arac_D", "arac_E"])

print("Orijinal Veri Çerçevesi:")
print(df)

# 1. iloc ile pozisyon bazlı seçim: 1. ve 2. satırlar (indeks 1:3), ilk 2 sütun (0:2)
print("\niloc[1:3, 0:2] Sonucu:")
print(df.iloc[1:3, 0:2])

# 2. loc ile etiket bazlı seçim: 'arac_B'den 'arac_D'ye kadar (D dahil!), 'hiz' ve 'durum' sütunları
print("\nloc['arac_B':'arac_D', ['hiz', 'durum']] Sonucu:")
print(df.loc["arac_B":"arac_D", ["hiz", "durum"]])

# 3. loc ile Koşullu Filtreleme (Boolean Masking): Hızı 70'ten büyük olanların mesafe ve durumları
print("\nKoşullu Filtreleme (hiz > 70):")
kritik_araclar = df.loc[df["hiz"] > 70, ["hiz", "mesafe", "durum"]]
print(kritik_araclar)
```

#### Konsol Çıktısı:
```text
Orijinal Veri Çerçevesi:
        hiz  mesafe      durum
arac_A   45     120     normal
arac_B   60      95     normal
arac_C   85      45      uyari
arac_D  110      18  acil_fren
arac_E   30     150     normal

iloc[1:3, 0:2] Sonucu:
        hiz  mesafe
arac_B   60      95
arac_C   85      45

loc['arac_B':'arac_D', ['hiz', 'durum']] Sonucu:
        hiz      durum
arac_B   60     normal
arac_C   85      uyari
arac_D  110  acil_fren

Koşullu Filtreleme (hiz > 70):
        hiz  mesafe      durum
arac_C   85      45      uyari
arac_D  110      18  acil_fren
```

#### Sık Yapılan Hatalar ve Çözümü:
- **`SettingWithCopyWarning` Hatası:** `df[df['hiz'] > 70]['durum'] = 'kritik'` şeklinde zincirleme indeksleme (chained indexing) yapıp değer değiştirmeye çalışırsanız Pandas uyarı verir; çünkü bir kopya mı yoksa orijinal veri mi güncellendi garanti edilemez.  
  *Çözüm:* Değer güncellerken mutlaka doğrudan `df.loc[df['hiz'] > 70, 'durum'] = 'kritik'` kalıbı kullanılmalıdır.

---

### 2.4 Kayıp Veri Yönetimi: `dropna()` ve `fillna()`

Gerçek saha verilerinde sensörlerin sinyal kaybetmesi veya veri iletim hataları nedeniyle `NaN` (*Not a Number*) değerleri oluşur.

#### a) `dropna()`: Eksik Değer İçeren Satır/Sütunları Silme
- `axis`: 0 ise satırları, 1 ise sütunları siler (Varsayılan: 0).
- `how`: `'any'` ise en az bir NaN varsa siler; `'all'` ise satırdaki TÜM elemanlar NaN ise siler.
- `subset`: Yalnızca belirli sütunlardaki eksikliklere bakarak filtreleme yapmayı sağlar.

#### b) `fillna()`: Eksik Değerleri Belirli Bir Mantıkla Doldurma
- `value`: Sabit bir değer (örneğin 0) veya istatistiksel bir değer (ortalama, medyan).
- `method`: `'bfill'` (backward fill - arkadaki değeri kopyala) veya `'ffill'` (forward fill - öndeki son geçerli değeri kopyala - sensör zaman serilerinde çok kullanılır).

#### Kod Örneği:
```python
import pandas as pd
import numpy as np

veriler = {
    "zaman": [1, 2, 3, 4, 5],
    "lidar_mesafe": [12.4, np.nan, np.nan, 8.2, 5.1],
    "kamera_guvenlik_skoru": [0.95, 0.88, np.nan, 0.91, 0.96]
}
df = pd.DataFrame(veriler)
print("Eksik Veri İçeren Tablo:")
print(df)

# Eksik verileri kontrol etme
print("\nSütun Bazında NaN Sayısı:")
print(df.isna().sum())

# 1. dropna ile herhangi bir NaN içeren satırları atma
df_silinmis = df.dropna()
print("\ndropna() Sonrası:")
print(df_silinmis)

# 2. fillna ile lidar eksiklerini ileri taşıma (ffill), kamera skorunu ortalamayla doldurma
df_doldurulmus = df.copy()
df_doldurulmus["lidar_mesafe"] = df_doldurulmus["lidar_mesafe"].ffill()
df_doldurulmus["kamera_guvenlik_skoru"] = df_doldurulmus["kamera_guvenlik_skoru"].fillna(
    df_doldurulmus["kamera_guvenlik_skoru"].mean()
)

print("\nfillna() Sonrası:")
print(df_doldurulmus)
```

#### Konsol Çıktısı:
```text
Eksik Veri İçeren Tablo:
   zaman  lidar_mesafe  kamera_guvenlik_skoru
0      1          12.4                   0.95
1      2           NaN                   0.88
2      3           NaN                    NaN
3      4           8.2                   0.91
4      5           5.1                   0.96

Sütun Bazında NaN Sayısı:
zaman                    0
lidar_mesafe             2
kamera_guvenlik_skoru    1
dtype: int64

dropna() Sonrası:
   zaman  lidar_mesafe  kamera_guvenlik_skoru
0      1          12.4                   0.95
3      4           8.2                   0.91
4      5           5.1                   0.96

fillna() Sonrası:
   zaman  lidar_mesafe  kamera_guvenlik_skoru
0      1          12.4                  0.950
1      2          12.4                  0.880
2      3          12.4                  0.925
3      4           8.2                  0.910
4      5           5.1                  0.960
```

#### Sık Yapılan Hatalar ve Çözümü:
- **İndeks Bozulması:** `dropna()` yapıldıktan sonra satırlar silinir ancak satır indeksleri (0, 3, 4 şeklinde) boşluklu kalır. Bu durum ileride döngü veya `iloc` işlemlerinde mantıksal hatalara yol açar.  
  *Çözüm:* Silme işleminden sonra `df.dropna().reset_index(drop=True)` kullanarak indeksleri tekrar 0, 1, 2... şeklinde sıfırlamak en iyi veri işleme pratiğidir.

---

### 2.5 Gruplama ve Toplulaştırma: `groupby()`

SQL'deki `GROUP BY` ifadesinin birebir karşılığıdır. "Split-Apply-Combine" (Böl-Uygula-Birleştir) prensibiyle çalışır:
1. Veriyi belirli bir veya birkaç kategorik sütunun değerlerine göre alt kümelere **böler**.
2. Her bir alt kümeye bir toplulaştırma fonksiyonu (`mean`, `sum`, `std`, `max`, `min` vb.) **uygular**.
3. Çıkan sonuçları tek bir özet tabloda **birleştirir**.

#### Önemli Parametreler:
- `by`: Gruplamanın yapılacağı sütun adı veya sütunlar listesi.
- `as_index`: Gruplama sütununun sonuç tablosunda indeks mi (`True`) yoksa normal sütun mu (`False`) olacağını belirler.

#### Kod Örneği:
```python
import pandas as pd

surus_kayitlari = {
    "surus_modu": ["Otonom", "Manuel", "Otonom", "Otonom", "Manuel", "Manuel"],
    "yol_tipi": ["Sehir_Ici", "Sehir_Ici", "Otoyol", "Otoyol", "Sehir_Ici", "Otoyol"],
    "ortalama_hiz": [35.0, 42.0, 115.0, 118.0, 38.0, 125.0],
    "enerji_tuketimi_kwh": [14.2, 18.5, 21.0, 19.8, 17.9, 24.2]
}
df_surus = pd.DataFrame(surus_kayitlari)

# Sürüş moduna göre ortalama tüketim ve hız
ozet_mod = df_surus.groupby("surus_modu")[["ortalama_hiz", "enerji_tuketimi_kwh"]].mean()
print("Sürüş Moduna Göre Ortalama Değerler:")
print(ozet_mod)

# Çoklu gruplama ve birden fazla istatistik hesabı (.agg() kullanımı)
ayrintili_analiz = df_surus.groupby(["surus_modu", "yol_tipi"]).agg({
    "ortalama_hiz": ["mean", "max"],
    "enerji_tuketimi_kwh": ["mean", "std"]
})
print("\nÇok Seviyeli Toplulaştırma Analizi:")
print(ayrintili_analiz)
```

#### Konsol Çıktısı:
```text
Sürüş Moduna Göre Ortalama Değerler:
            ortalama_hiz  enerji_tuketimi_kwh
surus_modu                                   
Manuel         68.333333            20.200000
Otonom         89.333333            18.333333

Çok Seviyeli Toplulaştırma Analizi:
                     ortalama_hiz      enerji_tuketimi_kwh          
                             mean  max                mean       std
surus_modu yol_tipi                                                 
Manuel     Otoyol           125.0  125               24.20       NaN
           Sehir_Ici         40.0   42               18.20  0.424264
Otonom     Otoyol           116.5  118               20.40  0.848528
           Sehir_Ici         35.0   35               14.20       NaN
```

---

### 2.6 Betimsel İstatistik Özeti: `describe()`

Veri kümesindeki sayısal sütunların merkezi eğilim, yayılım ve dağılım ölçülerini tek seferde hesaplayan en pratik keşifsel veri analizi (EDA) fonksiyonudur.

Hesapladığı Metrikler:
- `count`: Boş (NaN) olmayan gözlem sayısı.
- `mean`: Aritmetik ortalama.
- `std`: Örneklem standart sapması ($s$).
- `min`: Minimum değer.
- `%25` (Q1): Birinci kartil (verinin ilk %25'lik sınır değeri).
- `%50` (Medyan / Q2): Ortanca değer.
- `%75` (Q3): Üçüncü kartil.
- `max`: Maksimum değer.

#### Kod Örneği:
```python
import pandas as pd

telemetri = pd.DataFrame({
    "hiz_kmh": [50, 52, 48, 55, 120, 53, 51], # 120 aykırı değer (outlier)
    "direksiyon_tork": [1.5, 1.6, 1.4, 1.5, 1.7, 1.5, 1.4],
    "surucu_durumu": ["dikkatli", "dikkatli", "uykulu", "dikkatli", "dikkatli", "dikkatli", "dikkatli"]
})

# Sadece sayısal sütunların istatistiksel özeti
print("Sayısal Sütunlar describe():")
print(telemetri.describe())

# Kategorik sütunları da analize dahil etme
print("\nTüm Sütunlar describe(include='all'):")
print(telemetri.describe(include='all'))
```

#### Konsol Çıktısı:
```text
Sayısal Sütunlar describe():
          hiz_kmh  direksiyon_tork
count    7.000000         7.000000
mean    61.285714         1.514286
std     25.966095         0.106904
min     48.000000         1.400000
25%     50.500000         1.450000
50%     52.000000         1.500000
75%     54.000000         1.550000
max    120.000000         1.700000

Tüm Sütunlar describe(include='all'):
           hiz_kmh  direksiyon_tork surucu_durumu
count     7.000000         7.000000             7
unique         NaN              NaN             2
top            NaN              NaN      dikkatli
freq           NaN              NaN             6
mean     61.285714         1.514286           NaN
std      25.966095         0.106904           NaN
min      48.000000         1.400000           NaN
25%      50.500000         1.450000           NaN
50%      52.000000         1.500000           NaN
75%      54.000000         1.550000           NaN
max     120.000000         1.700000           NaN
```

#### İstatistiksel Yorum Notu:
Çıktıya baktığımızda `hiz_kmh` sütununda medyan (%50) 52 iken ortalamanın 61.28'e çıktığı görülüyor. Bu durum sağa çarpık bir dağılımı ve veri setinde (`120` gibi) bariz aykırı değerlerin (outliers) bulunduğunu haber verir.

---

### 2.7 Sıralama İşlemleri: `sort_values()`

Tabloyu bir veya birden fazla sütunun değerlerine göre artan (ascending) veya azalan (descending) sırada yeniden dizer.

#### Önemli Parametreler:
- `by`: Sıralamanın yapılacağı sütun adı veya sütunlar listesi.
- `ascending`: Küçükten büyüğe mi (`True` - varsayılan), yoksa büyükten küçüğe mi (`False`) sıralanacağı. Çoklu sütunda liste olarak verilebilir.
- `na_position`: `NaN` değerlerin nereye konulacağı (`'last'` sonuncu, `'first'` birinci).

#### Kod Örneği:
```python
import pandas as pd

filo = pd.DataFrame({
    "arac_id": ["Oto_1", "Oto_2", "Oto_3", "Oto_4", "Oto_5"],
    "batarya_yuzdesi": [85, 20, 95, 20, 45],
    "gorev_mesafesi_km": [120, 80, 210, 40, 15]
})

# 1. Bataryası en düşükten en yükseğe tek sütun sıralama
print("Bataryaya Göre Sıralı (Küçükten Büyüğe):")
print(filo.sort_values(by="batarya_yuzdesi"))

# 2. Çoklu sütun sıralama: Önce bataryaya göre artan, eşitlik durumunda mesafeye göre azalan
print("\nÇoklu Kriter Sıralaması (Batarya Artan, Mesafe Azalan):")
print(filo.sort_values(by=["batarya_yuzdesi", "gorev_mesafesi_km"], ascending=[True, False]))
```

#### Konsol Çıktısı:
```text
Bataryaya Göre Sıralı (Küçükten Büyüğe):
  arac_id  batarya_yuzdesi  gorev_mesafesi_km
1   Oto_2               20                 80
3   Oto_4               20                 40
4   Oto_5               45                 15
0   Oto_1               85                120
2   Oto_3               95                210

Çoklu Kriter Sıralaması (Batarya Artan, Mesafe Azalan):
  arac_id  batarya_yuzdesi  gorev_mesafesi_km
1   Oto_2               20                 80
3   Oto_4               20                 40
4   Oto_5               45                 15
0   Oto_1               85                120
2   Oto_3               95                210
```

---

## 3. Otonom Araçlarda Kullanım Örnekleri

Otonom araçların Ar-Ge aşamalarında, test filolarının yönetilmesinde ve gerçek zamanlı kaydedilen kara kutu (black-box) telemetri analizlerinde Pandas merkezi bir omurgadır.

---

### 3.1 CAN Bus Telemetri Loglarının Zaman Serisi Analizi

Modern bir otonom araçta motor, fren aktüatörleri, direksiyon motoru ve sensörler Controller Area Network (CAN Bus) protokolü üzerinden haberleşir. Bu veri akışı saniyede binlerce satırlık CSV veya Parquet dosyaları olarak diske yazılır.

#### Senaryo: Sürüş Esnasındaki Ani Hız Değişimlerinin Hesaplanması
Aracın hız profilini analiz ederek ani ivmelenme ve sert fren anlarını tespit etmek için zaman damgalı veriler Pandas ile işlenir:

```python
import pandas as pd
import numpy as np

# Simüle edilmiş 10 Hz (saniyede 10 örnek) telemetri verisi
zaman_damgalari = pd.date_range("2026-11-21 15:00:00", periods=6, freq="100ms")
telemetri_verisi = pd.DataFrame({
    "timestamp": zaman_damgalari,
    "arac_hizi_kmh": [80.0, 79.5, 78.0, 65.0, 40.0, 20.0], # Ani frenleme senaryosu
    "fren_basinci_bar": [0.0, 0.0, 5.0, 25.0, 45.0, 30.0]
})

telemetri_verisi.set_index("timestamp", inplace=True)

# 1. Hızın birinci türevi (İvme değişimi / Fark hesabı)
# diff() fonksiyonu bir önceki satırla olan farkı alır
telemetri_verisi["hiz_degisimi_kmh"] = telemetri_verisi["arac_hizi_kmh"].diff()

# İvmenin m/s^2 cinsinden yaklaşık hesabı (100 ms = 0.1 saniye)
telemetri_verisi["ivme_ms2"] = (telemetri_verisi["hiz_degisimi_kmh"] / 3.6) / 0.1

print("CAN Bus Telemetri Zaman Serisi:")
print(telemetri_verisi[["arac_hizi_kmh", "fren_basinci_bar", "ivme_ms2"]])
```

#### Konsol Çıktısı:
```text
CAN Bus Telemetri Zaman Serisi:
                         arac_hizi_kmh  fren_basinci_bar  ivme_ms2
timestamp                                                         
2026-11-21 15:00:00.000           80.0               0.0       NaN
2026-11-21 15:00:00.100           79.5               0.0 -1.388889
2026-11-21 15:00:00.200           78.0               5.0 -4.166667
2026-11-21 15:00:00.300           65.0              25.0 -36.111111
2026-11-21 15:00:00.400           40.0              45.0 -69.444444
2026-11-21 15:00:00.500           20.0              30.0 -55.555556
```
Analiz sonucu incelendiğinde, 15:00:00.300 anından itibaren ivmenin negatif yönde hızla tırmandığı ve acil fren manevrasının tetiklendiği açıkça raporlanır.

---

### 3.2 Güvenlik İhlali ve Kritik Anomali Filtreleme

Otonom sürüş testlerinde "Disengagement" adı verilen (otonom sistemin kontrolü insana devrettiği veya acil duruma düştüğü) anlar incelenir. 

#### Senaryo: Yüksek Hızda Şerit Takip Sapması ve Engel İhlali
Güvenlik kuralı: "Hız > 70 km/h iken ön engel mesafesi 25 metrenin altına düşmüşse VEYA şeritten sapma payı 40 cm'yi aşmışsa 'KRİTİK_İHLAL' olarak etiketle."

```python
import pandas as pd

log_tablosu = pd.DataFrame({
    "ornek_id": [101, 102, 103, 104, 105],
    "hiz_kmh": [75.0, 82.0, 60.0, 90.0, 45.0],
    "on_engel_m": [35.0, 18.5, 12.0, 22.0, 8.0],
    "serit_sapma_cm": [12.0, 15.0, 45.0, 48.0, 10.0]
})

# Pandas vektörel mantıksal operatörleri: & (VE), | (VEYA)
tehlike_maskesi = (log_tablosu["hiz_kmh"] > 70) & (
    (log_tablosu["on_engel_m"] < 25) | (log_tablosu["serit_sapma_cm"] > 40)
)

log_tablosu["guvenlik_durumu"] = "GUVENLI"
log_tablosu.loc[tehlike_maskesi, "guvenlik_durumu"] = "KRITIK_IHLAL"

print("Kritik İhlal Tespit Raporu:")
print(log_tablosu)
```

#### Konsol Çıktısı:
```text
Kritik İhlal Tespit Raporu:
   ornek_id  hiz_kmh  on_engel_m  serit_sapma_cm guvenlik_durumu
0       101     75.0        35.0            12.0         GUVENLI
1       102     82.0        18.5            15.0    KRITIK_IHLAL
2       103     60.0        12.0            45.0         GUVENLI
3       104     90.0        22.0            48.0    KRITIK_IHLAL
4       105     45.0         8.0            10.0         GUVENLI
```

---

### 3.3 Filo Performansı ve Otonom vs Manuel Mod Kıyaslaması

Bir otomotiv şirketinin 50 araçlık test filosunun verileri toplandığında, otonom sürüş algoritmalarının sürücü konforuna ve enerji tüketimine etkisi `groupby()` ile irdelenir:

```python
import pandas as pd

filo_verisi = pd.DataFrame({
    "arac_model": ["Model_X", "Model_X", "Model_Y", "Model_Y", "Model_X", "Model_Y"],
    "surus_modu": ["Otonom", "Manuel", "Otonom", "Manuel", "Otonom", "Otonom"],
    "ortalama_tuketim_wh_km": [165, 190, 158, 182, 162, 155],
    "ani_direksiyon_hareketi": [2, 14, 1, 11, 3, 0] # Sürücü konfor göstergesi
})

karsilastirma = filo_verisi.groupby("surus_modu").agg({
    "ortalama_tuketim_wh_km": "mean",
    "ani_direksiyon_hareketi": ["mean", "max"]
})

print("Otonom ve Manuel Sürüş Kıyaslama Tablosu:")
print(karsilastirma)
```

#### Konsol Çıktısı:
```text
Otonom ve Manuel Sürüş Kıyaslama Tablosu:
           ortalama_tuketim_wh_km ani_direksiyon_hareketi    
                             mean                    mean max
surus_modu                                                   
Manuel                      186.0                    12.5  14
Otonom                      160.0                     1.5   3
```
Tablo gösteriyor ki otonom mod hem tüketimi 186'dan 160 Wh/km'ye düşürmüş hem de ani direksiyon düzeltmelerini minimize ederek yolcu konforunu artırmıştır.

---

### 3.4 Sensör Kesintisi ve Tünel Girişi (Kayıp Veri Tamamlama)

Otonom araç bir tünele girdiğinde GPS ve hücresel bağlantı kopar, konum ve hız verilerinde boşluklar (`NaN`) oluşur. Bu veriler çevrimdışı işlenirken veya rota analizinde `interpolate(method='time')` veya doğrusal enterpolasyonla tamamlanır:

```python
import pandas as pd
import numpy as np

zaman = pd.date_range("2026-11-21 16:30:00", periods=5, freq="1s")
gps_log = pd.DataFrame({
    "hiz_kmh": [82.0, np.nan, np.nan, 80.5, 80.0] # Tünelde kaybolan 2 saniyelik okuma
}, index=zaman)

# Doğrusal Enterpolasyon (Linear Interpolation) ile eksik veriyi tamamlama
gps_log["tamamlanmis_hiz"] = gps_log["hiz_kmh"].interpolate(method="linear")

print("GPS Kesintisi ve Enterpolasyon Sonucu:")
print(gps_log)
```

#### Konsol Çıktısı:
```text
GPS Kesintisi ve Enterpolasyon Sonucu:
                     hiz_kmh  tamamlanmis_hiz
2026-11-21 16:30:00     82.0             82.0
2026-11-21 16:30:01      NaN             81.5
2026-11-21 16:30:02      NaN             81.0
2026-11-21 16:30:03     80.5             80.5
2026-11-21 16:30:04     80.0             80.0
```
Bu yöntem sayesinde tünel boyunca hız sıfır kabul edilip hata üretilmesi önlenir ve simülasyon sürekliliği sağlanır.
