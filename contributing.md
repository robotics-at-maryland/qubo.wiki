Once you have access to the [git repo](https://github.com/robotics-at-maryland/qubo):

**_PLEASE MAKE SURE TO NEVER PUSH TO MASTER OR ANY OTHER ACTIVE BRANCH UNLESS YOU’RE SURE THAT’S WHERE YOUR CODE SHOULD GO_. **
An accidental push  can be undone, but pushing to it accidentally still means someone will have to go and revert the changes and other people might have already pulled your changes in the meantime. 

    
Clone the [repo](https://github.com/robotics-at-maryland/qubo) if you haven’t already.

1) open a terminal and use the following 

`$ cd qubo`

`$ git branch <new branch name>`

2)  This part is really important and easy to forget!

`$ git checkout <new branch name>`

3) make and commit your changes, when you’re ready to share it you can then push it to the new branch.

`$ git push origin <new branch>` 

Once you think you’re finished open a pull request, the easiest way is to go to the github page and click the ‘pull request button’ and then for the ‘compare branch’ put your new test  
