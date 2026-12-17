<h1 align="center">Fake Social Media Account Detection</h1>

<p align="center">
  A machine-learning web app that estimates whether a social media profile is <b>fake or genuine</b> from 13 simple profile signals.<br>
  Team project · COSC 430 Machine Learning Systems Design (MLSD) · Khalifa University · Spring 2026
</p>

<p align="center">
  <a href="https://fake-account-api-440007635417.us-west1.run.app/"><img src="https://img.shields.io/badge/Try_the_live_demo-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Try the live demo"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kaggle-2nd_place-20BEFF?logo=kaggle&logoColor=white" alt="2nd place on the class Kaggle competition">
  <img src="https://img.shields.io/badge/Python-pandas_·_SHAP-3776AB?logo=python&logoColor=white" alt="Python with pandas and SHAP">
  <img src="https://img.shields.io/badge/scikit--learn-Random_Forest-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn Random Forest">
  <img src="https://img.shields.io/badge/Flask-API-000000?logo=flask&logoColor=white" alt="Flask API">
  <img src="https://img.shields.io/badge/Docker-Cloud_Run-2496ED?logo=docker&logoColor=white" alt="Docker on Google Cloud Run">
</p>

<p align="center">
  <img src="screenshots/01-home.png" width="720" alt="Landing page with the Manual and Drop & Classify options">
</p>

> [!NOTE]
> This repository is a **showcase**. The source code, trained model and notebooks are kept private. Recruiters and interviewers can request access.

## Results at a glance

| Kaggle | F1 score | Accuracy | ROC-AUC |
| :---: | :---: | :---: | :---: |
| **2nd place** | **0.970** | **98.8%** | **0.998** |

<sub>Our best submission scored 0.97341 on the class Kaggle competition. F1 is on the held-out validation set; accuracy and ROC-AUC are means from 5-fold cross-validation. All results are as reported in the team's final presentation on April 27, 2026.</sub>

## Screenshots

<table>
<tr>
<td width="50%"><img src="screenshots/02-manual-fake.png" alt="Manual classify page predicting a likely fake account with 98.5% probability"></td>
<td width="50%"><img src="screenshots/03-manual-genuine.png" alt="Manual classify page predicting a likely genuine account"></td>
</tr>
<tr>
<td align="center"><b>A suspicious profile</b><br><sub>No photo, no bio, 0 posts, 9 followers and following 1,200 accounts. Flagged as likely fake, with a 98.5% probability.</sub></td>
<td align="center"><b>A genuine-looking profile</b><br><sub>A photo, bio, website, 240 posts and 1,350 followers. Rated likely genuine. "Confidence" here is the probability that it's fake, which is near 0%.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="screenshots/04-bulk-upload.png" alt="Bulk upload page classifying 8 accounts: 4 fake and 4 not fake"></td>
</tr>
<tr>
<td colspan="2" align="center"><b>Drop & Classify</b><br><sub>Upload a CSV, XLSX or JSON file of many profiles. You get totals, a prediction and probability for each row, and a CSV of the results to download.</sub></td>
</tr>
</table>

<sub>Screenshots of the live service, taken December 18, 2026. The example profiles are made up for illustration.</sub>

## What it does

- **Manual mode:** enter one profile's details (profile picture, username and full-name characteristics, bio length, external link, private or public, posts, followers, following) and get a prediction with a probability.
- **Bulk mode:** drop in a file of many profiles and download all the predictions at once.
- **REST API:** send JSON for one profile or a list of profiles, and get predictions back.

## How it works

```mermaid
flowchart LR
    A["13 profile inputs<br/>(form, file or JSON)"] --> B["Feature engineering<br/>24 model features"]
    B --> C["Trained classifier<br/>(scikit-learn)"]
    C --> D["Fake / Not Fake<br/>+ probability"]
```

1. **Inputs:** raw signals such as username length and digit count, full-name words, bio length, and post, follower and following counts.
2. **Feature engineering:** the app derives ratios and flags that separate fake from genuine accounts, such as the followers-to-following ratio, posts per follower, low-followers and low-posts flags, and whether the profile has a bio or a full name.
3. **Prediction:** a trained classifier scores the profile and returns a Fake or Not Fake label with its probability.
4. **Serving:** a Flask app packaged with Docker, deployed to Google Cloud Run by a GitHub Actions workflow.

## What we learned in MLSD, and where it is in the project

The course project asked us to apply the methods from COSC 430 to a real dataset: 2,500 labelled accounts, 2,000 genuine and 500 fake.

| Course topic | What we did |
| --- | --- |
| **ML systems and business objectives** | Chose F1 instead of accuracy. With 4 genuine accounts for every fake one, a model that calls everything genuine is 80% accurate but catches no fakes. We also competed on the class Kaggle leaderboard and placed 2nd. |
| **Data engineering** | Filled missing values with each column's median, because follower counts have extreme outliers that would pull the mean far off. Scaled features with `StandardScaler`. |
| **Class imbalance** | Used `class_weight="balanced_subsample"`, which weights fake accounts about 4× in each tree. With everything else kept the same, F1 rose from 0.9659 to 0.9703 and precision from 0.9429 to 0.9608. |
| **Feature engineering** | Built 13 new features from the 11 raw ones, each based on how fake accounts behave. For example, a low-posts flag (2 posts or fewer), a has-bio flag, a low-followers flag (10 or fewer) and followers per post. That makes 24 features in total. |
| **Baselines and model evaluation** | Beat two baselines first: a dummy classifier (F1 0.000) and logistic regression (F1 0.906). Evaluated on a stratified 80/20 split, then with 5-fold cross-validation, where fold F1 ranged from 0.959 to 0.985. |
| **Decision thresholds** | Tried every threshold from 0.20 to 0.80 and picked **0.383**, the one with the best F1, instead of the default 0.5. |
| **Explainability** | Used SHAP to see which signals drive each prediction. No profile picture, few followers, few posts and many digits in the username push hardest toward "fake". |
| **Model deployment and Docker** | Wrapped the model in a Flask app and REST API, packaged it with Docker, and deployed it to Google Cloud Run with GitHub Actions. |
| **Distribution shift and continual learning** | *Next step, not done yet.* People who run fake accounts adapt, so the model should be monitored for shifts in the data and retrained over time. |

## Results

| Model | F1 score |
| --- | ---: |
| Dummy classifier (baseline) | 0.000 |
| Logistic regression (baseline) | 0.906 |
| **Random Forest, tuned threshold** | **0.970** |

The final model is a Random Forest with 500 trees and balanced subsampling. On the 500-account validation set it caught 98 of the 100 fakes and wrongly flagged 4 of the 400 genuine accounts.

<table>
<tr>
<td colspan="2"><img src="charts/threshold-tuning.png" alt="Confusion matrix at threshold 0.383, and F1, precision and recall plotted against the threshold"></td>
</tr>
<tr>
<td colspan="2" align="center"><b>Threshold tuning</b><br><sub>Left: the confusion matrix at the tuned threshold. Right: F1, precision and recall at each threshold; F1 peaks at 0.383.</sub></td>
</tr>
<tr>
<td width="55%"><img src="charts/cross-validation.png" alt="F1 score for each of the 5 cross-validation folds, with a mean of 0.9705"></td>
<td width="45%"><img src="charts/shap-summary.png" alt="SHAP summary plot showing each feature's effect on predictions"></td>
</tr>
<tr>
<td align="center"><b>5-fold cross-validation</b><br><sub>Mean F1 0.9705. The scores are close across folds, so the result isn't luck.</sub></td>
<td align="center"><b>SHAP feature importance</b><br><sub>Dots to the right push a prediction toward "fake". Red means a high feature value, blue a low one.</sub></td>
</tr>
</table>

The model estimates risk from profile metadata. It cannot prove that an account is fake.

## Try the API

Send a made-up profile to the live service:

```bash
curl -X POST https://fake-account-api-440007635417.us-west1.run.app/predict \
  -H "Content-Type: application/json" \
  -d '{"profile pic": 0, "username_length": 12, "username_digits": 4,
       "fullname words": 0, "fullname_length": 0, "fullname_digits": 0,
       "name==username": 0, "description length": 0, "external URL": 0,
       "private": 0, "#posts": 0, "#followers": 9, "#follows": 1200}'
```

Response (shortened):

```json
{
  "predictions": [1],
  "probabilities": [0.9846],
  "result": { "prediction": "Fake", "confidence": "98.5%", "title": "Likely Fake Account" }
}
```

Send a list of profiles to classify several at once. `GET /health` checks that the service and model are running.

## Tech stack

Python · pandas · scikit-learn · SHAP · Flask · Docker · GitHub Actions · Google Cloud Run

## Team

Built by **Team 3** for COSC 430: Machine Learning Systems Design (MLSD), Khalifa University, Spring 2026. Presented on April 27, 2026.

**Sara Alkhadhouri · Hamda Alkindi · Marwah Almarshoodi · Mariam Alshehhi · Fatema Alshehhi**

**Instructor:** Dr. Andreas Henschel

---

© 2026 Team 3. All rights reserved. This showcase does not grant a license to reuse the project, its code or its content.
