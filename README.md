# EXP 5 – Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## 1. AIM

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems using ChatGPT. The experiment focuses on improving the quality, accuracy, clarity, completeness, and usefulness of AI-generated solutions.

## 2. PROJECT TITLE

**AI-Driven Cybersecurity Threat Detection System**

## 3. PROBLEM STATEMENT

Traditional cybersecurity systems mainly depend on predefined rules and signatures to identify threats. They may fail to detect new and unknown cyberattacks. Therefore, an AI-driven cybersecurity threat detection system is proposed to analyze network traffic, identify suspicious activities, detect potential attacks, and generate security alerts using Machine Learning techniques.

## 4. SELECTED ENGINEERING SCENARIO

The selected scenario is detecting malicious network traffic using Machine Learning.

The system analyzes network traffic data, identifies abnormal patterns, classifies suspicious activities, and alerts administrators about possible cyber threats.

**Expected solution:**
- Collect network traffic data.
- Preprocess and clean the dataset.
- Extract important network features.
- Train a Machine Learning model.
- Detect normal and malicious traffic.
- Generate security alerts.

## 5. AI TOOL USED

**ChatGPT:** Used to generate, analyze, and compare solutions using different prompting techniques.

## 6. BASE PROMPT (NAÏVE PROMPT)

"How can I develop an AI-based cybersecurity threat detection system?"

**AI-generated output:**

An AI-based cybersecurity threat detection system can be developed using Machine Learning algorithms. First, collect network traffic data, preprocess the dataset, train a classification model, and evaluate its performance. The system can identify suspicious network activities and generate alerts.

## 7. DIFFERENT PROMPTING TECHNIQUES

### Technique 1 – Straightforward Prompt

**Prompt:**

"Suggest a method to detect cyber threats using Machine Learning."

**AI-generated output:**

Use network traffic datasets to train a Machine Learning classification model. Algorithms such as Random Forest, Decision Tree, and Support Vector Machine can classify network traffic as normal or malicious. Evaluate the model using accuracy, precision, recall, and F1-score.

### Technique 2 – Role-Based Prompt

**Prompt:**

"Act as a cybersecurity expert and explain how to design an AI-driven cybersecurity threat detection system for a final-year engineering project."

**AI-generated output:**

As a cybersecurity expert, I recommend developing a network intrusion detection system using Python and Machine Learning.

The development steps include:

1. Collect network traffic datasets.
2. Perform data preprocessing.
3. Select relevant network features.
4. Train a Random Forest classifier.
5. Evaluate the model using standard metrics.
6. Develop a dashboard to display detected threats.
7. Generate alerts when malicious traffic is identified.

### Technique 3 – Step-by-Step Prompt

**Prompt:**

"Explain step by step how to implement an AI-based cybersecurity threat detection system using Python, including dataset preparation, preprocessing, model training, testing, and threat detection."

**AI-generated output:**

Step 1: Collect network traffic datasets such as CICIDS2017.

Step 2: Import the dataset using Pandas.

Step 3: Remove duplicate records and handle missing values.

Step 4: Encode categorical features and normalize numerical data where appropriate.

Step 5: Divide the dataset into training and testing sets.

Step 6: Train a Random Forest classification model.

Step 7: Evaluate the model using confusion matrix, accuracy, precision, recall, and F1-score.

Step 8: Use the trained model to classify new network traffic records.

Step 9: Generate alerts for suspicious activities.

### Technique 4 – Context-Based Prompt

**Prompt:**

"I am a final-year Computer Science engineering student developing an AI-driven cybersecurity threat detection system. My project uses Python, Pandas, Scikit-learn, and Machine Learning. Suggest a practical architecture, suitable algorithms, and implementation steps for detecting malicious network traffic."

**AI-generated output:**

A suitable architecture consists of five modules:

1. Data Collection Module – Collect network traffic information.
2. Preprocessing Module – Clean and transform the collected data.
3. Detection Module – Apply a trained Machine Learning model.
4. Alert Module – Identify suspicious traffic and generate notifications.
5. Dashboard Module – Display network activity and detection results.

Random Forest is a suitable starting algorithm because it handles complex classification tasks and provides feature importance information.

The system can be implemented using Python, Pandas, Scikit-learn, and Flask.

### Technique 5 – Constraint-Based Prompt

**Prompt:**

"Design a cybersecurity threat detection system using Python and Machine Learning. Use only open-source tools, keep the implementation suitable for a student project, explain the architecture, and suggest an efficient classification algorithm with evaluation metrics."

**AI-generated output:**

A cost-effective solution can be developed using Python, Scikit-learn, Pandas, and Flask.

Recommended components:

- Dataset: CICIDS2017.
- Algorithm: Random Forest.
- Programming language: Python.
- Data processing: Pandas and NumPy.
- Visualization: Matplotlib.
- Web interface: Flask.

The model should be evaluated using accuracy, precision, recall, F1-score, and false positive rate.

The implementation can be divided into data preprocessing, model development, testing, and dashboard development.

## 8. COMPARISON AND EVALUATION TABLE

| Prompting technique | Quality | Accuracy | Depth |
|---|---|---|---|
| Naïve prompt | Moderate | Moderate | Low |
| Straightforward | Good | Good | Moderate |
| Role-based | Very good | Good | High |
| Step-by-step | Very good | Good | High |
| Context-based | Excellent | Very good | High |
| Constraint-based | Excellent | Very good | High |

## 9. ANALYSIS AND OBSERVATIONS

1. Naïve prompts provide general answers with limited technical details.
2. Straightforward prompts generate direct and relevant solutions.
3. Role-based prompting provides expert-oriented explanations.
4. Step-by-step prompting produces organized implementation procedures.
5. Context-based prompting generates project-specific solutions.
6. Constraint-based prompting produces practical solutions within specified requirements.

**Observation:** ChatGPT provides more relevant, detailed, and useful responses when prompts contain clear objectives, technical requirements, project context, and constraints.

Naïve prompts may work equally well for simple questions, but improved prompts are more effective for complex engineering problems.

## 10. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Context-Based + Constraint-Based Prompting**

This combination provides project-specific guidance while considering implementation requirements, available technologies, and practical limitations.

## 11. REFINED / FINAL PROMPT

"Act as an experienced AI and cybersecurity engineer. I am developing an AI-driven cybersecurity threat detection system as my final-year engineering project using Python and Machine Learning. Design a practical system to identify malicious network traffic. Explain the system architecture, recommend a suitable public dataset, describe preprocessing techniques, suggest appropriate classification algorithms, provide implementation steps, and explain evaluation metrics. Consider open-source tools, low development cost, accuracy, and real-world feasibility. Present the solution in a structured and easy-to-understand format."

## 12. ENGINEERING VALIDATION

The proposed solution can be validated through the following methods:

1. Test the system using a publicly available network traffic dataset.
2. Verify that the preprocessing process handles missing and duplicate values.
3. Train and test the classification model using separate datasets.
4. Evaluate the model using accuracy, precision, recall, and F1-score.
5. Check false positive and false negative predictions.
6. Verify whether the system generates alerts for suspicious traffic.
7. Test the dashboard and confirm that results are displayed correctly.

The AI-generated recommendations should be validated through actual implementation and experimental testing before claiming successful threat detection.

## 13. CONCLUSION

Different prompting techniques were successfully compared using an AI-driven cybersecurity threat detection system as the engineering problem. The experiment demonstrated that prompt clarity, context, role assignment, and constraints significantly influence the quality and depth of ChatGPT responses.

Among the evaluated techniques, context-based and constraint-based prompting produced more practical and detailed engineering solutions. Therefore, selecting an appropriate prompting technique helps improve AI-assisted problem-solving and supports effective engineering project development.

## RESULT

The different prompting techniques were successfully executed and compared using ChatGPT. The results demonstrated that improved prompts generally provide more relevant, accurate, detailed, and useful solutions than naïve prompts for complex engineering problems.
