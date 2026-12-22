# Guided Lab: Automated Machine Learning using AML

Welcome to your Guided Lab: Automated Machine Learning using AML! We've prepared a seamless environment for you to explore and learn Azure Services. Let's begin by making the most of this experience.

## Module 01: Explore Automated Machine Learning in Azure Machine Learning

### Overall Estimated timing: 60 minutes

## Overview

In this hands-on lab, you'll gain practical experience in using Azure Machine Learning to automate the process of training, evaluating, and deploying machine learning models. You will learn how to create an Azure Machine Learning workspace, utilize automated machine learning to train a model, and deploy the trained model to a real-time endpoint. By following step-by-step tasks, you'll explore how to configure your workspace, train a predictive model using historical data, and deploy it for real-time predictions. By the end of this lab, you'll be proficient in using Azure Machine Learning's automated capabilities, empowering you with the skills to apply machine learning in real-world scenarios without extensive coding.

## Objectives

By the end of this lab, you will be able to create a workspace in Azure Machine Learning, use automated machine learning to train a predictive model, and deploy the model to a real-time endpoint.

1. **Create an Azure Machine Learning workspace**: You will learn how to set up and configure an Azure Machine Learning workspace, which is the foundation for managing your machine learning resources and experiments.

2. **Train a model using automated machine learning**: You will explore how to use Azure’s automated machine learning feature to train a model that predicts ice cream sales, using a dataset of historical sales, seasonal and weather data, and compare different models to find the best one.

3. **Deploy and test the model**: You will learn how to deploy the trained model to a managed online endpoint and test it with sample data, enabling you to integrate the model into applications for practical use.

## Pre-requisites

Basic knowledge of Azure Machine Learning and machine learning concepts. Familiarity with working in the Azure Portal and understanding of datasets and model training would be beneficial.

## Architecture

In this hands-on lab, the architecture flow includes several essential components.

1. **Azure Machine Learning Workspace and AutoML**: Set up a workspace and use AutoML to train a model on ice cream sales data, automatically evaluating multiple algorithms for the best performance. The training job runs on serverless compute.

2. **Model deployment to a managed online endpoint**: Deploy the trained model to a managed online endpoint, which provides a REST API for real-time predictions.

## Architecture Diagram

 ![Lab architecture: create the workspace, then train and deploy the model](../media/lab01-arch.jpg)

## Explanation of Components

1. **Azure Machine Learning Workspace**: A centralized platform for managing machine learning resources, experiments, and models. It allows users to set up, train, and evaluate models efficiently while managing datasets and compute resources.

2. **Automated Machine Learning (AutoML)**: A feature in Azure Machine Learning that automates the process of model selection, training, and evaluation. It allows users to quickly build and optimize models without extensive coding by trying multiple algorithms and configurations.

3. **Managed online endpoint**: A fully managed endpoint that hosts the trained model and returns predictions in real time. In Azure Machine Learning studio, it is shown as a **Real-time endpoint**.

# Getting Started with the lab
 
## Accessing Your Lab Environment
 
Once you're ready to dive in, your virtual machine and **Guide** will be right at your fingertips within your web browser.
 
![Access Your VM and Lab Guide](../media/guide-0707.png)

### Virtual Machine & Lab Guide
 
Your virtual machine is your workhorse throughout the workshop. The lab guide is your roadmap to success.

## Exploring Your Lab Resources
 
To get a better understanding of your lab resources and credentials, navigate to the **Environment** tab.
 
![Explore Lab Resources](../media/env-0707.png)

## Lab Guide Zoom In/Zoom Out
 
To adjust the zoom level for the environment page, click the **A↕: 100%** icon located next to the timer in the lab environment.

![Lab guide zoom option next to the timer](../media/zoomin.png)

## Utilizing the Split Window Feature
 
For convenience, you can open the lab guide in a separate window by selecting the **Split Window** button from the top right corner.
 
![Use the Split Window Feature](../media/split-0707.png)

## Managing Your Virtual Machine
 
Feel free to **Start, Stop, or Restart (2)** your virtual machine as needed from the **Resources (1)** tab. Your experience is in your hands!
 
![Manage Your Virtual Machine](../media/res-0707.png)

<!--
## Lab Duration Extension

1. To extend the duration of the lab, kindly click the **Hourglass** icon in the top right corner of the lab environment. 

    ![Manage Your Virtual Machine](../media/gext.png)

    >**Note:** You will get the **Hourglass** icon when 10 minutes are remaining in the lab.

2. Click **OK** to extend your lab duration.
 
   ![Manage Your Virtual Machine](../media/gext2.png)

3. If you have not extended the duration prior to when the lab is about to end, a pop-up will appear, giving you the option to extend. Click **OK** to proceed.
-->

## Let's Get Started with Azure Portal
 
1. On your virtual machine, click on the Azure Portal icon as shown below:
 
   ![Launch Azure Portal](../media/sc900-image(1).png)

2. You'll see the **Sign into Microsoft Azure** tab. Here, enter your credentials:
 
   - **Email/Username:** <inject key="AzureAdUserEmail"></inject>
 
       ![Enter Your Username](../media/sc900-image-1.png)
 
3. Next, provide your Temporary Access Pass:
 
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>
 
     ![Enter your Temporary Access Pass](../media/pass-0707.png)
 
4. If prompted to stay signed in, you can click **No**.

    ![Stay signed in pop-up with No selected](../media/stay-signed-0707.png)
 
5. If a **Welcome to Microsoft Azure** pop-up window appears, simply click **Cancel**.

## Support Contact
 
The **CloudLabs support team** is available 24/7, 365 days a year, via email and live chat to ensure seamless assistance at any time. We offer dedicated support channels explicitly tailored for both learners and instructors, ensuring that all your needs are promptly and efficiently addressed.
 
Learner Support Contacts:
 
- Email Support: cloudlabs-support@spektrasystems.com
- Live Chat Support: https://cloudlabs.ai/labs-support

Click on **Next** in the lower right corner to move to the next page.

   ![Next button in the lower right corner of the lab guide](../media/automl-next.png)

## Happy Learning !!

