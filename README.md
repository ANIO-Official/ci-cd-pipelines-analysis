# CI/CD Pipelines Analysis

## The Single Most Important Business Reason for the CI/CD (DevOps) Pipeline
The most important business reason for the **CI/CD pipline** is its simplicity and efficiency that leads to lower overhead cost and better final product quality. 

Teams can create a detailed step by step process for commits using Continous Integration, which will help them detect integration bugs before merging to the main branch. Once this process is defined, it is reusable and lowers the time and money necessary for debugging. 

Continous Deployment allows the team to define their specific process to deploying the application. Thus automatically triggering once the Continous Integration changes result in success. There's no longer the need to painstakingly do this process by hand. Do it once, and profit financially, time-wise, and in product quality.

## Continuous Integration VS. Continuous Deployment
**Continous Integration (CI)** is the automated process of developers continously commiting their code to a repository frequently (often daily) to merge code changes to the main branch and identify any integration bugs.

**Continuous deployment (CD)** is the automated deployment process after a change successfully intergrates into the main brainch via the CI stage. Continuous Integetration ends and Continous Deployment begins once a change to the main branch is successful. The cycle loops and begins again when more changes are made to the application and are needed to be pulled via the CI process.

## Recommended CI/CD Tool: (For Small, Budget Concious Startups with code on GitHub)
Between **GitHub Actions**, **GitLab CI**, and **Jenkins**, I'd recommend GitHub Actions as the most budget friendly for startups with code on GitHub. Why?

- GitHub Actions has a **FREE TIER** that includes 2,000 Linux minutes a month.
- When your code is already on GitHub, you can easily and instantly setup GitHub actions using a `.github/workflows` file. 

It's best to remember, **"If your code is on GitHub, go with GitHub Actions**. Just as easy it is to remember because it's the name, it is easy to get started with GitHub Actions. You won't regret it.

```JS
//Folder Structure

> .github
    > workflows
        deploy.yml

```

## Jenkins VS. GitHub Actions: When is Jenkins the better choice?
GitHub Actions is wonderful, but there are cases where Jenkins can be the better choice even with it's higher maintenance cost. Here's a few:

- Your team is looking for unlimited customization for your CI/CD pipeline *and* you have someone on your team that is familiar or open to upskill & learn **[Groovy](https://www.jenkins.io/doc/pipeline/steps/groovy/)**.
- Your team loves plugins for your CI/CD pipeline. Jenkins have plugins for literally everything you need.
- Your team's app is a Legacy App that loves customization and has the patience to work with it. 


## Looking Back: Where could *I* have benefited from a CI/CD Pipeline?
Looking at previous projects I have personally created, I find that my React App **Your Next Meal App** in particular would have benefited from the CI/CD Pipeline. In order to ensure my application ran as expected, (without any fetch errors leading to blank displays on build), I repeatedly went back in forth checking and testing my patches for the app's updated build on Netlify. A CI/CD Pipleline could have automated my process of checking if my updates reflected properly in my deployment for me.


## Reference

Per Scholas | Deploying MERN Applications | Lesson 1

[GitHub Actions vs. GitLab CI vs. Jenkins: Which CI/CD Tool Fits Your Stack?](https://dev.to/alex_aslam/github-actions-vs-gitlab-ci-vs-jenkins-which-cicd-tool-fits-your-stack-21d6) 

[DevOps CI/CD Explained in 100 Seconds](https://www.youtube.com/watch?v=scEDHsr3APg) 

[CI/CD Tutorial using GitHub Actions](https://youtu.be/YLtlz88zrLg?feature=shared) 

## Author
[Amanda Ogletree](https://www.linkedin.com/in/amanda-ogletree-anio/)