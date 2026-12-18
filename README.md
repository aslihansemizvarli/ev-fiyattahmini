# İstanbul Ev Fiyatı Tahmini – Regresyon Projesi

İstanbul'un 6 ilçesindeki (Ataşehir, Beşiktaş, Kadıköy, Maltepe, Pendik, Üsküdar) ev ilanlarından **satış fiyatını tahmin eden** bir makine öğrenmesi çalışması.

Proje veri temizlemeden model karşılaştırmasına kadar uçtan uca bir regresyon sürecini kapsıyor. Aykırı ilanlar veriden **silinmedi**; bunun yerine aykırı değerlere dayanıklı bir model (Huber regresyonu) kullanıldı.

![Final model grafikleri](final_grafikler.png)

## Sonuç

| Model | Test MAPE | CV MAPE | R² |
|---|---|---|---|
| Doğrusal regresyon (ham fiyat) | 18,5% | 17,2% | 0,76 |
| Doğrusal regresyon (log-log) | 9,2% | 8,6% | 0,81 |
| **Huber regresyonu (log-log)** | **8,9%** | **8,4%** | **0,81** |
| Gradient Boosting | 11,2% | 10,7% | 0,79 |
| Random Forest | 12,7% | 12,2% | 0,78 |
| Karar ağacı (derinlik 8) | 18,7% | 18,4% | 0,68 |

En iyi model, ev fiyatını **ortalama %8,9 hatayla** tahmin ediyor. Evlerin yaklaşık üçte ikisi gerçek fiyatın ±%10'u içinde tahmin ediliyor.

## Veri

- 2450 ilan, 26 sütun (alan, oda, bina yaşı, kat, asansör, site, aidat, ısınma, otopark, tapu durumu, ulaşım ve okul/hastane uzaklıkları, fiyat vb.)
- Temizlik sonrası 2400 ilan

> Veri dosyası (`ev_fiyat_uygulama.xlsx`) bu depoda yer almıyor. Defteri çalıştırmak için dosyayı defterle aynı klasöre koyman gerekiyor.

## Yapılan adımlar

**1. Veri temizliği**
- `semt` sütunundaki 28 farklı yazım (`KADIKÖY`, `kadıköy`, `Kadikoy`, `Kadıköy ` …) 6 ilçeye indirildi.
- 50 tekrar eden satır silindi.
- Aynı bilgiyi taşıyan sütunlar (`cephe`, `gunes_durumu` ↔ `gunes_saati`) ayıklandı.

**2. Keşifsel veri analizi**
- Fiyat sağa çarpık (çarpıklık 2,1). Bu yüzden modelde log(fiyat) kullanıldı.
- m² fiyatının en güçlü belirleyicisi ilçe. Beşiktaş'ta m² fiyatı Pendik'in yaklaşık 2,7 katı.
- Site içi evlerin fiyat priminin büyük kısmı, bu evlerin daha yeni olmasından geliyor (karıştırıcı değişken).
- Asansörün etkisi kata bağlı. Asansörsüz binalarda her kat m² fiyatını yaklaşık %3,5 düşürüyor.
- İlçe içinde 30 aykırı ilan tespit edildi (ilçe medyanının 1,7–5,4 katı). Bunlar silinmedi.

**3. Özellik mühendisliği**
- `log(fiyat)` ve `log(m2)`: Alan esnekliği ≈ 1, yani fiyat alanla orantılı.
- `asansorsuz_kat = (asansör yok) × kat`: asansör ve kat arasındaki etkileşim.
- `deprem_yonetmeligi`, bina yaşıyla birlikte tutuldu: 1998 öncesi binalarda ayrı bir fiyat düşüşü var.

**4. Çıkarılan sütunlar**
- `tapu_harci`: **veri sızıntısı**. Fiyatın %4'ü ve satıştan sonra hesaplanıyor. Modele girince R² = 1,00 çıkıyor, bu yüzden çıkarıldı.
- `brut_m2` (m² ile r = 0,998), `oda`, `toplam_kat`, `aidat`, `kapici`, `hastaneye_km`, `kapi_no`: ek bilgi taşımıyor ya da fiyatla ilişkisi yok.

**5. Modelleme**
- %80 eğitim / %20 test ayrımı ve 5×3 tekrarlı çapraz doğrulama
- Metrikler: MAE, RMSE, R², MAPE
- Doğrusal, Huber, karar ağacı (derinlik taramasıyla), Random Forest ve Gradient Boosting karşılaştırıldı.

## Öne çıkan bulgular

- **Doğru dönüşüm, karmaşık modelden daha çok kazandırdı.** log-log dönüşümü MAPE'yi %18,5'ten %9,2'ye indirdi. Ağaç tabanlı modeller bu sonucu geçemedi, çünkü fiyatın yapısı çarpımsal ve düzgün.
- **Aykırı ilanlar R²'yi düşürüyor, MAPE'yi pek etkilemiyor.** Test setindeki 8 aykırı ilanın hatası yaklaşık %60. Diğer ilanlarda MAPE yaklaşık %8.
- **Karar ağacında derinlik arttıkça** eğitim hatası sıfıra iniyor ama test hatası 8. derinlikten sonra yeniden artıyor (aşırı öğrenme).

## Nasıl çalıştırılır?

**Google Colab ile (önerilen)**
1. `ev_fiyat_aykirili_analiz.ipynb` dosyasını Colab'da aç.
2. Sol paneldeki 📁 simgesinden `ev_fiyat_uygulama.xlsx` dosyasını yükle.
3. **Çalışma zamanı → Tümünü çalıştır**

**Kendi bilgisayarında**
```bash
pip install -r requirements.txt
jupyter notebook ev_fiyat_aykirili_analiz.ipynb
```

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `ev_fiyat_aykirili_analiz.ipynb` | Tüm analiz ve modeller (Colab defteri) |
| `final_grafikler.png` | Final modelin özet grafikleri |
| `requirements.txt` | Gerekli Python kütüphaneleri |

## Kullanılan araçlar

Python, pandas, NumPy, scikit-learn, Matplotlib, Google Colab
