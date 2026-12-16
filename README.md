{\rtf1\ansi\ansicpg1252\cocoartf2870
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fnil\fcharset0 Menlo-Regular;\f1\fnil\fcharset0 Menlo-Bold;}
{\colortbl;\red255\green255\blue255;\red0\green0\blue255;\red255\green255\blue254;\red0\green0\blue0;
\red144\green1\blue18;\red0\green0\blue117;}
{\*\expandedcolortbl;;\cssrgb\c0\c0\c100000;\cssrgb\c100000\c100000\c99608;\cssrgb\c0\c0\c0;
\cssrgb\c63922\c8235\c8235;\cssrgb\c0\c6667\c53333;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\deftab720
\pard\pardeftab720\partightenfactor0

\f0\fs28 \cf2 \cb3 \expnd0\expndtw0\kerning0
# Predicting the nightly price of Paris Airbnb listings\cf0 \cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf0 \cb3 Henri Bellamy & Timot\'e9e Richard, Machine Learning, Universit\'e9 Paris-Saclay, 2026\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ## Question\cf0 \cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf0 \cb3 Can we predict the nightly price of a Paris Airbnb listing at the moment it goes online,\cb1 \
\cb3 using only information available at that time (location, size, amenities, host profile)?\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ## Data\cf0 \cb1 \
\
\cf2 \cb3 - 
\f1\b \cf0 \cb3 **Source:**
\f0\b0  \cf5 [\cf0 Inside Airbnb\cf5 ](https://insideairbnb.com/get-the-data/)\cf0 , Paris, snapshot of 16 September 2026\cb1 \
\cf2 \cb3 - 
\f1\b \cf0 \cb3 **Files:**
\f0\b0 \cb1 \
\cf2 \cb3   - \cf6 \cb3 `listings.csv.gz`\cf0 : https://data.insideairbnb.com/france/ile-de-france/paris/2026-09-16/data/listings.csv.gz\cb1 \
\cf2 \cb3   - \cf6 \cb3 `neighbourhoods.geojson`\cf0 : https://data.insideairbnb.com/france/ile-de-france/paris/2026-09-16/visualisations/neighbourhoods.geojson\cb1 \
\cf2 \cb3 - 
\f1\b \cf0 \cb3 **MD5 (`listings.csv.gz`):**
\f0\b0  \cf6 `141d5a6ee3fdd003a305ac10e16f72e6`\cf0 \cb1 \
\cf2 \cb3 - 
\f1\b \cf0 \cb3 **Licence:**
\f0\b0  data \'a9 Inside Airbnb, used under \cf5 [\cf0 CC BY 4.0\cf5 ](https://creativecommons.org/licenses/by/4.0/)\cf0 \cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf0 \cb3 The data are not included in this repository. Run \cf6 `python data.py`\cf0  to download both files\cb1 \
\cb3 into \cf6 `data/`\cf0  and check the MD5. You can also download them manually from the URLs above\cb1 \
\cb3 and place them in \cf6 `data/`\cf0 .\cb1 \
\
\cb3 Personal data (host names, descriptions, photos) are dropped when the data are loaded;\cb1 \
\cb3 all results are aggregated.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ## Repository structure\cf0 \cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf5 \cb3     .\cf0 \cb1 \
\cf5 \cb3     \uc0\u9500 \u9472 \u9472  README.md\cf0 \cb1 \
\cf5 \cb3     \uc0\u9500 \u9472 \u9472  requirements.txt\cf0 \cb1 \
\cf5 \cb3     \uc0\u9500 \u9472 \u9472  .gitignore\cf0 \cb1 \
\cf5 \cb3     \uc0\u9500 \u9472 \u9472  data.py               # downloads the data into data/ and checks the MD5\cf0 \cb1 \
\cf5 \cb3     \uc0\u9500 \u9472 \u9472  airbnb.ipynb          # preparation, exploration, modelling\cf0 \cb1 \
\cf5 \cb3     \uc0\u9500 \u9472 \u9472  report.pdf            # project report\cf0 \cb1 \
\cf5 \cb3     \uc0\u9492 \u9472 \u9472  data/                 # not versioned, created by data.py\cf0 \cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ## How to run\cf0 \cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf0 \cb3 Requires Python 3.11 or later.\cb1 \
\
\cf5 \cb3     git clone https://github.com/henribellamy/airbnb-paris-price-prediction.git\cf0 \cb1 \
\cf5 \cb3     cd airbnb-paris-price-prediction\cf0 \cb1 \
\cf5 \cb3     pip install -r requirements.txt\cf0 \cb1 \
\cf5 \cb3     python data.py\cf0 \cb1 \
\
\cb3 Then run \cf6 `airbnb.ipynb`\cf0  from top to bottom. Random seeds are fixed, so results are reproducible.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ## Results\cf0 \cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf0 \cb3 Evaluation on the test set (20% of hosts, never used during model selection):\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 | Model | RMSE (log) | MAE (\'80) | R\'b2 |\cf0 \cb1 \
\cf2 \cb3 |---|---:|---:|---:|\cf0 \cb1 \
\cf2 \cb3 |\cf0 \cb3  Global median \cf2 \cb3 |\cf0 \cb3  0.649 \cf2 \cb3 |\cf0 \cb3  163 \cf2 \cb3 | -\cf0 \cb3 0.02 \cf2 \cb3 |\cf0 \cb1 \
\cf2 \cb3 |\cf0 \cb3  Median by arrondissement \cf2 \cb3 |\cf0 \cb3  0.606 \cf2 \cb3 |\cf0 \cb3  153 \cf2 \cb3 |\cf0 \cb3  0.11 \cf2 \cb3 |\cf0 \cb1 \
\cf2 \cb3 |\cf0 \cb3  
\f1\b **XGBoost**
\f0\b0  \cf2 \cb3 |\cf0 \cb3  
\f1\b **0.391**
\f0\b0  \cf2 \cb3 |\cf0 \cb3  
\f1\b **102**
\f0\b0  \cf2 \cb3 |\cf0 \cb3  
\f1\b **0.63**
\f0\b0  \cf2 \cb3 |\cf0 \cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf0 \cb3 XGBoost was selected by 5-fold cross-validation grouped by host, among Ridge regression,\cb1 \
\cb3 k-nearest neighbours, random forest and XGBoost (see notebook and report).\cb1 \
\
\cb3 XGBoost reduces the error of the best baseline by about a third (RMSE 0.391 vs 0.606 on the\cb1 \
\cb3 log price, MAE 102 \'80 vs 153 \'80) and explains 63% of the variance of the log price.\cb1 \
\cb3 Capacity, number of bedrooms and location drive most of the prediction. The model is less\cb1 \
\cb3 accurate on high-end listings, whose standing is described in the text rather than in the\cb1 \
\cb3 structured columns.\cb1 \
}