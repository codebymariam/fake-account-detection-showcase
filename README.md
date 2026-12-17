# Fake Social Media Account Detection

A machine-learning web app that estimates whether a social media profile is likely **fake or genuine** from 13 simple profile signals. It was a team project for Khalifa University's COSC 430 (Machine Learning and System Design) course in April 2026.

**[Try the live demo →](https://fake-account-api-440007635417.us-west1.run.app/)**

> This repository is a **showcase**. The source code, trained model and notebooks are kept private. Recruiters and interviewers can request access.

## Screenshots

**Manual classify: a suspicious profile.** It has no photo, no bio, 0 posts, 9 followers and follows 1,200 accounts. The model flags it as likely fake with a 98.5% probability.

![Manual classify page predicting a likely fake account with 98.5% probability](screenshots/02-manual-fake.png)

**Manual classify: a genuine-looking profile.** It has a photo, bio, website, 240 posts and 1,350 followers. The model rates it as likely genuine. Here "Confidence" shows the model's probability that the account is fake, which is near 0%.

![Manual classify page predicting a likely genuine account](screenshots/03-manual-genuine.png)

**Drop & Classify: bulk upload.** Upload a CSV, XLSX or JSON file of many profiles. The app returns totals, a per-row prediction with probability, and a CSV of results to download.

![Bulk upload page classifying 8 accounts: 4 fake and 4 not fake](screenshots/04-bulk-upload.png)

<sub>Screenshots of the live service, taken December 18, 2026. The example profiles are made up for illustration.</sub>

## What it does

- **Manual mode:** enter one profile's details (profile picture, username and full-name characteristics, bio length, external link, private or public, posts, followers, following) and get a prediction with a probability.
- **Bulk mode:** drop in a file of many profiles and download all predictions at once.
- **REST API:** JSON endpoints for single and batch predictions, plus health and schema checks.

## How it works

```mermaid
flowchart LR
    A["13 profile inputs<br/>(form, file or JSON)"] --> B["Feature engineering<br/>24 model features"]
    B --> C["Trained classifier<br/>(scikit-learn)"]
    C --> D["Fake / Not Fake<br/>+ probability"]
```

1. **Inputs:** raw signals such as username length and digit count, full-name words, bio length, and post, follower and following counts.
2. **Feature engineering:** the app derives ratios and flags that separate fake from genuine accounts, such as followers-to-following ratio, posts per follower, low-followers or low-posts flags, and whether the profile has a bio or full name.
3. **Prediction:** a trained classifier scores the profile and returns a Fake or Not Fake label with its probability.
4. **Serving:** a Flask app packaged with Docker, deployed to Google Cloud Run through a GitHub Actions workflow.

## Modeling approach and results

As reported in the team's final presentation on April 27, 2026:

- **Data:** 2,500 labeled training accounts, 2,000 genuine and 500 fake, a 4:1 class imbalance.
- **Baselines first:** a majority-class dummy classifier and logistic regression.
- **Main model:** a Random Forest with 500 trees and balanced subsampling to handle the imbalance. Its decision threshold was tuned to **0.383** to maximize F1 instead of accuracy.
- **Validation:** a held-out split plus 5-fold stratified cross-validation. Feature importance and SHAP were used to explain predictions.

| Model | F1 score |
| --- | ---: |
| Dummy classifier (baseline) | 0.000 |
| Logistic regression (baseline) | 0.906 |
| **Tuned Random Forest** | **0.970** |

Five-fold cross-validation: mean F1 **0.971**, mean accuracy **98.8%**, ROC-AUC **0.998**.

The model estimates risk from profile metadata. It cannot prove that an account is fake.

## Tech stack

Python · pandas · scikit-learn · SHAP · Flask · Docker · GitHub Actions · Google Cloud Run

## Team

Built collaboratively by **Team 3**, Khalifa University, COSC 430: Machine Learning and System Design, April 2026:

- Sara Alkhadhouri
- Hamda Alkindi
- Marwah Almarshoodi
- Mariam Alshehhi
- Fatema Alshehhi

**Instructor:** Dr. Andreas Henschel

---

© 2026 Team 3. All rights reserved. This showcase does not grant a license to reuse the project, its code or its content.
