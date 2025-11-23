# 📊 Steam Data Visualization Dashboard

> 🇹🇷 **Türkçe** | 🇬🇧 [English version below](#-english)

## Proje Hakkında
Steam'de en çok satan oyunlar veri setini (`data/bestSelling_games.csv`) **Streamlit** ve **Plotly** kullanarak etkileşimli biçimde incelemek için geliştirilmiş veri görselleştirme panosu.

Projede amaç sadece grafik çizdirmek değil; gerçek bir oyun mağazası verisini temizleyip (`app.py` içinde tip dönüşümü, tekilleştirme ve medyan ile eksik veri doldurma), kullanıcıların yan menüdeki filtrelerle dinamik olarak keşfedebileceği 9 farklı görselleştirme tekniğini bir araya getirmekti.

### Özellikler ve Filtreler
* **Veri Ön İşleme:** Metin boşluklarını temizleme, tarih/sayısal sütun dönüşümü, `(game_name, developer)` bazında tekilleştirme ve eksik değerlerin medyanla doldurulması.
* **Etkileşimli Filtreler (Sidebar):** Minimum indirme sayısı, çıkış yılı aralığı, geliştirici seçimi, desteklenen işletim sistemi (`Supported OS`) ve yalnızca ücretsiz oyunlar filtresi.
* **9 Farklı Plotly Görselleştirmesi:** Bar, Treemap, Parallel Coordinates, Scatter/Bubble, Sunburst, Violin, Sankey Diagram, Icicle ve 3D Scatter.

### 🛠️ Kurulum ve Çalıştırma
1. Python 3.10+ kurulu olduğundan emin olun.
2. Bağımlılıkları yükleyin:
   ```bash
   git clone https://github.com/MuzafferMut/data-visualization-project.git
   cd data-visualization-project
   pip install -r requirements.txt
   ```
3. Uygulamayı başlatın:
   ```bash
   streamlit run app.py
   ```

### 📂 Proje Yapısı
```text
data-visualization-project/
├── data/
│   └── bestSelling_games.csv   # Steam oyun veri seti
├── app.py                      # Veri temizleme ve Streamlit panosu
├── REPORT.pdf                  # Proje analiz raporu
├── requirements.txt            # Python bağımlılıkları
├── LICENSE
└── README.md
```

---

## 🇬🇧 English

### About the Project
An interactive **Streamlit** and **Plotly** analytics dashboard built to explore Steam's best-selling games dataset (`data/bestSelling_games.csv`) across downloads, ratings, pricing, genres/tags, and platform support.

Rather than plotting raw CSV columns directly, [app.py](app.py) implements a preprocessing pipeline (whitespace stripping, numeric/date coercion, duplicate removal, and median imputation) paired with sidebar filters that update all 9 charts dynamically.

### Dataset & Interactive Filters
* **Source:** `data/bestSelling_games.csv` (≥ 2,000 rows, covering `game_name`, `developer`, `release_date`, `estimated_downloads`, `reviews_like_rate`, `rating`, `price`, `difficulty`, `length`, `age_restriction`, `user_defined_tags`, `supported_os`, `supported_languages`, etc.)
* **Sidebar Filters:** Minimum Downloads, Release Year Range, Developers, Supported OS, and Free Only.

### Quick Start
```bash
git clone https://github.com/MuzafferMut/data-visualization-project.git
cd data-visualization-project
pip install -r requirements.txt
streamlit run app.py
```

### Visualizations & Insights
* **Bar Chart:** Top games ranked by estimated downloads.
* **Treemap:** Downloads hierarchy (`Developer → Free/Paid → Game`) colored by review like rate.
* **Parallel Coordinates:** Multi-dimensional comparison of downloads, rating, price, length, and difficulty.
* **Scatter / Bubble:** Price vs. rating with bubble size mapped to estimated downloads.
* **Sunburst:** Genre → developer → game breakdown weighted by downloads.
* **Violin:** Download distribution across age restriction tiers (`All Ages`, `Teen 13+`, `Mature 17+`).
* **Sankey Diagram:** Flow across `Age Restriction → Genre → Price Type`.
* **Icicle Chart:** Hierarchical breakdown of age restriction, primary genre, and top games.
* **3D Scatter:** Design complexity and quality clustering across `difficulty`, `length`, and `rating`.

Detailed findings are also documented in [REPORT.pdf](REPORT.pdf).

---

## 📄 Lisans / License
Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır. / Licensed under the [MIT License](LICENSE).
