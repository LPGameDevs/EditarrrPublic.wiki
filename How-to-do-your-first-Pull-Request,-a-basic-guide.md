Steps to do your first PR! (assuming a working knowledge of git). Screenshots/Improvements to come. Git commands are likely correct, but not correct in every circumstance

1. Prerequisites: download Unity, make a github account, install git command line tools if needed by your OS
2. Set up SSH key https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
3. in a reasonable directory, git clone git@github.com:LPGameDevs/EditarrrPublic.git 
4. change to the newly created directory, and run "git status" to make sure everything looks good
5. Fork the repository and set upstream to your forked version (git remote add upstream git@github.com:{{youruser}}/EditarrrPublic.git), replacing {{youruser}} with your github username (I think)
5. checkout a new branch "git checkout -b MyFirstChange"
6. Open Unity, make your changes
7. do the git stuff for your changes (git commit -a -m "useful commit message"), replacing what is inside the quotes with a useful commit message
8. git push --set-upstream upstream MyFirstChange
9. open a PR in github (should be UI to do this automatically if you've forked correctly)