# Creating Your First Issue Branch

**Once you've been assigned an issue, you'll need to create a branch to work on it in your local IDE. Issue branches give you the ability to work on the same codebase as your team without creating merge conflicts.**

> First, click the branch dropdown button from the repository home screen:
![image](https://user-images.githubusercontent.com/80142097/193421467-040a7c0c-1dc2-4092-b16c-85cceaeafaf6.png)
Next, type a name that specifically describes the issue you're solving. For example, if the issue you are assigned is to create a new button that links the home page, you might call it _HomePageButton_. After you've typed an appropriate name, click the area circled in red.
![image](https://user-images.githubusercontent.com/80142097/193421525-3a34c0a7-c77f-487a-aa72-7a741e93a02f.png)
Nice you created your first branch! In the picture below you can see you are now in the branch you created (which is a clone of our default branch, "develop")
![image](https://user-images.githubusercontent.com/80142097/193421574-95338330-67af-4b23-8195-8955442e5366.png)

# Cloning a Branch
> Now that we've created an issue branch, let's get it downloaded locally so we can start coding. One way to do this is by copying the HTTPS link to your clipboard.
![image](https://user-images.githubusercontent.com/80142097/193422077-4768a51d-c80d-4d01-b1bf-bdccca5093ad.png)

# 
> Next, open your IDE and find the "Cloning/Get From VCS (Version Control Source)" tool. Since I am using WebStorm, the option will display when I first open the software (if I don't have a program open) or once I click _file->new project_. 
![image](https://user-images.githubusercontent.com/80142097/193422280-d163b5a6-8468-4c8f-889f-96ba23a81031.png)
Paste the link in the URL box and click clone\
![image](https://user-images.githubusercontent.com/80142097/193422396-2edbe6bf-9654-4baf-8fb5-d20a4f993024.png)

# Pushing to the Right Branch
After you've made code changes, you need to confirm that you are pushing them to the correct branch. **_We never will push to develop or production_**, those are updated through merging your issue branch with develop after a pull request is approved. Every IDE has a different implementation of its GIT plugin, but in WebStorm, the "working" branch is displayed in the bottom right. You can switch between branches using the button there, as well as create new ones for convenience. 

> Below is a snippet of my WebStorm footer where I can see I am currently working in the develop branch. Since I was issued a task to create that home page button and I created a new issue branch to handle that I'll need to switch over to work in the _HomePageButton_ branch. Click the red circled area in the footer below to view the branch menu.
![image](https://user-images.githubusercontent.com/80142097/193422660-23956161-0ec8-47af-a232-777f58464b7d.png)
Now, click the branch you want to "checkout." (NOTE: in my case, I already have a local copy of HomePageButton, so you'll probably need to choose the Remote Branch origin/HomePageButton to get it from Github for the first time)

> ![image](https://user-images.githubusercontent.com/80142097/193422825-4b824ea4-5add-403c-a419-a9426892d1cc.png)

> Select Checkout highlighted in blue:

> ![image](https://user-images.githubusercontent.com/80142097/193422865-c762bdf3-0ac8-4465-b6d1-b03326669663.png)

> You have successfully switched working branches! Now you are safe to commit and push changes to the issue branch and make a pull request.

![image](https://user-images.githubusercontent.com/80142097/193422918-fbf5a8d9-3861-41cc-b96d-c7fda4ab1768.png)

# Installing Node

Node.js is a runtime environment we are using to execute our JavaScript code. This means you'll need to download the LTS version from their website [here](https://nodejs.org/en/). Node contains a useful tool called a package manager that will manage our dependency's and prepare scripts that start our code. It is called npm (Node Package Manager) and can be used as a command in a terminal (e.g., npm start).

<img width="478" alt="image" src="https://user-images.githubusercontent.com/80142097/193423230-a298f181-eabf-4d0b-8c17-4283c25d7452.png">

Great! Now that you've downloaded Node.js LTS and run the installer, you can restart your IDE for the changes to take effect. Now, either from your IDE's integrated terminal or your Command Line Interface (CLI), 
* Navigate to the "frontend" directory path. 
* Once you are in the frontend directory (e.g., "C:\Users\Luke\Projects\Music-Insights\frontend"), run "node --version" to verify it has been installed correctly. 
* If it is, Run " npm install " 
* Navigate to the backend directory and run " npm install " as well

Congratulations, you are able to run the code now. All you have to do is setup a one time configuration.

# Setting up a Configuration

Now that we have Node installed and our branch cloned locally, it's time to run some JavaScript. We want to use the play button at the top like we always do but it's not working 😢. That's because we haven't created a run configuration, which is what tells the computer where our script is to link our files as well as which command we want to actually execute etc..

> Start by finding the configuration settings option in your IDE or if you're using WebStorm, click here and select "Edit Configurations":
<img width="1918" alt="image" src="https://user-images.githubusercontent.com/80142097/193423823-b30828c5-ef06-4b89-916e-bb6b6152131c.png">

> Click the plus icon at the top or "Add new":

> <img width="782" alt="image" src="https://user-images.githubusercontent.com/80142097/193423872-4e7f2b2f-b607-4750-aea5-fbe832a14824.png">

> Select "npm" from the dropdown:

> ![image](https://user-images.githubusercontent.com/80142097/193424009-3d56dddd-c2f9-4646-af86-f31b57bf10b0.png)

1. Click the dropdown arrow to the right of the package.json input field and select the filepath that has frontend\package.json at the end
2. Click the dropwdown arrow to the right of the Scripts input field and select "start"
3. Hit apply at the bottom right of the configuration window
4. Hit OK

> ![image](https://user-images.githubusercontent.com/80142097/193424210-84a123e7-bb54-4898-b496-1864175a3b19.png)

Well done. You're ready to hit that big play button and see the code load in browser. 

`app.use((req, res, next) => {`
    `res.header('Access-Control-Allow-Origin', '*');`
    `res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept, x-client-key, x-client-token, x-client-secret, Authorization');`
    `res.header("Access-Control-Allow-Methods", "GET,PUT,POST,DELETE,PATCH,OPTIONS");`
    `next();`
`});`
