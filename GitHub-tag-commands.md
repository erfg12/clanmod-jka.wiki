## Creating a tag (or release) of an older commit

----------------------------------------

$ git tag -a v1.2 9fceb02 -m "Message here"

Where 9fceb02 is the beginning part of the commit id.

You can then push them up using git push --tags origin master

You can do git log to show all the commit id's in your current branch.