### Project Title
- alte_meister_front

### What programming language, from frontend to backend?
- Vue JS

## Contents
1. How can necessary languages and frameworks be installed?
   * 1.1 open terminal and write command `npm install -g vue-cli`  



2. How does a new developer clone the repo onto their computer? 
    * 2.1 open terminal and write command  `git clone git@github.com:TheDesignium/alte-meister-front.git`


3. What’s the suggested text editor and how to use it?
    * 3.1 download the Virtual Studio https://code.visualstudio.com/download
    * 3.2 install and open Virtual Studio in your computer
    * 3.3 add the clone's project folder in Virtual Studio workspace 


4. What are need to run the project?
   * 4.1 open terminal under clone's project folder and write command `npm install`

5. What are the different environments and how to run it?
   * 5.1 if local_development(environment) => npm run serve 
	 * 5.1.1 connect with local endpoint server =>  http://localhost:3000/graphql 
   * 5.2 if develop(environment) => npm run serve:develop
	 * 4.2.1 connect with development endpoint server =>  https://oaskjzw2ubd3vbsvjaw7ekmtqu.appsync-api.ap-northeast-1.amazonaws.com/graphql
   * 5.3 if production(environment) => npm run serve:production
	 * 5.3.1 connect with local production endpoint server =>  https://vhwcpvrymfhulej2c2c7jtxlma.appsync-api.ap-northeast-1.amazonaws.com/graphql
   * 5.4 if staging(environment) => npm run serve:staging
	 * 5.4.1 connect with staging endpoint server=> https://da4nr5vw75ht5gxqgfzp3g2qgq.appsync-api.ap-northeast-1.amazonaws.com/graphql

6. Reference the following link to Writing Code
   * https://element.eleme.io/#/en-US/component

7. How to create new form(page)?
   * router.js => vue file => usecase => service 
   * router.js => vue file => store (store data as temporarily)
    ![](https://user-images.githubusercontent.com/45645131/72956677-046d0680-3dcf-11ea-8f61-f72b1256665a.PNG)

8. How to create new git branch? (Manual) 
   * 8.1. open terminal under project folder 
   * 8.2  write command `git checkout -b yourBranchName`
     * 8.2.1 **branch name format** => `features/yourName/yearmonth/issueNumber ` 
   * 8.3 commit your sources changes as following picture
      
   * 8.4 push your commit as following picture 
   
   * 8.5 after pushing,create pull request to merge your branch into staging 
      `Pull Request Sample
			# Abstract
			- xx

			# What is fixed
			- [x] 
			- [x] 
			
			# How to check this PR
			 Please check the following files :
			 - file name

			 - Confirm URL : https://drb4mh1rl6usj.cloudfront.net/YourBranchName/index.html	

			# References Issue
			   Refs [#IssueNumberOnly](YourIssueLink)`
   