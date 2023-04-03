*Screenshots/Improvements to come. Git commands are likely correct, but not correct in every circumstance*

### Assumptions 

- A working knowledge of git
- Unity already installed
- Already have a github account
- Git installed on computer


### Video Guide

[![Video Guide to Editarrr Contributing](https://img.youtube.com/vi/GOCWatlXC2U/0.jpg)](https://www.youtube.com/watch?v=GOCWatlXC2U)


### Steps to do your first PR! 


1. Set up SSH key - [Instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
2. In a reasonable directory clone the repo - `git clone git@github.com:LPGameDevs/EditarrrPublic.git` 
3. Change to the newly created directory, and run `git status` to make sure everything looks good.
4. Fork the repository and set upstream to your forked version `git remote add upstream git@github.com:{{youruser}}/EditarrrPublic.git)` - replacing {{youruser}} with your github username.
5. Checkout a new branch `git checkout -b {{my_first_branch}}` - replacing {{my_first_branch}} with the name of your changes
6. Open the project in Unity and make your changes
7. Commit your changes `git commit -am "useful commit message"`, replacing what is inside the quotes with a useful commit message
8. Push your changes back up to github - `git push --set-upstream upstream my_first_branch`
9. Open a PR (Pull Request) in github (should be UI to do this automatically if you've forked correctly)