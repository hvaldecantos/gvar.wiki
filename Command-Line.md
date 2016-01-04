#### List SHA1
List all SHA-1 (Secure Hash Algorithm) commit identifications where a `.c` or `.h` file was added, changed or deleted in a git repository: 
```
$ gvar --list-shas
```
It can be specified with a range:
```
$ gvar --list-shas --rev-range=HEAD^^^..HEAD
```
