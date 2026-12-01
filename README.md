<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2E3440,100:4C566A&height=190&section=header&text=Ash-MLDev&fontSize=62&fontColor=ECEFF4&animation=fadeIn&fontAlignY=34&desc=Finance%20analytics%20%E2%86%92%20Data%20Science%2C%20ML%20and%20LLMs&descSize=17&descAlignY=54" width="100%" alt="banner" />

<a href="https://github.com/Ash-MLDev">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=3200&pause=900&color=81A1C1&center=true&vCenter=true&width=780&height=64&lines=Senior+Financial+Analyst+at+a+5G+telecom+operator" alt="typing" />
</a>

<br/>

<a href="mailto:ashotpalyants@gmail.com"><img src="assets/badges/email.svg" alt="Email" /></a>
<a href="https://www.linkedin.com/in/ashotp"><img src="assets/badges/linkedin.svg" alt="LinkedIn" /></a>

<img src="https://capsule-render.vercel.app/api?type=rect&color=4C566A&height=3&section=header" width="100%" alt="divider" />

</div>

## About

I'm a senior financial analyst at a 5G / fixed-wireless telecom operator in Tashkent — budgeting,
cash flow forecasting and variance analysis. Before that I spent two years at EY in business
analysis and advisory, and about a year and a half as a finance manager for US logistics
companies. I'm moving that work into data science and machine learning: same problems, better tools.

My ML background comes from a six-month Data Science program plus self-study, not from a job yet.
What I took from it is the full workflow rather than just calling `.fit()`: cleaning real data,
splitting it properly, tuning with cross-validation, checking for over- and underfitting, and
putting the finished model behind an interface someone can actually use.

- **Open to Data Scientist, Credit Risk / ML modeling, ML Engineer and AI Engineer roles** — on-site in Tashkent, hybrid, remote or relocation
- Current projects: credit default prediction on Home Credit data, and a RAG assistant over Central Bank of Uzbekistan regulations
- Banking industry experience from EY advisory work for a state bank: treasury operating model, liquidity policy and stress testing
- Working languages: **English** and **Russian** (fluent)

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=4C566A&height=3&section=header" width="100%" alt="divider" />
</div>

## Tech Stack

<div align="center">

<img src="assets/stack.svg" width="440" alt="Python, pandas, NumPy, Jupyter, SQLite, PostgreSQL, scikit-learn, TensorFlow, Ollama, Flask, Git, GitHub, PyCharm, VS Code" /> <img src="assets/ollama-tile.svg" width="48" alt="Ollama" />

</div>

**Languages**
<br/>
<img src="assets/badges/python.svg" alt="Python" /> <img src="assets/badges/sql.svg" alt="SQL" /> <img src="assets/badges/tsql.svg" alt="T-SQL" />

**Data & Analysis**
<br/>
<img src="assets/badges/pandas.svg" alt="pandas" /> <img src="assets/badges/numpy.svg" alt="NumPy" /> <img src="assets/badges/scipy.svg" alt="SciPy" /> <img src="assets/badges/matplotlib.svg" alt="Matplotlib" /> <img src="assets/badges/seaborn.svg" alt="Seaborn" /> <img src="assets/badges/powerbi.svg" alt="Power BI" />

**Machine Learning**
<br/>
<img src="assets/badges/sklearn.svg" alt="scikit-learn" /> <img src="assets/badges/tensorflow.svg" alt="TensorFlow / Keras" /> <img src="assets/badges/nltk.svg" alt="NLTK" /> <img src="assets/badges/lime.svg" alt="LIME" /> <img src="assets/badges/pyspark.svg" alt="PySpark" />

**LLM & RAG**
<br/>
<img src="assets/badges/ollama.svg" alt="Ollama" /> <img src="assets/badges/rag.svg" alt="RAG" /> <img src="assets/badges/embeddings.svg" alt="Embeddings" /> <img src="assets/badges/pypdf.svg" alt="pypdf" />

**Deployment & Tooling**
<br/>
<img src="assets/badges/flask.svg" alt="Flask" /> <img src="assets/badges/aiogram.svg" alt="aiogram" /> <img src="assets/badges/tkinter.svg" alt="Tkinter" /> <img src="assets/badges/joblib.svg" alt="joblib" /> <img src="assets/badges/jupyter.svg" alt="Jupyter" /> <img src="assets/badges/git.svg" alt="Git" />

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=4C566A&height=3&section=header" width="100%" alt="divider" />
</div>

## Projects

<table>
<tr>
<td width="50%" valign="top">

### [Phishing Website Detector](https://github.com/Ash-MLDev/phishing-website-detector)

<img src="assets/badges/python.svg" /> <img src="assets/badges/sklearn.svg" /> <img src="assets/badges/flask.svg" />

End-to-end classifier that flags phishing URLs from their feature set. EDA and cleaning,
a `GradientBoostingClassifier` tuned with `GridSearchCV` over `StratifiedKFold`, explicit
over- and underfitting checks, then persisted with joblib and served through a Flask app.
**0.97 accuracy** on the hold-out set.

</td>
<td width="50%" valign="top">

### [Spaceship Titanic — Neural Network Classifier](https://github.com/Ash-MLDev/spaceship-titanic)

<img src="assets/badges/python.svg" /> <img src="assets/badges/tensorflow.svg" /> <img src="assets/badges/flask.svg" />

Diploma project for the Data Science program. Three TensorFlow/Keras architectures compared;
the shallow L2-regularized network wins with **0.779 accuracy / 0.870 ROC-AUC** on the test set
with a quarter of the deep model's parameters. Served through a Flask web front end.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Book Sales & Ratings EDA](https://github.com/Ash-MLDev/books-sales-eda)

<img src="assets/badges/python.svg" /> <img src="assets/badges/pandas.svg" />

What drives a book's sales and ratings: cleaned 1,070 records, showed that zero revenue for 61% of
Amazon titles is a recording artifact rather than low sales, and planned a leakage-free model.

</td>
<td width="50%" valign="top">

### [Customer Churn Prediction](https://github.com/Ash-MLDev/customer-churn-prediction)

<img src="assets/badges/python.svg" /> <img src="assets/badges/sklearn.svg" />

Early learning project: EDA on 1,000 telecom customers, five classifiers tuned with `GridSearchCV`,
and a Streamlit app for live predictions. The README lists what the next version fixes: a
majority-class baseline, cost-based metrics instead of accuracy, and contract and support features.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Home Credit Default Risk](https://github.com/Ash-MLDev/project2_home_credit_default_risk)

<img src="assets/badges/python.svg" /> <img src="assets/badges/pandas.svg" /> <img src="assets/badges/in-progress.svg" />

Credit default prediction on the Home Credit dataset (307k loan applications). **Done so far:** EDA
showing why accuracy is the wrong metric here (8% default rate: an always-"no default" model scores
0.92 accuracy but 0.5 AUC), plus findings that missing external scores and the pensioner sentinel in
`DAYS_EMPLOYED` carry default signal. **Next:** logistic regression baseline, LightGBM with features
from bureau and previous-application tables, and evaluation by ROC-AUC, Gini and KS.

<!-- EDIT: add your best CV / leaderboard ROC-AUC once you have one -->

</td>
<td width="50%" valign="top">

### [CBU Docs Assistant — RAG over Central Bank Regulations](https://github.com/Ash-MLDev/RAG_CBuz)

<img src="assets/badges/python.svg" /> <img src="assets/badges/numpy.svg" /> <img src="assets/badges/ollama.svg" /> <img src="assets/badges/in-progress.svg" />

Question answering over five Central Bank of Uzbekistan regulations, built from scratch in plain
Python with local models. PDF pages are chunked with page metadata, embedded with Qwen3, searched by
cosine similarity, and answered with chunk-level citations. Says "I don't know" when the documents
don't contain the answer. **hit@5 = 1.00** on a 10-question retrieval eval.

</td>
</tr>
</table>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=4C566A&height=3&section=header" width="100%" alt="divider" />
</div>

## Experience

**Senior Financial Analyst — Perfectum Mobile** (5G / FWA telecom operator) · 2025 – present
> Budgeting, cash flow forecasting (IAS 7 direct method) and variance analysis. Built a Power Query /
> Power Pivot pipeline for subscriber revenue reporting, and maintain loan portfolio actuals and
> DSCR covenant reporting for the company's lenders. Work daily with commercial, network, IT and
> the CFO — turning open-ended questions into models that answer them.

**Senior Specialist, Business Analysis & Advisory — EY** · 2023 – 2025
> Treasury operating model, liquidity policy and stress-testing methodology for a state bank;
> comparative analysis of international financial centres (DIFC, AIFC and others) for a regulatory
> sandbox concept; an Excel dashboard and asset classification tool for a government client.

**Finance & Accounting** · earlier
> Senior finance manager, and accounting lead for US trucking companies (US GAAP, QuickBooks) —
> where I first automated reporting with Google Sheets and Apps Script.

**Data Science program** — six months, project-based · 2026
> Python and OOP, Pandas/NumPy, SQL and BI, statistics and A/B testing, classical ML,
> neural networks, NLP and recommenders, and model deployment. Followed by self-study
> on real datasets.

**Education**
> BBA, Business Management with Finance — Westminster International University in Tashkent

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=4C566A&height=3&section=header" width="100%" alt="divider" />
</div>

## What I Can Do

| Area | Detail |
|:--|:--|
| **Supervised ML** | Linear and logistic regression, decision trees, random forest, gradient boosting, SVM (SVC + SVR) |
| **Unsupervised** | K-means, hierarchical clustering |
| **Model workflow** | Train/test splits, `GridSearchCV` with stratified k-fold, over/underfitting diagnostics |
| **Evaluation** | Classification reports, confusion matrices, ROC-AUC, regression error metrics |
| **Deep learning** | Dense networks, CNNs for images, RNN/LSTM for sequences |
| **Applied** | Time series, NLP text classification (TF-IDF + Naive Bayes), recommenders, LIME for interpretability |
| **LLM & RAG** | Local RAG pipeline: chunking, embeddings, cosine retrieval, grounded answers with citations, hit@k evaluation (Ollama) |
| **Statistics** | Distributions, correlation, hypothesis testing, A/B test analysis |
| **Finance** | Cash flow forecasting, budgeting and variance analysis, credit covenants (DSCR), treasury and liquidity |
| **Shipping** | joblib persistence served through Flask, Tkinter, or an aiogram Telegram bot |

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=4C566A&height=3&section=header" width="100%" alt="divider" />

## Contact

Open to Data Science, Credit Risk and ML roles — Tashkent, remote or relocation. Email is the fastest way to reach me.

<a href="mailto:ashotpalyants@gmail.com"><img src="assets/badges/email-long.svg" alt="Email" /></a>
<a href="https://www.linkedin.com/in/ashotp"><img src="assets/badges/linkedin.svg" alt="LinkedIn" /></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4C566A,100:2E3440&height=140&section=footer" width="100%" alt="footer" />

</div>
