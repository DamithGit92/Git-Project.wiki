### Welcome to the Git-Project wiki!


![Git Branches Diagram](https://user-images.githubusercontent.com/66490235/200473611-361fafb7-51eb-4c33-b1ed-b3cfe350ef9e.jpg)


`ls -ltr`

`mkdir Final-Project`

`cd Final-Project/`

`mkdir Git`

`cd Git/`

	#Create production Repo

`git init Production/`

`cd Production/`

	#Create Initial version file
`vim index.html`

`git add .`

`git commit -m "Initial Version"`

	#Create Testing & Dev Repos under master branch

`git branch`

`git checkout -b Testing`

`git checkout -`

`git checkout -b Dev`

`git branch`

	#Create Feature-1 & Feature-2 Repos under Dev branch

`git checkout -b Feature-1`

`git checkout Dev`

`git checkout -b Feature-2`

`git branch`

	#Update index file under Feature-2 branch

`vi index.html`

`git add .`

`git commit -m "Added first <H1> tag"  `

`vi index.html                         `

`git add .                             `

`git commit -m "Several <P> tags added"`

`vi index.html                         `

`git status                            `

`git add .                             `

`git commit -m "Content Updated"       `

`git status                            `

`git checkout Dev                      `

	#compare differances between Dev and Feature-2

`git diff Dev..Feature-2               `

	#Update index file under Feature-1 branch

`git checkout Feature-1                `

`vi index.html                         `

`git add .                             `

`git commit -m "Body STYLES added"     `

	#Merge Feature-2 with Dev branch

`git checkout Dev                      `

`git merge Feature-2                   `

`git diff Dev..Feature-2               `

	#Rebase Feature-1 with Dev

`git diff Dev..Feature-1               `

`git rebase Feature-1                  `

`git diff Dev..Feature-1               `

`git status                            `

	#Tag with release version 1.0.0

`git tag -a REL01.00.00 -m "This is Release version 1.0.0" `

	#Merge Testing and Dev branches

`git checkout Testing                                      `

`git diff Testing..Dev                                     `

`git merge Dev                                             `

`git diff Testing..Dev                                     `

	#Merge Testing with master

`git checkout master                                       `

`git diff master..Testing                                  `

`git merge Testing                                         `

	#Update index file under Feature-1

`git checkout Feature-1                                    `

`vi index.html                                             `

`git status                                                `

`git add .                                                 `

`git commit -m "<H1> STYLES added"                         `

	#Merge Feature-1 with Dev branch

`git checkout Dev                                          `

`git diff Dev..Feature-1                                   `

`git merge Feature-1                                       `

`vi index.html                                             `

	#Tag with release version 2.0.0

`git tag -a REL02.00.00 -m "This is Release version 2.0.0" `

	#Merge Testing and Dev branches
	
`git checkout Testing                                      `

`git diff Testing..Dev                                     `

`git merge Dev                                             `

	#Merge Testing and master branches

`git checkout master                                       `

`git merge Testing                                         `

	#Update index file under Testing branch

`git checkout Testing                                      `

`vi index.html                                             `

`git add .                                                 `

`git commit -m "Left Body padding added"                   `

	#Updated release version tag with 2.0.1

`git tag -a REL02.00.01 -m "This is Release version 2.0.01"`

	#Merge Dev and master branches with Testing branch

`git checkout Dev                                          `

`git merge Testing                                         `

`vi index.html                                             `

`git checkout master                                       `

`git merge Testing                                         `

`vi index.html                                             `

`git status                                                `

![Git-GUI Branch History](https://user-images.githubusercontent.com/66490235/200474552-5bbff985-250a-42d6-995d-76271073fa3a.JPG)

    #Branch name change *master* to *Production*                    

`git checkout -b release master                            `

`git push -u origin release                                `

`git branch -d master                                      `

`git push --delete origin master                           `

`git remote prune origin                                   `

![Git-GUI Branch History2](https://user-images.githubusercontent.com/66490235/200475002-58d608a2-850f-40bb-8dff-e9b83f3680d9.JPG)
