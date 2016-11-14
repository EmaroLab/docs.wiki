# Overview:

this guide tells you how to create a repository that is composed by sub-repositories (sub-modules). This is used within ROS architecture to collect in a single folder several and independent packages that can be used together. 

Usually the parent repository (the projects) contains the documentations, ROS launchers and the link to the repository of each sub-module. This link is static (a snapshot) and it is set during project creation. Nevertheless, you can update this link during project cloning.

## Create a Project
to create a project in github (as a snapshot sub-modules):
- create a new repository from web
- clone this (empty) repository in you machine:

		git clone <https://github.com/proj>
- add sub repositories to this project by typing (for each repository): 

		git submodule add -b <branch_name> <https://github.com/submodul/rep1>
- push those changes:

		git commit -m "comment"
		git push origin master

## Clone the Project
to clone and update your project on local machine:
- clone the project:

		git clone <https://github.com/proj>
- go into the cloned folder:

		cd proj
- initialise all sub-modules at once:

		git submodule update --init --recursive --remote
- update all files and checkout to a specific branch (master in this case):

		git submodule foreach git pull origin master
		git submodule foreach git checkout master

## To make changes on the sub modules
every time you want to change something inside the sub modules do it from the sub-repository (not from the parent project repository) in order to have consistent commit and push. Than, if you wish commit and push parent repository to update the snapshot to those updated sub-modules.  