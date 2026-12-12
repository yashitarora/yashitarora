# Yashit Arora

**I work on time-series forecasting and anomaly detection.** I’m an AI/ML major at Thapar Institute of Engineering and Technology, graduating in 2028. I’m looking for internships in applied machine learning and data science.

[![Explore my portfolio at yashitarora.github.io](./portfolio-link.svg)](https://yashitarora.github.io/)

[Résumé (PDF)](https://yashitarora.github.io/Yashit_Arora_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/yashit-arora/) · [LeetCode](https://leetcode.com/u/yashitarora/) · [Email me](mailto:arorayashit22@gmail.com)

## Selected projects

### MeterIQ · Team project

Our team built a platform for exploring electricity use, forecasting demand, and investigating unusual readings. I worked on two parts of it.

- **Forecast evaluation.** I removed features that used the value we were trying to predict and applied a common time cutoff across meters. I also restored the anomaly evaluation module and added regression tests to CI. [Forecasting pull request](https://github.com/aarushi2006/MeterIQ/pull/8)
- **Customer billing.** I built the flow that turns a customer’s meter readings into monthly statements. Customers can review usage and bill history, try a demo payment, and download a PDF bill or receipt. [Billing pull request](https://github.com/aarushi2006/MeterIQ/pull/2)

[Open MeterIQ](https://meter-iq.vercel.app/) · [Team repository](https://github.com/aarushi2006/MeterIQ)

### MedLens · Research collaboration

Our team evaluated seven logistic regression models across three patient cohorts. I contributed to model training and evaluation and [wrote a script to reproduce the 14-day kidney injury progression results](https://github.com/aarushi2006/MedLens/pull/1). The rerun matched all 601 saved test predictions. [MedLens repository](https://github.com/aarushi2006/MedLens)

### CampusFind · Independent project

I built a campus lost-and-found app with explainable match suggestions and a staff claim-review workflow. I wrote a PostgreSQL 16 integration test for two staff members approving competing claims on the same item. Exactly one approval succeeds. [Website](https://yashitarora.github.io/campusfind-showcase/) · [Source](https://github.com/yashitarora/campusfind-showcase) · [93 passing tests](https://github.com/yashitarora/campusfind-showcase/actions/runs/47502267224/job/145618711830) · [PostgreSQL concurrency check](https://github.com/yashitarora/campusfind-showcase/actions/runs/47502267224/job/145618712041)

### CompliScan · Smart India Hackathon (SIH) team project

Our team built CompliScan to help inspectors check prices and quantities on product labels using PaddleOCR.

I found that a missing price on the front of a package could be filled with the “70” from “70 g” on the back. In [my fix (PR #1)](https://github.com/sawaransh/CompliScan/pull/1), I changed the evaluator to read each photo separately and keep each field tied to its source image. **All 8 regression tests I wrote passed locally**, including checks for split labels and conflicting prices.

[Team repository](https://github.com/sawaransh/CompliScan) · [Portfolio](https://yashitarora.github.io/#compliscan)

## Experience

**AI/ML Intern · NES Technologies**

I used weather data and past electricity demand to forecast short-term load. On time-ordered validation, I reduced mean absolute percentage error from **11.84% to 6.23%**. I also built a workflow for prioritizing unusual meter events for review.

## More work

My six-class emotion classifier achieved **0.8144 macro F1** and **86.38% accuracy** on its test split. [EmotionSense repository](https://github.com/yashitarora/nlp-emotion-app)
