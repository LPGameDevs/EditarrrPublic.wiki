*Screenshots/Improvements to come. Git commands are likely correct, but not correct in every circumstance*

### Assumptions 

- A working knowledge of git
- Unity already installed
- Already have a github account
- Git installed on computer

**Assuming **). 

### Steps to do your first PR! 


1. Set up SSH key - [Instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
2. In a reasonable directory clone the repo - `git clone git@github.com:LPGameDevs/EditarrrPublic.git` 
3. Change to the newly created directory, and run `git status` to make sure everything looks good.
5. Fork the repository and set upstream to your forked version `git remote add upstream git@github.com:{{youruser}}/EditarrrPublic.git)` - replacing {{youruser}} with your github username.
5. Checkout a new branch `git checkout -b {{my_first_branch}}` - replacing {{my_first_branch}} with the name of your changes
6. Open Unity, make your changes
7. do the git stuff for your changes (git commit -a -m "useful commit message"), replacing what is inside the quotes with a useful commit message
8. git push --set-upstream upstream MyFirstChange
9. open a PR in github (should be UI to do this automatically if you've forked correctly)