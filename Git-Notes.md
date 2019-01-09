git from starting onwards
----------------------------------

1.install git in ur system
2.set global user
  git config --global user.name "shiva krishna"

3.set email
   git config --global user.email "shivakrishna.d16@gmail.com"

4.git init

5.git remote add origin https://gitlab.com/shivakrishna12/my-app.git

6.git add .( before commit we need to run this command)

7. git commit -m "intial commit"

8.git push -u origin master

git push -u origin master --force(master to master)


git status

==========================================================

9. git branch(shows the all branches)

before creating new branch,compulsary we are in master branch(git checkout master)

10.git branch <new branch name>(create new branch from command line//)

11.git checkout <branch name>(switched to particular branch)

12.git checkout -b <new branch name>(this command creates new branch and switched to new branch)


13.after modified in some file
   
    git status(tell the status of the git)
    
    git add .(add all the changes)
    
    git add filename (add only particular file)

   git commit -m "commit message"


14.next changes push to newbranch first like


     git push origin <new branch name>

 
next checkout master 

   git checkout master
  
  git merge newbranchname

then if u want new branch ..create here.at that u will get updated code

  git status

  git push


=================================================================================

14. git pull
15.git diff