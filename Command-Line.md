#### List SHA1 commit ids
List all SHA-1 (Secure Hash Algorithm) commit identifications where a `.c` or `.h` file was added, changed or deleted in a git repository: 
```
$ gvar --list-shas
```
It can be specified with a range:
```
$ gvar --list-shas --rev-range=HEAD^^..HEAD
```
Note: a revision can be HEAD, a branch, a SHA1, a tag. The first one is not included in the range.

#### Show project age
Print the amount of days between the first and last commit:
```
$ gvar --project-inf
```

#### Extract commit messages
Allows to extract all commit messages in a text file named `commit.msgs`
```
$ gvar --extract-msgs
```
