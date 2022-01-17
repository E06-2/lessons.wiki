Deploy to Vercel
1.  Sign up to vercel.com
2.  Use github for sign up
3.  Check in settings > Email. This will be your login email
4.  Open a terminal and type npm install -g vercel
5.  If you are getting errors type sudo npm install -g vercel
6.  Once this is installed you’ll have to login to vercel
7.  Type vercel login
8.  Enter the email you found in your vercel settings
9.  Once entered DO NOT CLOSE YOUR TERMINAL
10. Go to your email client and you should have received an email from vercel
11. Click on the verify button
12. Your terminal should display a congratulations message
13. Lets deploy a React App
14. Open VS Code for the React project you wish to deploy and open a terminal
15. Or open a terminal window and go to the folder containing your React project
16. Type vercel and follow all the prompts
17. Once finished you will get two urls. One that says Inspect and another 
Production
18. If you want to see all the logs and information pertaining to the build and   
deployment of your project click on this url
19.Your site will be the Production url
20. On subsequent deployments for this project type: vercel --prod 
If you receive the following error:
Error! Command "yarn run build" exited with 1
Go to your project, open your package.json file, 
Inside your scripts you should see a build command that says “react-scripts build”
It should be changed to “CI=’ ’  react-scripts build”