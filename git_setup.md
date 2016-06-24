## get up and running with git

Assumption: you are using MS Windows. If not, you can do this on any other OS. 

I think the most appropriate system for us to use is the "Integration Manager Workflow" control system, described here: https://git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow. The big picture workflow is this: Option 1: users "fork" the repository to their own github site, clone their fork locally, make edits, push those changes to their fork online, make a pull request (PR) to the master repository. Option 2: users clone the master repository locally, make edits on a new branch, push up the branch, and make a PR to the master branch. *need to check out this option 2* !!

1. install github for windows, available here (https://desktop.github.com/). It will put two icons on your desktop, `GitHub` and `Git Shell`
1. run `Git Shell`, change directories over to the place you want to store this repository (`cd` to change directory)
1. type or paste this command `git clone https://github.com/NYNatHeritage/Regional_SDM.git`
1. voila, you now have a full and completely updated copy of the scripts in this folder. They are one folder down in the repository name (Regional_SDM)
1. you don't do any editing or script running in git - git is only for tracking changes in those files in the repository. So now open and run the scripts in your favorite R editor, such as R Studio. 

### Git basics for this project
1. in `Git Shell`, change directories into the repository folder, something like `cd G:\RegionalSDM\scripts\Regional_SDM`
2. in R Studio (or whatever your editor is), try running one of the scripts, improve it as needed, save it. Let's say you've modified the file "preproc_makeABrick.R."
3. back in Git Shell, type `git status` (in the repository), it will tell you the file has been altered.
4. type `git add preproc_makeABrick.R` to stage the file for commit.
5. type `git commit` You will have to write a commit message so a text editor will likely open up and ask for a commit message. A very short comment is appropriate. Because text editor integration may be funny (e.g. not work) in windows in this case, I tend to just add the message along with the commit command, with a -m switch, like this: `git commit -m "fixed file write error"`

### Updating your fixes to the repository online
The whole point for using this system is that it can handle ALL of our edits and fixes seamlessly and make sure edits don't get overwritten and everyone's fixes are integrated.

The 
