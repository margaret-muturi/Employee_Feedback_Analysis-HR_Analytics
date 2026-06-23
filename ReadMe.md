# Employee Feedback Analysis Using Word Cloud

## Project Overview

This project was developed to support Human Resources in analyzing employee survey responses. Employees were given an opportunity to share additional comments, concerns, and questions through an open-ended survey question. Since reviewing hundreds of text responses manually can be time-consuming, a Word Cloud was used to quickly identify the most frequently mentioned topics and concerns.

The analysis helped HR teams understand recurring themes, prioritize employee concerns, and focus follow-up actions on the issues most frequently raised by staff.

## Business Problem

Employee engagement surveys often generate large volumes of qualitative feedback. Reading every response individually can make it difficult to identify common concerns efficiently.

The objective of this project was to:

* Consolidate employee comments into a single text corpus.
* Remove common words and irrelevant terms.
* Identify frequently mentioned topics.
* Visualize key themes in an easy-to-understand format for management and HR teams.

## Tools and Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* WordCloud

## Methodology

### 1. Data Collection

Employee survey responses were imported from an Excel file containing feedback submitted through an employee satisfaction survey.

### 2. Data Preparation

The open-ended comments field was extracted and combined into a single text string. Missing values were handled and custom stop words were added to remove common but non-informative words such as:

* yellow
* training
* trainings
* client
* kindly
* make
* will

Standard WordCloud stop words were also applied.

### 3. Text Analysis

A Word Cloud was generated from the cleaned text data. Word size was determined by frequency, allowing the most commonly mentioned topics to stand out visually.

### 4. Visualization

The final visualization highlighted recurring themes and concerns raised by employees, enabling HR stakeholders to quickly identify areas requiring attention.

## Key Outcomes

* Reduced the time required to review large volumes of employee feedback.
* Improved visibility into recurring employee concerns.
* Enabled HR teams to focus discussions on the most frequently mentioned topics.
* Provided a simple and intuitive visualization for management reporting.


## Skills Demonstrated

* Data Cleaning
* Text Preprocessing
* Exploratory Text Analysis
* Data Visualization
* Employee Survey Analysis
* Stakeholder Reporting
* Python Programming


## Conclusion

This project demonstrates how simple text analytics techniques can transform qualitative employee feedback into meaningful insights. By leveraging Python and Word Clouds, HR teams were able to quickly identify common concerns and make more informed decisions based on employee feedback.
