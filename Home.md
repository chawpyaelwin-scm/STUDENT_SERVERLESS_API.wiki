### Project Title
- alte_meister_front

### What programming language use(front-end)?
- Vue JS

### Contents
1. **How can necessary languages and frameworks be installed?**
   * open terminal in your computer and write command `npm install -g vue-cli`  



2. **How does a new developer clone the repo onto their computer?**

    * open terminal in your computer and write command  
      `git clone git@github.com:TheDesignium/alte-meister-front.git`


3. **What’s the suggested text editor and how to use it?**
     * 3.1 download the Virtual Studio https://code.visualstudio.com/download
     * 3.2 install and open Virtual Studio in your computer
     * 3.3 add the clone's project folder in Virtual Studio workspace 


4. **What are need to run the project?**
    * open terminal under clone's project folder and write command `npm install`

5. **What are the different environments and how to run it?**
    * 5.1 local_development(environment) => npm run serve 
      * 5.1.1 connect with local endpoint server =>  http://localhost:3000/graphql 
    * 5.2 develop(environment) => npm run serve:develop
      * 5.2.1 connect with development endpoint server => 
            https://oaskjzw2ubd3vbsvjaw7ekmtqu.appsync-api.ap-northeast-1.amazonaws.com/graphql
    * 5.3 production(environment) => npm run serve:production
      * 5.3.1 connect with local production endpoint server =>  
            https://vhwcpvrymfhulej2c2c7jtxlma.appsync-api.ap-northeast-1.amazonaws.com/graphql
    * 5.4 staging(environment) => npm run serve:staging
      * 5.4.1 connect with staging endpoint server=> 
            https://da4nr5vw75ht5gxqgfzp3g2qgq.appsync-api.ap-northeast-1.amazonaws.com/graphql 

6. **Reference the following to Writing Code**
   * https://element.eleme.io/#/en-US/component

7. **How to create new form(page)?**
   * 7.1 router.js => vue file => usecase => service 
   * 7.2 router.js => vue file => store (store data as temporarily)
   * 7.3 step by step
    ![](https://user-images.githubusercontent.com/45645131/72956677-046d0680-3dcf-11ea-8f61-f72b1256665a.PNG)
   * 7.4 If you want to know the file structure ,you can see in
    https://github.com/TheDesignium/alte-meister-front/blob/master/README.md

8. **How to create new git branch? (Manual)**
   * 8.1. open terminal under project folder 
   * 8.2  write command `git checkout -b yourBranchName`
     * 8.2.1 **branch name format** => `features/yourName/yearmonth/issueNumber ` 
   * 8.3 commit your sources changes as following picture
        * 8.3.1 click + button beside of CHANGES        
        * 8.3.2 write message in Message Box
        * 8.3.3 click mark button beside of Source Control   
          ![](https://user-images.githubusercontent.com/45645131/72959212-169f7280-3dd8-11ea-8775-4ce877e86ae8.png)     
   * 8.4 push your commit as following picture 
        * 8.4.1 click refresh button beside of your branch name 
        * 8.4.2 click ok button  
         ![](https://user-images.githubusercontent.com/45645131/72962468-cc6fbe80-3de2-11ea-956b-38d6bd026cf9.png)
   * 8.5 after pushing,create pull request to merge your branch into staging 
        *  8.5.1 [Sample Pull Request](https://github.com/TheDesignium/alte-meister-front/pull/270#issue-363452135)
       
9. **Slack Deploy URL**

   * 9.1 after making 8.4 => appear the deploy url in channel #alte-meister-notify of slack app
    
      ![](https://user-images.githubusercontent.com/45645131/72966820-35a8ff00-3dee-11ea-87de-ce2fb0d158d5.PNG)  
    
    * 9.2 if the deploy url didn't appear,https://drb4mh1rl6usj.cloudfront.net/yourbranchName/index.html
    * 9.3 You can test your pushing contents in that deploy url.
  
    
10. **How to test the GraphQL API?**
     * 10.1 We can test the GraphQL API using Altair GraphQL Client.
        * 10.1.1 Add Altair GraphQL Client?
           (https://chrome.google.com/webstore/detail/altair-graphql-client/flnheeellpciglgpaodhkhmapeljopja?) in your 
            browser 
     * 10.2 alte-meister-front project have four graphql_endpoints (local,development,staging and production). 
         ![](https://user-images.githubusercontent.com/45645131/72959226-215a0780-3dd8-11ea-8f0e-d5c8697809a7.png)  
         
        By referencing following picture, For No.1

           local => use http://localhost:3000/graphql
	       development => use https://oaskjzw2ubd3vbsvjaw7ekmtqu.appsync-api.ap-northeast-1.amazonaws.com/graphql
           staging => use https://da4nr5vw75ht5gxqgfzp3g2qgq.appsync-api.ap-northeast-1.amazonaws.com/graphql
	       production => use https://vhwcpvrymfhulej2c2c7jtxlma.appsync-api.ap-northeast-1.amazonaws.com/graphql
	
	    By referencing following picture, For No.2
 
	       `If you get the data from server => use 'query' document and

	       If you post and put the data to server => use 'mutation'`
     
	    By referencing following picture, For No.3

	       `Click the ADD QUERY under fileds of query or mutation as following picture.
            You will get the query in No.3 place. 
            If occur the red line in No.3 place,you must add the arguments which is you want to get.`

         By referencing following picture, For No.4

               `You can see response result.`
	
	      
      * 10.3 If you learn more about the qraphql,can go to https://graphql.org/learn/

	
			