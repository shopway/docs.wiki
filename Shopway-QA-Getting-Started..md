Welcome to Shopway QA Getting Stated.

Tools We are using:

1) Jita for issue management
2) GitHub for code
3) Heroku for staging server
4) Code Magic for Mobile app build.


# Jira 
Login Jira ([https://shopway.atlassian.net/](https://shopway.atlassian.net/)) with your credentials and navigate to **SHOP board** 
we have 6 Row.
1) **BACKLOG** : Bugs, New feature will add here as a ticket.
2) **SELECTED FOR DEVELOPMENT** : Developers pick there work from here.
3) **IN PROGRESS** : Which tickets are currently working on.
4) **DONE** : Developer is done his work. QA will pick tickets from here.
5) **IN QA** : Which issues are currently under testing.
6) **CLOSED** : This ticket is completed.

Note: if any issue is found during **IN QA** state that ticket will move to **SELECTED FOR DEVELOPMENT** column.

![](https://github.com/shopway/docs/blob/master/QaDoc/jiraBoard.PNG)

# GitHub 
QA need GitHub to view branch's.
We use gmaster ([https://gmaster.io/ ](https://gmaster.io/ )). 

* Download and install it. 
* Singup and Login at gmaster
* Login your GitHub from gmaster and download repositories.
![https://github.com/shopway/docs/blob/master/QaDoc/gmasterLogin.PNG](https://github.com/shopway/docs/blob/master/QaDoc/gmasterLogin.PNG)
* Select your repository where you want to see all branch`s
![https://github.com/shopway/docs/blob/master/QaDoc/repository.PNG](https://github.com/shopway/docs/blob/master/QaDoc/repository.PNG)
* Click on Branch explorer To View Branch`s
![https://github.com/shopway/docs/blob/master/QaDoc/BranchView.PNG](https://github.com/shopway/docs/blob/master/QaDoc/BranchView.PNG)
* _**Note **_: Please Click On** Fetch ALL** (Under Fatch) and  **PULL** every time when you enter **Branch explorer**
![https://github.com/shopway/docs/blob/master/QaDoc/pullAndFetch.png](https://github.com/shopway/docs/blob/master/QaDoc/pullAndFetch.png)

# Heroku
We are using heroku as test/staging server. 
B2C Admin Panel : [https://adminbtwocstage.herokuapp.com/](https://adminbtwocstage.herokuapp.com/)

B2C Api Server URL : [https://apibtwocstage.herokuapp.com/](https://apibtwocstage.herokuapp.com/)

**Before start testing you should take fresh build from appropriate git branch each time.**
### Take Build:

* Login heroku ([https://id.heroku.com/login](https://id.heroku.com/login)) with your credential and go to dashboard.
* Select server which you want build
  * **apibtwocstage** For B2C Api Server Build 
  * **adminbtwocstage** for B2C Admin Panel
* Select **Deploy** Tap
* Select your branch from **Manual deploy** section
* Click on Deploy Branch
![https://github.com/shopway/docs/blob/master/QaDoc/HerokuDeploy.PNG](https://github.com/shopway/docs/blob/master/QaDoc/HerokuDeploy.PNG)
It will take few minutes to complete build and deploy.

# Codemagic
We use codemagic to build our mobile application.

* Login codemagic([https://codemagic.io/login](https://codemagic.io/login)) with your github account
* Go to Apps Section [https://codemagic.io/apps](https://codemagic.io/apps)
* Click On **Start new Build**
![https://github.com/shopway/docs/blob/master/QaDoc/newBuild.PNG](https://github.com/shopway/docs/blob/master/QaDoc/newBuild.PNG)
* select appropriate branch which you want to take build
* Click Start New Build.
![https://github.com/shopway/docs/blob/master/QaDoc/selectAppBranch.PNG](https://github.com/shopway/docs/blob/master/QaDoc/selectAppBranch.PNG)
* When Build is complete you will receive an email with app download link



