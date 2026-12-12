# Yashit Arora

**Software Developer | AI/ML & Data Science**

I’m a Computer Science student at Thapar Institute of Engineering & Technology, graduating in 2028. I build web applications and test how well machine learning models work on new data. I’m looking for Summer 2027 internships.

[![Explore my portfolio at yashitarora.github.io](./portfolio-link.svg)](https://yashitarora.github.io/)

[Résumé (PDF)](https://yashitarora.github.io/Yashit_Arora_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/yashit-arora/) · [LeetCode](https://leetcode.com/u/yashitarora/) · [Email me](mailto:arorayashit22@gmail.com)

## Featured project

### [MeterIQ](https://github.com/aarushi2006/MeterIQ) · Team project

[Explore the ML preview](https://meter-iq.vercel.app/ml-preview.html) · [Historical comparison](https://github.com/aarushi2006/MeterIQ/blob/master/FORECAST_PREVIEW.md) · [120 tests passed](https://github.com/aarushi2006/MeterIQ/actions/runs/49016513945)

Our team built a platform that helps customers understand their electricity bills and lets operators review demand forecasts and unusual usage across **84 meters**.

I built a [no-login forecast lab](https://github.com/aarushi2006/MeterIQ/pull/9) where you can switch between four methods and explore a simulated household’s usage by day. Our GitHub Actions run passed 84 ML tests, 24 backend tests and 12 browser tests.

- **Historical comparison** — I tested the last reading, the same interval last week, Ridge regression and gradient boosting on **363,562 three-minute intervals from 81 meters**. The last reading had the lowest MAE (1.829 Wh). Ridge had the lowest RMSE (5.516 Wh), which gives larger errors more weight.
- **[Model evaluation](https://github.com/aarushi2006/MeterIQ/pull/8)** — I removed features that leaked the prediction target, applied the same train/test cutoff across meters and restored the anomaly evaluation module. I added regression tests to GitHub Actions.
- **[Customer billing](https://github.com/aarushi2006/MeterIQ/pull/2)** — I built the APIs for monthly statements, usage history and PDF receipts. I checked one monthly bill against **13,920 historical readings**.

[Open the app](https://meter-iq.vercel.app/)

## Other projects

### [MedLens](https://github.com/aarushi2006/MedLens) · Research collaboration

I helped train and evaluate seven logistic regression models across three patient cohorts. [My evaluation script](https://github.com/aarushi2006/MedLens/pull/1) reproduced all **601 saved predictions** for the 14-day kidney injury progression model and checked the original evaluation metrics.

### [CampusFind](https://github.com/yashitarora/campusfind-showcase) · Independent project

I built a campus lost-and-found app that explains why two reports might match. My PostgreSQL integration test verifies that when two staff members approve competing claims for the same item simultaneously, only one approval succeeds.

[Website](https://yashitarora.github.io/campusfind-showcase/) · [93 passing tests](https://github.com/yashitarora/campusfind-showcase/actions/runs/47502267224/job/145618711830) · [PostgreSQL concurrency check](https://github.com/yashitarora/campusfind-showcase/actions/runs/47502267224/job/145618712041)

### [CompliScan](https://github.com/sawaransh/CompliScan) · Smart India Hackathon (SIH) team project

Our team used PaddleOCR to check product labels. [I fixed a bug](https://github.com/sawaransh/CompliScan/pull/1) that could turn “70 g” on the back of a package into a price of ₹70 on the front. Each extracted value now stays tied to its source photo. **All 8 regression tests passed locally.** [Project overview](https://yashitarora.github.io/#compliscan)

## Experience

**AI/ML Intern · NES Technologies · Summer 2026**

I used weather data and past electricity demand to reduce short-term forecasting error from **11.84% to 6.23% MAPE** on time-ordered validation. I also built a workflow to prioritize unusual meter events for review.

## Tools I use

- **Machine learning and data** — Python, SQL, pandas, NumPy, scikit-learn, PaddleOCR
- **Software development** — FastAPI, Java, Spring Boot, React, PostgreSQL, GitHub Actions

## More work

My six-class emotion classifier achieved **0.8144 macro F1** and **86.38% accuracy** on its test split. [EmotionSense repository](https://github.com/yashitarora/nlp-emotion-app)
