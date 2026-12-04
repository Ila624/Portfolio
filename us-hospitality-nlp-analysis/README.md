# US Hospitality Sector: Sentiment & Regional Grievance Analysis

This project delivers a data-driven evaluation of the US hospitality sector using Natural Language Processing (NLP) and geospatial analysis. By extracting customer pain points from hotel reviews, the analysis maps regional satisfaction trends and proposes strategic recommendations for service optimization and infrastructure modernizations.

📓 **Notebook:** [HotelReviewsEN.ipynb](HotelReviewsEN.ipynb)<br>
📈 **Interactive version with maps (nbviewer):** [open in nbviewer](https://nbviewer.org/github/Ila624/Portfolio/blob/main/us-hospitality-nlp-analysis/HotelReviewsEN.ipynb)

> GitHub does not display the interactive Folium maps: use the nbviewer link to see them.

## 📊 Core Features
* **Geospatial Mapping:** Interactive nationwide visualization of hotel clusters and performance metrics using `Folium` and `GeoPandas`.
* **Text Mining & Topic Modeling:** Unsupervised Learning via Latent Dirichlet Allocation (LDA) to group negative feedback into four core operational areas.
* **Regional Demographics:** Statistical breakdown of guest grievances across the 4 US Census macro-regions.

## 🛠️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ila624/Portfolio.git
   cd Portfolio/us-hospitality-nlp-analysis
   ```

2. **Dataset setup (important):**
   The original dataset `Datafiniti_Hotel_Reviews.csv` is too large to be hosted directly on GitHub.
   Download it from [Kaggle](https://www.kaggle.com/datasets/datafiniti/hotel-reviews?select=Datafiniti_Hotel_Reviews.csv) and place the CSV file in this folder, next to the notebook, before running it.

3. **Install dependencies:**
   Make sure you are using a Python environment with NumPy 1.x compatibility:
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the notebook:**
   Once the dataset is in place, launch Jupyter and run the analysis:
   ```bash
   jupyter notebook HotelReviewsEN.ipynb
   ```
