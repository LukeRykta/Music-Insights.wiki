# Creating Your First Issue Branch

**Once you've been assigned an issue, you'll need to create a branch to address it in your local IDE. Issue branches give you the ability to create new code features and make changes to add to our development environment.**

First, click the branch dropdown button from the repository home screen:
![image](https://user-images.githubusercontent.com/80142097/193421467-040a7c0c-1dc2-4092-b16c-85cceaeafaf6.png)
Next, type a name that specifically describes the issue you're solving. For example, if the issue you are assigned is to create a new button that links the home page, you might call it _HomePageButton_. After you've typed an appropriate name, click the area circled in red.
![image](https://user-images.githubusercontent.com/80142097/193421525-3a34c0a7-c77f-487a-aa72-7a741e93a02f.png)
Nice you created your first branch! In the picture below you can see you are now in the branch you created (which is a clone of our default branch, "develop")
![image](https://user-images.githubusercontent.com/80142097/193421574-95338330-67af-4b23-8195-8955442e5366.png)

# Cloning a Branch
Now that we've created an issue branch, let's get it downloaded locally so we can start coding. One way to do this is by copying the HTTPS link to your clipboard.
![image](https://user-images.githubusercontent.com/80142097/193422077-4768a51d-c80d-4d01-b1bf-bdccca5093ad.png)
Next, open your IDE and find the "Cloning/Get From VCS (Version Control Source)" tool. Since I am using WebStorm, the option will display when I first open the software (if I don't have a program open) or once I click _file->new project_. 
![image](https://user-images.githubusercontent.com/80142097/193422280-d163b5a6-8468-4c8f-889f-96ba23a81031.png)
Paste the link in the URL box and click clone\
![image](https://user-images.githubusercontent.com/80142097/193422396-2edbe6bf-9654-4baf-8fb5-d20a4f993024.png)

# Pushing to the Right Branch
After you've made some changes, you will need to confirm that you are pushing them to the correct branch. **_We never will push to develop or production_**, those are updated through merging your issue branch with develop after a pull request is approved. 

Every IDE has a different implementation of its GIT plugin, but in WebStorm, the "working" branch is displayed in the bottom right. You can switch between branches using the button there, as well as create new ones for convenience. Below is a snippet of my WebStorm footer where I can see I am currently working in the develop branch. Since I was issued a task to create that home page button and I created a new issue branch to handle that I'll need to switch over to work in the _HomePageButton_ branch. Click the red circled area in the footer below to view the branch menu.
![image](https://user-images.githubusercontent.com/80142097/193422660-23956161-0ec8-47af-a232-777f58464b7d.png)
Now, click the branch you want to "checkout." (NOTE: in my case, I already have a local copy of HomePageButton, so you'll probably need to choose the Remote Branch origin/HomePageButton to get it from Github for the first time)

![image](https://user-images.githubusercontent.com/80142097/193422825-4b824ea4-5add-403c-a419-a9426892d1cc.png)

Select Checkout highlighted in blue:

![image](https://user-images.githubusercontent.com/80142097/193422865-c762bdf3-0ac8-4465-b6d1-b03326669663.png)

You have successfully switched working branches! Now you are safe to commit and push changes to the issue branch and make a pull request.

![image](https://user-images.githubusercontent.com/80142097/193422918-fbf5a8d9-3861-41cc-b96d-c7fda4ab1768.png)





