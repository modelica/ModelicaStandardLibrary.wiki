When changing from svn to git/github there are some important features of svn that are no longer (directly) available in git/github. Find below such a list and also suggestions how to fix the issues:

1. **Files cannot be locked in git/github** (-> use git-lfs)\
   When making a large restructuring of a repository or when accessing binary files (such as a Word document),
   it is standard in svn to lock the corresponding files or directories beforehand. As a result, when making "update",
   users get read-only versions of the file (so they notice that they cannot modify the file until the lock
   is released). Since git is a distributed version management system, there is no "lock" feature, because there
   is no central repository. Also github does not support this as an addon.
   This can be fixed by using git lfs (git Large File System), see below.

2. **Binary files cannot be practically handled in git** (-> use git-lfs)\
   Git is a distributed version control system. Therefore, a user has a local copy of a complete repository,
   *including the whole history and all branches*. When storing a binary file, such as a Word document,
   git cannot compress much, and therefore every commit basicaly stores another copy of the binary file.
   If binary files are large, the local memory consumption and the "push"-time can become excessive.\
   This can be fixed by using git lfs (git Large File System), see below.

3. **Holding several branches in the file system** (-> use download ZIP or svn checkout)\
   Sometimes one has to merge branches manually together. In svn it is usual in this case to "checkout" or
   "export" the different branches into different locations of the file system, and the make the
   merge 
   Github has the nice feature that it supports an svn interface. This means by making an *svn checkout*
   on a Github repository (using the URL from the github "Clone or download" button for the svn client). 



The consequences are drastic:
   **It is usually not practical to store Word documents in git/github**.\
   Besides  
   