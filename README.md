# BMM4111 Makine Öğrenmesi – Dönem Ödevi

**Bir Veri Kümesi, Üç Problem: Sınıflandırma, Regresyon ve Kümeleme**

Balıkesir Üniversitesi, Bilgisayar Mühendisliği Bölümü

Bu depo, Sephora ürün verisi üzerinde aynı veri kümesinden üç farklı makine öğrenmesi problemini çözen çalışmanın kodunu içerir.

| Görev | Hedef | Soru |
|---|---|---|
| Sınıflandırma | `sephora_exclusive` | Ürün yalnızca Sephora'da mı satılıyor? (0/1) |
| Regresyon | `price_usd` | Ürünün fiyatı kaç dolar? |
| Kümeleme | – (hedef yok) | Ürünler hangi doğal gruplara ayrılıyor? |

## Veri kaynağı

- **Veri kümesi:** Sephora Products and Skincare Reviews (Kaggle, kullanıcı: nadyinky)
- **Bağlantı:** https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews
- **Kullanılan dosya:** yalnızca `product_info.csv` (8494 ürün, 27 sütun)

Veri, defterin içinde `kagglehub` ile otomatik olarak indirilir; ayrıca bir dosya yüklemeye gerek yoktur.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `ML_Donem_Odevi.ipynb` | Tüm çalışmanın bulunduğu Colab defteri |
| `README.md` | Bu dosya |

## Çalıştırma adımları

1. https://colab.research.google.com adresine gidin.
2. **Dosya → Not defterini aç → GitHub** sekmesine bu deponun adresini yapıştırın ve `ML_Donem_Odevi.ipynb` dosyasını seçin.
   (Alternatif: dosyayı bilgisayara indirip **Dosya → Not defterini yükle** ile açın.)
3. **Çalışma zamanı → Tümünü çalıştır** seçeneğine tıklayın.
4. İlk hücre veriyi Kaggle'dan indirir. Tüm defterin çalışması yaklaşık 7–8 dakika sürer.

Gerekli kütüphaneler (pandas, numpy, scikit-learn, matplotlib, seaborn, kagglehub) Colab'da hazır bulunur; eksik olursa defter `kagglehub`'ı kendisi kurar.

## Defterin bölümleri

1. **Veri tanıma:** eksik, aykırı ve tutarsız değerler; sütun planı
2. **Sınıflandırma:** Random Forest ve ANN (MLP); nöron/katman sayısı, `alpha` ve aktivasyon fonksiyonu denemeleri; 5 katlı tabakalı çapraz doğrulama; karmaşıklık matrisi ve metrikler
3. **Regresyon:** Doğrusal Regresyon ve Random Forest (log dönüşümlü hedef); MAE, MSE, RMSE, R², MAPE; gerçek–tahmin grafiği
4. **Kümeleme:** K-Means; dirsek yöntemi ve silhouette ile küme sayısı seçimi; kümelerin yorumu

## Ana sonuçlar

| Görev | En iyi model | Test sonucu |
|---|---|---|
| Sınıflandırma | Random Forest | F1 = 0,809 (baseline: 0,000) |
| Regresyon | Random Forest (log) | R² = 0,613, MAE = 15,03 $ (baseline MAE: 30,99 $) |
| Kümeleme | K-Means, k = 5 | Silhouette = 0,296 |

## Deney tasarımı ve veri sızıntısı önlemleri

- Veri, ön işlemeden **önce** %80 eğitim / %20 test olarak bölünmüştür (sınıflandırmada tabakalı).
- Eksik değer doldurma, log dönüşümü, ölçekleme ve one-hot kodlama `Pipeline` içinde yapılır; parametreler yalnız eğitim verisinden öğrenilir.
- Model seçimi yalnız eğitim kümesinde çapraz doğrulama ile yapılır; test kümesi en sonda bir kez kullanılır.
- Fiyattan türetilmiş sütunlar (`sale_price_usd`, `value_price_usd`, `child_min_price`, `child_max_price`) sızıntıyı önlemek için çıkarılmıştır.
- Bir görevin hedefi diğer görevde özellik olarak kullanılmamıştır.
- Tüm rastgele işlemlerde `SEED = 42` kullanılmıştır; sonuçlar her çalıştırmada aynıdır.
