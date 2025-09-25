# akbank-derin-ogrenme-projesi
# Akbank Derin Öğrenme Bootcamp - Beyin Tümörü Sınıflandırma Projesi

Akbank Derin Öğrenme Bootcamp - Beyin Tümörü Sınıflandırma Projesi
1. Projenin Amacı

Bu projenin amacı, beyin MR görüntülerinden yararlanarak bir derin öğrenme modeli (CNN) geliştirmektir. Geliştirilen modelin, kendisine verilen bir MR görüntüsünü "glioma", "meningioma", "pituitary" ve "no tumor" (tümör yok) olmak üzere dört sınıftan birine doğru bir şekilde ataması hedeflenmektedir.

2. Veri Seti Hakkında Bilgi

Projede, Kaggle üzerinde halka açık olarak yayınlanan "Brain Tumor MRI Dataset" kullanılmıştır. Veri seti, dört farklı sınıfa ayrılmış toplam 7,022 adet MR görüntüsü içermektedir. Sınıf dağılımı şu şekildedir:
| Sınıf      | Görüntü Sayısı |
| ---------- | -------------- |
| notumor    | 1,595          |
| pituitary  | 1,457          |
| meningioma | 1,339          |
| glioma     | 1,321          |

Eğitim, doğrulama ve test verileri ayrı ayrı hazırlanmıştır:

Eğitim + Doğrulama: 5,712 görüntü

Test: 1,311 görüntü
3. Kullanılan Yöntemler

Veri Ön İşleme: Görüntüler 224x224 boyutuna yeniden boyutlandırılmış ve 0-1 aralığına normalize edilmiştir.

Veri Çoğaltma (Data Augmentation): Döndürme, yakınlaştırma ve kaydırma gibi tekniklerle aşırı öğrenme önlenmiştir.

Model Mimarisi: Önceden eğitilmiş VGG16 mimarisi kullanılmış ve sonuna özel bir sınıflandırıcı katman eklenmiştir (Transfer Learning).

Değerlendirme Metrikleri: Model performansı doğruluk (accuracy), kayıp (loss), sınıflandırma raporu ve test sonuçları ile ölçülmüştür.

Model Yorumlanabilirliği: Modelin karar mekanizmasını anlamak için Grad-CAM tekniği ile ısı haritaları oluşturulmuştur.

4. Elde Edilen Test Sonuçları

| Metrik                    | Değer  |
| ------------------------- | ------ |
| Test Doğruluğu (Accuracy) | 87.72% |
| Test Kayıp (Loss)         | 0.3292 |

| Sınıf      | Precision | Recall | F1-Score |
| ---------- | --------- | ------ | -------- |
| glioma     | 0.97      | 0.74   | 0.84     |
| meningioma | 0.78      | 0.79   | 0.79     |
| notumor    | 0.90      | 0.97   | 0.93     |
| pituitary  | 0.88      | 0.97   | 0.92     |

Model, notumor ve pituitary sınıflarında en yüksek doğruluk ve F1-skora ulaşmıştır.
Model, notumor ve pituitary sınıflarında en yüksek doğruluk ve F1-skora ulaşmıştır.

5. Kaggle Notebook Linki

Projenin tüm kodlarını, açıklamalarını ve çıktılarını içeren Kaggle Notebook'una aşağıdaki linkten ulaşabilirsiniz:

https://www.kaggle.com/code/nilayozcelik/akbank-bootcamp-beyin-t-m-r-tespiti
