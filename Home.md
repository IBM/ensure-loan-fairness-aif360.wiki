# Short Name

Ensure Loan Fairness

# Short Description

A demonstration of the AI Fairness 360 toolbox for bias metrics, explanations, and remediation.

# Offering Type

Cognitive

# Introduction

During the training of Machine Learning models data scientists have observed that the model can include some type of bias. Due to the black box nature of the training process, these biases are difficult to root out. The [AI Fairness 360 toolbox](https://github.com/IBM/AIF360) offers a means to identify and quantify these biases, as well as a path for remediation.

# Author

By Michael Hind and Karthikeyan Natesan Ramamurthy

# Code

* https://github.com/IBM/ensure-loan-fairness-aif360

# Demo

* link to demo video

# Video

* link to youtube video

# Overview
A machine learning model makes predictions of an outcome for a particular instance. (Given an instance of a loan application, predict if the applicant will repay the loan.) The model makes these predictions based on a training dataset, where many other instances (other loan applications) and actual outcomes (whether they repaid) are provided. Thus, a machine learning algorithm will attempt to find patterns, or generalizations, in the training dataset to use when a prediction for a new instance is needed. (For example, one pattern it might discover is "if a person has salary > USD 40K and has outstanding debt < USD 5, they will repay the loan".) In many domains this technique, called supervised machine learning, has worked very well.

However, sometimes the patterns that are found may not be desirable or may even be illegal. For example, a loan repay model may determine that age plays a significant role in the prediction of repayment because the training dataset happened to have better repayment for one age group than for another. This raises two problems: 1) the training dataset may not be representative of the true population of people of all age groups, and 2) even if it is representative, it is illegal to base any decision on a applicant's age, regardless of whether this is a good prediction based on historical data.

[AI Fairness 360](https://github.com/IBM/AIF360) is designed to help address this problem with fairness metrics and bias mitigators. Fairness metrics can be used to check for bias in machine learning workflows. Bias mitigators can be used to overcome bias in the workflow to produce a more fair outcome.

When the reader has completed this Code Pattern, they will understand how to:

* Compute a fairness metric on original data using [AI Fairness 360](https://github.com/IBM/AIF360)
* Mitigate bias by transforming the original dataset
* Compute fairness metric on transformed training dataset

# Flow

![](https://github.com/IBM/ensure-loan-fairness-aif360/blob/master/doc/source/images/architecture.png)

1. User interacts with Watson Studio to create a Jupyter notebook
1. Notebook imports the AIF360 toolkit.
1. Data is loaded into the notebook.
1. User runs the notebook, which uses Samya tookit to assess fairness of Machine Learning model.

# Included components

* [Jupyter Notebook](http://jupyter.org/): An open source web application that allows you to create and share documents that contain live code, equations, visualizations, and explanatory text.
* [Tensorflow](https://www.tensorflow.org/): An open source software library for numerical computation using data flow graphs.
* [Watson Studio](https://www.ibm.com/cloud/watson-studio): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

## Featured technologies

* [Artificial Intelligence](https://medium.com/ibm-watson): Artificial intelligence can be applied to disparate solution spaces to deliver disruptive technologies.
* [Data Science](https://medium.com/ibm-watson): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.

# Featured technologies

# Blog

## Blog Title

AI Fairness 360: Raising AI Right!

## Blog Author

This post is co-authored by Aleksandra Mojsilovic, IBM Research Fellow,  Angel Diaz, Vice President, Developer Technology and Advocacy. and Ruchir Puri, Chief Architect, IBM Watson

## Blog Content

https://ibm.ent.box.com/notes/314203786418?s=paapkzcm5y2mq4owzf41sqd27yw7em0t

# Links

* [AI Fairness Toolkit (AIF360)](https://github.com/IBM/AIF360)
* [Contact AIF360 team on Slack](https://aif360.slack.com/)

