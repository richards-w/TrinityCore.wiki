This repository is built from a rebased copy of https://github.com/TrinityCore/TrinityCore.  This was necessary due to invalid author records in very old commits of the master branch.

To merge the original repo into this one, you must rebase from a specific commit.

1. Find the commit hash of the top commit in the source repository and copy it to a safe place.
2. In Git Extensions checkout the most recent merge commit for the branch you want to merge (master or 335)
3. Find the commit hash from the tag of the last merge.
4. In Git Extensions choose Commands > Rebase
5. For "Rebase on" select your working branch.
6. Click the "Show options" link.
7. Check the "Specific Range" checkbox.
8. Enter the previous commit hash from the last merge om the "From (exc.)" box.
9. Select the source branch from the "To" drop down.  Be sure you're selecting the correct source branch (master or 335).
10. Click "Rebase."
11. If there are any errors the rebase was probably set up incorrectly.  Abort and try again.
12. If successful, push the change to this repository.
13. Add a tag to the new commit with the commit hash from the parent repo (you saved this in step 1).
