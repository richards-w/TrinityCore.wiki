This repository is built from a rebased copy of https://github.com/TrinityCore/TrinityCore.  This was necessary due to invalid author records in very old commits of the master branch.

To merge the original repo into this one, you must rebase from a specific commit.

1. Checkout the current revision from the TrinityCore source.
2. Find the commit hash at the head and copy it to a safe place.
3. Create a new branch called tcrebase.
4. Find the commit hash from the tag of the last merge.
5. In Git Extensions choose Commands > Rebase
6. Be sure you're on tcrebase branch.
7. For "Rebase on" select your target branch (master or 3.3.5).
8. Click the "Show options" link.
9. Check the "Specific Range" checkbox.
10. Enter the commit hash from the last merge on the "From (exc.)" box.
11. Set the "To" dropdown to tcrebase.
12. Click "Rebase."
13. If there are any errors the rebase was probably set up incorrectly.  Abort and try again.
14. If successful, merge tcbase into the target branch (master or 3.3.5).
15. Push the change to the remote.
16. Delete tcrebase.
17. Add a tag to the new commit with the commit hash from the parent repo (you saved this in step 1).
