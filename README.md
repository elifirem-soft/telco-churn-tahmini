# Telco Müşteri Terk (Churn) Tahmini: Makine Öğrenmesi ile Müşteri Kaybı Analizi

Bir telekomünikasyon şirketinin müşterilerinin hizmeti bırakıp bırakmayacağını (churn) tahmin eden bir makine öğrenmesi projesi. Proje; veri temizleme, keşifsel veri analizi, üç farklı modelin karşılaştırılması ve etkileşimli bir tahmin fonksiyonundan oluşur.

## Projenin Amacı

Yeni müşteri kazanmak, mevcut müşteriyi elde tutmaktan genellikle daha pahalıdır. Bu projede amaç, hizmeti bırakma ihtimali yüksek müşterileri önceden tespit etmek ve bu müşterilerin hangi özelliklerinin terk etme ile ilişkili olduğunu anlamaktır.

## Veri Seti

- **Kaynak:** IBM Telco Customer Churn veri seti
- **Boyut:** 7043 müşteri, 21 sütun
- **Hedef değişken:** `Churn` (müşteri hizmeti bıraktı mı?)
- **Sınıf dağılımı:** Müşterilerin yaklaşık **%26,5**'i hizmeti bırakmıştır (dengesiz veri)

Notebook, veriyi önce Google Drive'dan okumayı dener. Dosya bulunamazsa veriyi otomatik olarak internetten indirir, bu yüzden ek bir dosya indirmeniz gerekmez.

## Yöntem

## 1. Veri temizleme
- `TotalCharges` sütunu metin olarak tutulduğu için sayısala çevrildi. Bu sırada 11 gizli boş değer ortaya çıktı.
- Bu 11 müşterinin tamamı henüz fatura ödememiş yeni müşteriler olduğu için boş değerler **0** ile dolduruldu.

## 2. Keşifsel veri analizi
Cinsiyet, sözleşme türü, ödeme yöntemi ve internet hizmeti türüne göre terk oranları hesaplandı ve grafiklerle gösterildi. Abonelik süresine (tenure) göre müşteri dağılımı incelendi.

## 3. Özellik hazırlama
- **Gerçekten sıralı** değişken (`Contract`: aylık < 1 yıllık < 2 yıllık) ve **ikili** değişken (`gender`) sayısal koda çevrildi.
- **Sırası olmayan** değişkenler (`InternetService`, `TechSupport`, `PaymentMethod`) **one-hot encoding** ile dönüştürüldü. Böylece modelin kategoriler arasında olmayan bir sıra varsaymasının önüne geçildi.
- Sonuçta 13 özellik kullanıldı.

## 4. Modelleme
Veri, churn oranı korunacak şekilde (`stratify`) %80 eğitim ve %20 test olarak ayrıldı. Üç model eğitildi:

| Model | Not |
|---|---|
| Karar Ağacı | `max_depth=3` |
| Lojistik Regresyon | `StandardScaler` ile ölçeklenmiş özellikler |
| Random Forest | 200 ağaç, `min_samples_leaf=5` |

Sınıf dengesizliği nedeniyle üç modelde de `class_weight="balanced"` kullanıldı.

## 5. Değerlendirme
Veri dengesiz olduğu için yalnızca accuracy'ye değil, **precision, recall, F1 ve ROC-AUC** değerlerine ve karışıklık matrislerine bakıldı. Herkese "kalır" diyen bir modelin bile %73,5 accuracy alacağı unutulmamalıdır.

### Sonuçlar

Test seti üzerindeki sonuçlar (churn sınıfı için):

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Karar Ağacı | 0,746 | 0,514 | 0,783 | 0,621 | 0,816 |
| Lojistik Regresyon | 0,730 | 0,495 | 0,799 | 0,611 | 0,839 |
| Random Forest | 0,769 | 0,550 | 0,719 | 0,623 | 0,838 |

> Referans: Her müşteriye "kalır" diyen bir modelin accuracy değeri 0,735'tir.

- Lojistik Regresyon ve Random Forest ROC-AUC bakımından neredeyse aynı performansı gösterdi (0,839 ve 0,838).
- Lojistik Regresyon terk edecek müşterileri yakalamada en iyisi oldu (recall 0,80). Random Forest ise daha az yanlış alarm üretti (precision 0,55).
- Hangi modelin seçileceği, terk eden müşterileri kaçırmanın mı yoksa gereksiz alarmın mı daha maliyetli olduğuna bağlıdır.

### Öne Çıkan Bulgular

- **Sözleşme türü** en belirleyici özelliktir. Terk oranı aylık sözleşmede %42,7, bir yıllıkta %11,3, iki yıllıkta %2,8'dir. Karar ağacında özellik önemi %73 ile `Contract`'a aittir.
- **Elektronik çek** ile ödeme yapan müşterilerde terk oranı %45,3 ile en yüksektir. Otomatik ödeme yöntemlerinde bu oran %15–17 civarındadır.
- **Fiber optik** internet kullanan müşterilerde terk oranı %41,9, DSL kullananlarda %19,0'dır.
- **Cinsiyetin** terk oranı üzerinde belirgin bir etkisi görülmemiştir (kadın %26,9, erkek %26,2).
- Abonelik süresi (`tenure`) kısa olan müşterilerin terk etme ihtimali daha yüksektir.

> Bu bulgular ilişkileri gösterir, neden-sonuç kanıtı değildir. Örneğin fiber internetteki yüksek terk oranının nedeni fiyat, hizmet kalitesi ya da farklı bir etken olabilir.


### Etkileşimli tahmin
Notebook'un sonunda iki tahmin bölümü vardır:
- `musteri_terk_eder_mi(...)` fonksiyonu, verilen müşteri bilgileri için tahmin ve terk olasılığı döndürür.
- Son hücre, müşteri bilgilerini `input()` ile sizden alıp tahmin üretir.

Kodlar: cinsiyet (0=Erkek, 1=Kadın), sözleşme (0=Aylık, 1=1 Yıllık, 2=2 Yıllık), internet (0=DSL, 1=Fiber, 2=Yok), teknik destek (0=Yok, 1=Var, 2=İnternet yok), ödeme (0=Elektronik çek, 1=Posta çeki, 2=Banka havalesi, 3=Kredi kartı).

### Sınırlılıklar

- Veri tek bir eğitim/test bölünmesiyle değerlendirildi, çapraz doğrulama yapılmadı. Modeller arasındaki küçük farklar şansa bağlı olabilir.
- Veri setindeki 19 özelliğin yalnızca 9'u kullanıldı (`OnlineSecurity`, `PaperlessBilling`, `Partner`, `Dependents` gibi sütunlar modele eklenmedi).
- Model hiperparametreleri ayrıca optimize edilmedi.

### Kullanılan Teknolojiler

Python · pandas · NumPy · Matplotlib · scikit-learn
