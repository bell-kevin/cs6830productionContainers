<a name="readme-top"></a>

# 


Skip To Content
Dashboard

    Kevin Bell
    Account

Dashboard
Courses
Calendar
Inbox
History
Kaltura
My Media

    Help


      


    CS 6830 WSU Fall 2025 25336AssignmentsModule 9 - Containers in Production

Fall 2025

    Home
    Announcements
    Modules
    Assignments
    Discussions
    Quizzes
    Syllabus
    Files
    Grades
    Course Evaluations
    People
    Student Resources

Module 9 - Containers in Production
Module 9 - Containers in Production
Due: Sun Nov 2, 2025 11:59pmDue: Sun Nov 2, 2025 11:59pm
Ungraded, 200 Possible Points200 Points Possible
Attempt
In Progress
NEXT UP: Submit Assignment
Unlimited Attempts Allowed

The assignment is outlined in the attached document.

Choose a submission type
Alternative formats


Containers in Production (Module 9)
CS6830 — Fundamentals of Data Engineering
In the last module, we experimented with containers on our local machines. Now, we’re going to try out some AWS services for building, managing and running containers in production. For all these exercises, use the Vocareum lab Containers in Production. As always, provide screenshots to support your work and delete infrastructure when you’ve completed an exercise.
Storing container images
So far, we’ve pulled publicly available container images from Docker Hub and built our own images locally. Now, let’s set up a container registry on AWS where we can store the images we’ve built. We’ll store our images using Amazon ECR (elastic container registry).
Set up ECR. (You can follow Amazon’s official documentation.)
Write a simple Dockerfile that pip installs pandas.
Build your container.
Push your container to ECR.
Show that the container appears in the registry.
Running Container Images in Amazon Fargate
AWS Fargate is a lightweight container hosting service. Fargate is serverless in the sense that underlying compute infrastructure is completely managed—you simply have to stipulate which containers you wish to run and Fargate will deploy them automatically. Create a simple service in Fargate by following this guide.
https://docs.aws.amazon.com/AmazonECS/latest/developerguide/getting-started-fargate.html
Provide screenshots; show that you can access the service hosted on Fargate.
Running a Service on EKS
Amazon EKS (Elastic Kubernetes Service) is designed for use cases that require greater control of underlying resources than Fargate provides. We’ll talk about the motivations and use cases for Kubernetes in a future lecture. EKS is a managed version of Kubernetes that deploys a fleet of EC2 instances to host our container workloads. Deploy a sample application on Kubernetes by following this guide:
https://docs.aws.amazon.com/eks/latest/userguide/sample-deployment.html
Building a Container Image Using AWS CodeBuild
It’s a bad practice to use a locally built container image in production. Instead, we build and test our images from an automated build system. (This is a key ingredient of continuous integration.) For this exercise, we’ll use AWS CodeBuild to build an image. Follow this guide:
https://docs.aws.amazon.com/codebuild/latest/userguide/sample-docker-custom-image.html


--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right"><a href="#readme-top">back to top</a></p>
