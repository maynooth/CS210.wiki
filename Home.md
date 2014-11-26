## Welcome to Maynooth/CS210 wikipedia, an encyclopedia for nerdy beginner in algorithm, data structure, GitHub or anything related.

### Introduction

**GitHub**
> _GitHub is a Git repository web-based hosting service, which offers all of the distributed revision control and source code management (SCM) functionality of Git as well as adding its own features. --Wikipedia ["GitHub" page](http://en.wikipedia.org/wiki/GitHub)_

We could use GitHub to share our code, new project, or improve other member's code, commit the change and reason, make study and work more productive.

### Installation Wizard ###
**Windows**  
Download the Git for Windows by click [here](http://msysgit.github.io/), and follow the instructions. Reboot your computer, and the installation will be complete.  

**Debian-based Linux**  
Debian-based Linux, such as Debian, Ubuntu (and its distribution in different uses e.g. Kubuntu, Edubuntu) could follow these steps:  
1. Open a new terminal window, or press _Ctrl+Alt+T_ hotkey if you want.  
2. Enter `git`, if it print error instead of help information, enter `sudo apt-get install git` to install git. If the user password required type the password (which will not show on the screen) and press Enter. Please note that the terminal is case sensitive, so make sure every letter in the command is in correct case.  
3. Once the installation finished, you could type `git` to see if it print out the default help information.  
  

### Configuration ###
Once you finish the install process you could configure your git client. At this moment, I would like to prompt you that the Git for Windows and git on Debian-based Linux has slightly different. For Windows, you might noticed you have "Git Bash" after the installation, that is an independent terminal session which has no connection to the default terminal application of Windows, Command Prompt or cmd.exe. Which means if you want to allocate the git folder (or directory) for Git Bash quickly you probably need to use default Windows Explorer to go to that folder and right click the blank and choose "Git Bash", but in Debian-based Linux, the git is an application without a "terminal shell", you could use it via the default terminal shall and run it with argument (or parameter, switch). You could change the current directory use "ls" command, which I will cover it later.  

**Basic Configuration**  
1. Choose a folder as your GitHub working folder. For instance, on Windows I assume it is `D:\github\` and in Ubuntu, I assume it is `~/Documents/github/`. And I will demonstrate how to use GitHub at these 2 folders.  
2. Go to the working folder and start Git Bash (for Windows) or Terminal (Linux). Add your GitHub account to it by type and run following code, change MY_USER_NAME and MY_EMAIL to your own information:  
`git config --global user.name "MY_USER_NAME"`  
`git config --global user.email "MY_EMAIL"`  
3. Download the repository to your local machine, in here we call it "clone", and in this case we clone /maynooth/CS210 to the working folder, you could easily find the clone link in each repository. Or you could simply download the zipped file by click _Download ZIP_ on that page:  
`git clone https://github.com/maynooth/CS210.git`  
After the command complete you can see you will have a new folder named "CS210" under your working folder, and it is the newest version at that moment.  
4. After this you could use your code on your own purpose. Enjoy!  


