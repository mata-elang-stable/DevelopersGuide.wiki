We use GitHub as a source code platform for version control and publish Mata Elang to the public.

## Version Control



## Branch Control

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

| Branch Name | Role | Derivation Source | Merge Destination |
| --- | --- | --- | --- |
| master | A branch to put the released version. |  |   |
| develop | A branch to store the developing source code | master | release |
| release | A branch to put the version to be released next | develop | develop, mater |
| feature-* | A branch to put the source code for the development of new features | develop | develop |
| bugfix-* | A branch to fix bugs of the developing version | develop | develop |
| hotfix-* | A branch to fix bugs of the released version | master | develop, master |

[>> Back to HOME](https://github.com/mata-elang-stable/developersguide/wiki)

