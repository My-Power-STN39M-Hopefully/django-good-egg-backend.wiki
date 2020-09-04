Found a maximum baller stuff its called hub: https://hub.github.com/#developer

### How to install: 
`brew install hub`

Example of use (in repo): `hub browse -- issues`

### BALLIN
If you add this to your ~/.bash_profile

```
#Set git to use hub
git(){
     command hub "$@"
}
```

Whenever you run the “git” command in your bash it will instead use “hub”.

_NOTE running:_
`git remote set-head origin development`

Will make it so that pull requests made will use “development” as the base. If that is not run you will need to specify you want “development” to be the base branch like so:
`git pull-request -b development`

_NOTE:_
That command needs to be run on each repo for it to apply

### MAXIUM BALLIN
With the above added (in your project repo) you can run: `git issue`
This will list the current issues.

And running: `git pull-request -i 22`
Will create a pull request that **REPLACES** the issue with the number stored in the `-i` flag eg. `git pull-request -i 22` will replace issue #22 and `git pull-request -i 12` will replace issue #12. (edited) 