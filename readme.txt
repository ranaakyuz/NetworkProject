v5 i calistirmak icin network_sim_project_v5 terminaline sirasiyla komutlari yapistir(önce eski sanal ortam venv yi sil):
       python -m venv venv
      .\venv\Scripts\activate
      pip install streamlit plotly networkx panda // kütüphane varsa buna gerek yok.
      streamlit run src/web_gui.py


KURULUM VE KULLANIM
1. KURULUM (ÖNCE BUNLARI YÜKLE) Projeyi çalıştırmadan önce gerekli kütüphaneleri yüklemen lazım. Terminale şu satırı yapıştırıp Enter'a bas:
pip install streamlit networkx pandas matplotlib numpy openpyxl



2. ARAYÜZÜ (HARİTAYI) AÇMAK İÇİN Görsel arayüzü başlatmak ve rotaları haritada görmek için şu komutu yapıştır:

streamlit run src/web_gui.py

(Tarayıcıda otomatik açılır. Sol menüden ayar yapıp "Hesapla" butonuna basabilirsin.)



3. TOPLU TEST VE RAPOR ALMAK İÇİN Tüm senaryoları arka planda test edip Excel/CSV raporu almak için şu komutu yapıştır:

python src/experiments/run_experiments.py

(Sonuçlar "experiment_results.csv" dosyasına kaydedilir. Bu işlem biraz zaman alabilir.)




📂 DOSYA YAPISI (NEREDE NE VAR?)

src/web_gui.py: Arayüzün çalıştığı ana dosya.

src/experiments/: Deney ve test kodları burada.

graph_csv/: Harita verileri ve senaryo listesi (DemandData.csv) burada.

src/algorithms/: Genetik Algoritma, Q-Learning vb. zeka kodları burada.



💡 ÖNEMLİ İPUÇLARI

Arayüzde: Haritadaki kırmızı kalın çizgi, algoritmanın bulduğu en iyi yoldur.

Hata Alırsan: "Yol bulunamadı" uyarısı çıkarsa, sol menüden farklı bir Talep (Senaryo) numarası seç.

Hızlandırma: Testler çok yavaşsa, "run_experiments.py" dosyasını açıp senaryo sayısını 20'ye düşürebilirsin.


v5 i calistirmak icin network_sim_project_v5 terminaline sirasiyla komutlari yapistir(önce eski sanal ortam venv yi sil):
       python -m venv venv
      .\venv\Scripts\activate
      pip install streamlit plotly networkx panda // kütüphane varsa buna gerek yok.
      streamlit run src/web_gui.py