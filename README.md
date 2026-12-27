# Projenin Adi : Finansal Veri Analizi ve Tahmin Projesi


# Projenin amacı
finansal veriler üzerinde analiz yaparak, belirli bir hisse senedinin kapanış değerini etkileyen faktörleri anlamak, bu faktörler arasındaki ilişkileri görselleştirmek ve bu veri analizi sonucunda regresyon modeli kullanarak aynı günün verilerinden kapanış değerini tahmin etmektir.

# Ana Hedefler
   Finansal veri analizi: Proje, çeşitli finansal veri kaynaklarından elde edilen verileri çeker ve analiz eder.
   İlişkisel analiz: Faktörler arasındaki ilişkileri belirlemek için korelasyon matrisleri ve grafikler kullanılır.
   Görselleştirme: Matplotlib ve Seaborn gibi kütüphaneler kullanılarak veriler görselleştirilir, analiz sonuçları kullanıcı dostu grafiklerle sunulur.
   Regresyon modeli: Veriler Scikit-learn ile hazırlanır, Keras (TensorFlow) ile bir yapay sinir ağı eğitilir.
   Tahmin ve Değerlendirme: Oluşturulan model kullanılarak test verisindeki kapanış değerleri tahmin edilir ve modelin performansı ortalama mutlak hata (MAE) ile değerlendirilir

# Projenin Adımları : 
1 - Hisse senedi verilerinin toplanması ve kullanılabilir hale getirilmesi.
(selenium kütüphanesi kullanmıştır veri çekme aşamasının kodu github hesabımda mevcutur)
2 - Veri ön işleme adımları ile null değerlerin temizlenmesi ve verilerin normalizasyonu.
3 - İlişki analizi ile değişkenler arasındaki bağlantıların anlaşılması.(Görselleştirme)
4 - Regresyon modeli kullanarak kapanış değerini tahmin etme.
5 - Güncel hisse verilerini ve teknik göstergeleri gösteren Flask web uygulaması.

# Çalıştırma
```bash
pip install -r requirements.txt
python run_analysis.py    # analiz, model eğitimi ve grafikler
python web_app.py         # web uygulaması: http://localhost:5000
```


# Kod Açıklamaları:

1.  run_analysis.py: 
    -Finansal verilerin analizi için kullanılan dosya.
   - Veri temizleme, düzenleme bu dosyada yapıldı
   - Korelasyon matrisleri ve grafiklerle ilişkiler gösterilir.
   - Matplotlib ve Seaborn gibi görselleştirme kütüphaneleri kullanılır.
   - Veri seti üzerinde istatistiksel analizler yapıldı.
   - Kapanış değerini tahmin etmek için regresyon modeli oluşturuldu.
   - Veri seti üzerinde eğitim ve test verisi ayrılır.
   - Yapay sinir ağı modeli Keras (TensorFlow) kütüphanesi kullanılarak oluşturulur.
   - Model performansı değerlendirilir.
   - modelin verdiği sonuçlar gerçek kapanış değerleriyle kıyaslandı

2.  model_kullanimi.py:
   - Kaydedilen modeli ve scaler'ı yükleyip örnek günler için tahmin yapar.

3.  web_app.py:
   - 15 Borsa İstanbul hissesinin fiyatını, hacmini, hareketli ortalamalarını, RSI ve Bollinger değerlerini gösteren Flask uygulaması.
   - Ayrıntılı kurulum ve kullanım: [README_WEB.md](README_WEB.md)


## Kullanılan Kütüphaneler

- [pandas](https://pandas.pydata.org/)
- [numpy](https://numpy.org/)
- [seaborn](https://seaborn.pydata.org/)
- [matplotlib](https://matplotlib.org/)
- [scikit-learn](https://scikit-learn.org/stable/)
- [tensorflow](https://www.tensorflow.org/)
- [selenium](https://www.selenium.dev/)
- [flask](https://flask.palletsprojects.com/)
- [yfinance](https://github.com/ranaroussi/yfinance)
