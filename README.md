🌍 Küresel İntihar Analizi (Global Suicide Analysis)

Bu projede, küresel intihar verileri kullanılarak keşifsel veri analizi (EDA) ve veri görselleştirme çalışmaları yapılmıştır.
Amaç, intihar oranlarının zaman, cinsiyet, yaş grupları, kuşaklar, nüfus ve kişi başına düşen gelir (GDP) gibi değişkenlere göre nasıl değiştiğini incelemektir.

📌 Projenin Amacı

Yıllara göre intihar oranlarının değişimini analiz etmek
İntihar oranlarını:
Cinsiyete göre
Yaş gruplarına göre
Kuşaklara göre karşılaştırmak
İntihar oranları ile:
Kişi başına düşen gelir (GDP)
Nüfus büyüklüğü
arasındaki ilişkileri incelemek
İstatistiksel olarak doğru ve anlamlı grafikler üretmek
Python ile gerçek veri üzerinde analiz pratiği yapmak

📊 Veri Seti

Projede kullanılan veri seti, küresel intihar istatistiklerini içermektedir.
Başlıca değişkenler:
year – Yıl
sex – Cinsiyet (male / female)
age – Yaş grubu
generation – Kuşak
suicides/100k pop – 100.000 kişi başına düşen intihar oranı
population – Nüfus
gdp_per_capita ($) – Kişi başına düşen gelir

🛠️ Kullanılan Teknolojiler ve Kütüphaneler

Python 3
Pandas – Veri işleme
NumPy – Sayısal işlemler
Matplotlib – Grafik çizimi
Seaborn – İstatistiksel görselleştirme

Jupyter Notebook

📈 Kullanılan Grafik Türleri

Projede, değişken türlerine uygun görselleştirme yöntemleri kullanılmıştır:
Analiz Türü	Kullanılan Grafik
Zaman içindeki değişim	Çizgi Grafiği (Line Plot)
Yaş ve cinsiyet karşılaştırması	Sütun Grafiği (Bar Plot)
Kuşak karşılaştırması	Nokta Grafiği (Point Plot)
GDP – intihar oranı ilişkisi	Saçılım Grafiği (Scatter Plot)
Nüfus – intihar oranı ilişkisi	Saçılım Grafiği (Scatter Plot)
Çok boyutlu analiz	FacetGrid
Grafiklerde kategorik ve sayısal değişken ayrımına dikkat edilmiştir.

📌 Örnek Bulgular

İntihar oranları cinsiyete göre belirgin farklılıklar göstermektedir.
Bazı yaş gruplarında intihar oranları daha yüksektir.
Kişi başına düşen gelir (GDP) tek başına intihar oranlarını açıklamak için yeterli değildir.
Kuşaklar arasında sosyal ve ekonomik etkilere bağlı farklılıklar gözlemlenmektedir.
