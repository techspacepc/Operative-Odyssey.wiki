# GitHub Desktop
-  Checking out commits
    - Think something worked in a previous version? You can always go back to check out if it did or did not by using the checkout function in GitHub desktop. Simply find the commit you want to go back to, right click it, and press *Checkout commit*. Can't find the commit ID in the history but you know the commit ID? You can use Git Bash to checkout branches by ID, `git checkout f614e5a`
-  Stashing changes
    - Working on your own branch and your teammate needs help? You can switch to their branch, which will prompt you to stash your changes. Your changes will be safely stored locally on your branch, so commands in Git Bash or actions with GitHub Desktop, will not overwrite your stash when on other branches.
-  Amending commits
    - Did you just push and realised you forgot something? You can right click your most recent commit and press *Amend commit*, this will take it back from the history, then you can change it up before pushing it again. Note: *Amending* is a process where a partial rewrite of the git history is done, it should not be used to revert features that didn't work. Commits cannot be *Amended* on the *main* or *dev* branch.
-  Committing Assets `f614e5a`
    - Commit assets seperate from code (and optionally scene change, if not denote it within the commit message/description)
-  Commiting Code `84d1300`, `3a33ed0`
    - Code commits should have cohesion, scripts that are not related to eachother should be seperate commits.
    - If it is not seperated, and it is needed somewhere else (Cherry Pick), then you'll have to utilise Git Bash (or undoing the commit in GitHub) to extracts what you need.
-  Reverting commits
    - For reverting commits, having a clean git history is incredibly helpful as well. Else the same process as in Commiting Code will have to be done. All that a revert does is invert the changes you made in the selected commit, inverting the *diff*. Thus file creation results in file removal, and changes results in the inverse being done.
-  Commit messages
    - Keep your commit messages clear. Recommended by GitHub Desktop, these commit messages shoudld be fewer than 50 characters. Extra information can be placed in the description of the commit. 
    - Can't think of a name? Feed GPT some of your code or describe what you've done, and ask it to generate a commit message with fewer than 50 characters. If you can't think of a description (if needed) either, you can also ask it for that.
-  File sizes 
    - Before you commit assets, check the file sizes of these assets If they're large (e.g. >5MB) check what you can with compression or different extensions. For example, `.jpg` is a more size-efficient format than `.png`. Maybe you can even not use the asset if it's big and know it will be placeholder anyway.
-  Moving scripts `ba777e6`
    - Moving scripts should be done in a meticioulous manner, you shouldn't move a script that you made changes to. Else the diff in the git will not highlight these, due to deleting and creating the file (moving) since you refoldered it, which would first give one completely red *diff* and one completely green *diff*, later when it's commited it'll be illustrated as moving with a blue arrow in the GitHub Desktop history.
-  Moving Folders/Refoldering
    - Moving folders/refoldering should be done with caution. If it's a directory that is solely yours and you know nobody will touch it, feel free to make your own folders/change it up. But do not refolder pre-existing folders when there are branching branches, this'll make us run into a lot of merge conflicts later on, that's why I restructured the project when there were no (except Jill, thanks Jill) branching paths.
-  Commiting after not having commited for a long time
    - Depending on what you're working on, it could be that you've a lot of different individually working systems developed. You can split these up into seperate commits by checking the boxes next to the change of what you do want and do not want to include in the commit. 
-  Committing selected code lines
    - If you want to go even further with splitting it up, because you've a complicated overarching system, but it exists in primarly one script, do not fret, since you can select the individual code lines you want to commit. (Note: the usage of this probably isn't that common within Unity, since scripts are reasonably short and self-composed, but it's still good to know in case it happens).
-  Scene changes
    - Scene changes are tricky. First of all, do not make scene changes to the Main scene, those will be discarded upon merging (besides cause a conflict that has to be resolved first by discarding the changes). Make a copy of the Main scene (or whatever the relevant scene is in your context), and work in there. You can't see what you changed within the scene in a commit, so be sure to commit scene changes here and there to keep track of your progress and changes, can also help to prevent loss of work due to potential crashes. It's also helpful to have these seperate commits for your scene, since you can always go back to an earlier scene state within your git history if you've screwed something up. Especially if you're CTRL+S prone, this will help a lot. 
-  Scene switching
    - When switching branches, the scene doesn't directly update. Be sure to always reopen the scene that's relevant on the branch you're going to, to prevent confusion of 'Why does it not match?' - because it's your old scene and not the one on the branch you switched to.
-  Merging (dev to branch)
    - When your work is ready to be merged to dev, you've to first merge the dev branch to your branch, this'll often result in a lot of commits being put on your branch - prompting you to want to push it. Do not push this merge untill you've tested if everything still works (and resolve conflicts if you've any before hand). If there are big conflicts with code, communicate with the relevant teammate of how you should go about this. (So that you don't accidentally discard their work).
-  Scene Merging & Prefabs
    - Once you've done the step above make sure you can get your features working within the Main scene by the use of Prefabs. If it works, great! But do not save the main scene, since that'd still conflict. When it's approved and merged to dev then these prefabs will be dragged into the main scene, assuring a smooth addition of your features - since you tested it on main scene with the same prefabs. Testing here will also be done, since the versions here can still differ depending on where you feature is in the merge queue.
-  Code merge conflicts
    - When dealing with merging code, conflicts can arise, it should be discussed with the author of the script what the final merge should look like.

# Git Bash
-  Commit ID
    - Commit IDs are vitally important, and are very helpful to allow you to quickly navigate to changes you've made. It'll surpass having to filter on a branch, directly finding the commit you're referring to since <u>every commit ID is unique</u>
-  Soft reset
    - This can be useful if you need to extract specific changes.
-  Hard reset
    - You won't be using this, unless there's a HEAD mismatch in which case I'll instruct everyone to use this command to a specific commit ID.
-  Force pushing
    -   I've decided that nobody but me will force push in this project. 
-  Stashed changes
    - As said before, it's saved to run commands on other branches while you still have stashed changes on another branch. 

# GitLab 
-  Making Merge Requests
    - I will live demo this.
-  Reviewing Merge Requests
    - Same goes for this.
-  Giving feedback/reading feedback/applying feedback
    - And this too.
-  Description template
    - I will add this in the future, and it will show up by default in the merge request description.

# Git ignore
-  Import folder
    - The import folder can be used to locally download tools, or to keep temporary assets on the project locally, but not in the repository. Personally I use this for the PlayerPrefs Editor as of right now, since I don't want that to be part of the project, but do use it to debug PlayerPrefs.
-  Pathing
    - .gitignore uses pathing just like your explorer does, if you give the path of a specific folder within the gitignore, it will ignore the folder and the contents of it. 
-  Wild cards (*)
    - There are several wild cards that you can use within the .gitignore though * is the most important, it will ignore any occurences of the folder/file you define. e.g. `*Import`.