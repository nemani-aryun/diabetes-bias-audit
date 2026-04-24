# Auditing Algorithmic Bias in a Clinical Diabetes Prediction Model
### Written Brief — DSCI 305 Final Project
**Author:** Aryun Nemani | **Date:** April 24, 2026

---

## 1. Intended Audience

This project is directed at two overlapping audiences: (1) healthcare data scientists and clinical informaticists who build or procure machine learning tools for patient risk stratification, and (2) hospital administrators and policymakers who make deployment decisions about algorithmic systems without always having the technical tools to interrogate their fairness properties. A secondary audience includes students and researchers learning reproducible and ethical practices for evaluating predictive models before they reach clinical settings.

---

## 2. The Problem

Machine learning models trained on observational health data are increasingly used to flag patients for additional screening, intervention, or resource allocation. When these models perform unevenly across demographic subgroups, they do not merely underperform, but they actively reproduce and amplify existing health inequities.

This project audits a logistic regression classifier trained on the Pima Indians Diabetes Dataset, a widely used benchmark that has appeared in published clinical ML research. The dataset contains 768 records of Pima Indigenous women with eight clinical features (glucose tolerance, BMI, insulin, blood pressure, skin thickness, number of pregnancies, a genetic risk score, and age) and a binary diabetes diagnosis outcome. Superficially, the model performs reasonably well overall (ROC-AUC of 0.813, accuracy of 73.4%). However, aggregate metrics conceal the question that matters most in a clinical context: Who does the model miss?

In healthcare, false negatives can cause significant harm. A missed diagnosis can delay treatment for years, with serious downstream consequences for a disease as manageable as Type 2 diabetes when caught early.


---

## 3. Framework Application: NIST AI Risk Management Framework (AI RMF 1.0)

The NIST AI RMF organizes responsible AI development around four iterative functions: Map, Measure, Manage, and Govern. This audit operationalizes all four.

**Map**. Before modeling, the project documented the deployment context and its stakes. The dataset presents a significant data quality problem: five clinical variables encode missing values as physiological zeros (e.g., blood pressure of zero, BMI of zero), which are impossible in living patients. As shown in Figure 1, Insulin is missing in approximately 49% of records, and SkinThickness in roughly 30%. The NIST RMF's Map function requires identifying risks before they become embedded in a model. Training on uncorrected zeros would have introduced systematic error from the start; here, zeros were replaced with NaN and imputed using column medians. The dataset's narrow demographic of exclusively Pima women was also documented as a known limitation that should constrain any claims about generalizability.

**Measure**. The audit's core contribution is the subgroup fairness analysis in Notebook 3. Rather than reporting only overall accuracy, the project disaggregated false negative rates (FNR) and false positive rates (FPR) by age and BMI subgroups. The findings are stark. Among younger patients (under 35), the model misses 50.0% of true diabetics, resulting in a coin-flip detection rate for the group, which makes up 65% of the dataset. Among older patients (35 and above), the FNR drops to 10.7%, indicating the model reliably detects disease among the patients it was easiest to learn from, while failing the majority of the patient population. The BMI analysis reveals an equally dramatic gradient: the FNR for low-BMI patients is 57.1%, compared to just 9.5% for high-BMI patients. The intersectional analysis (Figure 10) shows that the worst affected subgroup (younger patients with low BMI) has an FNR of 80.0%: four out of five diabetic patients in that cell are missed entirely.

The model is not failing randomly, but it has learned to associate diabetes with the features most common in older, higher-BMI patients. This inaccuracy occurs because the signal in the training data is strongest at that point. For patients who do not match that profile, it is nearly useless as a screening tool.

**Manage**. Based on these findings, three mitigations are recommended. First, decision thresholds should be adjusted per subgroup rather than applied uniformly: lowering the probability cutoff for the younger, low-BMI subgroup would increase sensitivity where it is currently worst. Second, any deployment should require human-in-the-loop (HITL) review, particularly for patients flagged as negative, rather than treating the model's output as a final decision. Third, the dataset's severe insulin missingness (49%) should be addressed through prospective data collection before any practical application, as imputation cannot substitute for measurements that were never taken.

**Govern**. The NIST RMF's Govern function calls for ongoing oversight structures, not just one-time audits. For a model like this, governance would require: IRB review before clinical deployment, regular audits after model updates or population shifts, clear documentation of the model's known limitations (a model card is included in this repository), and transparent disclosure to clinicians using the tool about its differential performance by patient subgroup.


---

## 4. Potential Impact and Limitations

The primary contribution of this project is not a better model but a replicable audit workflow. The pipeline (EDA → model training → fairness audit) can be adapted to any binary classification task in a health context. By releasing it as an open GitHub repository with full documentation, the project aims to lower the barrier for practitioners who want to interrogate their models but lack a structured framework for doing so.

The limitations of this specific dataset are significant and should be stated plainly. The Pima Indians Diabetes Dataset is narrow by design: all subjects are women of a single Indigenous population, collected decades ago under conditions that have not been fully disclosed. The age and BMI subgroups used here are the only demographic proxies available in the data, as race, socioeconomic status, geography, and access to prior care are all absent. The disparities found here are therefore likely an underestimate of the disparities that would appear in a demographically heterogeneous patient population. As Obermeyer et al. (2019) demonstrated in a widely cited audit of a commercially deployed healthcare algorithm (“Dissecting racial bias in an algorithm used to manage the health of populations”), predictive models trained on proxies for health need can systematically deprioritize black patients even when race is not a feature. The methodology used here of disaggregating error rates, not just aggregate accuracy, is precisely the approach needed to surface those problems before deployment, not after.

---

## AI Disclosure

Code in Notebooks 1–3 was drafted by the author and annotated/formatted with Claude Sonnet 4.5 (Anthropic). Key prompts included: *"Edit  Python for EDA, model training, and subgroup fairness audit for workflow efficiency, annotation, and general corrections."* All analytical decisions, interpretations, and conclusions are the student's own. Per course AI policy (DSCI 305, Spring 2026).

