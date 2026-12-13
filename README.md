# Hi there, I'm Ilaria! 👋
Welcome to my Data Science Portfolio. Here you'll find a collection of my projects, ranging from data analysis and visualization to machine learning models.

## 🤖 AI Agents & LLM
Conversational agents with tool calling, RAG and workflow automation.

| Project Name | Description | Tech Stack | Deliverables / Links |
| :--- | :--- | :--- | :--- |
| **[EcoBot – Residential Energy AI Agent](./ecobot-energy-agent/README.md)** | Conversational AI agent for solar energy analysis: cleans IoT sensor data, answers questions on production/consumption via tool-calling, generates charts, and uses RAG to answer conceptual questions from a knowledge base. | Python, LangChain, LangGraph, Groq (LLM), Streamlit, Pandas, Matplotlib, FAISS, Sentence-Transformers (embeddings + cross-encoder reranking), MultiQueryRetriever | [💻Notebook (EN)](./ecobot-energy-agent/agent_EN.ipynb) <br> [💻Notebook (IT)](./ecobot-energy-agent/agent_IT.ipynb) <br> [🖥️App (app.py)](./ecobot-energy-agent/app.py) <br> [📄App screenshots (PDF)](./ecobot-energy-agent/streamlit_screenshot.pdf) |
| **[Telegram AI Agent](./telegram-ai-agent/README.md)** | An advanced, autonomous AI Agent built on n8n that goes beyond simple chatbot interactions by leveraging Function Calling (Tool Use) and multimodal file processing to execute real-world tasks. | n8n, Groq API |[💻 File json ](./telegram-ai-agent/Telegram%20Agent.json) <br>  [📊Slides (Canva) (IT)](https://canva.link/lluptfvqcxyuqv1) <br>  [📊Slides (Canva) (EN)](#) |

## 🧠 Machine Learning
Supervised and unsupervised models, from feature selection to model interpretation.
| Project Name | Description | Tech Stack | Deliverables / Links |
| :--- | :--- | :--- | :--- |
| **[Airline Passenger Satisfaction Prediction](./airline-passenger-satisfaction/README.md)** | EDA and binary classification on ~130k airline passenger survey responses to identify the drivers of satisfaction. Includes feature selection (Chi-square, Mutual Information, T-test), metric choice with baselines, RandomForest/AdaBoost/Logistic Regression comparison and randomized hyperparameter search. Best model: RandomForest, 96.4% test accuracy. | Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib, Seaborn, Jupyter | [💻 Jupyter Notebook (IT)](./airline-passenger-satisfaction/PassengerAnalysis.ipynb) <br>  [📊Slides (Canva) (IT)](https://canva.link/lop6erevifwl455)  |
| [US Hotel Reviews: NLP Topic Modeling & Geospatial Analysis](./us-hospitality-nlp-analysis/README.md) | Unsupervised NLP (LDA) and geospatial analysis of hotel reviews to extract regional customer grievances and operational pain points. | Python, Pandas, Seaborn, Scikit-learn (LDA), NLTK, Folium, GeoPandas | [Jupyter Notebook](./us-hospitality-nlp-analysis/HotelReviewsEN.ipynb) <br> [📈Interactive Notebook](https://nbviewer.org/github/Ila624/Portfolio/blob/main/us-hospitality-nlp-analysis/HotelReviewsEN.ipynb) |
| **[Supermarket Sales & Apple Quality: ML Case Studies](./supermarket-apple-ml-case-studies/README.md)** | Two-part end-to-end ML analysis covering regression, time series forecasting, classification, and clustering. Tests whether transaction ratings can be predicted and analyzes gross income trends on a supermarket sales dataset, then classifies apple quality and explores unsupervised grouping on a separate produce dataset.|   Python, Pandas, NumPy, Scikit-learn, XGBoost, SciPy, Matplotlib, Seaborn |[💻 Jupyter Notebook (EN)](./supermarket-apple-ml-case-studies/SupermarketSales_EN.ipynb) <br>  [💻 Jupyter Notebook (IT)](./supermarket-apple-ml-case-studies/VenditeSupermercato_IT.ipynb)  |
| **[Diabetes Progression Prediction](./diabetes-progression-prediction/README.md)** | Predictive analysis of diabetes progression using **machine learning** regression models (Ridge, Lasso, Random Forest). Includes exploratory data analysis, model comparison via Pipeline and GridSearchCV, and in-depth interpretation of the winning Lasso model's coefficients. |  Python, Pandas, scikit-learn, Matplotlib, Seaborn |[📊Slides (Canva) (EN)](https://canva.link/i293exsl70ia7so) <br>  [📊Slides (Canva) (IT)](https://canva.link/e5u0sozzvzy8d6e) <br>[💻 Jupyter Notebook (EN)](./diabetes-progression-prediction/DiabetesProgression-EN.ipynb) <br>  [💻 Jupyter Notebook (IT)](./diabetes-progression-prediction/ProgressioneDiabete-IT.ipynb)  |
| **[Titanic Survival Prediction](./titanic-survival-prediction/README.md)** | A **machine learning** project to predict the survival of Titanic passengers, built with a rigorous methodology focused on result generalization and model interpretability. | Python, Pandas, Matplotlib, scikit-learn |[📊Slides (Canva) (EN)](https://canva.link/jknepu2i92dk1uq) <br>  [📊Slides (Canva) (IT)](https://canva.link/rs546q2icxy3ors) <br>[💻 Jupyter Notebook](./titanic-survival-prediction/TitanicAnalysis_(EN).ipynb)   |



## 📊 Data Analysis & BI
End-to-end analyses, SQL and interactive dashboards with business insights.
| Project Name | Description | Tech Stack | Deliverables / Links |
| :--- | :--- | :--- | :--- |
| **[RiCapo – Second-Hand Fashion Marketplace Analysis](./ricapo-fashion-marketplace/README.md)** | End-to-end analysis of a second-hand fashion marketplace (999 sales, 241 sellers, 2021–2023): Python EDA on sales trends, products, designers and seller behavior, followed by an interactive Tableau dashboard with user personas and a strategy proposal for the coming year. | Python (pandas, matplotlib, seaborn), Jupyter Lab, Tableau | [💻 Jupyter Notebook (IT)](./ricapo-fashion-marketplace/EDA_Fashion_Marketplace_IT.ipynb) <br> [💻 Jupyter Notebook (EN)](./ricapo-fashion-marketplace/EDA_Fashion_Marketplace_EN.ipynb)<br> [📊Slides (Canva) (IT)](https://canva.link/2beho7ltrpz99mh)  <br>  [📊Slides (Canva) (EN)](https://canva.link/wewi7enqdt3yslh) <br>[📈 Tableau Dashboard (IT)](https://public.tableau.com/views/MarketplaceSeconf-HandFascionProgettoFinaleB/IlMarketplaceinnumeri?:language=it-IT&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) <br>  [📈 Tableau Dashboard (EN)](https://public.tableau.com/views/Marketplace_Second-Hand_Fashion_Final_Project_EN/TheMarketplaceinNumbers)|
| **[Mapping Global Happiness: A Five-Year Data Analysis (2015–2019)](./global-happiness-analysis/README.md)** | A comprehensive data analysis project exploring the macroeconomic and socio-cultural drivers of world happiness prior to the COVID-19 pandemic. Built a Python data pipeline to clean and unify five disparate Gallup World Poll datasets, followed by exploratory data analysis (EDA) to uncover regional trend lines, institutional trust impacts, and socio-economic outliers. | Tableau, Python, Pandas |[📊Slides (Canva) (EN)](https://canva.link/mrc6hpm90xo9ym3) <br>  [📊Slides (Canva) (IT)](https://canva.link/rv7guh6c97peove) <br> [📈 Tableau Dashboard](https://public.tableau.com/views/WorldHappinessAnalysisEN/Dashboard4?:language=it-IT&publish=yes&:sid=&:display_count=n&:origin=viz_share_link)
| **[Global Higher Education Analysis](./global-higher-education-analysis/)** | A data-driven report exploring global university enrollment trends, regional gender disparities, and international student mobility across 1,397 institutions | Data Studio, Google Sheets, Pandas |[📊Slides (Canva) (EN)](https://canva.link/mkanln2ni4jridd) <br>  [📊Slides (Canva) (IT)](https://canva.link/97b44ztx14btjjk) <br>[📈 Data Studio Dashboard](https://datastudio.google.com/reporting/d1218396-0d63-40d2-ba98-8f0621eafbc4)   |
| **[Sustainable Development Goals](./sdg-global-trends-sql/README.MD)** | Global analysis of energy consumption trends, quality of life indicators, and international migration corridors (2000–2023). Features extensive data cleaning, anomaly evaluation (COVID-19/geopolitical impacts), and multi-dataset integration to uncover global socioeconomic divides. | SQL, Canva | [📊Slides (Canva) (EN)](https://canva.link/el132d1otp5j6k2) <br> [📊Slides (Canva) (IT)](https://canva.link/z02ks5aag1s38dp) <br> [💻 SQL file](./sdg-global-trends-sql/SustainableDev.sql) |

## 🛠 Skills & Tools

**Programming & Data**
Python (Pandas, NumPy, SciPy) · SQL (T-SQL / SQL Server) · Jupyter · Git & GitHub

**Machine Learning**
Scikit-learn · XGBoost · Regression, Classification, Clustering, Time Series Forecasting · Feature Selection (Chi-square, Mutual Information, T-test) · Pipelines & Hyperparameter Tuning (GridSearchCV, RandomizedSearchCV)

**NLP**
NLTK · Topic Modeling (LDA)

**Generative AI & Agents**
LangChain · LangGraph · RAG (FAISS, Sentence-Transformers, Cross-Encoder Reranking, MultiQueryRetriever) · Tool Calling · Groq API · n8n

**Data Visualization & BI**
Tableau · Looker Studio · Matplotlib · Seaborn · Folium · GeoPandas · Streamlit · Canva

**Methodologies**
Exploratory Data Analysis · Data Cleaning & Integration · Predictive Modeling · Geospatial Analysis · Data Storytelling


## 📫 Connect with me
* **LinkedIn:** [My profile](https://www.linkedin.com/in/ilariabertotti)
* **Email:** ilariabertotti9@gmail.com
