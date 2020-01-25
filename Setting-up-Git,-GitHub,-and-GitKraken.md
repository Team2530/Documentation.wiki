Git is a version-control system for code. GitHub is a cloud database for Git where we store our code and documentation. Everyone on the team can download, edit, and upload code here. To edit the code using VSCode, you need to set up GitKraken.

## Setting up Git
- First, check to see if Git is already installed. In the File Explorer, go to This PC > Local Disk > Program Files and look for a folder named "Git". Also, VSCode should alert you if it doesn't detect Git.
- Go to [their website](https://git-scm.com/) and download the installer.
- Run the installer. Leave everything at their default settings.

## Setting up GitHub
Before you begin, create a [GitHub](github.com) account. Use whatever email or name, it really doesn't matter too much. Just keep it school-appropriate.

Find out who has admin access to the team's GitHub and ask to join. You can't do anything programming-related without being a part of the [Team2530 Organization.](https://www.github.com/Team2530) You need to be a part of it to edit code or make documentation.

While they get on that, you can set up GitKraken.

## Setting up GitKraken
- Download it at [their website](https://www.gitkraken.com/).
- Run the installer.
- When the installation is finished, GitKraken will prompt you to sign in. Click "Sign in with Github." (Make sure you're actually signed in to GitHub first.)
- A webpage will open requesting access to your GitHub account. Click "Authenticate".
- When the authentication is finished, the page will show a success message.

You're not done! You need to clone (download) the robot code to your computer in order to edit it on VSCode. (You'll need to be a part of the Team2530 Organization first.)
- Go to File > Clone Repo and select "Github.com".
- Under "Where to clone to", click the Browse button and select a location on your computer. (It doesn't matter where -- though it might be a good idea to put it somewhere you'll remember.)
- Under "Repository to clone", select "RobotCodeYYYY" (where "YYYY" is the current season.)
 - Hit "Clone the repo!"

### Basic use of GitKraken
Open the folder you saved the repo to (hopefully you remember where that is) in VSCode.

When you want to make edits to the code, click the Pull button in GitKraken. This downloads the latest version of the code to your computer and updates VSCode in real-time.

When you're done and want to upload the code to GitHub:
- Save (Ctrl + S) whatever you're working on in VSCode.
- If you're working on something experimental, incomplete, or untested (or just want to save your progress so you can edit at home), make a new branch by clicking the Branch button. (To switch back to another branch, double-click the branch you want to switch to.)
- Click the "View changes" button in the right panel of GitKraken, then click "Stage all changes."
- Add a (helpful) title and description of the changes you made, then click "Stage files/changes to commit".
- At this point, your "commit" is only saved on your computer. Make sure you click the Push button to upload your changes so that everyone can see them! (You'll see a little 2530 icon in the branch label if the commit is uploaded.)
- If GitKraken alerts you of a merge conflict, STOP! Do not proceed or try to resolve the issue. Ask a lead for help.