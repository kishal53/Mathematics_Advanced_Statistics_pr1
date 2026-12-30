# 🎓 Expectation Decider
### Probability Analysis Using Student Data – Mathematics and Advanced Statistics

**"Understanding probability through data, calculations, and real-world applications."**

**Author:** Gosai Kishal  
**Project:** Expectation Decider  
**Subject:** Mathematics and Advanced Statistics  

---

## 📋 Table of Contents

- 📌 Overview
- 🎯 Problem Statement
- ✨ Key Features
- 🏗️ Project Structure
- 🔄 Project Workflow
- 📊 Dataset Description
- 🧮 Probability Analysis
- 📈 Results and Findings
- 🛠️ Tech Stack
- 🚀 How to Use
- 🏆 Learning Outcomes
- 👤 Author
- 🙏 Acknowledgements

---

## 📌 Overview

Expectation Decider is a probability analysis project based on a sample dataset of 200 students.

The project applies different probability and statistical concepts to student-related information, including study hours, attendance, group discussion participation, previous test scores, and final examination results.

Python and Google Colab are used to perform mathematical calculations, analyze the dataset, and create visualizations.

This project demonstrates how probability concepts can be applied to understand student performance and relationships between different events.

## 🎯 Problem Statement

**Objective:** To understand and apply different probability concepts using student data.

The project focuses on analyzing student information and calculating probabilities to understand the likelihood of different events.

The main concepts covered are:

1. Probability basics and key terminology.
2. Empirical and theoretical probability.
3. Probability distribution, mean, and variance.
4. Venn diagram and overlapping events.
5. Contingency table and conditional probability.
6. Independent, dependent, and mutually exclusive events.
7. Bayes' Theorem.

## ✨ Key Features

| Feature | Description |
|---|---|
| Dataset Analysis | Analysis of 200 student records |
| Basic Probability | Calculation of probabilities using student data |
| Empirical Probability | Probability based on observed data |
| Theoretical Probability | Probability calculated using combinations |
| Probability Distribution | Distribution of passing students among three selected students |
| Mean and Variance | Calculation of expected value and variation |
| Venn Diagram | Visual representation of overlapping events |
| Contingency Table | Comparison of group discussion and exam results |
| Conditional Probability | Probability of passing given participation in group discussions |
| Event Relationships | Identification of dependent and mutually exclusive events |
| Bayes' Theorem | Calculation of passing probability using given attendance information |

## 🏗️ Project Structure

```text
Expectation_Decider/
│
├── Expectation_Decider.ipynb
│   └── Google Colab notebook containing
│       calculations, code, tables and visualizations
│
├── expectation_decider.csv
│   └── Student dataset containing 200 records
│
├── Expectation_Decider_Notes.pdf
│   └── Handwritten theoretical calculations and explanations
│
└── README.md
    └── Project documentation
```

## 🔄 Project Workflow

```text
Student Dataset (CSV)
        |
        ▼
Importing Python Libraries
        |
        ▼
Loading and Understanding Data
        |
        ▼
Basic Probability Calculations
        |
        ▼
Empirical and Theoretical Probability
        |
        ▼
Probability Distribution
        |
        ▼
Mean and Variance
        |
        ▼
Venn Diagram and Contingency Table
        |
        ▼
Conditional Probability and Event Relationships
        |
        ▼
Bayes' Theorem
        |
        ▼
Results and Conclusion
```

## 📊 Dataset Description

The project uses a sample dataset containing information about 200 students.

| Column | Description |
|---|---|
| study_hours | Number of hours studied per week |
| attendance | Student attendance percentage |
| group_discussion | Whether the student participates in group discussions (Yes/No) |
| previous_test_score | Previous internal test marks out of 100 |
| final_exam_pass | Final examination result (Pass/Fail) |

The dataset is used to calculate probabilities and understand relationships between student-related events.

## 🧮 Probability Analysis

### 1. Probability Basics

Introduced probability and its basic terminology.

Calculated the probability of:
- Passing the final examination.
- Having attendance above 80%.
- Studying more than 10 hours per week.

### 2. Empirical and Theoretical Probability

Calculated empirical probability using observed student results.

Calculated theoretical probability for selecting exactly two passing students and one failing student from a group of three randomly selected students without replacement.

### 3. Probability Distribution, Mean and Variance

Defined a random variable X as the number of passing students among three randomly selected students.

Created a probability distribution for X = 0, 1, 2, and 3.

Calculated the expected value and variance of the distribution.

### 4. Venn Diagram

Created a Venn diagram to represent two events:

- Event A: Students studying more than 10 hours per week.
- Event B: Students having attendance above 80%.

Identified the students belonging to both events and those belonging to neither event.

### 5. Contingency Table and Conditional Probability

Created a contingency table to compare group discussion participation with final examination results.

Calculated:
- Joint probability.
- Marginal probability.
- Conditional probability of passing given participation in group discussions.

### 6. Understanding Relationships

Interpreted conditional probability in simple terms.

Checked whether group discussion participation and passing the final examination are independent, dependent, or mutually exclusive events.

### 7. Bayes' Theorem Application

Applied Bayes' Theorem using the given attendance and examination probability values to calculate the probability of passing when attendance is above 80%.

## 📈 Results and Findings

The following results were obtained from the student dataset.

### Basic Dataset Results

| Metric | Result |
|---|---:|
| Total Students | 200 |
| Students Passed | 149 |
| Students Failed | 51 |
| Students with Attendance Above 80% | 61 |
| Students Studying More Than 10 Hours | 74 |
| Students in Both Groups | 40 |
| Students Participating in Group Discussions | 70 |

### Probability Results

| Calculation | Result |
|---|---:|
| Probability of Passing | 0.745 (74.5%) |
| Probability of Attendance Above 80% | 0.305 (30.5%) |
| Probability of Studying More Than 10 Hours | 0.370 (37%) |
| Empirical Probability of Passing | 0.745 (74.5%) |
| Theoretical Probability of Exactly 2 Passes and 1 Fail | 0.4281 (42.81%) |
| Expected Value (Mean) | 2.235 |
| Variance | 0.5642 |
| Joint Probability of Discussion and Passing | 0.305 (30.5%) |
| Marginal Probability of Passing | 0.745 (74.5%) |
| Conditional Probability of Passing Given Discussion | 0.8714 (87.14%) |

### Probability Distribution

| Number of Passing Students (X) | Probability |
|---:|---:|
| 0 | 0.015856 |
| 1 | 0.144644 |
| 2 | 0.428145 |
| 3 | 0.411355 |
| **Total** | **1.000000** |

### Venn Diagram Results

| Category | Number of Students |
|---|---:|
| Study More Than 10 Hours Only | 34 |
| Attendance Above 80% Only | 21 |
| Both Conditions | 40 |
| Neither Condition | 105 |

### Contingency Table

| Group Discussion | Pass | Fail | Total |
|---|---:|---:|---:|
| Yes | 61 | 9 | 70 |
| No | 88 | 42 | 130 |
| **Total** | **149** | **51** | **200** |

### Event Relationship

Group discussion participation and passing the final examination are **dependent events** because:

P(A ∩ B) = 0.305

P(A) × P(B) = 0.26075

Since these values are not equal, the events are dependent.

They are not mutually exclusive because 61 students participated in group discussions and passed the examination.

### Bayes' Theorem Result

The probability of passing the examination given that a student has attendance above 80% is:

**P(Pass | High Attendance) = 0.7778 = 77.78%**

This result is calculated using the probability values provided in the Bayes' Theorem question.

## 🛠️ Tech Stack

| Tool / Technology | Purpose |
|---|---|
| Python | Programming language for calculations |
| Google Colab | Writing and executing Python code |
| Pandas | Loading and analyzing the dataset |
| NumPy | Mathematical calculations |
| Matplotlib | Creating visualizations |
| Matplotlib-Venn | Creating the Venn diagram |
| CSV | Storing student data |
| Jupyter Notebook (.ipynb) | Documenting code, calculations and results |

## 🚀 How to Use

1. Download or clone the project repository.
2. Open `Expectation_Decider.ipynb` using Google Colab or Jupyter Notebook.
3. Upload `expectation_decider.csv` to the notebook environment.
4. Make sure the dataset file path matches the path used in the notebook.
5. Run the notebook cells in order.
6. View the probability calculations, tables, Venn diagram, and results.
7. Refer to the handwritten notes PDF for theoretical explanations and mathematical calculations.

## 🏆 Learning Outcomes

Through this project, I learned:

- Basic probability concepts and terminology.
- How to calculate empirical and theoretical probability.
- How to create and understand probability distributions.
- How to calculate mean and variance.
- How to represent events using Venn diagrams.
- How to create and interpret contingency tables.
- How to calculate joint, marginal, and conditional probabilities.
- How to identify independent, dependent, and mutually exclusive events.
- How to apply Bayes' Theorem.
- How to use Python libraries for mathematical and statistical analysis.
- How to apply probability concepts to student-related data.

## Video Explanation Link 
Video Link:- https://drive.google.com/file/d/1F-EfKUSA0gOG56WW_OgeL1bgG6rav8qO/view?usp=sharing


## 👤 Author

**Gosai Kishal**

🎓 Student – Computer Engineering

**Project:** Expectation Decider

**Subject:** Mathematics and Advanced Statistics

## 🙏 Acknowledgements

I would like to thank my faculty and institution for providing the opportunity to work on this project.

This project uses a sample student dataset created for educational and probability analysis purposes.

I also acknowledge the developers of Python, Google Colab, Pandas, NumPy, Matplotlib, and Matplotlib-Venn for providing tools that helped me complete this project.

---

**"Mathematics becomes meaningful when we apply it to understand real-world situations."**

**Made with ❤️ using Python and Google Colab.**
