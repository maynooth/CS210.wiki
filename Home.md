## Welcome to Maynooth/CS210 wikipedia, an encyclopedia for nerdy beginner in algorithm, data structure, GitHub or anything related.

### Introduction

**GitHub**
> _<p style="font-family:serif">GitHub is a Git repository web-based hosting service, which offers all of the distributed revision control and source code management (SCM) functionality of Git as well as adding its own features.</p> --Wikipedia ["GitHub" page](http://en.wikipedia.org/wiki/GitHub)_

<span style="font-family:serif">We could use GitHub to share our code, new project, or improve other member's code, commit the change and reason, make study and work more productive.</span>

***

### Installation Wizard ###
**Windows**  
Download the Git for Windows by click [here](http://msysgit.github.io/), and follow the instructions. Reboot your computer, and the installation will be complete.  

**Debian-based Linux**  
Debian-based Linux, such as Debian, Ubuntu (and its distribution in different uses e.g. Kubuntu, Edubuntu) could follow these steps:  
    
1. Open a new terminal window, or press _Ctrl+Alt+T_ hotkey if you want.  
2. Enter `git`, if it print error instead of help information, enter `sudo apt-get install git` to install git. If the user password required type the password (which will not show on the screen) and press Enter. Please note that the terminal is case sensitive, so make sure every letter in the command is in correct case.  
3. Once the installation finished, you could type `git` to see if it print out the default help information.  
  

***

### Configuration ###
Once you finish the install process you could configure your git client. At this moment, I would like to prompt you that the Git for Windows and git on Debian-based Linux has slightly different. For Windows, you might noticed you have "Git Bash" after the installation, that is an independent terminal session which has no connection to the default terminal application of Windows, Command Prompt or cmd.exe. Which means if you want to allocate the git folder (or directory) for Git Bash quickly you probably need to use default Windows Explorer to go to that folder and right click the blank and choose "Git Bash", but in Debian-based Linux, the git is an application without a "terminal shell", you could use it via the default terminal shall and run it with argument (or parameter, switch). You could change the current directory use "ls" command, which I will cover it later.  

**Basic Configuration**  
    
1. Choose a folder as your GitHub working folder. For instance, on Windows I assume it is `D:\github\` and in Ubuntu, I assume it is `~/Documents/github/`. And I will demonstrate how to use GitHub at these 2 folders.  
2. Go to the working folder and start Git Bash (for Windows) or Terminal (Linux). Add your GitHub account to it by type and run following code, change MY_USER_NAME and MY_EMAIL to your own information:  
`git config --global user.name "MY_USER_NAME"`  
`git config --global user.email "MY_EMAIL"`  
3. Download the repository to your local machine, in here we call it "clone", and in this case we clone /maynooth/CS210 to the working folder, you could easily find the clone link in each repository. Or you could simply download the zipped file by click _Download ZIP_ on that page:  
`git clone URL`  
where _URL_ is the address of git file, in this case it is _https://github.com/maynooth/CS210.git_.    
After the command complete you can see you will have a new folder named "CS210" under your working folder, and it is the newest version at that moment.  
4. After this you could use your code on your own purpose. Enjoy!  

**Revision and Commit**  
Once you revised your code and willing to push, which is a term of "upload" in git, first you should make sure you have the correct access right to upload to its origin. In this case, we already cloned the CS210 repository and if you are one member of CS210 you could push it back. But if you are not a part of this repository, you could only push it to the repository which you have the correct access right.  
But don't be hurry! Before you push the branch, you must notate what have you done, which we call it "commit" here, to allow other people understand your code and the reason of revision. If you do not willing to do so, no one could understand your code by one glimpse.  
    
1. After the revision you should check the status by typing `git status` in the terminal. It will show you which file has been modified, and which file are new and has not been tracked yet. You could add file to tracking list and add the commit by typing:  
`git add filename`  
`git commit filename -m "MESSAGE"`  
where _filename_ is the name of file which you have modified, or you could use _[wildcard characters](http://en.wikipedia.org/wiki/Wildcard_character)_ by typing * instead of filename. It will include all files in the git branch. Furthermore, fill _MESSAGE_ as your reason of revision.  
2. And check the status again, confirm that all files you tend to push are tracking. By typing `git push` to push the git branch to its default repository. In this case, is maynooth/CS210. Then it will request your account email and password. And, as I mentioned above, you have to had the correct access right to push the branch. If you don't have it the pull procedure will be failed. By push the branch to your own repository by typing:  
`git push remote branch`  
where _remote_ is the destination repository and you can find _branch_ name on the repository page or, in the .git/config file of your own repository. The original _remote_ value is "origin". In this case if I do `git push origin master` the effect is same as `git push`.
3. After these procedures, you can see that the modified files and new files are on the GitHub repository page.  

**Pull**  
Pull is the term of "update" in git. It will keep your local working folder up to date. Once you run `git pull` it will automatically download the newest files in the repository. Unlike `git clone` which acquire a certain URL to clone, `git pull` allows you update your working folder as long as your current directory is the one which you want to update.  
For instance, we could do `git clone https://github.com/maynooth/CS210.git` at `D:\github\` (in Windows) or `~/Documents/github/` (in Linux) when we clone maynooth/CS210, but if CS210 folder is already exist, this command will not be execuate. Otherwise if we are current at `D:\github\CS210\` or `~/Documents/github/CS210/` we just need to run `git pull` to keep everything up to date. This is the difference between 2 commands.  

***

### Useful Reading ###
[Setting up a repository](https://www.atlassian.com/git/tutorials/setting-up-a-repository)  

***
### Edit Info ###
starkshaw at 00:20 Nov, 27, 2014.