1.to create pull request and merge remote branch to master.
2.Merge local branch changes to local master and push to remote
 mkdir git_local
 cd git_local/
git clone https://github.com/manasashetty15/DevopsTraining.git
cd DevopsTraining/
git branch hello-branch
git checkout hello-branch
 ls -la
 git checkout master
 ls -la
 git push origin hello-branch

 
  touch hello.txt
 git status
 git add hello.txt
git commit -m "added hello.txt"
 git push origin hello-branch

 
 git branch world-branch
git checkout world-branch
 vi touch.txt
git add touch.txt
 git commit -m "added touch.txt"
 git checkout master
 git merge world-branch
git push origin master

