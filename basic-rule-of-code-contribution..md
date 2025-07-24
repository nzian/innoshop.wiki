 # Basic Rules to contribute a git managed project

## Project setup
When its either a open source or public project or a private project and owner add you add as a contributor then for project setup in your local do as follows
* Go to project git url. for example [Innoshop project github url](https://github.com/nzian/innoshop/)
* Then fork the project with a suitable name for example innoshopdev.
* Clone the repository into in your local web server root folder. if you already fork the project with a suitable unique name then no need to rename.
* Follow the all step to setup the project. like if its a laravel project then first install composer dependency, then migrate(before migrate create a database and update .env file as required), then build asset if necessary.
* Reload the web server and go to browser and check project is load properly, otherwise contact project owner.
## Before add new code
So local environment is ready and project run properly. Now you can plan to contribute to the project. Follow bellow set of rule to make contribution with no hassle.
* First you need to pull from the remote repository if any. you can pull from remote then merge into your local branch. for example all code are merge in remote master branch. normally it can be main or master. but it can be any branch as default. so your first task is git pull or fetch upstream. normally we add upstream as remote origin. or you can go to browser and sync fork and then git pull in local or you can use ide plugin (git lense or desktop github gui for those tasks.

## Creating Branch
When code are updated then before change any code create a branch.
* You can create a branch of module you want to work. for example you want to changes frontend theme then name of the branch can be frontend-theme-change. then add or update code in the project.
## Push code
When all code add or update done. then push the code. 
* Commit the code and push those code on that branch and then make a pull request. 
## Be careful
conflict issue, forget to pull or project not work after merge.
* If you know how to resolve conflict then you can try. otherwise talk with owner or senior developer in the team.
* if you forget to pull then you can discart all changes if small then follows above otherwise changes all code and commit but not push before push go to master branch and pull then merge with new branch then push the new branch to the remote.
* If project not work then discuss with senior developer or project owner.