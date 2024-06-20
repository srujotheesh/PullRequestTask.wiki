Welcome to the PullRequestTask wiki....By Sruthi👋!
This repository is committed to my learning journey📚, with a specific focus on using Git Bash to create pull requests (PRs).
---------------------------------------------------------------------------------------------------------------------------------------------------------
STEPS TO FOLLOW😊
-----------------
1.Download Git  
2.Install the Git in the System  
3.Create a folder by right click the mouse 🖱️or using git command🧾 "mkdir <foldername>"  
4.In the folder open the terminal if created using mouse or Using "cd <foldername>"  
5.Follow the commands format in the below picture🖼️,After "git init" create a text file in and save it.  
6.Check in which branch we are using "git branch" [If it is in master move to main (Command: git branch -M main)]  
7.Commit the file using "git commit" followed by "git add"  
    - if Not logined to github it shows error before performing commit do,  
        --> git config --global user.email <your-github-mail>  
        --> git config --global user.name <your-github-username>  
8.Then, To move local repo to remote repo,  
     - "git remote origin" and then "git push"   
9.Now By refreshing the git repository page we can view _the created text document_  
---------------------------------------------------------------------------------------------------------------------------------------------------------
![image](https://github.com/srujotheesh/PullRequestTask/assets/105485964/0b2bd3f2-b955-4e1d-a6bc-269a82786740)
       After doing the above process, In GitHub -> Settings⭐ ->Branches -> Add Branch Protection Rule -> In Repository branch patter -<branchname> and give restriction which you want.After adding rule, go to the terminal and create another branch _"git checkout -b <branchname>"_ .To check✅, whether the branch is moved from main -> <branchname> .After this open the text document and edit [Note📒: The changes in one branch will not change the document in another branch].Using "**git status**" used to verify✅ the text document is modified or not.  
       Again, "git add" and " git commit" are  performed,then move to GitHub a pull request will be shown.  
    -- In Pull requests, create a pull request with a collaborator. The colaborator get a invitaion to their github mail
    -- Then From Reviewers the colaborator need to accept the pull request to merge our changes.  

![image](https://github.com/srujotheesh/PullRequestTask/assets/105485964/c2c5cb23-0608-4f45-a908-16b69923ec91)
      The Below picture🖼️ gives the rough view of pull request pages,  

![image](https://github.com/srujotheesh/PullRequestTask/assets/105485964/c750c016-8215-4950-9720-4bafc50b7449)
     Here one can see the merged pull request done after changes done in other branch local repo to chnage it in main repository😊👍
![image](https://github.com/srujotheesh/PullRequestTask/assets/105485964/58d4d632-a9fc-4c18-82c8-a2f6e51e49ba)
 To learn more view other tasks and projects.........👋👋👋

  _**GIT COMMANDS DESCRIPTION🏫**_
  -----------------------------
   - **git init** -> With the help of this command, you can create a new Git repository in your current directory and store all of your project's configuration and version history in a hidden.git folder.
   - **git status** -> This command displays the untracked files, changes not staged for commit and changes to be commited
   - **git add <filename>** -> This commands explains the file that changes to be commited need to be added to staging area.
   - **git commit -m "/*resonable message*/"** -> It commits to the local repository
   - **git remote add origin <repository-url>** -> It enables you to push and pull changes from a remote GitHub repository to your local repository.
   - **git push origin <branchname>** -> It transfers your changes to the relevant branch on the remote repository from the designated local branch.
   - **git branch** -> Lists all the branches in your repository, indicating the current active branch
   - **git checkout -b <newbranchname>** -> Creates a new branch with the specified name and switches to it, allowing you to work on a separate line of development.
