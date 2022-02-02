We use GitHub as out application version control. Mata Elang Project is hosted on Github as a public organization for collaboration (https://github.com/mata-elang-stable).
The repository of Mata Elang is publicly accessible. Everyone can propose changes by forking the repository by using the pull request feature.

## Two Main Branches of Mata Elang
***Mata Elang repository*** have two main branches, `master` and `develop`. In generally, The **main branch** is derivation source for the **supporting branch**. 

<img src="https://user-images.githubusercontent.com/89955708/151509375-cdee61fa-e2c8-4461-8e36-5ce9e619c6e7.png" width="500px" alt="Two Main branches" title="Two Main Branches">

## Supporting Branches of Mata Elang
The **supporting branch** will exist during development, but at the end of development, they will be merged into the **main branch** and deleted. The following branches are supporting the main branch.
- `bugfix` 
- `feature`
- `release`
- `hotfixes`

<img src="https://user-images.githubusercontent.com/89955708/151321633-a4f9bee6-3c4a-4ced-ba03-cd46c86fab1e.png" width="800px" alt="Fig" title="Supporting branches">  <br>
Source : <a href="https://nvie.com/posts/a-successful-git-branching-model/"><i> https://nvie.com/posts/a-successful-git-branching-model/ </i></a>


## Each role of the branches is explained in the following table:

| Branch Name | Roles | Derivation Source | Merge Destination |
|:--:|:--:|:--:|:--:|
| **master** | **A branch to put the source that will be finally released. The origin of all support branches.** | **master** | **master** |
| **develop** | **A branch to put the source under development** | **develop** | **develop,master** |
| release  | A branch to put the source will be released next | develop | develop, mater|
| feature  | A branch to put the source under development of new features | develop | develop |
| bugfix  | A branch to fix bugs in the source under development | develop | develop |
| hotfix  | A branch to fix bugs in public sources | master | develop, master |

[>> Back to HOME](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki)