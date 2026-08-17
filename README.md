# Case Study 02 – Enerji Perakende Veri Analizi

Ahmet Çalık Vakfı İleri Veri Analitiği Eğitimi kapsamında hazırlanan Case Study 2 çalışmasıdır.

## Proje İçeriği

Çalışma üç Jupyter Notebook üzerinden yürütülmüştür:

- `notebook_01_veri_kesfi.ipynb`  
  Veri keşfi, veri kalitesi kontrolleri ve tanımlayıcı istatistikler.

- `notebook_02_gorsellestirme.ipynb`  
  İlçe, hesap sınıfı, mevsimsellik, tahsilat ve tüketim dağılımlarının görselleştirilmesi.

- `notebook_03_veri_hikayesi.ipynb`  
  İlçe karşılaştırması, müşteri segmentasyonu, ödeme davranışı analizi ve iş önerileri.

## Veri

Analizde `elektrik_veri_hashed.xlsx` veri seti kullanılmıştır.

Veri dosyası yaklaşık 142 MB büyüklüğünde olduğu için GitHub dosya boyutu sınırları nedeniyle repository içerisine dahil edilmemiştir.

Notebookların çalıştırılabilmesi için veri dosyasının aşağıdaki konuma eklenmesi gerekmektedir:

`data/elektrik_veri_hashed.xlsx`

## Çıktılar

Analiz sırasında oluşturulan temel grafikler `outputs/figures` klasöründe yer almaktadır.

## Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Temel Analiz Başlıkları

- Veri keşfi ve veri kalitesi
- İlçe bazında tüketim karşılaştırması
- Hesap sınıfı dağılımı
- Mevsimsellik analizi
- Tahsilat ve ödeme davranışı
- Müşteri seviyesinde segmentasyon
- Segment bazlı iş önerileri
