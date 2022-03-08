## Introduction to Version Control
Version control systems(VCS) help project contributors track the alterations made to the code and communicate with each other effectively, which makes it much easier to put new ideas into action while preserving the currently working code. There are two types of version control: centralized and distributed. The main distinction between them is that centralized VCSs keep the development history on a central server. That means everyone sharing the server also shares everyone’s work. On the other hand, on a distributed VCS, each collaborator has a local clone of the project's history. There isn’t a central entity responsible for the project's history, and each clone is a full backup of all the data. Git is a distributed type of version control system.

<br />

## Git
Git is free, distributed, and open-source software that was originally authored by Linus Torvalds in 2005. One of the striking aspects of Git that makes it differ from most other version control systems is the way it thinks of its data. Git basically takes "snapshots" of all the files and stores a reference to the snapshot every time collaborators commit. Git doesn't store the files that have not changed again for the sake of efficiency. It only stores a reference to the current identical file it has already stored. In this way, all the development history is more like a flow of snapshots from the perspective of Git.


<br />

## GitHub
GitHub is a hosting service site for Git. It provides a web interface to Git repositories and management tools while enabling efficient social coding. It comes with its own features along with the source code management functionality of Git. For instance, every repository on GitHub is equipped with a section for documentation, called wiki, to share detailed content about projects. With Wiki and many other features, GitHub is the most popular platform for the storage of development projects.

<br />

## Definitions[**[1]**](https://www.researchgate.net/publication/291327784_A_Quick_Introduction_to_Version_Control_with_Git_and_GitHub)
* **Version Control System (VCS):** a program that tracks changes to specified files over time and maintains a library of all past versions of those files
* **Git:** a version control system
* **<a name="repo"></a>repository (repo):** folder containing all [tracked](#track) files as well as the version control history
* <a name="commit"></a>**commit:** a snapshot of changes made to the [staged](#stage) file(s); to save a snapshot of changes made to the [staged](#stage) file(s)
* <a name="stage"></a>**stage:** the staging area holds the files to be included in the next [commit](#commit); to mark a file to be included in the next [commit](#commit)
* <a name="track"></a>**track:** a tracked file is one that is recognized by the Git [repository](#repo)
* <a name="branch"></a>**branch:** a parallel version of the files in a [repository](#repo)
* <a name="local"></a>**local:** the version of your [repository](#repo) that is stored on your personal computer
* <a name="remote"></a>**remote:** the version of your [repository](#repo) that is stored on a remote server; for instance, on GitHub
* <a name="clone"></a>**clone:** to create a [local](#local) copy of a [remote](#remote) [repository](#repo) on your personal computer
* <a name="fork"></a>**fork:** a copy of another user’s [repository](#repo) on GitHub; to copy a [repository](#repo);
for instance, from one user’s GitHub account to your own
* <a name="merge"></a>**merge:** to update files by incorporating the changes introduced in new [commits](#commit)
* <a name="pull"></a>**pull:** to retrieve [commit](#commit)s from a [remote](#remote) [repository](#repo) and [merge](#merge) them into a [local](#local) [repository](#repo)
* <a name="push"></a>**push:** to send [commit](#commit)s from a [local](#local) [repository](#repo) to a [remote](#remote) [repository](#repo)
* <a name="pull request"></a>**pull request:** a message sent by one GitHub user to [merge](#merge) the [commit](#commit)s in their [remote](#remote) [repository](#repo) into another user’s [remote](#remote) [repository](#repo)
* <a name="origin"></a>**origin:** a shorthand name for the [remote](#remote) [repository](#repo) that a project was originally [cloned](#clone) from. More precisely, it is used instead of that original repository's URL - and thereby makes referencing much easier.

<br />

## Basic Commands[**[2]**](https://github.com/joshnh/Git-Commands)

### Creating & Getting Repositories
| Command | Description |
| ------- | ----------- |
| `git init` | Initialize a [local](#local) Git [repository](#repo) |
| `git clone [url of repo]` | Create a [local](#local) copy of a [remote](#remote) [repository](#repo) |

<br />

### Snapshotting
| Command | Description |
| ------- | ----------- |
| `git status` | List the changes that Git sees at a particular time |
| `git add [file-name.txt]` | Add a file to the [staging](#stage) area |
| `git add -A or .` | Add all new and changed files to the [staging](#stage) area |
| `git commit -m "[commit message]"` | Once your changes are [staged](#stage), save those changes into the Git [repository](#repo) |
| `git rm -r [file-name.txt]` | Remove a file (or folder) |

<br />

### Branching & Merging
| Command | Description |
| ------- | ----------- |
| `git branch` | List [branches](#branch) (the asterisk denotes the current [branch](#branch)) |
| `git branch -a` | List all [branches](#branch) ([local](#local) and [remote](#remote)) |
| `git branch [branch name]` | Create a new [branch](#branch) |
| `git branch -d [branch name]` | Delete a [branch](#branch) |
| `git branch -m [old branch name] [new branch name]` | Rename a [local](#local) [branch](#branch) |
| `git push origin --delete [branch name]` | Delete a [remote](#remote) [branch](#branch) |
| `git checkout -b [branch name]` | Create a new [branch](#branch) and switch to it |
| `git checkout -b [branch name] origin/[branch name]` | [Clone](#clone) a [remote](#remote) [branch](#branch) and switch to it |
| `git checkout [branch name]` | Switch to a [branch](#branch) |
| `git checkout -` | Switch to the [branch](#branch) last checked out |
| `git checkout -- [file-name.txt]` | Discard changes to a file |
| `git merge [branch name]` | [Merge](#merge) a [branch](#branch) into the active [branch](#branch) |
| `git merge [source branch] [target branch]` | [Merge](#merge) a [branch](#branch) into a target [branch](#branch) |

<br />

### Pushing & Pulling
| Command | Description |
| ------- | ----------- |
| `git push origin [branch name]` | [Push](#push) a [branch](#branch) to your [remote](#remote) [repository](#repo) |
| `git push -u origin [branch name]` | [Push](#push) changes to [remote](#remote) [repository](#repo) (and remember the [branch](#branch)) |
| `git push` | [Push](#push) changes to [remote](#remote) [repository](#repo) (remembered [branch](#branch)) |
| `git push origin --delete [branch name]` | Delete a [remote](#remote) [branch](#branch) |
| `git pull` | Update [local](#local) [repository](#repo) to the newest [commit](#commit) |
| `git pull origin [branch name]` | [Pull](#pull) changes from [remote](#remote) [repository](#repo) |

<br />

### Inspecting & Comparing
| Command | Description |
| ------- | ----------- |
| `git log` | View changes |
| `git log --summary` | View changes (detailed) |
| `git log --oneline` | View changes (briefly) |
| `git diff [source branch] [target branch]` | Preview changes before [merging](#merge) |

<br />

## References

1.  [Blischak, John & Davenport, Emily & Wilson, Greg. (2016). A Quick Introduction to Version Control with Git and GitHub. PLoS computational biology. 12. e1004668. 10.1371/journal.pcbi.1004668.](https://www.researchgate.net/publication/291327784_A_Quick_Introduction_to_Version_Control_with_Git_and_GitHub) 
2.  https://github.com/joshnh/Git-Commands



