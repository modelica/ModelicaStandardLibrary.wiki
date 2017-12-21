When changing from svn to git/github there are some important features of svn that are no longer (directly) available in git/github:

1. **Files cannot be locked in git/github*\
   When making a large restructuring of a repository or when accessing binary files (such as a Word document),
   it is standard in svn to lock the corresponding files or directories beforehand. As a result, when making "update",
   users get read-only versions of the file (so they notice that they cannot modify the file until the lock
   is released). Since git is a distributed version management system, there is no "lock" feature, because there
   is no central repository. Also github does not support this as an addon.\
   The consequences are drastic: **It is usually not practical to store Word documents in git/github**. 
   