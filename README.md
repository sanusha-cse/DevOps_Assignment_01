\# DEVOPS ASSIGNMENT - 01



\*\*Course:\*\* DevOps  

\*\*Assignment Type:\*\* Scenario-Based / Application-Oriented  

\*\*Name:\*\* R. Sanusha  

\*\*Register Number:\*\* UTK24CS1001  

\*\*Department:\*\* Computer Science and Engineering  

\*\*Institution:\*\* Karunya Institute of Technology and Sciences



\---



\## Question 1: Version Control Using Git



\*\*Scenario:\*\* A team of five developers is working on the same project. One developer accidentally overwrites another developer's code. Explain how Git branching, merging, and version control can prevent this problem.



\### Answer:



Git is a distributed version control system that helps developers track changes and collaborate on projects without overwriting each other's code.



\*\*1. Branching\*\*

\- Each developer creates a separate branch for their task.

\- Developers can work independently without affecting the main branch.

\- For example, one developer works on the login feature while another works on the payment feature.



\*\*2. Merging\*\*

\- After completing their work, developers create a Pull Request.

\- The team leader reviews the code before merging it into the main branch.

\- Git identifies merge conflicts if multiple developers modify the same lines.

\- Developers resolve conflicts before completing the merge.



\*\*3. Version Control\*\*

\- Git maintains the history of all code changes.

\- Each commit records the changes made by a developer.

\- Previous versions can be restored if code is accidentally overwritten.

\- Commands such as `git log`, `git diff`, and `git revert` help track and recover changes.



\*\*Example Git Commands:\*\*



```bash

git branch feature-login

git checkout feature-login

git add .

git commit -m "Added login feature"

git checkout main

git merge feature-login

```



\*\*Conclusion:\*\*



Git branching, merging, and version control help developers collaborate safely, prevent accidental code overwriting, track changes, and maintain project stability.



\---



\## Question 2: Online Shopping Application



\*\*Scenario:\*\* An e-commerce company frequently releases new features. However, manual testing and deployment take several days. How can DevOps practices help automate the software development and deployment process?



\### Answer:



DevOps combines Development and Operations practices to improve collaboration and automate software delivery. It helps e-commerce companies release new features quickly and reliably.



\*\*1. Continuous Integration (CI)\*\*

\- Developers regularly upload their code to a shared Git repository.

\- Tools like GitHub and Jenkins automatically detect code changes.

\- The application is automatically built whenever new code is pushed.



\*\*2. Automated Testing\*\*

\- Automated testing checks whether new features work correctly.

\- Unit testing, integration testing, and functional testing are performed.

\- Bugs can be identified early without spending several days on manual testing.



\*\*3. Continuous Delivery / Deployment (CD)\*\*

\- After successful testing, the application is prepared for deployment.

\- The tested application can be automatically deployed to staging or production.

\- This reduces manual work and deployment time.



\*\*4. Containerization\*\*

\- Docker packages the application with its dependencies.

\- Containers ensure that the application runs consistently across different environments.

\- This reduces environment-related errors.



\*\*5. Cloud Deployment\*\*

\- Cloud platforms such as AWS, Microsoft Azure, and Google Cloud can host the shopping application.

\- Cloud services allow the company to scale resources based on customer traffic.



\*\*6. Monitoring and Feedback\*\*

\- Tools like Prometheus and Grafana monitor application performance.

\- Errors, server usage, and application availability can be tracked.

\- Developers can quickly identify and fix problems.



\### CI/CD Pipeline



Code Development → GitHub → Jenkins → Automated Testing → Docker → Cloud Deployment → Monitoring



\*\*Conclusion:\*\*



By implementing DevOps practices such as Git, Jenkins, automated testing, Docker, cloud deployment, and monitoring, the e-commerce company can reduce manual effort, minimize errors, improve collaboration, and release new features faster.



\---



\## References



1\. Git Documentation: https://git-scm.com/doc

2\. Jenkins Documentation: https://www.jenkins.io/doc/

3\. Docker Documentation: https://docs.docker.com/

4\. AWS Documentation: https://docs.aws.amazon.com/

