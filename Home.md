p5js -- Porject Home 
--------------------
### Project branch organization and purpose (Note: explanation can be re-worded so that it is suitable to middle school students )

1. Project features are branches where the actual work takes place.
2. All changes will be pushed to feature branches. 
3. If the feature's objective is reached, changes are merged to the develop
 branch and the feature branch is removed and a new feature branch can be
 created for new objectives. 
4. If feature branch objective is not reached, branch can be left for the future
 or removed. 
5. Branches will be project features and named according to issues created (note: issues are numbered, so branch features
 will have this issue number associated with it ) and should be related to a feature's objective. 

Note: instructions assume [git](https://git-scm.com/ "Official git site") is installed in your computer. 

**Instructions:**

1. Clone this repository to a directory (a folder) in your computer.
 1. `git clone https://github.com/aurelianonava/myp5js.git 
3. Check for Github repository connection:
  1. `git remote -v` and  you should see:
  ![git remote -v](https://github.com/aurelianonava/myp5js/wiki/img/git-remote-v.png)
4. Project branches need to be tracked:
  1. To track a branch named `project-01`
    1. git checkout --track origin/project-01
    2. To check if you are tracking desired branch (check from branch):
      1. git remote -v 
 

Instructions for first project:
[Project: addEllipseToCanvas](https://github.com/aurelianonava/myp5js/wiki/1-addEllipseToCanvas "Project: addEllipseToCanvas") 
 

