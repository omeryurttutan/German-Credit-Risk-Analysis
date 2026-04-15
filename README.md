# German Credit Risk Analysis & Customer Segmentation

## Proje Hakkında
Bu proje, "German Credit Data" veri seti kullanılarak gerçekleştirilmiş kapsamlı bir veri bilimi çalışmasıdır. Projenin temel amacı, kredi alan müşterilerin özelliklerini analiz etmek, benzer özelliklere sahip müşterileri gruplamak ve kredi risklerini (iyi/kötü kredi başvurusu) tahmin etmektir. 

Proje üç ana aşamadan oluşmaktadır:
1. **Keşifçi Veri Analizi (EDA):** Veri setini anlama, eksik verileri işleme, aykırı değerleri inceleme ve özelliklerin dağılımlarını görselleştirerek veriyi modellemeye hazır hale getirme aşamasıdır.
2. **Beklenmeyen Durum Analizi ve Müşteri Segmentasyonu (Clustering):** Müşterilerin çeşitli özelliklerine (yaş, kredi miktarı, vade vb.) göre kümelenmesi ve belirli risk gruplarına veya segmentasyonlarına ayrılması işlemidir.
3. **Sınıflandırma (Classification):** Kredi başvurularının risk profillerine göre yapay zeka modelleri kullanılarak sınıflandırılması ve kredi onay/red durumlarına yönelik tahminsel modeller çıkarılmasıdır.

## Proje Dizini
- `01_EDA_Data_Exploration_Complete.ipynb`: Veri ön işleme ve keşifçi veri analizi adımlarını içerir.
- `02_Clustering_Customer_Segmentation.ipynb`: Müşteri segmentasyonu için kümeleme (clustering) algoritmalarının uygulandığı not defteridir.
- `03_Classification_Complete.ipynb`: Kredi riski tahmin modelinin eğitilmesi ve değerlendirilmesini içeren sınıflandırma (classification) analizidir.
- `german_credit_data_processed.csv`: İşlenmiş ve temizlenmiş yapılandırılmış veri seti.
- `german_credit_data_clustered.csv`: Kümeleme analizi sonrasında küme numaralarının (segmentlerin) eklendiği veri seti.

## Kullanılan Teknolojiler ve Kütüphaneler
- Python
- Pandas, NumPy
- Scikit-Learn
- Matplotlib, Seaborn
- Jupyter Notebook

## Nasıl Çalıştırılır?
1. Repoyu bilgisayarınıza klonlayın:
   ```bash
   git clone <repo-url>
   ```
2. Gerekli kütüphanelerin sisteminizde kurulu olduğundan emin olun (örn. `pip install pandas numpy scikit-learn matplotlib seaborn`).
3. Jupyter Notebook veya Jupyter Lab ortamını başlatarak `.ipynb` uzantılı dosyaları sırasıyla çalıştırabilirsiniz.
