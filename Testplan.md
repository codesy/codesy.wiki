codesy.io Testplan 

1. Intro


Quality Assurance testing for codesy.io 


2. Objectives and Tasks


Objectives: Test user experience upon installation of codesy across Chrome, Firefox and Opera browsers on mac and pc. 

Tasks: Installation and deployment 

3. Scope


Testing ease of installation on multiple browser and operating systems and functioning of features. 

4. Testing Strategy 


Monitoring Client experience from website - installation - sign up - information acquisition - bid 


5. Test Types 


    5.1 Download/Install 

    5.2 New Users (Stage)

    5.3 Widget Testing 

    5.4 Updates 

6. Test Schedule 

7. Control Procedures

    7.1 Reviews

    7.2 Issue Reporting 

    7.3 Change Requests 

8. Approvals 

--------------------------------------------------------------------------------------------------------------------------------

**5. Test Types**

   **5.1 Download/Install**

Chrome: 
1. codesy.io 
2. sign in with github
3. download for chrome 
4. Redirect to chrome web store (https://chrome.google.com/webstore/detail/codesyio/hodcjbmkedjlhlimhcobafpnehhpdnfe/related)
5. add to chrome 
6. add extension (popup)
7. refresh codesy.io page 
8. Browser Extension Installed 
9. Add Credit Card information 

Firefox:
1. codesy.io
2. sign in with GitHub
3. download for Firefox 
4. add to Firefox (https://addons.mozilla.org/en-US/firefox/addon/codesy-io/)
5. Install (popup)
6. refresh codesy.io page 
7. Browser Extension Installed 
8. Add Credit Card Information 

Opera:
1. codesy.io 
2. sign in with GitHub 
3. download for opera 
4. add to opera (https://addons.opera.com/en/extensions/details/codesyio/)
5. install (stays on page)
6. refresh codesy.io page 
7. Browser Extension installed 
8. Add Credit Card Information 


**5.2 Testing New Users (Stage)**

Codesy-stage address:

codesy-stage.herokuapp.com/admin

Chrome:
1. codesy/admin as
2. Delete testuser@codesy.io 
3. Sign out of codesy and git 
4. Sign in github as testuser@codesy.io
5. Sign in codesy-stage as testuser@codesy.io
   * Verify thank you page  
6. Sign out of github 
7. Sign in github and codesy-stage aprilchomp
8. Activate testuser@codesy.io 
   * Admin - Users - Active - Save 
9. Sign out codesy-stage and github aprilchomp
10. Sign in gitbub testuser@codesy.io 
11. Sign in codesy-stage as testuser@codesy.io
   * Verify Add CC page


Test Credit Card Numbers:

https://stripe.com/docs/testing#cards

All Broswers:
1. Sign in github as testuser@codesy.io
2. Sign in codesy-stage as testuser@codesy.io 
   * Verify Thanks for signing up page 


**5.3 Widget Testing**

Build Latest Extension Version 
1. Terminal 
2. Widgets Directory 
3. git pull (checks for latest version on master)

   To check a specific branch…
   * git fetch origin
   * git checkout origin/<branch-name>
4. npm install (or, npm install -g)
5. gulp publish-all 


Install/Widget  - Developer Mode

Chrome: (zip)
1. codesy.io - ensure homepage with video 
2. Settings - Extensions 
3. Check Developer Mode
4. Load unpacked extensions 
5. Navigate to Folders - Widgets / Build / (unzipped folder) codesy-0.0.0.?
6. Refresh codesy.io 
7. Sign In 
   * You are ready to bid page


Firefox: (.xpi)
1. codesy.io - ensure homepage with video 
2. about:debugging (address bar)
3. Load Temporary Add-on
4. Navigate to Folders Widgets / Build / .xpi 
5. Refresh codesy.io
6. Sign In 
   * You are ready to bid page


Opera: (zip)
1. codesy.io - ensure homepage with video 
2. Extensions 
3. Developer Mode
4. Load unpacked Extensions
5. Navigate to Folders Widget / Build / (unzipped folder) codesy-0.0.0.?
6. Refresh codesy.io 
7. Sign In 
   * You are ready to bid page

Testing Widget Install Success on Chrome, Firefox, Opera 
1. Navigate to codesy repository 
2. Select an issue 
3. verify widget appears 

**5.4 Updates**

new Install/Update behavior to test on each browser:
1. De-install addon
2. Open a codesy home page.  Link to addon should be displayed
3. Open a github issue. Codesy widget should not be displayed
4. Install the addon and confirm next two steps happen automatically
5. ** The codesy home page is selected and reloaded.  The 'you are ready' page should be displayed.
6. ** The github issue page will reload in the background
7. Check the codesy home page for console errors
8. Select the github issue tab.  The widget should be displayed.
9. Check the console for errors

